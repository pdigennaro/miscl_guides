# Concurrency and the JVM: Threads, Virtual Threads, Memory, GC and Diagnostics

Java has had threads since version 1.0, and `java.util.concurrent` since Java 5. Java 21 added **virtual threads**, which make the simple thread-per-request style scale to hundreds of thousands of concurrent tasks, and Java 25 finalized **scoped values** while **structured concurrency** is still in preview. Underneath all of it sits the JVM: its memory layout, garbage collectors, class loader and JIT compiler decide how fast and how predictably your code runs.
This guide covers both halves: the concurrency toolkit (threads, executors, `CompletableFuture`, locks, atomics, concurrent collections, the Java Memory Model, virtual threads, structured concurrency, scoped values) and the JVM you operate in production (memory areas, choosing a GC, class loading, JIT and startup, JFR/JMC, `jcmd`/`jstack`/`jmap`, heap dumps, tuning flags and containers).

Versions are a snapshot as of December 2026: the baseline is **Java 25 LTS**. Preview APIs (structured concurrency) are marked and may change in later releases. Language basics are in [The Java language](01-java-language.md); production JVM flags for Spring Boot apps, container images, CDS/AOT and native images are discussed from the packaging side in [Spring core and Boot](05-spring-core-and-boot.md).

## Table of Contents

1. [Concurrency on the JVM: models and choices](#1-concurrency-on-the-jvm-models-and-choices)
2. [Threads](#2-threads)
3. [Executors and thread pools](#3-executors-and-thread-pools)
4. [CompletableFuture](#4-completablefuture)
5. [synchronized, wait/notify and locks](#5-synchronized-waitnotify-and-locks)
6. [Atomics and VarHandles](#6-atomics-and-varhandles)
7. [Synchronizers: latches, semaphores and barriers](#7-synchronizers-latches-semaphores-and-barriers)
8. [Concurrent collections](#8-concurrent-collections)
9. [The Java Memory Model](#9-the-java-memory-model)
10. [Virtual threads](#10-virtual-threads)
11. [Structured concurrency (preview)](#11-structured-concurrency-preview)
12. [Scoped values](#12-scoped-values)
13. [Fork-join pool and parallel streams](#13-fork-join-pool-and-parallel-streams)
14. [JVM architecture and memory areas](#14-jvm-architecture-and-memory-areas)
15. [Garbage collection and choosing a collector](#15-garbage-collection-and-choosing-a-collector)
16. [Class loading](#16-class-loading)
17. [JIT compilation, startup and the AOT cache](#17-jit-compilation-startup-and-the-aot-cache)
18. [Java Flight Recorder and Mission Control](#18-java-flight-recorder-and-mission-control)
19. [Diagnostic command-line tools](#19-diagnostic-command-line-tools)
20. [Heap dumps and memory leaks](#20-heap-dumps-and-memory-leaks)
21. [Tuning flags](#21-tuning-flags)
22. [Running the JVM in containers](#22-running-the-jvm-in-containers)
23. [Legacy you will still see](#23-legacy-you-will-still-see)
24. [Best practices](#24-best-practices)
25. [Common pitfalls](#25-common-pitfalls)
26. [Cheat sheet](#26-cheat-sheet)
27. [Official references](#27-official-references)

---

## 1. Concurrency on the JVM: models and choices

Two different problems hide behind the word "concurrency":

- **Throughput for I/O-bound work**: a server handles many requests that mostly *wait* (database, HTTP calls, message brokers). You need many tasks in flight cheaply.
- **Speed-up for CPU-bound work**: a computation is split across cores (parallelism). You need roughly one busy thread per core.

Java offers several models. They are not mutually exclusive; most applications use two or three.

| Model | Good for | Cost / caveat |
|---|---|---|
| Platform threads + thread pools (`ExecutorService`) | CPU-bound work, bounded background jobs, legacy servers | Each thread is an OS thread (~1 MB stack reserved, expensive to create); pools must be sized |
| Virtual threads (Java 21) | I/O-bound request handling, "one task per request/call" code | Do not pool them; limit access to scarce resources with semaphores/pools; watch for pinning in native code |
| `CompletableFuture` pipelines | Composing asynchronous results, fan-out/fan-in on executors | Callback-style code, harder stack traces and error handling |
| Structured concurrency (preview in 25) | Fan-out of subtasks with a clear lifetime and cancellation | Preview API; needs `--enable-preview` |
| Reactive streams (Project Reactor, RxJava) | Streaming data with backpressure, existing WebFlux stacks | Steep learning curve, viral `Mono`/`Flux` types; see [Spring web](06-spring-web-and-security.md) |
| Fork/join and parallel streams | Divide-and-conquer CPU work on in-memory data | Shared common pool; bad for blocking work |
| Message-driven (Kafka, JMS) | Decoupling services in time | Infrastructure; see [Spring Data and messaging](07-spring-data-and-messaging.md) |

### Decision guide

| Situation | Reach for |
|---|---|
| Web/service code that calls databases and other services | Virtual threads (Spring Boot: `spring.threads.virtual.enabled=true`) with plain blocking code |
| Run N independent remote calls and combine the results | Structured concurrency if you accept preview, otherwise `CompletableFuture` on a virtual-thread executor, or `ExecutorService.invokeAll` |
| CPU-heavy batch computation on a large in-memory dataset | Parallel streams or a fixed pool sized to the core count |
| Periodic background job | `ScheduledExecutorService` (or the framework's scheduler) |
| Shared counter / statistic | `LongAdder` / `AtomicLong` |
| Shared map accessed by many threads | `ConcurrentHashMap` |
| Hand work from producers to consumers | `BlockingQueue` |
| Limit concurrent access to a resource (e.g. 10 calls to a rate-limited API) | `Semaphore` |
| Per-request context (user, trace id) visible to callees | `ScopedValue` (Java 25) or `ThreadLocal` |

The guiding principle, from *Java Concurrency in Practice*: **avoid shared mutable state**. Immutable objects (records, `List.of`), confinement (data used by only one thread), and message passing (queues) remove most of the need for locks.

---

## 2. Threads

### Creating and starting threads

```java
// Platform thread via the builder API (Java 21)
Thread t = Thread.ofPlatform()
        .name("importer-", 0)                  // importer-0, importer-1, ...
        .daemon(false)
        .start(() -> importOrders());

// Virtual thread (section 10)
Thread v = Thread.ofVirtual().name("handler-", 0).start(() -> handle(request));
Thread v2 = Thread.startVirtualThread(() -> handle(request));

// Classic form, still common
Thread classic = new Thread(() -> importOrders(), "importer");
classic.start();                               // start(), not run(): run() executes on the current thread

t.join();                                      // wait for it to finish
t.join(Duration.ofSeconds(5));                 // with a timeout (Java 19); returns boolean
```

In application code you rarely create threads directly: submit tasks to an executor (section 3) and let it manage threads.

### Thread lifecycle

```
NEW --start()--> RUNNABLE <--> BLOCKED        (waiting for a monitor lock)
                    |    <--> WAITING         (wait(), join(), park() without timeout)
                    |    <--> TIMED_WAITING   (sleep(), wait(ms), join(ms), parkNanos)
                    v
               TERMINATED
```

`RUNNABLE` includes "running on a CPU" and "ready to run". A thread blocked in socket I/O is also reported as `RUNNABLE` by the JVM. You see these states in thread dumps (section 19).

### Daemon threads and JVM exit

The JVM exits when all **non-daemon** threads have finished (or `System.exit` is called). Daemon threads are killed abruptly at exit, so never use them for work that must complete (writing files, committing transactions). Virtual threads are always daemon threads.

### Interruption: cooperative cancellation

Java has no safe way to kill a thread (`Thread.stop()` now throws `UnsupportedOperationException`). Cancellation is **cooperative**: you call `thread.interrupt()`, which sets a flag and wakes the thread if it is blocked in `sleep`, `wait`, `join`, `BlockingQueue.take`, `Lock.lockInterruptibly`, and similar methods; those then throw `InterruptedException`.

```java
public void run() {
    try {
        while (!Thread.currentThread().isInterrupted()) {   // check the flag in loops
            Order order = queue.take();                      // throws InterruptedException when interrupted
            process(order);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();                  // restore the flag, then exit
    }
}
```

Rules for `InterruptedException`:

1. Best: let it propagate (declare `throws InterruptedException`).
2. If you cannot (e.g. inside `Runnable.run`), **restore the flag** with `Thread.currentThread().interrupt()` and return.
3. Never swallow it silently. Code that ignores interruption cannot be shut down cleanly by executors.

`Thread.interrupted()` (static) reads *and clears* the flag; `isInterrupted()` only reads it.

### Sleeping and yielding

```java
Thread.sleep(Duration.ofMillis(200));    // Java 19; Thread.sleep(200) for older code
Thread.onSpinWait();                     // hint inside busy-wait loops (rarely needed)
```

`Thread.sleep` for coordination ("sleep until the other thread is probably done") is a bug; use a latch, a future or `join`.

### Uncaught exceptions

An exception thrown out of `run()` terminates that thread and is printed to stderr by the default handler. In a pool, the exception is captured in the `Future` (for `submit`) or goes to the handler (for `execute`). Set a handler so failures are logged:

```java
Thread.setDefaultUncaughtExceptionHandler((thread, ex) ->
        log.error("Uncaught exception in {}", thread.getName(), ex));
```

### ThreadLocal

`ThreadLocal<T>` gives each thread its own copy of a variable. Classic uses: per-thread non-thread-safe objects (`SimpleDateFormat` in legacy code), and per-request context (security context, transaction, MDC in logging frameworks).

```java
private static final ThreadLocal<MessageDigest> SHA256 = ThreadLocal.withInitial(() -> {
    try { return MessageDigest.getInstance("SHA-256"); }
    catch (NoSuchAlgorithmException e) { throw new IllegalStateException(e); }
});

byte[] hash = SHA256.get().digest(bytes);
```

Problems with `ThreadLocal`:

- **Leaks in pools**: a pooled thread lives forever, so values set during one request stay around (and leak into the next request) unless you `remove()` them in a `finally` block.
- **Unbounded lifetime and mutability**: any code can `set` at any time; data flow is hard to follow.
- **Cost with virtual threads**: millions of virtual threads each holding a copy of a large object is expensive. Do not use `ThreadLocal` to cache expensive objects when running on virtual threads.

`ScopedValue` (section 12) is the modern replacement for passing context down a call chain.

---

## 3. Executors and thread pools

An `ExecutorService` decouples *what* to run (tasks) from *how* it runs (threads). It manages thread creation, reuse, queuing and shutdown, and gives you `Future`s for results.

### Factory methods

| Factory | Threads | Queue | Use for |
|---|---|---|---|
| `Executors.newVirtualThreadPerTaskExecutor()` (21) | New virtual thread per task | None | I/O-bound tasks; the default choice on Java 21+ for blocking work |
| `Executors.newFixedThreadPool(n)` | Exactly `n` platform threads | **Unbounded** `LinkedBlockingQueue` | CPU-bound work sized to cores |
| `Executors.newCachedThreadPool()` | Grows without limit, idle threads die after 60 s | Direct handoff | Short-lived bursty tasks; dangerous under load (unbounded threads) |
| `Executors.newSingleThreadExecutor()` | 1 | Unbounded | Serializing work (tasks run one at a time, in order) |
| `Executors.newScheduledThreadPool(n)` | `n` | Delay queue | Delayed and periodic tasks |
| `Executors.newWorkStealingPool()` | `ForkJoinPool` with parallelism = cores | Per-thread deques | Many small CPU tasks |
| `Executors.newThreadPerTaskExecutor(factory)` (21) | One thread per task from your factory | None | Custom-named virtual threads |
| `new ThreadPoolExecutor(...)` | Fully configurable | Your choice | Production pools where you need bounds and a rejection policy |

### Submitting tasks and getting results

```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {   // AutoCloseable since Java 19

    Future<Customer> customer = executor.submit(() -> customerClient.fetch(id));  // Callable
    Future<List<Order>> orders = executor.submit(() -> orderRepository.findByCustomer(id));

    var view = new CustomerView(customer.get(), orders.get(2, TimeUnit.SECONDS)); // get() blocks

    List<Callable<Price>> quotes = suppliers.stream()
            .<Callable<Price>>map(s -> () -> s.quote(sku))
            .toList();
    List<Future<Price>> all = executor.invokeAll(quotes, 3, TimeUnit.SECONDS);  // waits for all (or timeout)
    Price fastest = executor.invokeAny(quotes);                                  // first successful result
}   // close(): shutdown() + wait for running tasks to finish
```

`Future.get()` wraps the task's exception in `ExecutionException` (use `getCause()`); a timed `get` throws `TimeoutException` but does **not** cancel the task. Call `future.cancel(true)` to interrupt it. Since Java 19, `Future.state()`, `resultNow()` and `exceptionNow()` let you inspect completed futures without checked exceptions.

`execute(Runnable)` vs `submit(...)`: with `submit`, an exception is stored in the `Future` and is lost if nobody calls `get()`. That is a common reason for "the task silently did nothing".

### A production ThreadPoolExecutor

The factory methods hide two dangerous defaults: unbounded queues (`newFixedThreadPool`) and unbounded threads (`newCachedThreadPool`). Under overload both end in `OutOfMemoryError` instead of a clear rejection. For platform-thread pools that matter, configure explicitly:

```java
ThreadFactory factory = Thread.ofPlatform().name("report-worker-", 0).factory();

ThreadPoolExecutor pool = new ThreadPoolExecutor(
        4,                                      // core pool size
        8,                                      // maximum pool size (only used when the queue is full)
        30, TimeUnit.SECONDS,                   // idle time before extra threads die
        new ArrayBlockingQueue<>(500),          // bounded queue = backpressure
        factory,
        new ThreadPoolExecutor.CallerRunsPolicy() // when saturated, the submitting thread runs the task
);
```

Rejection policies: `AbortPolicy` (default, throws `RejectedExecutionException`), `CallerRunsPolicy` (slows producers down, natural backpressure), `DiscardPolicy` (drops silently, rarely appropriate), `DiscardOldestPolicy` (drops the oldest queued task).

Note the counter-intuitive growth rule: a `ThreadPoolExecutor` creates threads up to *core* size, then *queues*, and only creates threads beyond core when the queue is full.

### Sizing pools

| Workload | Starting point |
|---|---|
| CPU-bound | `Runtime.getRuntime().availableProcessors()` (maybe +1) |
| Blocking I/O on platform threads | `cores * (1 + waitTime / computeTime)`; often tens to hundreds |
| Blocking I/O on Java 21+ | Do not size a pool: use virtual threads and limit the *resource* (connection pool, semaphore) |

Then measure. In containers, `availableProcessors()` reflects the CPU limit (section 22).

### Shutting down

Executors created by you must be shut down, or their non-daemon threads keep the JVM alive. With try-with-resources (Java 19+) `close()` does it. The explicit form, for long-lived executors shut down at application stop:

```java
executor.shutdown();                                   // no new tasks; queued tasks still run
if (!executor.awaitTermination(30, TimeUnit.SECONDS)) {
    executor.shutdownNow();                            // interrupts running tasks, returns queued ones
    executor.awaitTermination(10, TimeUnit.SECONDS);
}
```

In Spring, define executors as beans (`ThreadPoolTaskExecutor`, `SimpleAsyncTaskExecutor` with virtual threads) and let the container manage their lifecycle ([Spring core and Boot](05-spring-core-and-boot.md)).

### Scheduling

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);

scheduler.schedule(() -> sendReminder(orderId), 10, TimeUnit.MINUTES);           // once, after a delay
scheduler.scheduleAtFixedRate(this::pollQueue, 0, 5, TimeUnit.SECONDS);          // every 5 s from start times
scheduler.scheduleWithFixedDelay(this::cleanup, 1, 60, TimeUnit.SECONDS);        // 60 s between end and next start
```

If a periodic task throws, **all future executions are silently cancelled**. Catch and log inside periodic tasks. Executions of the same periodic task never overlap.

---

## 4. CompletableFuture

`CompletableFuture<T>` (Java 8) is a future you can compose: attach transformations and callbacks that run when it completes, combine several futures, and handle errors, without blocking a thread per step.

### Creating

```java
ExecutorService io = Executors.newVirtualThreadPerTaskExecutor();

CompletableFuture<Customer> customerF = CompletableFuture.supplyAsync(() -> customers.fetch(id), io);
CompletableFuture<Void> sent = CompletableFuture.runAsync(() -> mailer.send(mail), io);
CompletableFuture<String> done = CompletableFuture.completedFuture("cached");
CompletableFuture<String> failed = CompletableFuture.failedFuture(new IllegalStateException());  // Java 9

// Manual completion, e.g. bridging a callback API
CompletableFuture<Response> promise = new CompletableFuture<>();
legacyClient.call(request, new Callback() {
    public void onSuccess(Response r) { promise.complete(r); }
    public void onError(Throwable t)  { promise.completeExceptionally(t); }
});
```

Always pass an executor to `*Async` methods for blocking work. Without it they use `ForkJoinPool.commonPool()`, which is sized to the CPU count and shared by parallel streams; blocking it starves everything else.

### Composing

| Method | Input -> output | Analogy |
|---|---|---|
| `thenApply(fn)` | `T -> U` | `map` |
| `thenCompose(fn)` | `T -> CompletableFuture<U>` | `flatMap` (chain dependent async calls) |
| `thenAccept(consumer)` / `thenRun(runnable)` | `T -> void` / `() -> void` | terminal side effect |
| `thenCombine(other, bifn)` | `(T, U) -> V` | zip two independent futures |
| `allOf(f1, f2, ...)` | `CompletableFuture<Void>` | wait for all |
| `anyOf(f1, f2, ...)` | `CompletableFuture<Object>` | first to complete (success *or* failure) |
| `exceptionally(fn)` | `Throwable -> T` | recover from failure |
| `exceptionallyCompose(fn)` (12) | `Throwable -> CompletableFuture<T>` | recover with another async call |
| `handle(bifn)` | `(T, Throwable) -> U` | always runs; transform success or failure |
| `whenComplete(biconsumer)` | `(T, Throwable) -> void` | always runs; observe without changing the result |
| `orTimeout(t, unit)` (9) | | fail with `TimeoutException` after `t` |
| `completeOnTimeout(value, t, unit)` (9) | | use a fallback value after `t` |

Each method has an `...Async` variant that runs the callback on an executor instead of on whichever thread completed the previous stage.

```java
CompletableFuture<OrderView> view =
        CompletableFuture.supplyAsync(() -> orders.find(orderId), io)
                .thenCompose(order -> CompletableFuture
                        .supplyAsync(() -> customers.fetch(order.customerId()), io)
                        .thenCombine(
                                CompletableFuture.supplyAsync(() -> shipping.track(order.id()), io),
                                (customer, tracking) -> new OrderView(order, customer, tracking)))
                .orTimeout(2, TimeUnit.SECONDS)
                .exceptionally(ex -> OrderView.unavailable(orderId));

OrderView result = view.join();    // join() throws unchecked CompletionException; get() throws checked ExecutionException
```

### Fan-out / fan-in

```java
List<CompletableFuture<Price>> futures = suppliers.stream()
        .map(s -> CompletableFuture.supplyAsync(() -> s.quote(sku), io)
                .completeOnTimeout(Price.UNAVAILABLE, 500, TimeUnit.MILLISECONDS))
        .toList();

CompletableFuture<List<Price>> all = CompletableFuture
        .allOf(futures.toArray(CompletableFuture[]::new))
        .thenApply(v -> futures.stream().map(CompletableFuture::join).toList());  // join is safe: all done
```

### Error handling pitfalls

- Exceptions arrive wrapped in `CompletionException` inside `handle`/`exceptionally` when they come from an earlier stage; unwrap with `ex.getCause()` when matching types.
- A failure that nobody observes (no `join`, no `exceptionally`, no `whenComplete`) disappears silently.
- `cancel(true)` on a `CompletableFuture` does **not** interrupt the running task; it only completes the future exceptionally. Cancellation does not propagate up or down the chain the way it does in structured concurrency.
- With virtual threads you can often replace a chain of `thenCompose` calls with plain sequential blocking code, which gives readable stack traces and normal `try/catch`. Use `CompletableFuture` where you need its composition operators, or when an API already returns one.

---

## 5. synchronized, wait/notify and locks

When threads share mutable state, two things can go wrong: **race conditions** (interleaved read-modify-write sequences lose updates) and **visibility** problems (one thread never sees another's writes; section 9). Locks solve both: only one thread holds the lock at a time, and releasing a lock publishes all writes made while holding it to the next thread that acquires it.

### The classic race

```java
class Counter {
    private int count;
    void increment() { count++; }     // read, add, write: three steps, not atomic
    int get() { return count; }
}
// Two threads calling increment() 1,000,000 times each typically end well below 2,000,000.
```

### synchronized

Every object has an intrinsic lock (monitor). `synchronized` acquires it for a method or block, and is reentrant (a thread holding the lock can enter it again).

```java
class Counter {
    private int count;
    public synchronized void increment() { count++; }        // locks 'this'
    public synchronized int get() { return count; }          // reads need the lock too (visibility)
}

class Inventory {
    private final Object lock = new Object();                // private lock: outsiders cannot interfere
    private final Map<String, Integer> stock = new HashMap<>();

    public boolean reserve(String sku, int qty) {
        synchronized (lock) {                                // keep the critical section small
            int available = stock.getOrDefault(sku, 0);
            if (available < qty) return false;
            stock.put(sku, available - qty);                 // check-then-act must be atomic
            return true;
        }
    }
}
```

`static synchronized` methods lock the `Class` object. Prefer a private final lock object over `synchronized` on `this` or on public objects (strings, boxed integers and class literals are shared and can deadlock unrelated code).

Since Java 24 (JEP 491), a virtual thread that blocks inside `synchronized` no longer pins its carrier thread, so `synchronized` is fine with virtual threads again (section 10).

### wait / notify (recognize, do not write)

`Object.wait()`, `notify()` and `notifyAll()` are the low-level condition mechanism behind `synchronized`. They must be called while holding the monitor, and `wait` must always be in a loop because of spurious wakeups:

```java
synchronized (lock) {
    while (queue.isEmpty()) lock.wait();
    item = queue.remove();
}
```

In new code use `BlockingQueue`, `CountDownLatch`, `CompletableFuture`, or `Lock` + `Condition` instead.

### ReentrantLock

`java.util.concurrent.locks.ReentrantLock` does what `synchronized` does, plus: try-lock with timeout, interruptible acquisition, optional fairness, and multiple condition queues. The price is that you must unlock in `finally`.

```java
private final ReentrantLock lock = new ReentrantLock();

public void transfer(Account from, Account to, long cents) throws InterruptedException {
    if (!lock.tryLock(500, TimeUnit.MILLISECONDS)) {          // give up instead of waiting forever
        throw new IllegalStateException("busy, try later");
    }
    try {
        from.withdraw(cents);
        to.deposit(cents);
    } finally {
        lock.unlock();                                       // always in finally
    }
}
```

`Condition` objects replace `wait`/`notify` with named conditions:

```java
final class BoundedBuffer<T> {
    private final Lock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();
    private final Deque<T> items = new ArrayDeque<>();
    private final int capacity;

    BoundedBuffer(int capacity) { this.capacity = capacity; }

    void put(T t) throws InterruptedException {
        lock.lock();
        try {
            while (items.size() == capacity) notFull.await();
            items.addLast(t);
            notEmpty.signal();
        } finally { lock.unlock(); }
    }

    T take() throws InterruptedException {
        lock.lock();
        try {
            while (items.isEmpty()) notEmpty.await();
            T t = items.removeFirst();
            notFull.signal();
            return t;
        } finally { lock.unlock(); }
    }
}
```

(This is what `ArrayBlockingQueue` already does; use it.)

### Read-write and stamped locks

| Lock | Use when |
|---|---|
| `synchronized` | Default for simple mutual exclusion |
| `ReentrantLock` | You need `tryLock`, timeouts, interruptibility, fairness, or several conditions |
| `ReentrantReadWriteLock` | Many concurrent readers, rare writers, and reads are long enough to matter |
| `StampedLock` (Java 8) | Read-mostly hot paths; optimistic reads without locking; **not** reentrant, no conditions |

```java
private final StampedLock sl = new StampedLock();
private double x, y;

double distanceFromOrigin() {
    long stamp = sl.tryOptimisticRead();     // no lock taken
    double cx = x, cy = y;
    if (!sl.validate(stamp)) {               // a write happened meanwhile: fall back to a real read lock
        stamp = sl.readLock();
        try { cx = x; cy = y; } finally { sl.unlockRead(stamp); }
    }
    return Math.hypot(cx, cy);
}
```

### Deadlock, livelock, starvation

- **Deadlock**: thread A holds lock 1 and waits for lock 2, thread B holds 2 and waits for 1. Prevent it by always acquiring locks in a **global order**, by using `tryLock` with timeouts, or by not holding a lock while calling unknown code (callbacks, listeners, other services). Thread dumps report detected deadlocks (section 19).
- **Livelock**: threads keep reacting to each other and make no progress (e.g. both back off and retry in lockstep). Add randomized backoff.
- **Starvation**: a thread never gets the lock or CPU. Fair locks reduce it at a throughput cost.

---

## 6. Atomics and VarHandles

For single variables, lock-free atomic classes (`java.util.concurrent.atomic`) are simpler and faster than locks. They use hardware compare-and-set (CAS) instructions.

```java
AtomicInteger requests = new AtomicInteger();
requests.incrementAndGet();
requests.addAndGet(5);
requests.updateAndGet(n -> Math.min(n + 1, 100));        // function may be retried: keep it pure
requests.accumulateAndGet(3, Math::max);
boolean swapped = requests.compareAndSet(10, 0);         // set to 0 only if currently 10

AtomicReference<Config> config = new AtomicReference<>(Config.defaults());
config.set(newConfig);                                    // safe publication of an immutable object
config.updateAndGet(c -> c.withTimeout(Duration.ofSeconds(5)));

AtomicBoolean started = new AtomicBoolean();
if (started.compareAndSet(false, true)) { /* runs exactly once */ }
```

### LongAdder for hot counters

Under heavy contention many threads CAS-ing the same `AtomicLong` keep failing and retrying. `LongAdder` spreads updates across cells and sums them on read; use it for metrics and statistics that are written often and read rarely.

```java
LongAdder hits = new LongAdder();
hits.increment();
long total = hits.sum();          // not an atomic snapshot while updates continue; fine for metrics

ConcurrentHashMap<String, LongAdder> perEndpoint = new ConcurrentHashMap<>();
perEndpoint.computeIfAbsent(path, k -> new LongAdder()).increment();
```

`LongAccumulator` generalizes it to any associative function (e.g. max).

### volatile

`volatile` guarantees **visibility and ordering** for a single field (section 9), but not atomicity of compound actions. `volatile int x; x++` is still a race. Use it for flags and for publishing references to immutable objects:

```java
private volatile boolean running = true;
public void stop() { running = false; }
public void loop() { while (running) doWork(); }   // without volatile the loop might never see the update
```

### VarHandle

`java.lang.invoke.VarHandle` (Java 9) gives atomic and ordered access (CAS, get/set with acquire/release semantics) to ordinary fields and array elements, replacing `sun.misc.Unsafe` and the `Atomic*FieldUpdater` classes. It is a library-author tool; application code should use the atomic classes.

```java
class Node {
    volatile Node next;
    private static final VarHandle NEXT;
    static {
        try { NEXT = MethodHandles.lookup().findVarHandle(Node.class, "next", Node.class); }
        catch (ReflectiveOperationException e) { throw new ExceptionInInitializerError(e); }
    }
    boolean casNext(Node expected, Node update) { return NEXT.compareAndSet(this, expected, update); }
}
```

---

## 7. Synchronizers: latches, semaphores and barriers

| Synchronizer | What it does | Reusable? | Typical use |
|---|---|---|---|
| `CountDownLatch(n)` | Threads `await()` until `countDown()` has been called `n` times | No | Wait for N services to start; start gate in tests |
| `Semaphore(permits)` | Limits how many threads hold a permit at once | Yes | Throttle access to a resource (DB, rate-limited API), especially with virtual threads |
| `CyclicBarrier(n, action)` | `n` threads wait for each other at a barrier, then all continue | Yes | Iterative parallel algorithms in phases |
| `Phaser` | Flexible barrier with dynamic registration and multiple phases | Yes | Rare; complex phased computations |
| `Exchanger<T>` | Two threads swap objects | Yes | Rare; double-buffering pipelines |

```java
// Wait for parallel initialization
CountDownLatch ready = new CountDownLatch(3);
for (var svc : List.of(cache, index, connector)) {
    executor.submit(() -> { svc.init(); ready.countDown(); });
}
if (!ready.await(30, TimeUnit.SECONDS)) throw new IllegalStateException("startup timed out");

// Limit concurrency to an external API to 10 calls in flight
private final Semaphore apiPermits = new Semaphore(10);

public Quote quote(String sku) throws InterruptedException {
    apiPermits.acquire();
    try {
        return api.quote(sku);
    } finally {
        apiPermits.release();     // always release in finally
    }
}
```

With virtual threads, `Semaphore` is the idiomatic way to bound concurrency, replacing "a pool of 10 threads" with "any number of virtual threads, 10 permits".

---

## 8. Concurrent collections

The ordinary collections (`ArrayList`, `HashMap`) are not thread-safe. Concurrent modification can corrupt them (lost entries, infinite loops in old `HashMap` versions, `ConcurrentModificationException`). `java.util.concurrent` provides scalable thread-safe alternatives.

| Need | Use | Notes |
|---|---|---|
| Shared map | `ConcurrentHashMap` | Fine-grained locking/CAS; no `null` keys or values; weakly consistent iterators |
| Shared sorted map / set | `ConcurrentSkipListMap` / `ConcurrentSkipListSet` | O(log n), lock-free |
| Read-mostly list (listeners, config) | `CopyOnWriteArrayList` / `CopyOnWriteArraySet` | Every write copies the array; iteration never throws CME |
| Producer/consumer handoff, bounded | `ArrayBlockingQueue` | Fixed capacity, one lock |
| Producer/consumer, optionally bounded | `LinkedBlockingQueue` | Default capacity `Integer.MAX_VALUE`: set one |
| Priority handoff | `PriorityBlockingQueue` | Unbounded |
| Delayed tasks | `DelayQueue` | Elements become available after their delay |
| Direct handoff (no capacity) | `SynchronousQueue` | Each `put` waits for a `take` |
| Non-blocking queue | `ConcurrentLinkedQueue` / `ConcurrentLinkedDeque` | Lock-free; `size()` is O(n) |
| Shared deque for work stealing | `LinkedBlockingDeque` | |
| Wrap any collection with a single lock | `Collections.synchronizedList/Map(...)` | Simple but coarse; iteration still needs manual `synchronized` |

### ConcurrentHashMap: use the atomic methods

Each individual call is thread-safe, but a *sequence* of calls is not:

```java
ConcurrentHashMap<String, Integer> stock = new ConcurrentHashMap<>();

// WRONG: check-then-act race between get and put
if (!stock.containsKey(sku)) stock.put(sku, 0);
stock.put(sku, stock.get(sku) + 1);

// RIGHT: atomic compound operations
stock.putIfAbsent(sku, 0);
stock.merge(sku, 1, Integer::sum);                         // atomic increment
stock.compute(sku, (k, v) -> v == null ? 1 : v + 1);
stock.computeIfAbsent(customerId, k -> loadCustomer(k));   // atomic lazy load: a simple cache

// Bulk operations with a parallelism threshold
long lowStock = stock.reduceValuesToLong(1_000, v -> v < 5 ? 1L : 0L, 0L, Long::sum);
```

Keep the functions passed to `compute*`/`merge` short and side-effect free: they run while holding a lock on that bin, and must not modify the same map (that can deadlock or throw `IllegalStateException: Recursive update`).

### BlockingQueue producer/consumer

```java
BlockingQueue<OrderPlaced> events = new ArrayBlockingQueue<>(1_000);

// Producer
if (!events.offer(event, 100, TimeUnit.MILLISECONDS)) {
    metrics.dropped();                    // queue full: shed load instead of blocking forever
}

// Consumer
Thread.ofVirtual().start(() -> {
    try {
        while (true) {
            OrderPlaced e = events.take();        // blocks until available
            handle(e);
        }
    } catch (InterruptedException ie) {
        Thread.currentThread().interrupt();       // shutdown signal
    }
});
```

| Method | Full/empty behavior |
|---|---|
| `add` / `remove` | Throws exception |
| `offer` / `poll` | Returns `false` / `null` |
| `put` / `take` | Blocks |
| `offer(e, timeout)` / `poll(timeout)` | Blocks up to timeout |

---

## 9. The Java Memory Model

The **Java Memory Model** (JMM, JLS chapter 17) defines when a write by one thread is guaranteed to be visible to a read by another. Without that guarantee, the compiler, the JIT and the CPU are free to reorder instructions and keep values in registers or caches, so a thread may see stale values, or see writes in a different order than they were made.

### happens-before

If action A *happens-before* action B, then B sees A's effects (and everything A saw). The main happens-before rules:

| Rule | Guarantee |
|---|---|
| Program order | Within one thread, each action happens-before the next one |
| Monitor lock | Unlocking a monitor (`synchronized` exit, `Lock.unlock`) happens-before every later lock of the same monitor |
| `volatile` | A write to a volatile field happens-before every later read of that field |
| Thread start | `thread.start()` happens-before any action in the started thread |
| Thread termination | All actions in a thread happen-before another thread returns from `join()` on it |
| Interruption | `interrupt()` happens-before the interrupted thread detects it |
| Final fields | Values written to `final` fields in a constructor are visible to any thread that sees the object, if `this` did not escape during construction |
| `java.util.concurrent` | Putting into a concurrent collection / queue happens-before taking it out; `Future` completion happens-before `get()` returns; `countDown` before `await` returns; executor `submit` before the task runs |
| Transitivity | If A hb B and B hb C, then A hb C |

A **data race** is two accesses to the same variable from different threads, at least one a write, not ordered by happens-before. Programs with data races can observe surprising values; correctly synchronized programs behave as if sequentially consistent.

### The visibility bug

```java
class Worker {
    private boolean stop;                 // not volatile
    void run() { while (!stop) { } }      // the JIT may hoist the read: loops forever
    void requestStop() { stop = true; }
}
```

Fix: make `stop` `volatile`, use an `AtomicBoolean`, or use interruption.

### Safe publication

An object is safely published when another thread is guaranteed to see it fully constructed. Safe ways:

1. Initialize it in a `static` initializer (class initialization is thread-safe).
2. Store the reference in a `volatile` field or an `AtomicReference`.
3. Store it in a `final` field of a properly constructed object.
4. Store it in a field guarded by a lock, or put it in a concurrent collection / queue.

Immutable objects (all fields `final`, no `this` escape) are safe to share even when published through a data race; that is one more reason to prefer records.

### Lazy initialization done right

```java
// 1. Holder class idiom: lazy, thread-safe, no synchronization cost on reads
public final class Registry {
    private Registry() {}
    private static final class Holder { static final Registry INSTANCE = new Registry(); }
    public static Registry instance() { return Holder.INSTANCE; }
}

// 2. Double-checked locking: correct ONLY with volatile
private volatile ExpensiveThing thing;
ExpensiveThing thing() {
    ExpensiveThing local = thing;
    if (local == null) {
        synchronized (this) {
            local = thing;
            if (local == null) thing = local = new ExpensiveThing();
        }
    }
    return local;
}
```

`StableValue` (preview in Java 25, JEP 502) is a JDK API for lazily initialized "set once" values that the JIT can treat as constants. Java 26 reworked and renamed it to `LazyConstant` (JEP 526, second preview), so the API is still moving; until it is final, use the holder idiom or a framework-managed singleton.

### Practical rules

- Every shared mutable variable needs a single synchronization policy: guarded by a specific lock, `volatile`, or atomic. Document it (`// guarded by lock`).
- Both reads and writes must synchronize; locking only the writer does not make reads visible.
- `volatile` gives visibility, not atomicity of `x++` or check-then-act.
- Do not let `this` escape from a constructor (registering listeners, starting threads in constructors).
- Prefer higher-level tools (`java.util.concurrent`, immutable data) over reasoning about happens-before by hand.

---

## 10. Virtual threads

### The problem they solve

The thread-per-request model is the simplest way to write server code: each request runs top to bottom on its own thread, blocking on I/O, with readable stack traces and ordinary `try/catch`. Its limit is that platform threads are OS threads: each costs a large reserved stack and kernel resources, so a server tops out at a few thousand concurrent requests, even though most of them are just waiting on a socket. Asynchronous and reactive styles work around this by never blocking, at the cost of callback-shaped code.

**Virtual threads** (JEP 444, final in Java 21) are threads implemented by the JDK rather than the OS. They are cheap to create (a few hundred bytes to start, stacks grow and shrink on the heap), so you can have millions. When a virtual thread blocks on I/O or a `java.util.concurrent` lock, the JDK *unmounts* it from its **carrier** (a platform thread in a `ForkJoinPool`, by default one per core) and runs another virtual thread there. Blocking code gets the scalability of asynchronous code.

```
 virtual threads (millions)    v1   v2   v3   v4   v5 ...
                                \    |    /     \    |
 carrier threads (= cores)      [ carrier-1 ]  [ carrier-2 ]   ForkJoinPool scheduler
                                      |              |
 OS threads                         OS thread     OS thread
```

### Using them

```java
// One virtual thread per task: the normal way
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<Quote>> quotes = suppliers.stream()
            .map(s -> executor.submit(() -> s.quote(sku)))      // 10,000 blocking calls? fine
            .toList();
    for (var q : quotes) process(q.get());
}

// Direct creation
Thread vt = Thread.ofVirtual().name("order-", 0).start(() -> handle(order));
ThreadFactory factory = Thread.ofVirtual().name("worker-", 0).factory();

vt.isVirtual();   // true
```

Frameworks switch with configuration: Spring Boot `spring.threads.virtual.enabled=true` runs Tomcat/Jetty request handling, `@Async`, scheduling and some messaging listeners on virtual threads ([Spring core and Boot](05-spring-core-and-boot.md)); Quarkus uses `@RunOnVirtualThread` ([Quarkus](10-jakarta-ee-and-quarkus.md)); Helidon 4 is built on them.

### When they help, and when not

| Workload | Virtual threads help? |
|---|---|
| Many concurrent tasks that block on network/database/file I/O | Yes: this is the target |
| A few long CPU-bound computations | No: you still have only N cores; use a fixed pool or parallel streams |
| Code that is already fully asynchronous/reactive | Little: it does not block anyway; but it can be rewritten in blocking style |
| Low concurrency (tens of requests) | Little: platform threads were not the bottleneck |

Virtual threads make *waiting* cheap; they do not make code faster.

### Rules for virtual-thread code

1. **Do not pool virtual threads.** Create one per task; a pool of virtual threads only adds a limit you did not want.
2. **Limit resources, not threads.** The database connection pool, a `Semaphore`, or a rate limiter is now the bound. With a pool of 20 DB connections and 10,000 virtual threads, 9,980 wait for a connection; size pools and timeouts accordingly.
3. **Avoid caching expensive objects in `ThreadLocal`.** There may be millions of threads; each would get its own copy. `ThreadLocal` still works for small per-request context, but prefer `ScopedValue` (section 12).
4. **Keep CPU-heavy work off them** or bound it, otherwise a few hot virtual threads monopolize the carriers.
5. **Use `java.util.concurrent` locks or `synchronized`** (fine since Java 24) around shared state, as usual.

### Pinning

A virtual thread is **pinned** when it cannot unmount from its carrier while blocked, so it blocks the carrier too. If all carriers are pinned, other virtual threads stop making progress.

| Cause | Status |
|---|---|
| Blocking inside a `synchronized` block/method, or in `Object.wait()` | Pinned in Java 21-23; **fixed in Java 24** (JEP 491) |
| Blocking inside a native method or a foreign (FFM) function call | Still pins |
| Blocking while a class is being initialized (static initializer) | Still pins (rarely matters) |

On Java 21-23 the common advice was "replace `synchronized` with `ReentrantLock` around blocking I/O"; on Java 24+ that is no longer necessary. Many libraries (JDBC drivers, HTTP clients) made the change anyway.

Detecting pinning: JFR records `jdk.VirtualThreadPinned` events when a pinned virtual thread blocks longer than a threshold (20 ms by default). The old `-Djdk.tracePinnedThreads` system property was removed in Java 24; use JFR.

### Observing virtual threads

- `jstack` and `jcmd <pid> Thread.print` show platform threads; virtual threads that are mounted appear on their carrier.
- For a full dump including all virtual threads: `jcmd <pid> Thread.dump_to_file -format=json threads.json` (or `-format=text`). It groups threads by executor / structured task scope.
- JFR events: `jdk.VirtualThreadStart`, `jdk.VirtualThreadEnd` (disabled by default), `jdk.VirtualThreadPinned`, `jdk.VirtualThreadSubmitFailed`.
- Scheduler tuning (rarely needed): `-Djdk.virtualThreadScheduler.parallelism=N` (carriers, default = cores) and `-Djdk.virtualThreadScheduler.maxPoolSize=M`.

---

## 11. Structured concurrency (preview)

> **Status:** preview in Java 25 (JEP 505, fifth preview). It requires `--enable-preview` at compile and run time, and the API has changed between previews (the Java 25 version replaced the earlier `ShutdownOnFailure`/`ShutdownOnSuccess` subclasses with `StructuredTaskScope.open(...)` and `Joiner`s). The code below is the Java 25 API. Java 26 (JEP 525, sixth preview) changed it slightly: `Joiner.anySuccessfulResultOrThrow()` is renamed `anySuccessfulOrThrow()`, `Joiner.allSuccessfulOrThrow()` makes `join()` return a `List` of results instead of a stream of subtasks, the configuration argument of `open` is a `UnaryOperator`, and `Joiner` gained an `onTimeout()` method. A seventh preview follows in JDK 27 (JEP 533).

### The idea

With an executor, a task can fork subtasks that outlive it, leak when the parent fails, or keep running after their result is no longer needed. **Structured concurrency** ties subtasks to a lexical scope, like structured programming does for control flow: subtasks are forked inside a `try` block and are guaranteed to be finished (completed or cancelled) when the block exits. If one subtask fails, its siblings are cancelled; if the parent is interrupted, the subtasks are cancelled; thread dumps show the parent-child relationship.

### Java 25 API shape

```java
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

OrderView loadView(UUID orderId) throws InterruptedException {
    try (var scope = StructuredTaskScope.open()) {               // default: all must succeed
        Subtask<Order> order = scope.fork(() -> orders.find(orderId));
        Subtask<Tracking> tracking = scope.fork(() -> shipping.track(orderId));

        scope.join();          // waits for both; if one fails, the other is cancelled and join throws
                               // StructuredTaskScope.FailedException (cause = the subtask's exception)

        return new OrderView(order.get(), tracking.get());
    }                          // close(): guarantees no subtask is still running
}
```

Each `fork` starts a new virtual thread by default. A **Joiner** decides the completion policy and what `join()` returns:

| Joiner (Java 25) | Behavior | `join()` returns |
|---|---|---|
| (default, `open()`) / `Joiner.awaitAllSuccessfulOrThrow()` | Wait for all; cancel the rest on first failure and throw | `null` (read each `Subtask.get()`) |
| `Joiner.allSuccessfulOrThrow()` | Same, collecting results | `Stream<Subtask<T>>` |
| `Joiner.anySuccessfulResultOrThrow()` | First success wins; cancel the rest | The winning result `T` |
| `Joiner.awaitAll()` | Wait for all, regardless of failures | `null` (inspect `Subtask.state()`) |
| `Joiner.allUntil(predicate)` | Cancel when the predicate accepts a completed subtask | `Stream<Subtask<T>>` |

```java
// Race replicas: first successful answer wins, the rest are cancelled
Quote fastest(String sku) throws InterruptedException {
    try (var scope = StructuredTaskScope.open(
            StructuredTaskScope.Joiner.<Quote>anySuccessfulResultOrThrow(),
            cf -> cf.withTimeout(Duration.ofSeconds(2)))) {     // whole-scope deadline
        replicas.forEach(r -> scope.fork(() -> r.quote(sku)));
        return scope.join();
    }
}
```

If the timeout expires before `join()` completes, the scope is cancelled (unfinished subtasks are cancelled) and `join()` throws `StructuredTaskScope.TimeoutException`. The configuration function can also set a thread factory (`withThreadFactory`) and a name for monitoring (`withName`).

Rules enforced by the API: `fork` and `join` may only be called by the thread that opened the scope, `join` must be called before reading subtask results, and the scope must be closed (try-with-resources). Scoped values bound in the parent are inherited by the subtasks (section 12).

### Without preview: the closest equivalent

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Order> order = executor.submit(() -> orders.find(orderId));
    Future<Tracking> tracking = executor.submit(() -> shipping.track(orderId));
    try {
        return new OrderView(order.get(), tracking.get());
    } catch (ExecutionException e) {
        order.cancel(true);
        tracking.cancel(true);
        throw new IllegalStateException("failed to load view", e.getCause());
    }
}
```

It works, but cancellation and error propagation are manual, and a slow `order` delays noticing that `tracking` already failed.

---

## 12. Scoped values

> **Status:** final in Java 25 (JEP 506), after previews in 21-24.

A `ScopedValue<T>` is a way to pass data to code deep in a call chain without adding a parameter to every method, like a `ThreadLocal`, but **immutable** and **bounded to a scope**: a value is bound for the duration of a `run`/`call`, visible to everything called from it (including structured-concurrency subtasks), and automatically unbound afterwards.

```java
public final class RequestContext {
    public static final ScopedValue<User> CURRENT_USER = ScopedValue.newInstance();
    public static final ScopedValue<String> TRACE_ID = ScopedValue.newInstance();
}

// At the entry point (e.g. a request handler or filter)
ScopedValue.where(RequestContext.CURRENT_USER, user)
           .where(RequestContext.TRACE_ID, traceId)
           .run(() -> orderService.placeOrder(request));        // bound only inside run

// Returning a value
Receipt receipt = ScopedValue.where(RequestContext.CURRENT_USER, user)
                             .call(() -> orderService.placeOrder(request));

// Anywhere below in the call chain
User u = RequestContext.CURRENT_USER.get();                     // NoSuchElementException if unbound
if (RequestContext.TRACE_ID.isBound()) log(RequestContext.TRACE_ID.get());
String trace = RequestContext.TRACE_ID.orElse("none");
```

A nested `where(...).run(...)` can *rebind* a value for a sub-scope (e.g. run part of the work as a system user); the outer binding is restored afterwards. There is no `set` method.

### ScopedValue or ThreadLocal?

| | `ThreadLocal` | `ScopedValue` |
|---|---|---|
| Mutability | `set` anywhere, any time | Immutable within a scope; rebinding only via nested scope |
| Lifetime | Until `remove()` or thread death (leaks in pools) | Exactly the `run`/`call` duration |
| Inheritance by child threads | Only `InheritableThreadLocal`, by copying | Automatic for structured concurrency subtasks, no copying |
| Cost with millions of virtual threads | One copy per thread | Cheap; designed for it |
| Use for | Per-thread caches of non-thread-safe objects; framework code that needs mutation | Request context: user, tenant, trace id, transaction-like context |

Frameworks still use `ThreadLocal` for security and transaction context and for logging MDC; scoped values are best for your own context passing, and adoption in frameworks is gradual.

---

## 13. Fork-join pool and parallel streams

`ForkJoinPool` (Java 7) runs divide-and-conquer tasks with **work stealing**: each worker has its own deque; idle workers steal from the tail of others'. It is the engine behind parallel streams, `CompletableFuture`'s default async executor, and the virtual thread scheduler (a separate instance).

```java
class SumTask extends RecursiveTask<Long> {
    private static final int THRESHOLD = 10_000;
    private final long[] data; private final int from, to;

    SumTask(long[] data, int from, int to) { this.data = data; this.from = from; this.to = to; }

    @Override protected Long compute() {
        if (to - from <= THRESHOLD) {                     // small enough: compute directly
            long sum = 0;
            for (int i = from; i < to; i++) sum += data[i];
            return sum;
        }
        int mid = (from + to) >>> 1;
        var left = new SumTask(data, from, mid);
        left.fork();                                      // run asynchronously
        long right = new SumTask(data, mid, to).compute(); // compute the other half here
        return right + left.join();
    }
}

long total = ForkJoinPool.commonPool().invoke(new SumTask(data, 0, data.length));
```

### Parallel streams

```java
long primes = LongStream.rangeClosed(2, 10_000_000).parallel().filter(Primes::isPrime).count();
```

Parallel streams use the **common pool** (parallelism = cores - 1, plus the calling thread). They are worth it when:

| Helps | Hurts |
|---|---|
| Large data (roughly 10,000+ elements, or expensive per-element work) | Small collections: splitting overhead dominates |
| CPU-bound, stateless, non-interfering operations | Blocking I/O in the pipeline: starves the shared common pool |
| Sources that split well: arrays, `ArrayList`, `IntStream.range` | `LinkedList`, `Stream.iterate`, I/O-backed sources |
| Associative reductions (`sum`, `toList`, `groupingByConcurrent`) | Order-dependent ops (`findFirst`, `limit`, `forEachOrdered`) on ordered sources |
| | Shared mutable state in lambdas (races) |

Measure with a benchmark harness (JMH) before and after. In servers, the cores are already busy serving other requests, so parallel streams inside request handling rarely help throughput.

Tuning: `-Djava.util.concurrent.ForkJoinPool.common.parallelism=N`. Running a parallel stream inside a custom `ForkJoinPool` (`pool.submit(() -> list.parallelStream()...).get()`) works in practice but relies on an implementation detail; for bounded concurrent mapping prefer `Gatherers.mapConcurrent` ([The Java language](01-java-language.md#14-streams-and-collectors)).

---

## 14. JVM architecture and memory areas

### What happens when you run `java -jar app.jar`

1. The launcher starts the JVM (HotSpot in all mainstream OpenJDK builds) with the flags you gave it plus ergonomic defaults computed from the machine or container.
2. The **class loader subsystem** loads, verifies and initializes classes on demand (section 16).
3. The **execution engine** interprets bytecode at first, profiles it, and JIT-compiles hot methods to native code (section 17).
4. The **garbage collector** manages the heap (section 15).
5. Runtime services (JFR, JMX, attach API for `jcmd`) run alongside.

### Memory areas

| Area | Contains | Sized by | Error when exhausted |
|---|---|---|---|
| **Heap** | All objects and arrays | `-Xms`, `-Xmx`, `-XX:MaxRAMPercentage` | `OutOfMemoryError: Java heap space` |
| **Metaspace** (native) | Class metadata, method bytecode, constant pools | Unbounded by default; `-XX:MaxMetaspaceSize` | `OutOfMemoryError: Metaspace` |
| **Thread stacks** (native) | One per platform thread: frames, local variables | `-Xss` (default 1 MB on 64-bit Linux, reserved not committed) | `StackOverflowError` (one thread), `OutOfMemoryError: unable to create native thread` |
| **Code cache** (native) | JIT-compiled native code | `-XX:ReservedCodeCacheSize` (240 MB default with tiered compilation) | Warning "CodeCache is full. Compiler has been disabled" and a slowdown |
| **Direct / off-heap buffers** (native) | `ByteBuffer.allocateDirect`, Netty buffers, NIO | `-XX:MaxDirectMemorySize` (defaults to max heap size) | `OutOfMemoryError: Direct buffer memory` |
| GC and JVM internals (native) | Card tables, remembered sets, symbol tables, compiler arenas | Indirectly (GC choice, heap size) | Container OOM kill |

Virtual thread stacks live on the **heap** as stack chunk objects, which is part of why they are cheap.

The total memory of a Java process is therefore **heap + everything native**, often 20-50 % more than `-Xmx`. That matters in containers (section 22). Native Memory Tracking shows the breakdown:

```bash
java -XX:NativeMemoryTracking=summary -jar app.jar
jcmd <pid> VM.native_memory summary
```

### The generational heap

Most objects die young (the *weak generational hypothesis*). Generational collectors split the heap so they can collect short-lived objects cheaply:

```
+------------------------- Heap ---------------------------+
|  Young generation                 |  Old generation      |
|  +--------+--------+--------+     |                      |
|  |  Eden  |  S0    |  S1    |     |  long-lived objects  |
|  +--------+--------+--------+     |                      |
+----------------------------------------------------------+
  new objects -> Eden; survivors copied between S0/S1; after N collections promoted to Old
```

G1 implements this with many equal-sized *regions* rather than contiguous spaces; generational ZGC and generational Shenandoah use their own region-based layouts. In Java 25, Serial, Parallel, G1 and ZGC are always generational; Shenandoah is single-generation by default, with generational mode opt-in; Epsilon never collects.

### Object layout

On a 64-bit JVM, an object has a header (mark word + class pointer: 12 bytes with compressed class pointers) followed by fields, padded to 8 bytes. A `new Object()` costs 16 bytes; an `Integer` 16 bytes; an empty `ArrayList` about 40 bytes plus its array. Two settings matter:

- **Compressed oops**: with heaps below ~32 GB, references are 4 bytes instead of 8. A 33 GB heap may hold *less* than a 31 GB one.
- **Compact object headers** (JEP 519, product feature in Java 25, opt-in with `-XX:+UseCompactObjectHeaders`): shrinks headers to 8 bytes, typically reducing heap usage by 10-20 % for object-heavy workloads. It was experimental in Java 24 (JEP 450) and becomes the default in JDK 27 (JEP 534). Test it before enabling in production.

---

## 15. Garbage collection and choosing a collector

A garbage collector finds objects that are no longer reachable from **GC roots** (thread stacks, static fields, JNI references) and reclaims their memory. Collectors differ in how much of that work pauses the application ("stop-the-world") and how much runs concurrently.

The trade-off triangle: **throughput** (fraction of time not spent in GC), **latency** (pause lengths), **footprint** (extra memory needed). No collector wins all three.

### The collectors in Java 25

| Collector | Flag | Pauses | Best for | Notes |
|---|---|---|---|---|
| **G1** (Garbage-First) | `-XX:+UseG1GC` (default) | Short, targeted (`-XX:MaxGCPauseMillis`, default 200 ms) | General purpose: most services, heaps from ~1 GB to tens of GB | Region-based, mostly concurrent marking, incremental compaction. The safe default |
| **ZGC** | `-XX:+UseZGC` | Sub-millisecond, independent of heap size | Latency-sensitive services, very large heaps (up to 16 TB) | Generational since 21 (opt-in), default mode in 23, only mode since 24. Uses more CPU and some extra memory |
| **Shenandoah** | `-XX:+UseShenandoahGC` | Very short, concurrent compaction | Low latency, similar niche to ZGC | Developed by Red Hat; included in most OpenJDK builds (Temurin, Corretto, Red Hat) but **not in Oracle JDK** or Oracle's OpenJDK builds on jdk.java.net. Generational mode (`-XX:ShenandoahGCMode=generational`) became a product feature in Java 25 (JEP 521) |
| **Parallel** | `-XX:+UseParallelGC` | Longer stop-the-world, multi-threaded | Batch jobs and throughput-oriented workloads where pauses do not matter | Highest throughput, lowest overhead |
| **Serial** | `-XX:+UseSerialGC` | Stop-the-world, single-threaded | Small heaps (< ~100-200 MB), single CPU, small containers, CLI tools | Lowest footprint. The JVM selects it automatically on machines it does not consider "server class" (fewer than 2 CPUs or less than ~1.8 GB of memory) |
| **Epsilon** | `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC` | None (never collects) | Benchmarks, very short-lived jobs | The process dies when the heap is exhausted |

CMS was removed in Java 14 and non-generational ZGC in Java 24.

### Choosing

| Situation | Start with |
|---|---|
| Typical web service / microservice, no special requirements | G1 (default; do nothing) |
| p99 latency matters, pauses of tens of ms are visible to users, or heap > ~32 GB | Generational ZGC |
| Batch processing, ETL, offline computation | Parallel |
| Container with < 2 CPUs or < 2 GB, CLI tools | Serial (often chosen automatically); consider giving the container more CPU instead |
| You already run Red Hat builds and want low latency | Shenandoah or ZGC |

Then measure with GC logs and JFR. Most "GC problems" are allocation or sizing problems: too small a heap, a memory leak, or allocating far more than needed.

### Reading GC behavior

Enable unified GC logging (Java 9+) in every production JVM; it is cheap:

```bash
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```

Short form for the console: `-Xlog:gc`. A G1 line looks like:

```
[12.345s][info][gc] GC(42) Pause Young (Normal) (G1 Evacuation Pause) 512M->128M(1024M) 8.123ms
```

Read: collection number 42, a young pause, heap went from 512 MB to 128 MB with 1024 MB committed, pause 8 ms. Warning signs: frequent `Pause Full`, `To-space exhausted`/evacuation failures, old generation that keeps growing after each cycle (leak), allocation stalls in ZGC (heap too small for the allocation rate).

Tools: JFR's GC events (section 18), `jstat -gcutil <pid> 1000`, and GC log analyzers such as GCViewer or GCEasy.

### GC tuning basics

1. **Set the heap size** appropriately (section 21) before touching anything else.
2. For G1, set a realistic pause goal if needed (`-XX:MaxGCPauseMillis=100`); do not set young generation sizes manually (`-Xmn`), as that disables G1's adaptive sizing.
3. For ZGC, mainly give it enough heap headroom; `-XX:SoftMaxHeapSize` lets it try to stay below a soft limit.
4. Reduce allocation: avoid boxing in hot paths, reuse buffers, stream instead of materializing huge lists.
5. Change one flag at a time and measure under realistic load.

---

## 16. Class loading

### Loaders and delegation

| Loader | Loads | Notes |
|---|---|---|
| Bootstrap | Core modules (`java.base`, ...) | Built into the JVM; represented as `null` |
| Platform | Other Java SE / JDK modules (`java.sql`, `java.net.http`, ...) | Was the "extension" loader before Java 9 |
| Application (system) | Your class path / module path | `ClassLoader.getSystemClassLoader()` |
| Custom | Whatever the creator decides | Application servers, Spring Boot's fat-jar launcher, plugin systems, OSGi, hot reload tools |

Loaders follow **parent-first delegation**: a loader asks its parent first and only loads the class itself if the parent cannot. This keeps `java.lang.String` from being replaced by a class on your class path. Web containers often invert this for web applications (child-first) so each app can use its own library versions.

A class's identity at run time is **(fully qualified name, defining class loader)**. The same `.class` file loaded by two loaders gives two distinct classes, which explains `ClassCastException: com.example.Foo cannot be cast to com.example.Foo`.

### Phases

1. **Loading**: find the bytes (JAR, directory, network, generated) and create the class.
2. **Linking**: *verification* (bytecode is well-formed and type-safe), *preparation* (static fields allocated with default values), *resolution* (symbolic references to other classes/methods resolved, often lazily).
3. **Initialization**: static initializers and static field assignments run, exactly once, in a thread-safe way, on first active use (creating an instance, calling a static method, reading a non-constant static field, `Class.forName`).

### Typical errors

| Error | Meaning | Common cause |
|---|---|---|
| `ClassNotFoundException` (checked) | Explicit loading by name failed (`Class.forName`, `loadClass`) | Missing dependency, wrong class name in config |
| `NoClassDefFoundError` | A class that was present at compile time is missing at run time, **or its static initializer failed earlier** | Dependency with `provided`/`compileOnly` scope missing at run time; look for an earlier `ExceptionInInitializerError` |
| `ExceptionInInitializerError` | A static initializer threw | Bad config read in a `static {}` block |
| `NoSuchMethodError` / `NoSuchFieldError` / `AbstractMethodError` / `IncompatibleClassChangeError` | Class found, but not the version you compiled against | Dependency version conflict on the class path ([Build tools](03-build-tools-maven-gradle.md) covers resolving conflicts) |
| `UnsupportedClassVersionError` | Class compiled for a newer Java than the runtime (class file major version 69 = Java 25, 65 = 21, 61 = 17, 55 = 11, 52 = 8) | Build with `--release` matching the runtime, or upgrade the runtime |
| `LinkageError: loader constraint violation` | Two loaders disagree on a class | Duplicated libraries in app server and app |

Diagnostics: `-Xlog:class+load=info` (or `-verbose:class`) prints every loaded class with its source; `jcmd <pid> VM.classloaders` and `VM.classloader_stats` show the loader hierarchy; `jcmd <pid> GC.class_histogram` shows instance counts per class.

Class loader leaks (Metaspace growing on every redeploy in an app server or hot-reload tool) happen when something outside the app's loader keeps a reference into it: a `ThreadLocal` on a container thread, a JDBC driver registered in `DriverManager`, a thread started by the app and never stopped.

---

## 17. JIT compilation, startup and the AOT cache

### Tiered compilation

HotSpot starts by **interpreting** bytecode while collecting profiles (which branches are taken, which types appear at call sites). Hot methods are compiled:

| Tier | Compiler | Purpose |
|---|---|---|
| 0 | Interpreter | Start immediately, collect profile |
| 1-3 | **C1** (client compiler) | Fast compilation, light optimization, with profiling (tier 3) |
| 4 | **C2** (server compiler) | Slow compilation, aggressive optimization based on the profile |

Key optimizations: **inlining** (the most important: removes call overhead and enables everything else), **escape analysis** (objects that never escape a method can be scalar-replaced and never allocated), loop unrolling and vectorization, intrinsics (hand-written native code for `String.equals`, `Math`, crypto, array copies), and **speculative optimization** (e.g. "this call site only ever sees `ArrayList`"). When a speculation is invalidated, the JVM **deoptimizes** back to the interpreter and recompiles later.

Consequences:

- A JVM needs **warm-up**: the first thousands of requests run slower. Load tests and benchmarks must include a warm-up phase; Kubernetes readiness should not route full traffic instantly to a cold pod.
- Micro-benchmarks written with `System.nanoTime()` loops are misleading (dead-code elimination, on-stack replacement, warm-up). Use **JMH**.
- Small, monomorphic methods inline well; megamorphic call sites (many implementations seen) do not.

Diagnostics: `-XX:+PrintCompilation`, `jcmd <pid> Compiler.codecache`, `jcmd <pid> Compiler.queue`, JFR compilation events. Graal is available as an alternative JIT in Oracle GraalVM builds; for native images see [Spring core and Boot](05-spring-core-and-boot.md).

### Startup: CDS and the AOT cache

Startup time is dominated by loading, linking and initializing thousands of classes, then running cold code. Project Leyden is progressively shifting that work to a training run:

| Technique | Since | How |
|---|---|---|
| Default CDS archive for JDK classes | 12 | On by default |
| AppCDS: archive your application classes | 10 (dynamic archive since 13) | `-XX:ArchiveClassesAtExit=app.jsa` in a training run, then `-XX:SharedArchiveFile=app.jsa` |
| AOT cache: classes loaded *and linked* (JEP 483) | 24 | Three steps: `-XX:AOTMode=record -XX:AOTConfiguration=app.aotconf`, then `-XX:AOTMode=create -XX:AOTConfiguration=app.aotconf -XX:AOTCache=app.aot`, then run with `-XX:AOTCache=app.aot` |
| AOT command-line ergonomics (JEP 514) | 25 | One training step: `-XX:AOTCacheOutput=app.aot`, then run with `-XX:AOTCache=app.aot` |
| AOT method profiling (JEP 515) | 25 | Profiles from the training run are stored in the AOT cache, so the JIT warms up faster |

```bash
# Java 25: training run (exercise the app, then let it exit), then production runs
java -XX:AOTCacheOutput=app.aot -jar app.jar --spring.context.exit=onRefresh
java -XX:AOTCache=app.aot -jar app.jar
```

The cache is only valid for the same JDK build and the same class path; build it as part of the container image build. Spring Boot's support for CDS/AOT cache and GraalVM native images is covered in [Spring core and Boot](05-spring-core-and-boot.md). (The `--spring.context.exit=onRefresh` argument above is Spring Boot's way to start the context and exit for a training run; plain applications need their own training workload.)

Other startup options you may meet: GraalVM **native image** (closed-world AOT compilation to a native executable: very fast startup and low memory, but longer builds and reflection configuration), and **CRaC** (Coordinated Restore at Checkpoint: snapshot a warmed-up JVM and restore it; available in some vendor builds such as Azul Zulu and BellSoft Liberica, not in mainline OpenJDK).

---

## 18. Java Flight Recorder and Mission Control

**Java Flight Recorder (JFR)** is an event recorder built into the JVM. It captures GC, allocation, locking, thread, I/O, class loading, compilation, exception and method-sampling events with low overhead (around 1 % with the default settings), which makes it safe to run continuously in production. **JDK Mission Control (JMC)** is the desktop tool that opens and analyzes `.jfr` files; it is a separate download from the JDK.

### Recording

```bash
# From startup: continuous recording kept in a ring buffer, dumped on exit
java -XX:StartFlightRecording=name=app,settings=default,maxage=6h,maxsize=500m,dumponexit=true,filename=/var/log/app/app.jfr \
     -jar app.jar

# A fixed-length profiling recording from startup
java -XX:StartFlightRecording=duration=120s,settings=profile,filename=startup.jfr -jar app.jar

# On a running JVM
jcmd <pid> JFR.start name=incident settings=profile duration=5m filename=/tmp/incident.jfr
jcmd <pid> JFR.check                        # list active recordings
jcmd <pid> JFR.dump name=app filename=/tmp/now.jfr   # snapshot of a continuous recording
jcmd <pid> JFR.stop name=incident
```

| Settings | Overhead | Use |
|---|---|---|
| `default` | ~1 % | Always-on production recording |
| `profile` | ~2 % or a bit more | Focused investigations: more frequent sampling, allocation profiling, more lock events |

### Analyzing

```bash
jfr summary app.jfr                               # event counts and sizes
jfr print --events jdk.GarbageCollection app.jfr  # dump events as text (also --json, --xml)
jfr view hot-methods app.jfr                      # predefined views (Java 21+)
jfr view gc-pauses app.jfr
jfr view allocation-by-class app.jfr
jfr view --width 200 contention-by-site app.jfr
jcmd <pid> JFR.view hot-methods                   # same views against a live JVM
```

Run `jfr view` without arguments to list available views. In JMC, open the file and start with the **Automated Analysis** page, then the Method Profiling (flame graph), Memory, Lock Instances, Threads and Garbage Collections pages. IntelliJ IDEA (Ultimate) and async-profiler's converters can also open JFR files.

### What to look for

| Symptom | JFR events / views |
|---|---|
| High CPU | Method profiling samples (`jdk.ExecutionSample`), `hot-methods` |
| Slow requests, threads waiting | `jdk.JavaMonitorEnter`, `jdk.ThreadPark`, `contention-by-site`; socket/file read/write events |
| GC pressure | `jdk.GarbageCollection`, `jdk.GCPhasePause`, allocation samples (`jdk.ObjectAllocationSample`) |
| Memory leak | Old Object Sample (`jdk.OldObjectSample`, with `path-to-gc-roots=true`) |
| Virtual thread pinning | `jdk.VirtualThreadPinned` |
| Exceptions thrown in a loop | `jdk.JavaErrorThrow`; exception statistics |

Newer additions in Java 25:

- **CPU-time profiling** (JEP 509, experimental, Linux only): samples stacks at fixed intervals of CPU time into the `jdk.CPUTimeSample` event, which is off by default. Enable it with `-XX:StartFlightRecording=jdk.CPUTimeSample#enabled=true,filename=profile.jfr` and view it with `jfr view cpu-time-hot-methods profile.jfr`.
- **Cooperative sampling** (JEP 518): JFR walks sampled stacks only at safepoints while limiting safepoint bias. It is an internal stability improvement; there is nothing to configure.
- **Method timing and tracing** (JEP 520): the `jdk.MethodTiming` and `jdk.MethodTrace` events instrument selected methods via a filter, e.g. `-XX:StartFlightRecording:jdk.MethodTrace#filter=java.util.HashMap::resize,filename=recording.jfr`, or the `method-timing` / `method-trace` options of `default.jfc` (`'-XX:StartFlightRecording:method-timing=::<clinit>,filename=clinit.jfr'` times all static initializers).

### Custom events and streaming

```java
import jdk.jfr.*;

@Name("com.example.OrderPlaced")
@Label("Order placed")
@Category("Orders")
class OrderPlacedEvent extends Event {
    @Label("Order id") String orderId;
    @Label("Total cents") long totalCents;
}

void placeOrder(Order order) {
    var event = new OrderPlacedEvent();
    event.begin();
    // ... work ...
    event.orderId = order.id().toString();
    event.totalCents = order.totalCents();
    event.commit();                         // cheap when the event is disabled
}
```

`jdk.jfr.consumer.RecordingStream` (Java 14) lets an application consume its own events live, for example to export GC pause times to metrics. In practice, Micrometer already exposes JVM metrics ([Microservices](09-microservices-spring-cloud.md)); use JFR for deep dives.

---

## 19. Diagnostic command-line tools

All of these ship with the JDK (not with jlink-trimmed runtimes unless you include the `jdk.jcmd` module). They attach to a running JVM by PID; run them as the same OS user as the JVM, and in containers run them *inside* the container (`kubectl exec`, `docker exec`).

| Tool | Use |
|---|---|
| `jcmd` | The Swiss-army knife: thread dumps, heap dumps, JFR, flags, system properties, NMT, class histograms. Prefer it over the older single-purpose tools |
| `jps` | List running JVMs (`jps -lv`); `jcmd` with no arguments does the same |
| `jstack <pid>` | Thread dump (older equivalent of `jcmd <pid> Thread.print`) |
| `jmap` | Heap dump and histogram (older equivalent of `jcmd GC.heap_dump` / `GC.class_histogram`) |
| `jstat` | Sample GC and class loading statistics periodically |
| `jinfo` | Show or set flags and system properties |
| `jhsdb` | Serviceability agent: inspect hung processes and core dumps |
| `jfr` | Inspect JFR recordings |
| `jconsole`, VisualVM | GUIs over JMX (VisualVM is a separate download since Java 9) |

### jcmd essentials

```bash
jcmd                                         # list JVMs and PIDs
jcmd <pid> help                              # commands supported by this JVM
jcmd <pid> VM.version
jcmd <pid> VM.flags                          # effective non-default flags
jcmd <pid> VM.command_line
jcmd <pid> VM.system_properties
jcmd <pid> VM.uptime
jcmd <pid> GC.heap_info                      # heap regions and usage
jcmd <pid> GC.class_histogram | head -30     # instance counts and bytes per class (triggers a full GC)
jcmd <pid> GC.heap_dump /tmp/heap.hprof      # heap dump (live objects)
jcmd <pid> Thread.print -l                   # thread dump with lock info
jcmd <pid> Thread.dump_to_file -format=json /tmp/threads.json   # includes virtual threads (Java 21)
jcmd <pid> VM.native_memory summary          # needs -XX:NativeMemoryTracking=summary at startup
jcmd <pid> JFR.start ...                     # see section 18
```

### Reading a thread dump

Take **three dumps a few seconds apart**: a thread stuck in the same frame in all three is your suspect.

```
"http-nio-8080-exec-7" #45 daemon prio=5 os_prio=0 cpu=1520.33ms elapsed=3600.12s tid=0x... nid=12345 waiting for monitor entry
   java.lang.Thread.State: BLOCKED (on object monitor)
        at com.example.orders.Inventory.reserve(Inventory.java:42)
        - waiting to lock <0x00000000c1a2b3c4> (a java.lang.Object)
        at com.example.orders.OrderService.place(OrderService.java:88)
        ...

"http-nio-8080-exec-3" #41 ...
   java.lang.Thread.State: RUNNABLE
        at java.net.SocketInputStream.socketRead0(Native Method)
        ...
        at com.example.orders.Inventory.reserve(Inventory.java:45)
        - locked <0x00000000c1a2b3c4> (a java.lang.Object)
```

Here exec-3 holds the lock while doing network I/O, and exec-7 (and probably many others) wait for it. Fix: do not do I/O while holding a lock. At the end of a dump, the JVM prints `Found one Java-level deadlock:` with the cycle if it detects one.

| State in dump | Usually means |
|---|---|
| `RUNNABLE` in your code | CPU work (or a busy loop) |
| `RUNNABLE` in `socketRead`/`read0`/`epollWait` | Waiting on I/O (the JVM reports it as runnable) |
| `BLOCKED (on object monitor)` | Waiting for a `synchronized` lock: contention |
| `WAITING (parking)` in `LinkedBlockingQueue.take` / `ThreadPoolExecutor.getTask` | Idle pool worker: normal |
| `WAITING (parking)` in `HikariPool.getConnection` | Connection pool exhausted |
| `TIMED_WAITING (sleeping)` | `Thread.sleep` |

To find which thread burns CPU on Linux: `top -H -p <pid>` gives native thread ids; convert to hex and match `nid=0x...` in the dump (newer JDKs print `nid` in decimal; the `cpu=` field also helps).

### jstat for a quick GC view

```bash
jstat -gcutil <pid> 1000      # every second: survivor/eden/old/metaspace usage %, GC counts and times
```

Old (`O`) climbing after every full GC and never dropping back is a leak signal.

---

## 20. Heap dumps and memory leaks

### OutOfMemoryError flavors

| Message | Area | Typical cause | First step |
|---|---|---|---|
| `Java heap space` | Heap | Leak, or heap too small for the workload, or one huge allocation (loading a whole table/file) | Heap dump, check sizing |
| `GC overhead limit exceeded` | Heap | Spending > 98 % of time in GC recovering < 2 % (Parallel GC) | Same as above |
| `Metaspace` | Metaspace | Class loader leak, unbounded dynamic class generation (proxies, scripting) | `VM.classloader_stats`, heap dump of loaders |
| `unable to create native thread` | OS | Too many platform threads, low `ulimit -u` / container pid limit | Thread dump; bound pools or use virtual threads |
| `Direct buffer memory` | Off-heap | Unreleased direct buffers (Netty, NIO) | `-XX:MaxDirectMemorySize`, NMT, library leak detection |
| `Requested array size exceeds VM limit` | Heap | Attempt to allocate an array near `Integer.MAX_VALUE` elements | Fix the code |
| Process killed, exit code 137, `OOMKilled` | Container | Total RSS (heap + native) over the container limit; **no Java error at all** | Lower `MaxRAMPercentage`, NMT, check native usage (section 22) |

### Capturing a heap dump

```bash
# Automatically on OOM (always set these in production)
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps/        # directory: file named java_pid<pid>.hprof

# On demand
jcmd <pid> GC.heap_dump /dumps/heap.hprof          # live objects only (forces a full GC first)
jcmd <pid> GC.heap_dump -all /dumps/heap-all.hprof # include unreachable objects
jmap -dump:live,format=b,file=/dumps/heap.hprof <pid>   # older equivalent
```

Cautions: a heap dump pauses the JVM for seconds to minutes and writes a file roughly the size of the used heap. Make sure the target volume has space (in Kubernetes, mount a persistent or `emptyDir` volume big enough), and take dumps from an instance removed from the load balancer if possible. Heap dumps contain everything in memory, including passwords, tokens and personal data: handle them as sensitive.

### Analyzing

Open the `.hprof` file in **Eclipse Memory Analyzer (MAT)** (best for large dumps), VisualVM, or IntelliJ IDEA. Key concepts:

- **Shallow size**: memory of the object itself. **Retained size**: memory freed if the object were collected (it plus everything only it keeps alive).
- **Dominator tree**: objects sorted by retained size; the top entries usually point straight at the leak.
- **Path to GC roots**: why an object is still alive (exclude weak/soft references).
- MAT's **Leak Suspects** report is a good first click.

### Usual suspects

| Leak pattern | Example | Fix |
|---|---|---|
| Unbounded caches | `static Map<String, Result> cache = new HashMap<>()` | Bounded cache with eviction (Caffeine), or `computeIfAbsent` on a size-limited structure |
| Collections that only grow | Listener lists, "seen ids" sets, session maps | Remove entries; use weak references or TTLs |
| `ThreadLocal` on pooled threads | Context never removed | `try { set } finally { remove() }` |
| Inner classes / lambdas holding outer objects | A long-lived callback captures a whole request object | Static nested classes, capture only what is needed |
| Class loader leaks | Redeploys in app servers, dev hot-reload | Stop threads, deregister drivers, avoid static references across loaders |
| Unclosed resources | Streams, result sets, HTTP responses holding buffers | try-with-resources |
| Huge results loaded at once | `findAll()` on a large table, reading a whole file into memory | Paging, streaming |

---

## 21. Tuning flags

Start with defaults plus heap sizing, GC logging and OOM handling. Add other flags only for a measured reason; many flags found in old blog posts are obsolete or harmful on modern JVMs.

### Production baseline

```bash
# Heap = 75 % of available memory; dump and exit on OOM so the orchestrator restarts a clean JVM;
# rotating GC log; always-on JFR ring buffer dumped on exit.
java \
  -XX:MaxRAMPercentage=75 \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/dumps \
  -XX:+ExitOnOutOfMemoryError \
  -Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
  -XX:StartFlightRecording=settings=default,maxage=6h,dumponexit=true,filename=/logs/app.jfr \
  -jar app.jar
```

### Flag reference

| Flag | Purpose | Notes |
|---|---|---|
| `-Xms<size>` / `-Xmx<size>` | Initial / maximum heap | Setting them equal avoids resizing; common for servers |
| `-XX:MaxRAMPercentage=<pct>` | Max heap as % of available memory | Better than `-Xmx` in containers: follows the limit. Default is only **25 %** |
| `-XX:InitialRAMPercentage=<pct>` | Initial heap as % | |
| `-Xss<size>` | Platform thread stack size | Lower (e.g. `512k`) for many threads; raise for deep recursion |
| `-XX:MaxMetaspaceSize=<size>` | Cap Metaspace | Turns a class loader leak into a clear error instead of unbounded growth |
| `-XX:MaxDirectMemorySize=<size>` | Cap direct buffers | |
| `-XX:ReservedCodeCacheSize=<size>` | JIT code cache | Rarely needed |
| `-XX:+UseG1GC` / `UseZGC` / `UseParallelGC` / `UseSerialGC` / `UseShenandoahGC` | Choose GC | Section 15 |
| `-XX:MaxGCPauseMillis=<ms>` | G1 pause goal | A goal, not a guarantee |
| `-XX:+AlwaysPreTouch` | Touch all heap pages at startup | Avoids page-fault latency later; slower startup |
| `-XX:+UseStringDeduplication` | Deduplicate identical `String` backing arrays during GC | Supported by all mainstream collectors since Java 18 |
| `-XX:+UseCompactObjectHeaders` | 8-byte object headers (Java 25 product, opt-in) | Section 14 |
| `-XX:+HeapDumpOnOutOfMemoryError`, `-XX:HeapDumpPath=` | Dump on OOM | Always |
| `-XX:+ExitOnOutOfMemoryError` / `-XX:+CrashOnOutOfMemoryError` | Exit (or crash with core dump) on first OOM | A JVM after OOM is in an undefined state |
| `-XX:NativeMemoryTracking=summary` | Enable NMT | Small overhead (5-10 % in some workloads with `detail`); use `summary` |
| `-XX:ActiveProcessorCount=<n>` | Override detected CPU count | Affects GC threads, `availableProcessors()`, common pool |
| `-Xlog:...` | Unified logging (GC, class loading, safepoints) | `-Xlog:help` lists options |
| `-XX:+PrintFlagsFinal` | Print all flag values and exit (with `-version`) | `java -XX:+PrintFlagsFinal -version \| grep -i heapsize` |
| `-XX:+UnlockDiagnosticVMOptions`, `-XX:+UnlockExperimentalVMOptions` | Allow diagnostic/experimental flags | Avoid in production unless you know why |
| `--enable-preview` | Allow preview features | Also needed at compile time |
| `--add-opens module/package=ALL-UNNAMED` | Allow deep reflection into a JDK package | Last resort for old libraries |

### Where to put flags

| Mechanism | Scope |
|---|---|
| Command line | That launch |
| `JAVA_TOOL_OPTIONS` env var | Picked up by **every** JVM and JDK tool in the environment (prints "Picked up JAVA_TOOL_OPTIONS") |
| `JDK_JAVA_OPTIONS` env var (Java 9+) | Picked up only by the `java` launcher; preferred in containers |
| `@argfiles` | `java @jvm.options -jar app.jar` reads flags from a file |
| Build plugins / Boot buildpacks | `BPL_JVM_*`/`JAVA_TOOL_OPTIONS` in buildpack images ([Spring core and Boot](05-spring-core-and-boot.md)) |

Check what a JVM actually runs with: `jcmd <pid> VM.flags` and `jcmd <pid> VM.command_line`.

---

## 22. Running the JVM in containers

Modern JVMs are **container-aware**: since Java 10 (backported to 8u191) they read cgroup limits for memory and CPU, and since Java 15 (backported to 11.0.16 and 8u372) they understand cgroup v2. They size the heap, GC threads, JIT threads and the common pool from the container's limits rather than the host's.

### Memory

- Default max heap is **25 % of the container memory limit**, which wastes most of a typical container. Set `-XX:MaxRAMPercentage` (commonly 60-80 %) or an explicit `-Xmx`.
- Leave room for native memory: metaspace (often 100-200 MB for Spring apps), thread stacks, code cache, direct buffers, GC structures. A rule of thumb: heap at most ~75 % of the limit, lower for small containers (in a 512 MB container, 50-60 % is safer).
- Set the container **memory request equal to the limit** in Kubernetes to avoid eviction surprises.
- If the pod is `OOMKilled` (exit code 137) without a Java `OutOfMemoryError`, native memory is the problem, not the heap: use NMT to find out which area grows.

### CPU

- `Runtime.availableProcessors()` reflects the CPU *limit* (cgroup quota), rounded up. Since Java 19 CPU *shares* (requests) are no longer used to compute it by default.
- With fewer than 2 available CPUs (or less than ~1.8 GB memory) the JVM picks Serial GC and is "client class". Give JVM containers at least 2 CPUs if you can, or set the GC explicitly.
- Very low CPU limits cause throttling during startup and JIT compilation: slow startup, failing liveness probes. Use a startup probe and consider CPU limits that allow bursts.
- `-XX:ActiveProcessorCount=N` overrides the detected value when the heuristics are wrong.

### Images and process handling

```dockerfile
FROM eclipse-temurin:25-jre
WORKDIR /app
COPY target/app.jar app.jar
ENV JDK_JAVA_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError -XX:HeapDumpPath=/dumps -XX:+HeapDumpOnOutOfMemoryError"
USER 10001
ENTRYPOINT ["java", "-jar", "app.jar"]      # exec form: java is PID 1 and receives SIGTERM
```

- Use the **exec form** of `ENTRYPOINT` so the JVM receives `SIGTERM` and runs shutdown hooks (graceful shutdown). With the shell form, `sh` is PID 1 and may not forward the signal.
- JRE images are smaller but lack `jcmd`/`jfr`; either use a JDK image, add the `jdk.jcmd` and `jdk.jfr` modules to a `jlink` runtime, or attach a debug sidecar/ephemeral container when you need diagnostics.
- `jlink --add-modules $(jdeps --print-module-deps ...) --output runtime` builds a minimal runtime for smaller images.
- Layered JARs, buildpacks, Jib, CDS/AOT cache in images and GraalVM native images are covered in [Spring core and Boot](05-spring-core-and-boot.md); Kubernetes probes and configuration in [Microservices](09-microservices-spring-cloud.md).

---

## 23. Legacy you will still see

| You see | What it is | Today |
|---|---|---|
| `class Worker extends Thread { public void run() ... }` | Subclassing `Thread` | Implement `Runnable`/`Callable` and submit to an executor |
| `new Thread(r).start()` everywhere | Unmanaged threads | Executors; `Thread.ofVirtual()` for one-off virtual threads |
| `wait()` / `notify()` / `notifyAll()` | Low-level monitor conditions | `BlockingQueue`, `CountDownLatch`, `CompletableFuture`, `Condition` |
| `Vector`, `Hashtable`, `Collections.synchronizedMap` | Coarse-grained synchronized collections | `ConcurrentHashMap`, `CopyOnWriteArrayList`, concurrent queues |
| `java.util.Timer` / `TimerTask` | Single-threaded scheduler; one failing task kills it | `ScheduledExecutorService` or the framework scheduler |
| `Thread.stop()`, `suspend()`, `resume()` | Unsafe thread control | Throw `UnsupportedOperationException` since Java 20/21; use interruption |
| `ThreadGroup` | Grouping threads | Effectively obsolete; executors and structured concurrency |
| Reactive code written only to avoid blocking threads | Callback/`Mono`/`Flux` style for plain request/response | Often simpler with virtual threads and blocking code (keep reactive for streaming/backpressure) |
| `synchronized` replaced by `ReentrantLock` "for Loom" | Java 21-23 pinning workaround | No longer necessary since Java 24 |
| `-Djdk.tracePinnedThreads=full` | Pinning diagnostics in Java 21-23 | Removed; use JFR `jdk.VirtualThreadPinned` |
| `-XX:PermSize`, `-XX:MaxPermSize` | Permanent generation (Java 7 and older) | Metaspace since Java 8; flags are ignored or rejected |
| `-XX:+UseConcMarkSweepGC` (CMS) | Old low-pause collector | Removed in Java 14; use G1 or ZGC |
| `-XX:+UseParNewGC`, `-XX:+UseBiasedLocking`, `-XX:+AggressiveOpts` | Removed or obsolete flags | Delete them; the JVM refuses to start with some removed flags |
| `-XX:+ZGenerational` | Opt-in for generational ZGC (21-23) | Generational is the only ZGC mode since Java 24 |
| `-XX:+PrintGCDetails`, `-XX:+PrintGCDateStamps`, `-Xloggc:` | Pre-Java 9 GC logging | `-Xlog:gc*` unified logging |
| `-XX:+UseContainerSupport` explicitly / `-XX:+UnlockExperimentalVMOptions -XX:+UseCGroupMemoryLimitForHeap` | Early container support flags (Java 8/9) | Container support is on by default |
| `-Xmx` hard-coded in Dockerfiles | Heap ignoring the container limit | `-XX:MaxRAMPercentage` |
| `jvisualvm` in the JDK `bin` folder | VisualVM bundled up to Java 8 | Separate download; or JMC + JFR |
| `jmap -heap`, `jhat` | Old heap tools | `jcmd GC.heap_info`, MAT/VisualVM |
| `finalize()` for cleanup | Finalization (deprecated for removal) | try-with-resources, `Cleaner` |
| `sun.misc.Unsafe` in libraries | Low-level memory/CAS access | `VarHandle` and the FFM API; memory-access methods warn since Java 24 |

---

## 24. Best practices

1. **Prefer immutability and confinement** to locks: records, `List.of`, one-thread ownership, message passing via queues.
2. **Use virtual threads for blocking I/O work on Java 21+**, and bound scarce resources with connection pools and semaphores instead of thread counts.
3. **Never create unbounded things**: unbounded queues, unbounded caches, `newCachedThreadPool` under load. Bounded queues with a rejection policy give backpressure.
4. **Pass an executor to `CompletableFuture.*Async`** for blocking work; do not block the common pool.
5. **Handle interruption**: propagate `InterruptedException` or restore the flag.
6. **Always set timeouts** on `Future.get`, latches, locks (`tryLock`), HTTP clients and database calls.
7. **Hold locks briefly** and never perform I/O or call unknown code while holding one.
8. **Use the atomic compound methods** of `ConcurrentHashMap` (`merge`, `compute*`), never check-then-act sequences.
9. **Shut down executors** you create (try-with-resources on Java 19+, or at application stop).
10. **Name your threads** (`Thread.ofPlatform().name("x-", 0)`) so dumps and logs are readable.
11. **Use `ScopedValue` for new context-passing code**; `remove()` any `ThreadLocal` you set on pooled threads.
12. **Keep preview APIs (structured concurrency) out of production** unless you accept upgrading the code with each JDK.
13. **Size the heap explicitly** (`MaxRAMPercentage` in containers), keep the default G1 unless measurements say otherwise.
14. **Always enable GC logging, heap dump on OOM, exit on OOM and a continuous JFR recording** in production; they cost almost nothing and save incidents.
15. **Diagnose with data**: three thread dumps for hangs, JFR for CPU/latency, heap dump + MAT for memory, NMT for container OOM kills.
16. **Benchmark with JMH** and load-test with warm-up; never trust a `nanoTime` loop.

---

## 25. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Unsynchronized shared counter / map | Lost updates, corrupted `HashMap`, flaky tests | `AtomicLong`/`LongAdder`, `ConcurrentHashMap`, or a lock |
| Check-then-act on a concurrent map (`containsKey` then `put`) | Duplicate work, overwritten values | `putIfAbsent`, `computeIfAbsent`, `merge` |
| Non-volatile stop flag | Thread never stops | `volatile`, `AtomicBoolean`, or interruption |
| Swallowing `InterruptedException` | Executors cannot shut down; app hangs on stop | Rethrow or `Thread.currentThread().interrupt()` |
| `submit()` and never calling `get()` | Exceptions silently disappear | Call `get()`, use `execute()` with an uncaught handler, or attach `whenComplete` |
| Exception in a `scheduleAtFixedRate` task | Periodic job silently stops forever | Catch and log inside the task |
| `newFixedThreadPool` with an unbounded queue under overload | Memory grows until `OutOfMemoryError` | `ThreadPoolExecutor` with a bounded queue and rejection policy |
| `newCachedThreadPool` under load | Thousands of threads, `unable to create native thread` | Bounded pool or virtual threads + semaphore |
| Blocking calls in `CompletableFuture.supplyAsync` without an executor | Parallel streams and other async work stall (common pool starved) | Pass a dedicated or virtual-thread executor |
| Blocking I/O inside a parallel stream | Same as above, poor throughput | Use an executor, or `Gatherers.mapConcurrent` |
| Lock acquisition in inconsistent order | Deadlock; threads `BLOCKED` forever; dump shows "Found one Java-level deadlock" | Global lock order, `tryLock` with timeout, smaller critical sections |
| I/O while holding a lock | Throughput collapses; many threads `BLOCKED` on one monitor | Do I/O outside the lock |
| `lock()` without `unlock()` in `finally` | Lock leaked after an exception; later deadlock | `try { ... } finally { lock.unlock(); }` |
| Double-checked locking without `volatile` | Rare half-constructed objects | `volatile` field, or holder class idiom |
| Pooling virtual threads or limiting them with a small pool | No scalability gain | One virtual thread per task; bound resources instead |
| 10,000 virtual threads, 10 DB connections, no timeout | Requests pile up waiting for connections | Connection-acquire timeouts, semaphores, backpressure at the edge |
| Large objects cached in `ThreadLocal` with virtual threads | Memory explodes | Share a thread-safe instance or use a pool; `ScopedValue` for context |
| `ThreadLocal` not removed on pooled threads | Data leaks between requests; memory leaks | `try/finally remove()` |
| CPU-bound loops on virtual threads | Other virtual threads starve | Platform-thread pool sized to cores for CPU work |
| Pinning on Java 21-23 (`synchronized` around blocking I/O) | Throughput collapse under load | Upgrade to 24+, or use `ReentrantLock` |
| Default heap (25 % of container memory) | Frequent GC, `OutOfMemoryError` while the container has plenty of free memory | `-XX:MaxRAMPercentage=70..80` |
| Heap set too close to the container limit | Pod `OOMKilled` (exit 137), no Java error | Leave room for native memory; NMT |
| No `HeapDumpOnOutOfMemoryError` | OOM in production with no evidence | Always set it, with a writable `HeapDumpPath` |
| Continuing to run after `OutOfMemoryError` | Zombie JVM: half-working threads, corrupted state | `-XX:+ExitOnOutOfMemoryError` and let the orchestrator restart |
| `-Xmn` or many GC flags copied from old blogs | Worse pauses than defaults; JVM refuses to start (removed flags) | Start from defaults; change one flag at a time with measurements |
| Heap > 32 GB "for safety" | More memory used for the same data (no compressed oops) | Stay under ~31 GB or go well above |
| Micro-benchmark with a `nanoTime` loop | Absurd results (dead code eliminated, no warm-up) | JMH |
| Classpath with two versions of a library | `NoSuchMethodError`, `NoClassDefFoundError` at run time | Dependency convergence ([Build tools](03-build-tools-maven-gradle.md)) |
| JRE-only image | No `jcmd`/`jfr` during an incident | JDK image, jlink with `jdk.jcmd`/`jdk.jfr`, or ephemeral debug container |
| Shell-form `ENTRYPOINT` | No graceful shutdown; killed after grace period | Exec-form `ENTRYPOINT ["java", ...]` |

---

## 26. Cheat sheet

```java
// --- Executors ----------------------------------------------------------------
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {          // I/O-bound
    Future<A> a = exec.submit(() -> callA());
    Future<B> b = exec.submit(() -> callB());
    return combine(a.get(2, TimeUnit.SECONDS), b.get(2, TimeUnit.SECONDS));
}
var cpuPool = Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors());
var bounded = new ThreadPoolExecutor(4, 8, 30, TimeUnit.SECONDS, new ArrayBlockingQueue<>(500),
        Thread.ofPlatform().name("w-", 0).factory(), new ThreadPoolExecutor.CallerRunsPolicy());

// --- CompletableFuture --------------------------------------------------------
CompletableFuture.supplyAsync(() -> load(id), exec)
        .thenCompose(x -> CompletableFuture.supplyAsync(() -> enrich(x), exec))
        .thenCombine(otherFuture, Result::new)
        .orTimeout(2, TimeUnit.SECONDS)
        .exceptionally(ex -> Result.fallback());
CompletableFuture.allOf(fs.toArray(CompletableFuture[]::new)).join();

// --- Shared state -------------------------------------------------------------
private final ConcurrentHashMap<String, LongAdder> counts = new ConcurrentHashMap<>();
counts.computeIfAbsent(key, k -> new LongAdder()).increment();
private final AtomicReference<Config> config = new AtomicReference<>(Config.defaults());
private volatile boolean running = true;
private final ReentrantLock lock = new ReentrantLock();
if (lock.tryLock(1, TimeUnit.SECONDS)) { try { /* critical */ } finally { lock.unlock(); } }
private final Semaphore permits = new Semaphore(10);
permits.acquire(); try { callApi(); } finally { permits.release(); }

// --- Interruption ---------------------------------------------------------------
try { queue.take(); } catch (InterruptedException e) { Thread.currentThread().interrupt(); return; }

// --- Virtual threads / scoped values (Java 25) ----------------------------------
Thread.ofVirtual().name("job-", 0).start(task);
static final ScopedValue<User> USER = ScopedValue.newInstance();
ScopedValue.where(USER, user).run(() -> service.handle(req));   // USER.get() below

// --- Structured concurrency (PREVIEW in 25, --enable-preview) -------------------
try (var scope = StructuredTaskScope.open()) {
    var a = scope.fork(() -> callA());
    var b = scope.fork(() -> callB());
    scope.join();
    return combine(a.get(), b.get());
}
```

```bash
# --- JVM operations -------------------------------------------------------------
java -XX:MaxRAMPercentage=75 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps \
     -XX:+ExitOnOutOfMemoryError -Xlog:gc*:file=gc.log:time,uptime:filecount=5,filesize=20m \
     -XX:StartFlightRecording=settings=default,maxage=6h,dumponexit=true,filename=app.jfr -jar app.jar
jcmd                                             # list JVMs
jcmd <pid> Thread.print -l                       # thread dump (take 3, seconds apart)
jcmd <pid> Thread.dump_to_file -format=json t.json   # incl. virtual threads
jcmd <pid> GC.heap_info
jcmd <pid> GC.class_histogram | head -30
jcmd <pid> GC.heap_dump /dumps/heap.hprof
jcmd <pid> JFR.start settings=profile duration=2m filename=/tmp/p.jfr
jcmd <pid> VM.native_memory summary              # needs -XX:NativeMemoryTracking=summary
jcmd <pid> VM.flags
jstat -gcutil <pid> 1000
jfr view hot-methods p.jfr
java -XX:AOTCacheOutput=app.aot -jar app.jar     # Java 25 AOT cache training run
java -XX:AOTCache=app.aot -jar app.jar
```

| Task | Tool |
|---|---|
| Many blocking tasks (HTTP, DB) | `Executors.newVirtualThreadPerTaskExecutor()` |
| CPU-bound parallel work | Fixed pool sized to cores, parallel streams, `ForkJoinPool` |
| Compose async results | `CompletableFuture` (`thenCompose`, `thenCombine`, `allOf`) |
| Fan-out with automatic cancellation | `StructuredTaskScope` (preview) |
| Per-request context | `ScopedValue` (final in 25); `ThreadLocal` + `remove()` on older code |
| Shared counter | `LongAdder` (hot) / `AtomicLong` |
| Shared map / cache | `ConcurrentHashMap` (`computeIfAbsent`, `merge`); Caffeine for eviction |
| Producer/consumer | `ArrayBlockingQueue` (bounded) |
| Limit concurrency to a resource | `Semaphore` |
| Wait for N events | `CountDownLatch` |
| Timeouts on locks | `ReentrantLock.tryLock(timeout)` |
| Read-mostly listener list | `CopyOnWriteArrayList` |
| Periodic job | `ScheduledExecutorService.scheduleWithFixedDelay` |
| Default GC / low latency / batch / tiny | G1 / ZGC / Parallel / Serial |
| App hangs | 3 x `jcmd Thread.print` |
| High CPU | JFR `hot-methods`, `top -H` + thread dump |
| Memory leak | Heap dump + Eclipse MAT dominator tree |
| Container OOMKilled | NMT `VM.native_memory`, lower `MaxRAMPercentage` |
| Slow startup | CDS / AOT cache, check CPU limits; native image for extreme cases |
| GC behavior | `-Xlog:gc*`, JFR GC views, `jstat -gcutil` |

---

## 27. Official references

- [Java SE 25 documentation (Oracle)](https://docs.oracle.com/en/java/javase/25/)
- [java.util.concurrent package (Java SE 25 API)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/concurrent/package-summary.html)
- [Virtual threads (Core Libraries guide)](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)
- [JLS chapter 17: Threads and Locks (Java Memory Model)](https://docs.oracle.com/javase/specs/jls/se25/html/jls-17.html)
- [HotSpot Virtual Machine Garbage Collection Tuning Guide](https://docs.oracle.com/en/java/javase/25/gctuning/)
- [Java Platform, Standard Edition Troubleshooting Guide](https://docs.oracle.com/en/java/javase/25/troubleshoot/)
- [JDK tool specifications: java, jcmd, jfr, jstat, jmap, jstack](https://docs.oracle.com/en/java/javase/25/docs/specs/man/index.html)
- [JDK Mission Control](https://docs.oracle.com/en/java/java-components/jdk-mission-control/)
- [Learn Java: concurrency (dev.java)](https://dev.java/learn/)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
- [JEP 525: Structured Concurrency (Sixth Preview, Java 26)](https://openjdk.org/jeps/525)
- [JEP 506: Scoped Values](https://openjdk.org/jeps/506)
- [JEP 439: Generational ZGC](https://openjdk.org/jeps/439)
- [JEP 521: Generational Shenandoah](https://openjdk.org/jeps/521)
- [JEP 519: Compact Object Headers](https://openjdk.org/jeps/519)
- [JEP 483: Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483)
- [JEP 514: Ahead-of-Time Command-Line Ergonomics](https://openjdk.org/jeps/514)
- [JEP 515: Ahead-of-Time Method Profiling](https://openjdk.org/jeps/515)
- [OpenJDK ZGC project page](https://openjdk.org/projects/zgc/)
- [OpenJDK Project Leyden](https://openjdk.org/projects/leyden/)
