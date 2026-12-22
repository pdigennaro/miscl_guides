# The Complete Redis Guide

*Written in December 2026 against **Redis Open Source 8.12.2**. Commands that need a recent version are marked, for example (8.4+).*

> **How the examples were checked.** Every block of `redis-cli` commands with its output, every Python and Node.js example, and the replication, Sentinel, Cluster, ACL and persistence steps were run against a Redis 8.12.2 server built from source on macOS. Not run: the Docker, Linux package, systemd and TLS examples, and the JSON, search, time series and Bloom filter commands (that build did not include those modules). These follow the official documentation.

## Table of contents

1. [What Redis is](#1-what-redis-is)
2. [Install and connect](#2-install-and-connect)
3. [Keys and expiration](#3-keys-and-expiration)
4. [Data types](#4-data-types)
5. [Streams](#5-streams)
6. [Pipelines, transactions and scripts](#6-pipelines-transactions-and-scripts)
7. [Pub/Sub and keyspace notifications](#7-pubsub-and-keyspace-notifications)
8. [Using Redis from code](#8-using-redis-from-code)
9. [Patterns](#9-patterns)
10. [Memory and eviction](#10-memory-and-eviction)
11. [Persistence and backups](#11-persistence-and-backups)
12. [Replication and Sentinel](#12-replication-and-sentinel)
13. [Redis Cluster](#13-redis-cluster)
14. [Security](#14-security)
15. [Performance](#15-performance)
16. [Monitoring and troubleshooting](#16-monitoring-and-troubleshooting)
17. [Running in production](#17-running-in-production)
18. [Cheat sheet](#18-cheat-sheet)
19. [Sources and further reading](#19-sources-and-further-reading)

---

## 1. What Redis is

Redis is an in-memory data structure server. You store values under keys, and a value can be a string, hash, list, set, sorted set, stream and more. Reads and writes happen in memory, so most commands take microseconds on the server; the network round trip usually costs more than the command.

Three properties explain most of its behaviour:

- **Data lives in RAM.** The dataset must fit in memory. Disk is used for persistence, not for serving reads.
- **Commands run one at a time.** A single thread executes commands, so each one is atomic. It also means one slow command delays every client.
- **Durability is a setting.** By default Redis takes periodic snapshots, so a crash can lose recent writes. Section 11 covers the options.

### When to use it

| Good fit | Poor fit |
| --- | --- |
| Caching database queries, API responses, rendered pages | The only copy of data you cannot afford to lose |
| Sessions, tokens, rate limits, anything with a time limit | Datasets much larger than RAM |
| Leaderboards, counters, unique counts | Complex relational queries and joins |
| Job queues and event streams of moderate size | Long-term event storage at large scale (Kafka) |
| Locks and coordination, where a rare double run is tolerable | Locks that must never fail (use a consensus system) |

### Versions, licence and Valkey

- Since 8.0, Redis Open Source is available under your choice of RSALv2, SSPLv1 or **AGPLv3**. Version 7.4 had only the first two, and 7.2 and earlier were BSD.
- **Valkey** is a BSD-licensed fork of Redis 7.2, run by the Linux Foundation. Both share the core commands and the protocol. Features added after the split differ, so commands marked 8.x in this guide may not exist there.
- Since 8.0, JSON, search, time series and probabilistic types ship with Redis. They used to be the separate "Redis Stack".

---

## 2. Install and connect

### Docker

```bash
docker run -d --name redis -p 127.0.0.1:6379:6379 -v redis-data:/data redis:8
docker exec -it redis redis-cli
```

> **Warning:** the official image turns *protected mode* off, so there is no password and no other barrier. Publishing the port with `-p 6379:6379` opens Redis to anyone who can reach the host. Bind to `127.0.0.1`, or do not publish the port at all.

### Linux (Debian and Ubuntu)

```bash
sudo apt-get install lsb-release curl gpg
curl -fsSL https://packages.redis.io/keys/deb | sudo gpg --dearmor --yes -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" \
  | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
sudo apt-get install redis
sudo systemctl enable --now redis-server
```

### macOS and Windows

```bash
brew tap redis/redis
brew install --cask redis
```

On Windows, use Docker or WSL 2. There is no official native build.

### From source

```bash
curl -fLO https://download.redis.io/releases/redis-8.12.2.tar.gz
tar xzf redis-8.12.2.tar.gz && cd redis-8.12.2
make -j4
src/redis-server
```

JSON, search, time series and Bloom filters need extra build tools. Without them `make` ends with a module error, but `src/redis-server` is built and works for everything else.

### `redis-cli`

```bash
redis-cli                                   # localhost:6379
redis-cli -h 10.0.0.5 -p 6380
redis-cli -u redis://app@10.0.0.5:6379/0
REDISCLI_AUTH='secret' redis-cli --user app # keeps the password out of the process list
redis-cli GET mykey                         # run one command and exit
redis-cli --raw GET mykey                   # no quotes or escaping
redis-cli --stat                            # live counters
redis-cli --scan --pattern 'user:*'         # list keys without blocking
redis-cli < commands.txt                    # run a file of commands
```

A first session:

```redis
> PING
PONG
> SET greeting "hello"
OK
> GET greeting
"hello"
> GET missing
(nil)
> DEL greeting
(integer) 1
```

`HELP @string`, `HELP SET` and Tab completion work inside `redis-cli`.

---

## 3. Keys and expiration

### Naming keys

Keys are binary-safe strings. Redis has no tables or folders; the usual convention is colon-separated parts:

```text
user:1042                 a user
user:1042:sessions        something that belongs to that user
cache:v2:product:88       a version, so a format change can use new keys
rate:login:203.0.113.7    a counter
```

Keep keys readable but short, since every key name uses memory. Numbered databases (`SELECT 1`) are only a weak separation: they share memory and CPU. Use key prefixes, or separate instances for separate concerns.

### Working with keys

```redis
> MSET user:1 ann user:2 bob
OK
> EXISTS user:1 user:9
(integer) 1
> TYPE user:1
string
> RENAME user:1 user:10
OK
> UNLINK user:10 user:2
(integer) 2
> DBSIZE
(integer) 0
```

`UNLINK` removes a key immediately and frees its memory in the background. Prefer it to `DEL` for large collections.

### Never use `KEYS` in production

`KEYS pattern` walks the whole keyspace and blocks every other client. `SCAN` does the same work in small steps:

```bash
redis-cli SCAN 0 MATCH 'user:*' COUNT 100
```

Each call returns a new cursor and some keys. Repeat with that cursor until it returns `0`. A page can be empty while the scan is not finished, and the same key can appear twice. `HSCAN`, `SSCAN` and `ZSCAN` do the same inside one large collection.

### Expiration

```redis
> SET session:abc "data" EX 1800
OK
> TTL session:abc
(integer) 1800
> EXPIRE session:abc 60
(integer) 1
> PERSIST session:abc
(integer) 1
> TTL session:abc
(integer) -1
> TTL no-such-key
(integer) -2
```

`-1` means the key has no expiration; `-2` means it does not exist.

Rules that catch people out:

- **A plain `SET` removes the TTL.** Use `SET key value KEEPTTL` to keep it. Commands that change a value in place, such as `INCR` or `HSET`, leave the TTL alone.
- **Use `SET key value EX n`**, not `SET` followed by `EXPIRE`. If the client dies between the two, the key never expires.
- **`EXPIRE` takes conditions:** `NX` (only if there is no TTL), `XX`, `GT` and `LT`.
- **Expired keys are not freed at the exact moment.** They are invisible to reads from then on, and Redis reclaims the memory on access or in a background cycle.

### Expiration inside collections

Fields of a hash (7.4+) and members of a set (8.12+) can expire on their own:

```redis
> HSET user:7 name ann otp 123456
(integer) 2
> HEXPIRE user:7 300 FIELDS 1 otp
1) (integer) 1
> HTTL user:7 FIELDS 2 name otp
1) (integer) -1
2) (integer) 300
> SADD online ann bob
(integer) 2
> SEXPIRE online 60 MEMBERS 1 ann
1) (integer) 1
> STTL online MEMBERS 2 ann bob
1) (integer) 60
2) (integer) -1
```

`HSETEX` (8.0+) sets fields and their TTL in one step. Lists, sorted sets and streams have no per-element TTL.

---

## 4. Data types

| Type | Think of it as | Typical use |
| --- | --- | --- |
| String | Bytes, text or a number, up to 512 MB | Cache entries, counters, flags |
| Hash | A small object with fields | Users, sessions, settings |
| List | A queue you can push and pop at both ends | Simple queues, recent items |
| Set | Unique, unordered members | Tags, membership, unique visitors |
| Sorted set | Unique members ordered by a score | Leaderboards, schedules, sliding windows |
| Stream | An append-only log with consumer groups | Job queues, events ([section 5](#5-streams)) |
| Bitmap | A string addressed bit by bit | Daily activity flags |
| HyperLogLog | An approximate unique counter | Unique visitors at large scale |
| Geospatial | A sorted set of coordinates | "What is near me?" |
| Vector set (8.0+) | Vectors searchable by similarity | Semantic search, recommendations |

### Strings

```redis
> SET page:home "<html>" EX 60
OK
> SET counter 10
OK
> INCR counter
(integer) 11
> INCRBY counter 5
(integer) 16
> DECR counter
(integer) 15
> SET lock:1 me NX
OK
> SET lock:1 you NX
(nil)
> MGET counter lock:1 nothing
1) "15"
2) "me"
3) (nil)
> GETDEL counter
"15"
```

`NX` sets only if the key does not exist, and `XX` only if it does. Counters are atomic: a thousand clients calling `INCR` never lose an update.

**Compare and set (8.4+).** `IFEQ` writes only if the current value is the one you expect, and `DELEX` deletes on the same condition:

```redis
> SET config:theme light
OK
> SET config:theme dark IFEQ blue
(nil)
> SET config:theme dark IFEQ light
OK
> DELEX config:theme IFEQ light
(integer) 0
> DELEX config:theme IFEQ dark
(integer) 1
```

### Hashes

```redis
> HSET user:1 name "Ann" email ann@example.com visits 1
(integer) 3
> HGET user:1 name
"Ann"
> HINCRBY user:1 visits 1
(integer) 2
> HMGET user:1 name visits phone
1) "Ann"
2) "2"
3) (nil)
> HGETALL user:1
1) "name"
2) "Ann"
3) "email"
4) "ann@example.com"
5) "visits"
6) "2"
> HDEL user:1 email
(integer) 1
```

Use a hash when you read or update single fields. Use a JSON string when you always read and write the whole object. Hashes are flat: a field cannot contain another hash.

### Lists

```redis
> RPUSH jobs a b c
(integer) 3
> LRANGE jobs 0 -1
1) "a"
2) "b"
3) "c"
> LPOP jobs
"a"
> LMOVE jobs processing LEFT RIGHT
"b"
> LLEN jobs
(integer) 1
> LPUSH recent page1 page2 page3
(integer) 3
> LTRIM recent 0 1
OK
> LRANGE recent 0 -1
1) "page3"
2) "page2"
```

- `BLPOP key 5` waits up to 5 seconds for an element, so a worker does not have to poll.
- `LPUSH` followed by `LTRIM` keeps a fixed-size "most recent" list.
- Access at the ends is fast. `LINDEX` and `LINSERT` in the middle of a long list are not.

### Sets

```redis
> SADD post:1:tags redis database cache
(integer) 3
> SADD post:2:tags redis python
(integer) 2
> SISMEMBER post:1:tags redis
(integer) 1
> SINTER post:1:tags post:2:tags
1) "redis"
> SCARD post:1:tags
(integer) 3
> SREM post:1:tags cache
(integer) 1
> SUNIONSTORE all:tags post:1:tags post:2:tags
(integer) 3
```

`SMEMBERS` returns everything. On a set of unknown size, use `SSCAN`.

### Sorted sets

Each member has a numeric score, and Redis keeps the members in score order.

```redis
> ZADD board 300 ann 150 bob 220 cid
(integer) 3
> ZINCRBY board 100 bob
"250"
> ZRANGE board 0 1 REV WITHSCORES
1) "ann"
2) "300"
3) "bob"
4) "250"
> ZREVRANK board cid
(integer) 2
> ZRANGE board 200 260 BYSCORE
1) "cid"
2) "bob"
> ZSCORE board ann
"300"
> ZREMRANGEBYSCORE board 0 225
(integer) 1
```

- Ranks start at 0. Members with the same score are ordered alphabetically.
- `ZADD` options: `NX`, `XX`, `GT` (only raise a score), `LT` and `CH` (count changed members too).
- Scores are 64-bit floats, exact for integers up to 2^53. Millisecond timestamps fit; 64-bit IDs may not.
- `ZRANGE` with `BYSCORE`, `BYLEX`, `REV` and `LIMIT` replaces the older `ZRANGEBYSCORE` and `ZREVRANGE`.

### Bitmaps

```redis
> SETBIT active:2026-12-22 1042 1
(integer) 0
> SETBIT active:2026-12-22 7 1
(integer) 0
> GETBIT active:2026-12-22 1042
(integer) 1
> BITCOUNT active:2026-12-22
(integer) 2
```

One bit per user ID: 10 million users take about 1.2 MB per day. `BITOP AND` combines days. IDs should be small and dense, because a high offset allocates everything below it.

### HyperLogLog

```redis
> PFADD visitors:today u1 u2 u3 u1
(integer) 1
> PFCOUNT visitors:today
(integer) 3
```

It counts unique items with a standard error of 0.81% and at most 12 KB per key, however many items you add. You cannot list the members.

### Geospatial

```redis
> GEOADD cities 9.19 45.4642 milan 12.4964 41.9028 rome 7.6869 45.0703 turin
(integer) 3
> GEOSEARCH cities FROMMEMBER milan BYRADIUS 200 km ASC
1) "milan"
2) "turin"
```

The order is **longitude, then latitude**, the reverse of what most map sites show.

### Vector sets (8.0+)

Store embeddings and search by similarity. Real vectors come from an embedding model and have hundreds of dimensions; these have two:

```redis
> VADD docs VALUES 2 1 0 east
(integer) 1
> VADD docs VALUES 2 0 1 north
(integer) 1
> VSIM docs VALUES 2 0.9 0.1 COUNT 1
1) "east"
```

For search across documents with filters and full text, use the query engine below instead.

### JSON, search and the rest

These ship with the official packages and Docker images. They were not run for this guide.

```text
JSON.SET product:1 $ '{"name":"Lamp","price":30,"tags":["home"]}'
JSON.GET product:1 $.name
JSON.NUMINCRBY product:1 $.price 5

FT.CREATE idx:products ON JSON PREFIX 1 product: SCHEMA $.name AS name TEXT $.price AS price NUMERIC
FT.SEARCH idx:products '@name:lamp @price:[0 50]'

TS.ADD temp:room1 * 21.5
BF.ADD emails:seen ann@example.com
BF.EXISTS emails:seen bob@example.com
```

- **JSON** updates part of a document without rewriting it.
- **Search** indexes hashes and JSON documents by text, number, tag, location and vector. The index updates as you write.
- **Bloom filters** answer "definitely not seen" or "probably seen" in very little memory.

---

## 5. Streams

A stream is an append-only log. Unlike a list, reading does not remove entries; unlike Pub/Sub, consumers that were offline can catch up.

### Add and read

`XADD key *` generates an ID from the current time. The examples use fixed IDs so the output is predictable.

```redis
> XADD orders 1-0 item book qty 1
"1-0"
> XADD orders 2-0 item pen qty 3
"2-0"
> XLEN orders
(integer) 2
> XRANGE orders - + COUNT 1
1) 1) "1-0"
   2) 1) "item"
      2) "book"
      3) "qty"
      4) "1"
```

`XREAD BLOCK 5000 STREAMS orders $` waits for new entries only. In a loop, pass the last ID you received instead of `$`, or you miss entries that arrive between calls.

### Consumer groups

A group shares the entries among its consumers. Each entry goes to one consumer and stays *pending* until that consumer acknowledges it.

```redis
> XADD orders 1-0 item book
"1-0"
> XADD orders 2-0 item pen
"2-0"
> XGROUP CREATE orders billing 0
OK
> XREADGROUP GROUP billing worker1 COUNT 1 STREAMS orders >
1) 1) "orders"
   2) 1) 1) "1-0"
         2) 1) "item"
            2) "book"
> XPENDING orders billing
1) (integer) 1
2) "1-0"
3) "1-0"
4) 1) 1) "worker1"
      2) "1"
> XACK orders billing 1-0
(integer) 1
```

- `XGROUP CREATE ... 0` starts from the beginning, and `$` from new entries. Add `MKSTREAM` to create the stream if it is missing.
- `>` means "entries never delivered to this group". An ID such as `0` returns this consumer's own pending entries instead, which is how a restarted worker resumes.
- **Delivery is at least once.** A worker can crash after doing the work and before `XACK`, so make processing idempotent.

### Recovering from dead workers

```redis
> XADD orders 1-0 item book
"1-0"
> XGROUP CREATE orders billing 0
OK
> XREADGROUP GROUP billing dead STREAMS orders >
1) 1) "orders"
   2) 1) 1) "1-0"
         2) 1) "item"
            2) "book"
> XAUTOCLAIM orders billing worker2 0 0
1) "0-0"
2) 1) 1) "1-0"
      2) 1) "item"
         2) "book"
3) (empty array)
```

`XAUTOCLAIM` takes over entries that have been idle for at least the given time. The example uses 0 ms; use something longer than your slowest job. Since 8.4, `XREADGROUP ... CLAIM 60000 STREAMS orders >` reads new entries and claims idle ones in a single call.

An entry that fails every time (a *poison message*) is redelivered forever. Check the delivery count with `XPENDING orders billing - + 10`, and move the entry to a separate stream after a few attempts.

### Keeping streams small

`XACK` does not delete the entry, so an untrimmed stream grows forever:

```bash
redis-cli XADD orders MAXLEN '~' 100000 '*' item book   # trim to about 100,000 entries
redis-cli XTRIM orders MINID '~' 1766361600000          # drop entries older than a timestamp
redis-cli XACKDEL orders billing ACKED IDS 1 1-0        # 8.2+: acknowledge, delete once every group has
```

`~` allows approximate trimming, which is much cheaper. Trimming ignores pending entries, so leave enough room for slow consumers.

---

## 6. Pipelines, transactions and scripts

| Tool | Gives you | Does not give you |
| --- | --- | --- |
| Pipeline | Many commands in one round trip | Atomicity |
| `MULTI` / `EXEC` | Commands run together with nothing in between | Rollback, or decisions based on values read inside |
| Lua script or function | Logic that reads, decides and writes atomically | Freedom to be slow: it blocks the server |

### Pipelining

With a network round trip of 1 ms, 1,000 separate commands take at least a second. In a pipeline they take a few milliseconds. Send batches of some hundreds or thousands rather than one enormous pipeline, because Redis holds the replies in memory. Section 8 has examples.

### Transactions

```redis
> SET stock 5
OK
> MULTI
OK
> DECR stock
QUEUED
> RPUSH sold item1
QUEUED
> EXEC
1) (integer) 4
2) (integer) 1
```

**There is no rollback.** If a command fails while running, the others still apply:

```redis
> SET name ann
OK
> MULTI
OK
> INCR name
QUEUED
> SET done yes
QUEUED
> EXEC
1) (error) ERR value is not an integer or out of range
2) OK
> GET done
"yes"
```

`WATCH key` before `MULTI` makes `EXEC` return nil if another client changed the key in the meantime. Your code then retries. For string values, `SET ... IFEQ` (8.4+) is often simpler.

### Lua scripts

A script runs atomically. This one takes stock only if there is enough:

```redis
> SET stock 5
OK
> EVAL "local n = tonumber(redis.call('GET', KEYS[1]) or '0') if n < tonumber(ARGV[1]) then return -1 end return redis.call('DECRBY', KEYS[1], ARGV[1])" 1 stock 3
(integer) 2
> EVAL "local n = tonumber(redis.call('GET', KEYS[1]) or '0') if n < tonumber(ARGV[1]) then return -1 end return redis.call('DECRBY', KEYS[1], ARGV[1])" 1 stock 3
(integer) -1
```

- Pass every key through `KEYS` and every value through `ARGV`. Never build the script text from user input.
- Lua numbers lose their decimals when returned. Return strings for decimals.
- Keep scripts short. While one runs, nobody else is served. After `busy-reply-threshold` (5 seconds by default) other clients get `BUSY` errors, and `SCRIPT KILL` works only if the script has not written anything.
- Client libraries cache scripts with `EVALSHA`. For code that belongs to the database, use functions (`FUNCTION LOAD`, `FCALL`, 7.0+), which are persisted and replicated.

---

## 7. Pub/Sub and keyspace notifications

### Pub/Sub

```bash
redis-cli SUBSCRIBE news              # terminal 1
redis-cli PUBLISH news "hello"        # terminal 2: returns the number of receivers
redis-cli PSUBSCRIBE 'news.*'         # subscribe by pattern
```

**Messages are never stored.** A subscriber that is offline, or too slow and disconnected, loses them for good. Use Pub/Sub for live updates such as chat typing indicators or cache invalidation. Use a stream when every message counts.

In a cluster, ordinary messages are broadcast to every node. `SSUBSCRIBE` and `SPUBLISH` (7.0+) keep a channel on one shard.

### Keyspace notifications

Redis can publish an event when keys change. This is off by default:

```bash
redis-cli CONFIG SET notify-keyspace-events Ex      # E = by event, x = expired
redis-cli PSUBSCRIBE '__keyevent@0__:expired'
```

The event fires when Redis actually removes the key, which can be later than its TTL, and it is lost if nobody is listening. Do not build a scheduler on it; use a sorted set (section 9).

---

## 8. Using Redis from code

Rules for every language:

- **Create one client for the whole application** and share it. Do not connect per request.
- **Set timeouts.** Without them a network problem can hang your requests.
- **Plan for Redis being down.** A cache failure should slow the application, not break it.

### Python (`redis`)

```bash
pip install redis
```

```python
import redis

r = redis.Redis(
    host="localhost",
    port=6379,
    decode_responses=True,       # str instead of bytes
    socket_connect_timeout=1,
    socket_timeout=1,
)

r.set("user:1:name", "Ann", ex=3600)
print(r.get("user:1:name"))              # Ann

r.hset("user:1", mapping={"name": "Ann", "visits": 1})
print(r.hgetall("user:1"))               # {'name': 'Ann', 'visits': '1'}

# Pipeline: one round trip. transaction=False skips MULTI/EXEC.
with r.pipeline(transaction=False) as pipe:
    for i in range(1000):
        pipe.set(f"item:{i}", i, ex=60)
    results = pipe.execute()
print(len(results))                      # 1000

# Iterate over keys safely
print(sum(1 for _ in r.scan_iter(match="item:*", count=500)))   # 1000
```

Values always come back as strings, so convert numbers yourself. For `asyncio`, use `redis.asyncio.Redis`, which has the same methods with `await`.

### Node.js (`redis`)

```bash
npm install redis
```

```js
import { createClient } from "redis";

const client = createClient({
  url: "redis://localhost:6379",
  socket: { connectTimeout: 1000 },
});
client.on("error", (err) => console.error("Redis error", err)); // required: an unhandled error event ends the process
await client.connect();

await client.set("user:1:name", "Ann", { expiration: { type: "EX", value: 3600 } });
console.log(await client.get("user:1:name")); // Ann

await client.hSet("user:1", { name: "Ann", visits: 1 });
console.log((await client.hGetAll("user:1")).visits); // 1

// Commands issued together are pipelined automatically
const values = await Promise.all([client.incr("hits"), client.incr("hits")]);
console.log(values.length); // 2

await client.close();
```

A connection that runs a blocking command or subscribes cannot do anything else meanwhile. Use `client.duplicate()` to get a second one.

---

## 9. Patterns

The Python examples in this section share this setup:

```python
import json, random, secrets, time
import redis

r = redis.Redis(decode_responses=True)
```

### Cache-aside

Read from the cache; on a miss, read the database and store the result.

```python
def get_product(product_id, load_from_db):
    key = f"cache:product:{product_id}"
    try:
        cached = r.get(key)
        if cached is not None:
            return json.loads(cached)
    except redis.RedisError:
        return load_from_db(product_id)          # Redis is down: still answer

    product = load_from_db(product_id)
    ttl = 300 + random.randint(0, 60)            # spread out the expirations
    try:
        r.set(key, json.dumps(product), ex=ttl)
    except redis.RedisError:
        pass
    return product


def product_changed(product_id):
    r.delete(f"cache:product:{product_id}")      # after the database commit
```

- **Delete on update rather than writing the new value.** Two concurrent updates could otherwise leave the older one in the cache.
- **Always set a TTL**, even with explicit invalidation. It limits how long a mistake lasts.
- **Cache "not found" too**, with a short TTL, or requests for missing items always reach the database.
- **Watch for stampedes.** When a popular key expires, many requests recompute it at once. Random TTLs help across keys. For one hot key, let a single caller recompute it behind a short lock.

### Rate limiting

A fixed window with `INCREX` (8.8+): add 1 up to a limit, and set the TTL only when the window starts.

```redis
> INCREX rate:ann UBOUND 2 EX 60 ENX
1) (integer) 1
2) (integer) 1
> INCREX rate:ann UBOUND 2 EX 60 ENX
1) (integer) 2
2) (integer) 1
> INCREX rate:ann UBOUND 2 EX 60 ENX
1) (integer) 2
2) (integer) 0
```

The second number is what was actually added: `0` means the request is over the limit.

On older versions a script does the same. Separate `INCR` and `EXPIRE` calls are a common bug: a crash between them leaves a counter that never resets.

```python
FIXED_WINDOW = r.register_script("""
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
return n
""")

def allowed(user, limit=100, window=60):
    return FIXED_WINDOW(keys=[f"rate:{user}"], args=[window]) <= limit
```

A fixed window allows up to twice the limit around the boundary between two windows. For a strict limit, keep timestamps in a sorted set: `ZREMRANGEBYSCORE` the old ones, `ZCARD`, then `ZADD`, all in one script.

### Locks

```python
def with_lock(name, work, ttl=30):
    key, token = f"lock:{name}", secrets.token_hex(16)
    if not r.set(key, token, nx=True, ex=ttl):
        return False                                       # someone else has it
    try:
        work()
    finally:
        r.execute_command("DELEX", key, "IFEQ", token)     # 8.4+: release only our own lock
    return True
```

- **The TTL is required**, or a crash leaves the lock held forever.
- **The random token is required**, or a slow worker can delete a lock that has expired and now belongs to someone else.
- Before 8.4, release with a script: `if redis.call('GET',KEYS[1])==ARGV[1] then return redis.call('DEL',KEYS[1]) end return 0`.

**A Redis lock is not a guarantee.** If the work outlasts the TTL, or the server fails over before the lock is replicated, two workers can run together. That is fine for avoiding duplicate work. When correctness depends on it, also enforce it where the data lives, for example with a unique constraint or a version number.

### Job queue

For jobs that must not be lost, use a stream with a consumer group ([section 5](#5-streams)):

```python
STREAM, GROUP = "jobs", "workers"

try:
    r.xgroup_create(STREAM, GROUP, id="0", mkstream=True)
except redis.ResponseError as e:
    if "BUSYGROUP" not in str(e):          # the group already exists
        raise

def enqueue(payload):
    return r.xadd(STREAM, {"data": json.dumps(payload)}, maxlen=100_000, approximate=True)

def work_once(consumer, handle):
    # 1. take over jobs that a dead worker left behind for a minute
    _, claimed, *_ = r.xautoclaim(STREAM, GROUP, consumer, min_idle_time=60_000, count=10)
    # 2. read new jobs, waiting up to 500 ms (keep this below socket_timeout)
    fresh = r.xreadgroup(GROUP, consumer, {STREAM: ">"}, count=10, block=500)
    batch = claimed + (fresh[0][1] if fresh else [])
    for job_id, fields in batch:
        handle(json.loads(fields["data"]))  # must be safe to run twice
        r.xack(STREAM, GROUP, job_id)
    return len(batch)
```

Libraries such as Celery, RQ, BullMQ and Sidekiq add retries, scheduling and dashboards. Prefer one of them over your own queue for anything serious.

### Delayed jobs

Use a sorted set with the due time as the score. `ZREM` returns 1 for only one worker, so each job is taken once:

```python
def schedule(job, delay):
    r.zadd("delayed", {json.dumps(job): time.time() + delay})

def take_due():
    taken = []
    for raw in r.zrange("delayed", "-inf", time.time(), byscore=True, offset=0, num=10):
        if r.zrem("delayed", raw):
            taken.append(json.loads(raw))
    return taken
```

A crash right after `zrem` loses the job. If that matters, move it to a stream inside a script.

### Sessions

```python
def create_session(user_id, ttl=1800):
    sid = secrets.token_urlsafe(32)
    with r.pipeline() as pipe:                    # MULTI/EXEC: both or neither
        pipe.hset(f"session:{sid}", mapping={"user": user_id})
        pipe.expire(f"session:{sid}", ttl)
        pipe.execute()
    return sid

def load_session(sid, ttl=1800):
    key = f"session:{sid}"
    data = r.hgetall(key)
    if data:
        r.expire(key, ttl)                        # sliding expiration
    return data or None
```

### Idempotency

To process a webhook or payment request once, claim its ID first:

```redis
> SET processed:evt_123 1 NX EX 86400
OK
> SET processed:evt_123 1 NX EX 86400
(nil)
```

Only the caller that gets `OK` continues. If its work fails, delete the key so that a retry can succeed.

---

## 10. Memory and eviction

### Set a limit

`maxmemory` is `0` (no limit) by default on 64-bit systems. Redis then grows until the operating system kills it. Always set it:

```text
maxmemory 2gb
maxmemory-policy allkeys-lfu
```

Leave headroom: replication buffers and the copy-on-write pages of a background save are not covered by the limit. A common starting point is 60 to 75% of the machine's or container's memory.

### Eviction policies

| Policy | Evicts | Use it for |
| --- | --- | --- |
| `noeviction` (default) | Nothing; writes fail with an `OOM` error | Queues, locks, primary data |
| `allkeys-lru` | Least recently used | A general cache |
| `allkeys-lfu` | Least frequently used | A cache with a stable set of popular keys |
| `allkeys-lrm` (8.6+) | Least recently modified | A cache where stale entries should go first |
| `allkeys-random` | Random keys | Evenly used keys |
| `volatile-lru`, `-lfu`, `-lrm`, `-random` | The same, only among keys with a TTL | Mixed data |
| `volatile-ttl` | Keys closest to expiring | Keys whose TTL reflects their value |

- **Do not mix a cache and a queue in one instance.** With `allkeys-*` your queue can be evicted. With `noeviction` a full cache blocks the queue. Run two instances.
- With `volatile-*`, if no key has a TTL, writes fail as with `noeviction`.
- `BLESS SET key NO-EVICT` (8.12+) protects single keys from eviction.

### Measure

```bash
redis-cli INFO memory | grep -E 'used_memory_human|maxmemory_human|mem_fragmentation_ratio'
redis-cli MEMORY USAGE user:1 SAMPLES 0       # bytes used by one key
redis-cli --bigkeys                           # largest key of each type
redis-cli --memkeys                           # keys using the most memory
redis-cli MEMORY DOCTOR
```

### Use less

- Set TTLs. Forgotten keys are the most common cause of growth.
- Small collections use a compact encoding. A hash keeps it up to 512 fields, with each value at most 64 bytes; sorted sets and sets up to 128 members. One hash with 50 fields is far smaller than 50 string keys.
- Compress large values in the client, and shorten key names if you have many millions.

```redis
> HSET small a 1
(integer) 1
> OBJECT ENCODING small
"listpack"
> HSET small b "a value that is quite a bit longer than the sixty-four byte limit for listpacks"
(integer) 1
> OBJECT ENCODING small
"hashtable"
```

---

## 11. Persistence and backups

| | RDB snapshot | AOF (append-only file) |
| --- | --- | --- |
| What it writes | The whole dataset at intervals | Every write command |
| You can lose | Everything since the last snapshot | About 1 second with the default `everysec` |
| Restart speed | Fast | Slower, but the base file is an RDB snapshot |
| Default | On | Off |

- **Pure cache:** neither (`save ""`, `appendonly no`).
- **Data you want to keep:** use both.

```text
# Snapshot after 1 hour if at least 1 key changed, 5 minutes if 100, 1 minute if 10000 (the default)
save 3600 1 300 100 60 10000

appendonly yes
appendfsync everysec     # always = slowest and safest, no = the operating system decides
```

### Turning on AOF without losing your data

> **Warning:** do not just add `appendonly yes` to the config of a server that already has data and restart it. With AOF on, Redis loads the AOF and ignores `dump.rdb`. There is no AOF yet, so it starts **empty**, and the next snapshot overwrites your old `dump.rdb`.

Switch it on while the server is running, so that Redis writes the current data to the new AOF:

```bash
redis-cli CONFIG SET appendonly yes
redis-cli INFO persistence | grep -E 'aof_enabled|aof_rewrite_in_progress|aof_last_bgrewrite_status'
# wait until aof_rewrite_in_progress is 0, then save the setting to the config file
redis-cli CONFIG REWRITE
```

### Backups

`dump.rdb` is replaced atomically, so you can copy it at any time:

```bash
redis-cli LASTSAVE
redis-cli BGSAVE                              # wait for LASTSAVE to change
cp /var/lib/redis/dump.rdb /backup/redis-$(date +%F).rdb

redis-cli --rdb /backup/redis-$(date +%F).rdb # or stream a snapshot from a remote server
```

Since 8.10, `BACKUP` prepares a consistent copy of base file plus changes on the node:

```bash
redis-cli BACKUP START
redis-cli BACKUP STATUS
redis-cli BACKUP SEAL        # freeze it
redis-cli BACKUP LIST        # files to copy, under backupdirname
redis-cli BACKUP CLEANUP     # after copying them elsewhere
```

**To restore an RDB file:** stop Redis, put the file in place as `dump.rdb`, make sure `appendonly` is `no`, start Redis, check the data, then turn AOF on with the steps above. Practise it before you need it. A replica is not a backup: a mistaken `FLUSHALL` is replicated at once.

### If the disk fails

After a failed snapshot, Redis refuses writes with a `MISCONF` error (`stop-writes-on-bgsave-error yes`). Free disk space or fix permissions. Do not turn the check off unless the data is disposable. `redis-check-aof` and `redis-check-rdb` inspect damaged files.

---

## 12. Replication and Sentinel

### Replication

A replica keeps a live copy of a primary, for failover and extra read capacity.

```bash
redis-server --port 6380 --replicaof 127.0.0.1 6379
redis-cli -p 6380 INFO replication | grep -E 'role|master_link_status'
redis-cli -p 6380 REPLICAOF NO ONE        # promote it by hand
```

- **Replication is asynchronous.** A primary that dies can take acknowledged writes with it. Replicas can also return slightly old data.
- `WAIT 1 100` waits up to 100 ms for one replica to confirm. It narrows the window but does not make Redis strongly consistent.
- `min-replicas-to-write 1` with `min-replicas-max-lag 10` stops a primary accepting writes when it has lost its replicas.
- **Never run a primary with persistence off and automatic restart on.** It comes back empty, and the replicas then copy the empty dataset.
- With a password, set `masterauth` (and `masteruser`) on every node.

### Sentinel: automatic failover

Sentinel watches a primary, promotes a replica when it fails, and tells clients the new address. Run **at least three**, on separate machines.

```text
# sentinel.conf
port 26379
sentinel monitor mymaster 10.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
# sentinel auth-pass mymaster <password>
```

```bash
redis-sentinel /etc/redis/sentinel.conf
redis-cli -p 26379 SENTINEL GET-MASTER-ADDR-BY-NAME mymaster
redis-cli -p 26379 SENTINEL CKQUORUM mymaster
```

The final `2` is the quorum: how many Sentinels must agree that the primary is down. A majority of all Sentinels must also be reachable to run the failover, so two are not enough. Sentinel rewrites its config file, so the file must be writable.

Clients must connect through Sentinel, not to a fixed address:

```python
from redis.sentinel import Sentinel

sentinel = Sentinel([("10.0.0.1", 26379), ("10.0.0.2", 26379), ("10.0.0.3", 26379)], socket_timeout=0.5)
primary = sentinel.master_for("mymaster", socket_timeout=0.5, decode_responses=True)
primary.set("key", "value")
```

| Need | Use |
| --- | --- |
| Data fits on one machine; short downtime is acceptable | One server with persistence and backups |
| Data fits on one machine; automatic failover | Replication and Sentinel, or a managed service |
| More data or writes than one machine can handle | Redis Cluster |

---

## 13. Redis Cluster

Cluster splits the keys over several primaries, each with its own replicas, and handles failover itself. Every key belongs to one of 16,384 *hash slots*, and every primary owns some slots.

### Create one

Each node needs:

```text
port 7001
cluster-enabled yes
cluster-config-file nodes-7001.conf
cluster-node-timeout 5000
cluster-bus-port-protected-mode no   # only if a firewall protects the bus port, see below
appendonly yes
```

Redis 8.12, and recent patch releases of 8.2 to 8.10, refuse to start a cluster node until you decide how the *cluster bus*, the port the nodes use among themselves, is protected. Anyone who can reach that port can join the cluster. Either set `tls-cluster yes` with certificates, or restrict the port with a firewall and acknowledge it with the setting above. Check this before a patch upgrade of an existing cluster. Releases without the setting, such as 7.4.0, reject it as an unknown directive, so leave the line out there.

```bash
redis-cli --cluster create \
  127.0.0.1:7001 127.0.0.1:7002 127.0.0.1:7003 \
  127.0.0.1:7004 127.0.0.1:7005 127.0.0.1:7006 \
  --cluster-replicas 1

redis-cli --cluster check 127.0.0.1:7001
redis-cli -c -p 7001 SET foo bar          # -c follows redirects to the right node
```

Three primaries are the minimum. Nodes also talk to each other on the port plus 10000 (17001 here), so open both in the firewall.

### Multi-key commands and hash tags

Commands that touch several keys work only if all the keys are in the same slot:

```text
> MSET user:1 a user:2 b
(error) CROSSSLOT Keys in request don't hash to the same slot
> MSET {user:1}:name ann {user:1}:email a@example.com
OK
```

Only the part inside `{...}` is hashed, so related keys can share a slot. The same rule applies to transactions, scripts and `SUNIONSTORE`. Do not put everything under one tag, or one node does all the work.

### What to expect

- Use a cluster-aware client, for example `redis.cluster.RedisCluster` in Python or `createCluster` in Node.js.
- Only database 0 is recommended.
- Failover takes a few seconds, and recent writes can be lost, because replication is still asynchronous.
- If all nodes for some slots are down, the whole cluster refuses queries by default (`cluster-require-full-coverage yes`).
- Move slots with `redis-cli --cluster reshard` or `rebalance`. Since 8.4, `CLUSTER MIGRATION` moves them atomically.

---

## 14. Security

Redis was designed for trusted networks. An open Redis port is found by scanners within minutes and is often used to take over the host.

1. **Keep it off the internet.** Use `bind 127.0.0.1 -::1` or a private address, plus a firewall.
2. **Leave `protected-mode yes` on.** It refuses remote connections when no password is set. The Docker image turns it off.
3. **Require authentication** with ACL users.
4. **Use TLS** when traffic leaves the host or a private network.
5. **Run as an unprivileged user**, never as root.
6. **Update promptly.** 8.12.2 itself is a security release.

### ACL users

Give each application its own user, limited to its own keys and commands:

```redis
> ACL SETUSER app on >s3cret ~app:* &app:* +@all -@dangerous
OK
> ACL DRYRUN app SET app:x 1
OK
> ACL DRYRUN app SET other:x 1
"User app has no permissions to access the 'other:x' key"
> ACL DRYRUN app FLUSHALL
"User app has no permissions to run the 'flushall' command"
> ACL DELUSER app
(integer) 1
```

| Rule | Meaning |
| --- | --- |
| `on` / `off` | Enable or disable the user |
| `>password` | Add a password |
| `~app:*` | Keys it may use (`%R~app:*` for read only) |
| `&app:*` | Pub/Sub channels it may use |
| `+@read`, `-@dangerous`, `+get` | Allow or deny categories and commands |

`@dangerous` includes `INFO`, `KEYS`, `FLUSHALL`, `CONFIG` and `SHUTDOWN`. Some client libraries need `INFO`; add `+info` if yours does.

Users created this way are lost on restart. Put them in the config, or in an ACL file and run `ACL SAVE`:

```text
# redis.conf
aclfile /etc/redis/users.acl
```

```text
# users.acl
user default off
user admin on #<sha256-of-password> ~* &* +@all
user app on #<sha256-of-password> ~app:* &app:* +@all -@dangerous
```

Create a hash with `printf '%s' 'the-password' | shasum -a 256`. Use long random passwords (`ACL GENPASS`): Redis is so fast that short ones can be guessed quickly.

### TLS

```text
port 0
tls-port 6379
tls-cert-file /etc/redis/tls/redis.crt
tls-key-file /etc/redis/tls/redis.key
tls-ca-cert-file /etc/redis/tls/ca.crt
tls-auth-clients no          # yes (the default) also requires client certificates
tls-replication yes
```

```bash
redis-cli --tls --cacert /etc/redis/tls/ca.crt -h redis.example.com
```

---

## 15. Performance

### Avoid slow commands

One slow command delays everyone. Cost depends on the size of the collection:

| Avoid | Why | Instead |
| --- | --- | --- |
| `KEYS *` | Walks every key | `SCAN` |
| `HGETALL`, `SMEMBERS`, `LRANGE 0 -1` on large keys | Copies everything | `HMGET`, `SSCAN`, a limited range |
| `DEL` on a huge key | Frees memory while blocking | `UNLINK` |
| `FLUSHALL` | May block, and deletes everything | `FLUSHALL ASYNC`, if you mean it |
| Set operations on large sets | Proportional to their size | Run on a replica, or precompute |
| Long Lua scripts | Block the server | Smaller steps |
| Values of many MB | Network time and memory spikes | Split, or use object storage |

### Get more from one server

In order of effect:

1. **Fewer round trips:** pipelines, `MGET`, `HMGET`.
2. **Reuse connections.**
3. **Smaller values.**
4. **I/O threads:** `io-threads 4` spreads network work over cores. Commands still run on one thread. Try it on machines with at least four cores when the network is the bottleneck; it needs a restart.
5. **Client-side caching** (`CLIENT TRACKING`, RESP3): the client keeps hot keys in its own memory and Redis tells it when they change.

### Benchmark

```bash
redis-benchmark -q -n 100000 -t set,get            # no pipelining
redis-benchmark -q -n 100000 -t set,get -P 16      # 16 commands per round trip
redis-cli --latency                                # round-trip time from here
```

Run it from another machine, with value sizes like yours (`-d 1000`), and never against production.

---

## 16. Monitoring and troubleshooting

### Look here first

```bash
redis-cli INFO stats | grep -E 'instantaneous_ops|keyspace_hits|keyspace_misses|evicted_keys|expired_keys|rejected'
redis-cli INFO memory
redis-cli INFO clients
redis-cli SLOWLOG GET 10                           # slowest commands (times in microseconds)
redis-cli CLIENT LIST
redis-cli LATENCY DOCTOR                           # after: CONFIG SET latency-monitor-threshold 100
redis-cli HOTKEYS START METRICS 1 CPU DURATION 10  # 8.6+; then HOTKEYS GET
```

`SLOWLOG` records commands above `slowlog-log-slower-than` (10,000 microseconds by default) and counts execution time only, not network or queueing. `MONITOR` prints every command and slows the server noticeably, so use it only briefly. It also shows your data.

### What to alert on

| Metric | Problem when |
| --- | --- |
| `used_memory` / `maxmemory` | Above about 80% for data that must not be evicted |
| `evicted_keys` | Rising on an instance that is not a cache |
| `keyspace_hits / (hits + misses)` | Falling suddenly |
| `connected_clients` | Growing steadily (a connection leak) |
| `rejected_connections` | Above 0 (`maxclients` reached) |
| `master_link_status` | Not `up` on a replica |
| `rdb_last_bgsave_status`, `aof_last_write_status` | Not `ok` |

For Prometheus, `oliver006/redis_exporter` is the usual exporter.

### Common problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Connection refused` | Not running, wrong port, or bound to another address | Check `bind`; in Docker use the service name, not `localhost` |
| `DENIED Redis is running in protected mode` | Remote connection without a password | Set up authentication; do not just disable protected mode |
| `NOAUTH` / `WRONGPASS` | Missing or wrong credentials | Pass user and password |
| `NOPERM` | The ACL does not allow the command or key | `ACL LOG` shows what was denied |
| `WRONGTYPE Operation against a key` | The key holds another type | `TYPE key`; usually a key name clash |
| `OOM command not allowed` | `maxmemory` reached with `noeviction` | Raise the limit, add TTLs, or choose a policy |
| `MISCONF ... unable to persist` | Snapshot failed | Check disk space, permissions and the log |
| `READONLY You can't write against a read only replica` | Client connected to a replica | Connect through Sentinel or a cluster client |
| `CROSSSLOT` / `MOVED` | Cluster | Hash tags / a cluster-aware client |
| `BUSY Redis is busy running a script` | A slow script | `SCRIPT KILL`, then fix it |
| Keys disappear | TTL, eviction, or a restart without persistence | Check `evicted_keys`, `expired_keys` and section 11 |
| Regular latency spikes | Snapshot fork, or many keys expiring together | `LATENCY DOCTOR`; add jitter to TTLs |
| Memory does not fall after deleting | Allocator fragmentation | `mem_fragmentation_ratio`; `activedefrag yes` |

---

## 17. Running in production

### Docker Compose

```yaml
services:
  redis:
    image: redis:8.12
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    volumes:
      - ./redis:/usr/local/etc/redis:ro    # config directory, read-only for the container
      - redis-data:/data
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep -qE 'PONG|NOAUTH'"]
      interval: 10s
      timeout: 3s
      retries: 5
    deploy:
      resources:
        limits:
          memory: 3G
    stop_grace_period: 30s                 # time to save on shutdown
    restart: unless-stopped
    # no "ports": other services connect to redis:6379

volumes:
  redis-data:
```

```text
# redis/redis.conf
dir /data
maxmemory 2gb
maxmemory-policy noeviction
appendonly yes
aclfile /usr/local/etc/redis/users.acl
```

- The `users.acl` file from section 14 goes in the same directory. Redis does not start if `aclfile` points to a missing file.
- **Remove `:ro` if Redis must write there.** `CONFIG REWRITE` and `ACL SAVE` fail on a read-only mount, and so does Sentinel, which always rewrites its config.
- Keep `maxmemory` well below the container limit, or the kernel kills Redis during a save.

### Linux host settings

```bash
echo 'vm.overcommit_memory = 1' | sudo tee /etc/sysctl.d/99-redis.conf   # lets background saves fork
sudo sysctl --system
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled        # avoids latency spikes; not kept after a reboot
```

Redis logs a warning at startup when the memory overcommit setting is wrong.

### Upgrading

1. Read the release notes for every version in between.
2. Take a backup and copy it off the machine.
3. Upgrade the replicas first, then fail over, then upgrade the old primary.
4. **Plan the way back.** An older version may not read files written by a newer one, so rolling back means restoring the backup.

### Checklist

- [ ] Not reachable from the internet; ACL users with strong passwords
- [ ] `maxmemory` and a suitable eviction policy
- [ ] Cache and durable data on separate instances
- [ ] Persistence matches how much data you can lose
- [ ] Backups copied elsewhere, and a restore tested
- [ ] Automatic failover if downtime matters
- [ ] TTLs on everything temporary
- [ ] Client timeouts set, and the application survives Redis being down
- [ ] Alerts on memory, evictions, replication and failed saves

---

## 18. Cheat sheet

```text
KEYS       SET k v EX 60 [NX|XX|KEEPTTL]   GET k   DEL k   UNLINK k   EXISTS k   TYPE k
           EXPIRE k 60   TTL k   PERSIST k   SCAN 0 MATCH p* COUNT 100
STRINGS    INCR k   INCRBY k 5   MSET a 1 b 2   MGET a b   GETDEL k   SET k v IFEQ old (8.4+)
HASHES     HSET k f v   HGET k f   HMGET k f1 f2   HGETALL k   HINCRBY k f 1   HDEL k f
LISTS      LPUSH k v   RPUSH k v   LPOP k   RPOP k   BLPOP k 5   LRANGE k 0 -1   LTRIM k 0 99
SETS       SADD k m   SREM k m   SISMEMBER k m   SCARD k   SINTER a b   SUNION a b   SSCAN k 0
SORTED     ZADD k 10 m   ZINCRBY k 1 m   ZRANGE k 0 9 REV WITHSCORES   ZREVRANK k m   ZREM k m
STREAMS    XADD k * f v   XRANGE k - +   XGROUP CREATE k g 0 MKSTREAM
           XREADGROUP GROUP g c COUNT 10 BLOCK 5000 STREAMS k >   XACK k g id   XAUTOCLAIM k g c 60000 0
ATOMIC     MULTI ... EXEC   WATCH k   EVAL script numkeys k ... arg ...
PUBSUB     SUBSCRIBE ch   PUBLISH ch msg
SERVER     INFO   DBSIZE   SLOWLOG GET 10   CLIENT LIST   CONFIG GET p   CONFIG SET p v   CONFIG REWRITE
SAVE       BGSAVE   LASTSAVE   BGREWRITEAOF
```

| I want to… | Use |
| --- | --- |
| Cache with a time limit | `SET k v EX n` |
| Count safely | `INCR` |
| Rate limit | `INCREX k UBOUND limit EX window ENX` (8.8+), or a script |
| Do something once | `SET k 1 NX EX n` |
| Take a lock | `SET k token NX EX n`, release with `DELEX k IFEQ token` (8.4+) |
| Keep a leaderboard | `ZINCRBY`, `ZRANGE ... REV` |
| Run a reliable queue | Stream and consumer group |
| Broadcast live events | Pub/Sub |
| Count unique items cheaply | `PFADD`, `PFCOUNT` |
| Change several keys together | `MULTI`/`EXEC`, or a script if you must decide first |

---

## 19. Sources and further reading

Checked in December 2026:

- [Redis releases](https://github.com/redis/redis/releases): features and versions from 8.0 to 8.12.2
- [Command reference](https://redis.io/docs/latest/commands/): syntax and complexity of every command
- [Install on Debian and Ubuntu](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/)
- [Redis Docker Official Image](https://hub.docker.com/_/redis)

Where to go next:

- [Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/), [Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) and [Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
- [Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/) and [ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)
- [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html), Martin Kleppmann, on the limits of Redis locks
- [Valkey](https://valkey.io/)
