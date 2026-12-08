# Build Tools: Maven and Gradle

A Java build tool resolves your dependencies from repositories, compiles your code, runs your tests, packages the result (a JAR, a WAR, a container image) and publishes it so other projects can depend on it. In the Java world there are two that matter: **Maven**, declarative and convention-driven, configured in XML; and **Gradle**, programmable and incremental, configured in Kotlin (or Groovy).
This guide starts with the concepts both share (coordinates, repositories, scopes, transitive dependencies and conflict resolution), then covers Maven in depth, then Gradle in depth with the Kotlin DSL, and ends with a Maven-to-Gradle mapping table so you can read either build fluently.

Versions are a snapshot as of December 2026: Java 25 LTS, Maven 3.10.x (3.9.x is still maintained; notes on Maven 4), Gradle 9.x with the Kotlin DSL. Plugin and library versions in snippets were the latest stable releases on Maven Central in December 2026; newer ones will follow, so look up the current release before copying them. Language features are in [Java language](01-java-language.md); Spring Boot's own build plugins and packaging (fat jars, layered jars, images, native) are in [Spring Core and Boot](05-spring-core-and-boot.md); test libraries and their wiring are in [Testing, logging and libraries](04-testing-logging-libraries.md).

## Table of Contents

1. [Why a build tool, and Maven or Gradle](#1-why-a-build-tool-and-maven-or-gradle)
2. [Shared concepts: coordinates, artifacts and repositories](#2-shared-concepts-coordinates-artifacts-and-repositories)
3. [Shared concepts: scopes, configurations and the classpath](#3-shared-concepts-scopes-configurations-and-the-classpath)
4. [Shared concepts: transitive dependencies and conflicts](#4-shared-concepts-transitive-dependencies-and-conflicts)
5. [Maven: the POM](#5-maven-the-pom)
6. [Maven: lifecycle, phases and goals](#6-maven-lifecycle-phases-and-goals)
7. [Maven: essential plugins](#7-maven-essential-plugins)
8. [Maven: dependencyManagement and BOMs](#8-maven-dependencymanagement-and-boms)
9. [Maven: multi-module projects](#9-maven-multi-module-projects)
10. [Maven: properties, resources and profiles](#10-maven-properties-resources-and-profiles)
11. [Maven: wrapper, settings.xml, mirrors and CI](#11-maven-wrapper-settingsxml-mirrors-and-ci)
12. [Maven: publishing artifacts](#12-maven-publishing-artifacts)
13. [Maven 4 notes](#13-maven-4-notes)
14. [Gradle: the model and the Kotlin DSL](#14-gradle-the-model-and-the-kotlin-dsl)
15. [Gradle: Java projects and toolchains](#15-gradle-java-projects-and-toolchains)
16. [Gradle: dependencies and configurations](#16-gradle-dependencies-and-configurations)
17. [Gradle: version catalogs and platforms](#17-gradle-version-catalogs-and-platforms)
18. [Gradle: tasks](#18-gradle-tasks)
19. [Gradle: multi-project builds and convention plugins](#19-gradle-multi-project-builds-and-convention-plugins)
20. [Gradle: performance (daemon, build cache, configuration cache)](#20-gradle-performance-daemon-build-cache-configuration-cache)
21. [Gradle: wrapper and publishing](#21-gradle-wrapper-and-publishing)
22. [Supply chain: reproducibility, verification and SBOMs](#22-supply-chain-reproducibility-verification-and-sboms)
23. [Maven-to-Gradle mapping](#23-maven-to-gradle-mapping)
24. [Legacy you will still see](#24-legacy-you-will-still-see)
25. [Best practices](#25-best-practices)
26. [Common pitfalls](#26-common-pitfalls)
27. [Cheat sheet](#27-cheat-sheet)
28. [Official references](#28-official-references)

---

## 1. Why a build tool, and Maven or Gradle

You can build Java by hand with `javac` and `jar`. It stops being practical the moment you have:

- **Third-party dependencies**, each with their own dependencies (Spring Boot pulls in well over a hundred JARs).
- **Several kinds of classpath**: compile, runtime, test, annotation processors.
- **Repeatable steps**: compile, generate code, run unit tests, run integration tests, package, sign, publish.
- **Several modules** that depend on each other.
- **Other developers and CI** that must produce the same output from the same sources.

A build tool solves these with a declarative description of the project plus a dependency resolver that talks to artifact repositories such as Maven Central.

### The two tools at a glance

| Aspect | Maven | Gradle |
|---|---|---|
| Configuration | `pom.xml` (XML, declarative) | `build.gradle.kts` (Kotlin DSL, a real program) or `build.gradle` (Groovy) |
| Model | Fixed lifecycle of phases; plugins bind goals to phases | Directed acyclic graph of tasks; plugins add tasks and conventions |
| Extensibility | Write a plugin (a Mojo) in Java; little logic in the POM itself | Logic in build scripts, convention plugins, or binary plugins |
| Incrementality | Mostly per-plugin; whole phases re-run by default | Up-to-date checks per task, build cache, configuration cache |
| Speed on large builds | Good; slower on big multi-module builds (the Maven Daemon `mvnd` helps) | Usually faster thanks to incrementality and caching |
| Learning curve | Low: one way to do things | Higher: flexible, more concepts (lazy properties, configuration phases) |
| IDE support | Excellent everywhere | Excellent (IntelliJ especially); Kotlin DSL gives completion |
| Ecosystem defaults | Most library docs show Maven first | Android is Gradle-only; Spring Initializr offers both |
| Dependency conflicts | "Nearest wins" | "Highest version wins" (with rich version constraints) |

### Which one to use

| Situation | Recommendation |
|---|---|
| Team already uses one | Keep it; the cost of switching rarely pays off |
| Small to medium service, conservative team, strict conventions wanted | **Maven** |
| Large multi-project build, custom build logic, code generation, build speed matters | **Gradle** |
| Android or Kotlin Multiplatform | **Gradle** (no choice) |
| Library published to Maven Central | Either; Maven needs fewer moving parts for publishing |
| You need to understand a third-party project | Learn to read both (section 23) |

Both produce the same artifacts in the same repository layout, so a Gradle project can depend on a Maven-built library and vice versa.

---

## 2. Shared concepts: coordinates, artifacts and repositories

### Coordinates (GAV)

Every artifact is identified by its **coordinates**:

| Part | Meaning | Example |
|---|---|---|
| `groupId` | Organisation or project namespace, usually a reversed domain | `com.fasterxml.jackson.core` |
| `artifactId` | The module name | `jackson-databind` |
| `version` | The release | `2.23.0` |
| `classifier` (optional) | A variant of the same version | `sources`, `javadoc`, `tests`, `linux-x86_64` |
| `type` / extension (optional) | Packaging of the file | `jar` (default), `pom`, `war`, `zip` |

Written in short form as `group:artifact:version` (Gradle style) or `group:artifact:type:classifier:version` (Maven's full form used by some plugins).

```text
com.fasterxml.jackson.core:jackson-databind:2.23.0
org.junit:junit-bom:6.1.3@pom              (Gradle notation for a POM-only artifact)
```

### Release vs SNAPSHOT versions

- A **release** version (for example `1.4.0`) is immutable: once published to a repository it must never change.
- A **SNAPSHOT** version (for example `1.5.0-SNAPSHOT`) means "the latest development build of 1.5.0". Repositories store timestamped copies (`1.5.0-20261201.101500-3`) and resolvers re-check for newer ones (Maven: once a day by default; Gradle: every 24 hours by default for changing modules).

Never ship a release that depends on a SNAPSHOT: the build becomes non-reproducible. The Maven Release plugin and the Enforcer rule `requireReleaseDeps` both check for this.

### Version ordering

Both tools compare versions component by component, with qualifiers ordered roughly as `alpha < beta < milestone (M) < rc/cr < snapshot < release (no qualifier) < sp`. So `2.0.0-M1 < 2.0.0-RC1 < 2.0.0 < 2.0.1`. Ordering details differ slightly between Maven and Gradle for unusual strings; stick to `MAJOR.MINOR.PATCH` with standard qualifiers.

### Repository layout

A Maven repository is just an HTTP directory tree derived from the coordinates:

```text
https://repo.maven.apache.org/maven2/
  com/fasterxml/jackson/core/jackson-databind/2.23.0/
    jackson-databind-2.23.0.pom          <- metadata: dependencies, parent, licences
    jackson-databind-2.23.0.jar          <- the code
    jackson-databind-2.23.0-sources.jar  <- classifier "sources"
    jackson-databind-2.23.0.module       <- Gradle Module Metadata (if published by Gradle)
    *.sha1, *.md5, *.asc                 <- checksums and PGP signatures
  com/fasterxml/jackson/core/jackson-databind/maven-metadata.xml  <- list of versions
```

The `.pom` file is what makes transitive resolution possible: it lists the artifact's own dependencies. Gradle can additionally publish a `.module` file (Gradle Module Metadata) that carries richer information (variants, capabilities, rich version constraints); Gradle reads it when present, Maven ignores it.

### Kinds of repositories

| Repository | Where | Used for |
|---|---|---|
| Local repository | `~/.m2/repository` (Maven); Gradle uses its own cache in `~/.gradle/caches` | Cache of everything downloaded; Maven also installs your own builds here with `mvn install` |
| Maven Central | `https://repo.maven.apache.org/maven2` | The default public repository for open-source artifacts |
| Google Maven | `https://maven.google.com` | Android and some Google artifacts |
| Corporate proxy / repository manager | Nexus, Artifactory, GitHub Packages, cloud artifact registries | Caching proxy of Central, hosting internal artifacts, access control |
| Gradle Plugin Portal | `https://plugins.gradle.org/m2` | Gradle plugins |

In companies, configure a single **mirror** (repository manager) that proxies Central and hosts internal artifacts; builds should not reach the internet directly. Maven does this in `settings.xml` (section 11), Gradle in `settings.gradle.kts` (section 16).

### Standard directory layout

Both tools default to the same layout. Stick to it; fighting it costs more than it saves.

```text
my-app/
  pom.xml | build.gradle.kts
  src/
    main/
      java/          <- production sources
      resources/     <- files copied onto the classpath (application.yaml, logback.xml)
    test/
      java/          <- test sources
      resources/     <- test-only classpath resources
  target/ | build/   <- output (Maven | Gradle); never commit it
```

---

## 3. Shared concepts: scopes, configurations and the classpath

A dependency is not needed everywhere. A JDBC driver is needed at runtime but your code never imports it; JUnit is needed only for tests; Lombok only during compilation. Both tools let you say **where** a dependency is visible.

There are really four questions per dependency:

1. Is it on the **compile classpath** of my main code (can I `import` it)?
2. Is it on the **runtime classpath** (is it packaged / present when the app runs)?
3. Is it visible to **tests**?
4. Does it **leak to my consumers** (projects that depend on my artifact)?

### Maven scopes

| Scope | Compile main | Runtime | Tests | Transitive to consumers | Typical use |
|---|---|---|---|---|---|
| `compile` (default) | yes | yes | yes | yes (as `compile`) | Libraries your API uses |
| `provided` | yes | no (the container provides it) | yes | no | Servlet API in a WAR, Lombok (older style) |
| `runtime` | no | yes | yes | yes (as `runtime`) | JDBC drivers, SLF4J backends |
| `test` | no | no | yes | no | JUnit, AssertJ, Mockito |
| `system` | yes | no | yes | no | Deprecated: a JAR at a filesystem path; never use |
| `import` | n/a | n/a | n/a | n/a | Only in `<dependencyManagement>`, to import a BOM (section 8) |

Plus `<optional>true</optional>`: the dependency is used by this module but **not** passed on to consumers (they must add it themselves if they want the feature).

### Gradle configurations (Java plugins)

| Configuration | Compile main | Runtime | Tests | Leaks to consumers | Maven equivalent |
|---|---|---|---|---|---|
| `implementation` | yes | yes | yes | runtime only (not on their compile classpath) | `compile` (but stricter) |
| `api` (needs `java-library`) | yes | yes | yes | compile and runtime | `compile` |
| `compileOnly` | yes | no | no | no | `provided` |
| `runtimeOnly` | no | yes | yes | runtime | `runtime` |
| `testImplementation` | no | no | yes | no | `test` |
| `testCompileOnly` | no | no | compile only | no | `test` + `provided` |
| `testRuntimeOnly` | no | no | runtime only | no | `test` (runtime) |
| `annotationProcessor` | processor path only | no | no | no | `annotationProcessorPaths` in the compiler plugin |
| `testAnnotationProcessor` | test processor path | no | no | no | same, test compile |

The key difference: Gradle's `api` vs `implementation` split. If your module uses Guava only internally, declare it as `implementation`; consumers do not get Guava on their compile classpath, so they cannot accidentally depend on it, and changing it does not force them to recompile. Use `api` only for types that appear in your public method signatures. Maven has no such distinction: every `compile` dependency leaks to consumers' compile classpath.

### Annotation processors

Annotation processors (Lombok, MapStruct, Hibernate metamodel, Micronaut, Dagger) run inside `javac`. They belong on the **processor path**, not on the regular classpath.

Important since **JDK 23**: `javac` no longer runs annotation processors found on the plain classpath by default (implicit discovery is off unless you pass `-proc:full`). Declare processors explicitly:

- Maven: `<annotationProcessorPaths>` in `maven-compiler-plugin` (section 7).
- Gradle: the `annotationProcessor` configuration (section 16).

Details for Lombok and MapStruct are in [Testing, logging and libraries](04-testing-logging-libraries.md#18-lombok).

### The module path (JPMS)

If your code has a `module-info.java`, both tools put modular JARs on the **module path** instead of the classpath automatically (Maven compiler plugin 3.x and Gradle 7+ detect it). Most application code does not use JPMS; libraries increasingly do. If you do not have `module-info.java`, nothing changes.

---

## 4. Shared concepts: transitive dependencies and conflicts

When you depend on `A`, and `A` depends on `B`, you get `B` too: a **transitive dependency**. That is the main convenience of a build tool, and also the main source of trouble, because two paths can bring in **different versions of the same artifact**.

```text
my-app
+-- lib-x:1.0
|   +-- jackson-databind:2.17.0
+-- lib-y:2.0
    +-- jackson-databind:2.23.0
```

Only one `jackson-databind` can be on the classpath. The tools pick differently.

### Maven: nearest definition wins

Maven picks the version **closest to the root** of the tree; on a tie, the **first declared** wins. In the tree above both are at depth 2, `lib-x` is declared first, so Maven picks **2.17.0**, which may be older than what `lib-y` needs. Your fix is to declare the version yourself, either directly or (better) in `<dependencyManagement>`, which overrides every transitive occurrence.

### Gradle: highest version wins

Gradle performs **conflict resolution by picking the highest version** among all requested ones (2.23.0 here), then honours stronger constraints (`strictly`, `enforcedPlatform`) if declared. This usually does the right thing for compatible upgrades, but can silently upgrade a library across a major version.

| | Maven | Gradle |
|---|---|---|
| Default rule | Nearest in the tree, then first declared | Highest requested version |
| Force a version | `<dependencyManagement>` or a direct dependency | `constraints {}`, `platform()`, `strictly`, `resolutionStrategy.force` |
| Fail on conflict | Enforcer `dependencyConvergence` rule | `resolutionStrategy { failOnVersionConflict() }` |
| See the tree | `mvn dependency:tree` | `./gradlew dependencies` |
| Ask "why this version?" | `mvn dependency:tree -Dverbose -Dincludes=group:artifact` | `./gradlew dependencyInsight --dependency artifact` |

### Exclusions

Sometimes you must cut a transitive dependency out, for example a library pulling in `commons-logging` when you route logging through SLF4J (see [Testing, logging and libraries](04-testing-logging-libraries.md#12-slf4j-the-logging-facade)).

```xml
<dependency>
    <groupId>org.example</groupId>
    <artifactId>legacy-client</artifactId>
    <version>3.1.0</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

```kotlin
dependencies {
    implementation("org.example:legacy-client:3.1.0") {
        exclude(group = "commons-logging", module = "commons-logging")
    }
}
// Or globally, for every configuration:
configurations.configureEach {
    exclude(group = "commons-logging", module = "commons-logging")
}
```

### Classpath conflicts that are not version conflicts

Two **different** artifacts can contain the same classes:

- `javax.servlet:servlet-api` and `jakarta.servlet:jakarta.servlet-api` (different packages, but different libraries expect different ones).
- `log4j:log4j` (1.x) and `org.slf4j:log4j-over-slf4j` (both provide `org.apache.log4j.*`).
- `com.google.collections:google-collections` and `com.google.guava:guava`.

The resolver cannot detect these by coordinates. Gradle can, if you declare **capabilities** (section 16). Maven needs the Enforcer `banDuplicateClasses` rule (from the `extra-enforcer-rules` extension) or manual exclusions.

### Symptoms of dependency problems

| Error | Usual cause |
|---|---|
| `NoSuchMethodError`, `NoSuchFieldError` | Compiled against version N, running with an older version |
| `NoClassDefFoundError`, `ClassNotFoundException` | Dependency missing at runtime (wrong scope, excluded, `compileOnly`) |
| `AbstractMethodError`, `IncompatibleClassChangeError` | Binary-incompatible versions of an interface and its implementation |
| `LinkageError: loader constraint violation` | Same class loaded twice by different class loaders (app servers, plugins) |
| SLF4J "multiple providers" warning | Two logging backends on the classpath |
| `UnsupportedClassVersionError: class file version 69.0` | Compiled for Java 25, running on an older JVM (see `release` in sections 7 and 15) |

Class-file versions to recognise: 52 = Java 8, 55 = 11, 61 = 17, 65 = 21, 69 = 25.

---

## 5. Maven: the POM

The **Project Object Model** (`pom.xml`) describes the project declaratively. You say *what* the project is; Maven's conventions and plugins decide *how* to build it.

### A complete minimal POM for a Java 25 application

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- Coordinates of this project -->
    <groupId>com.example</groupId>
    <artifactId>inventory</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <name>Inventory</name>
    <description>Small example application</description>

    <properties>
        <!-- One property sets source level, target level and API level (the javac release flag) -->
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <!-- Used by plugins for reproducible timestamps in archives -->
        <project.build.outputTimestamp>2026-12-01T00:00:00Z</project.build.outputTimestamp>

        <junit.version>6.1.3</junit.version>
        <assertj.version>3.27.7</assertj.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- Import the JUnit BOM so every junit-* artifact uses one version -->
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>${junit.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.23.0</version>
        </dependency>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <!-- no version: comes from the BOM -->
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.assertj</groupId>
            <artifactId>assertj-core</artifactId>
            <version>${assertj.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <pluginManagement>
            <!-- Pin plugin versions: Maven's defaults are old and vary by Maven version -->
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.16.0</version>
                </plugin>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <version>3.6.1</version>
                </plugin>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-jar-plugin</artifactId>
                    <version>3.5.1</version>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

### Main POM sections

| Element | Purpose |
|---|---|
| `modelVersion` | Always `4.0.0` for Maven 3 (Maven 4 also accepts `4.1.0`, section 13) |
| `groupId`, `artifactId`, `version`, `packaging` | Coordinates; packaging `jar` (default), `war`, `pom` (aggregator/parent), `maven-plugin` |
| `parent` | Inherit configuration from another POM (section 9; Spring Boot's `spring-boot-starter-parent`) |
| `modules` | Child modules built together (aggregation, section 9) |
| `properties` | Named values, referenced as `${name}`; also configure plugins via user properties |
| `dependencyManagement` | Versions and scopes for dependencies, without adding them (section 8) |
| `dependencies` | Actual dependencies of this module |
| `build` | `plugins`, `pluginManagement`, `resources`, `finalName`, source directories |
| `profiles` | Conditional configuration (section 10) |
| `repositories`, `pluginRepositories` | Extra repositories (prefer `settings.xml` mirrors in companies) |
| `distributionManagement` | Where `mvn deploy` uploads (section 12) |
| `scm`, `licenses`, `developers`, `url` | Metadata; required by Maven Central |

### Inheritance and the effective POM

Every POM implicitly inherits from Maven's **Super POM**, which defines the standard layout, Maven Central, and default plugin bindings. A `<parent>` adds another layer. What Maven actually executes is the **effective POM**: all layers merged, properties interpolated.

```bash
mvn help:effective-pom                 # print the merged model
mvn help:effective-pom -Doutput=effective.xml
mvn help:evaluate -Dexpression=project.version -q -DforceStdout   # print one value (useful in CI scripts)
```

Merging rules worth knowing:

- Scalar values (version, properties) are overridden by the child.
- `<dependencies>` are added (child's list merges with parent's).
- Plugin `<configuration>` elements merge **recursively by element name**; lists are replaced unless you use `combine.children="append"` or `combine.self="override"` attributes.

```xml
<configuration>
    <compilerArgs combine.children="append">
        <arg>-Xlint:all</arg>
    </compilerArgs>
</configuration>
```

### Built-in properties

| Property | Value |
|---|---|
| `${project.version}`, `${project.groupId}`, `${project.artifactId}` | Coordinates of the current module |
| `${project.basedir}` | Directory containing the POM |
| `${project.build.directory}` | `target` |
| `${project.build.outputDirectory}` | `target/classes` |
| `${project.parent.version}` | Parent's version |
| `${maven.multiModuleProjectDirectory}` | Root of the build (where `.mvn/` lives) |
| `${env.HOME}` | Environment variable |
| `${user.home}`, `${java.version}` | Java system properties |
| `${settings.localRepository}` | Local repository path |

---

## 6. Maven: lifecycle, phases and goals

Maven's central idea: a **lifecycle** is a fixed, ordered list of **phases**; **plugins** contribute **goals** (units of work, implemented as Mojos) that are **bound** to phases. Running a phase runs every earlier phase in that lifecycle too.

### The three lifecycles

| Lifecycle | Main phases (in order) |
|---|---|
| `clean` | `pre-clean`, `clean`, `post-clean` |
| `default` (build) | `validate`, `initialize`, `generate-sources`, `process-sources`, `generate-resources`, `process-resources`, `compile`, `process-classes`, `generate-test-sources`, `process-test-sources`, `generate-test-resources`, `process-test-resources`, `test-compile`, `process-test-classes`, `test`, `prepare-package`, `package`, `pre-integration-test`, `integration-test`, `post-integration-test`, `verify`, `install`, `deploy` |
| `site` | `pre-site`, `site`, `post-site`, `site-deploy` |

### Default bindings for `jar` packaging

| Phase | Goal bound by default |
|---|---|
| `process-resources` | `resources:resources` |
| `compile` | `compiler:compile` |
| `process-test-resources` | `resources:testResources` |
| `test-compile` | `compiler:testCompile` |
| `test` | `surefire:test` |
| `package` | `jar:jar` |
| `install` | `install:install` |
| `deploy` | `deploy:deploy` |

`integration-test` and `verify` have nothing bound by default; the Failsafe plugin binds there (section 7).

### Phases vs goals on the command line

```bash
mvn verify                      # run all phases up to and including verify
mvn clean install               # clean lifecycle, then default lifecycle up to install
mvn compiler:compile            # run a single goal only (no earlier phases!)
mvn dependency:tree             # plugin goal not bound to any phase
mvn org.apache.maven.plugins:maven-dependency-plugin:3.11.0:tree   # fully-qualified goal
```

Plugin prefixes (`dependency`, `compiler`, `versions`) resolve via the `org.apache.maven.plugins` and `org.codehaus.mojo` groups by default.

### Which phase should I run?

| Goal | Command |
|---|---|
| Compile and run unit tests | `mvn test` |
| Full check before pushing (unit + integration tests, static checks) | `mvn verify` |
| Make the artifact available to other local projects | `mvn install` (only if another local build really consumes it) |
| CI build | `mvn -B -ntp verify` (section 11) |
| Release to a repository | `mvn deploy` (usually from CI only) |

`mvn clean install` is a habit worth breaking: `verify` is enough to validate a build, and `install` pollutes `~/.m2` with SNAPSHOTs that other builds may silently pick up. In multi-module builds, Maven resolves sibling modules from the **reactor** (the current build) without installing them.

### Binding a goal to a phase yourself

```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>build-helper-maven-plugin</artifactId>
    <version>3.9.0</version>
    <executions>
        <execution>
            <id>add-generated-sources</id>          <!-- unique per plugin -->
            <phase>generate-sources</phase>          <!-- when -->
            <goals>
                <goal>add-source</goal>              <!-- what -->
            </goals>
            <configuration>
                <sources>
                    <source>${project.build.directory}/generated-sources/openapi</source>
                </sources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Execution ids `default-compile`, `default-testCompile`, `default-test`, `default-jar` etc. name the built-in bindings; reuse them to reconfigure or disable a default execution (set `<phase>none</phase>`).

### Useful command-line flags

| Flag | Meaning |
|---|---|
| `-pl module-a,module-b` | Build only these modules (project list) |
| `-am` | Also make: build the modules they depend on |
| `-amd` | Also make dependents: build modules that depend on them |
| `-rf :module-c` | Resume from a module after a failure |
| `-o` | Offline |
| `-U` | Force update of SNAPSHOTs and missing releases |
| `-T 1C` | Parallel build, one thread per CPU core |
| `-DskipTests` | Compile tests but do not run them |
| `-Dmaven.test.skip=true` | Do not even compile tests (breaks modules that depend on test-jars) |
| `-Dtest=OrderServiceTest#cancels*` | Run selected tests with Surefire |
| `-P profile,!other` | Activate / deactivate profiles |
| `-D name=value` | Set a user property |
| `-B` / `--batch-mode` | Non-interactive, no colours (CI) |
| `-ntp` / `--no-transfer-progress` | Hide download progress lines |
| `-q`, `-X`, `-e` | Quiet; debug output; full stack traces |
| `-s settings.xml`, `-gs` | User / global settings file |
| `-f path/pom.xml` | Use another POM |

---

## 7. Maven: essential plugins

Everything Maven does is done by plugins. Always pin their versions in `<pluginManagement>` (in the parent POM): otherwise the version comes from the Super POM of whichever Maven version runs the build, and Maven prints a warning.

### maven-compiler-plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.16.0</version>
    <configuration>
        <release>25</release>                  <!-- or the maven.compiler.release property -->
        <parameters>true</parameters>          <!-- keep parameter names; Spring and Jackson use them -->
        <compilerArgs>
            <arg>-Xlint:all,-processing</arg>
        </compilerArgs>
        <!-- Annotation processors: explicit, required for JDK 23+ -->
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>${mapstruct.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

Why `release` and not `source`/`target`: `--release N` also restricts the JDK **API** to version N, so compiling with JDK 25 for `release 21` fails if you call a Java 25-only method. With only `source`/`target`, it compiles and then fails at runtime with `NoSuchMethodError`.

Since compiler plugin 3.12, `annotationProcessorPaths` can omit `<version>` when the version is managed in `<dependencyManagement>` (it then uses the managed version). If you are on an older version, keep versions explicit.

### maven-surefire-plugin (unit tests) and maven-failsafe-plugin (integration tests)

| | Surefire | Failsafe |
|---|---|---|
| Phase | `test` | `integration-test` + `verify` |
| Default includes | `**/Test*.java`, `**/*Test.java`, `**/*Tests.java`, `**/*TestCase.java` | `**/IT*.java`, `**/*IT.java`, `**/*ITCase.java` |
| On failure | Fails immediately | Lets `post-integration-test` run (tear down servers, containers), fails in `verify` |
| Skip | `-DskipTests` | `-DskipTests` or `-DskipITs` |

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.6.1</version>
    <configuration>
        <!-- Tag-based filtering for JUnit Jupiter -->
        <excludedGroups>slow</excludedGroups>
        <!-- @{argLine} keeps whatever other plugins (JaCoCo, Mockito agent) put in argLine -->
        <argLine>@{argLine} -XX:+EnableDynamicAgentLoading</argLine>
    </configuration>
</plugin>

<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <version>3.6.1</version>
    <executions>
        <execution>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Surefire 3.x detects the JUnit Platform automatically when `junit-jupiter` is on the test classpath. Wiring the Mockito agent and JaCoCo is shown in [Testing, logging and libraries](04-testing-logging-libraries.md#7-mockito).

If `argLine` is not defined at all, the literal `@{argLine}` causes the forked JVM to fail; define an empty `<argLine/>` property in `<properties>` as a default when using it.

### maven-jar-plugin and executable JARs

A plain `jar` contains only your classes. To run it with `java -jar`, you need a `Main-Class` in the manifest and the dependencies somewhere:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <version>3.5.1</version>
    <configuration>
        <archive>
            <manifest>
                <mainClass>com.example.inventory.Main</mainClass>
                <addClasspath>true</addClasspath>
                <classpathPrefix>lib/</classpathPrefix>   <!-- dependencies copied next to the jar -->
            </manifest>
        </archive>
    </configuration>
</plugin>
```

Options to ship dependencies:

| Approach | Plugin | Notes |
|---|---|---|
| JAR + `lib/` folder | `maven-dependency-plugin:copy-dependencies` | Simple; good for containers |
| Uber/fat JAR (all classes merged) | `maven-shade-plugin` | Can relocate packages; must merge `META-INF/services` files |
| Spring Boot nested JAR | `spring-boot-maven-plugin` | Boot's own loader; see [Spring Core and Boot](05-spring-core-and-boot.md) |
| Distribution archive (zip/tar.gz with scripts) | `maven-assembly-plugin` | For CLI tools |
| Custom runtime image | `jlink` (via `maven-jlink-plugin`) | Only for modular apps |

### maven-shade-plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.2</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
                <createDependencyReducedPom>false</createDependencyReducedPom>
                <transformers>
                    <!-- Set Main-Class -->
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.example.inventory.Main</mainClass>
                    </transformer>
                    <!-- Merge ServiceLoader files instead of keeping only the first one -->
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                </transformers>
                <filters>
                    <filter>
                        <!-- Signed dependency JARs break when merged -->
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/*.SF</exclude>
                            <exclude>META-INF/*.DSA</exclude>
                            <exclude>META-INF/*.RSA</exclude>
                        </excludes>
                    </filter>
                </filters>
                <relocations>
                    <!-- Rename a bundled dependency so it cannot clash with the host's copy -->
                    <relocation>
                        <pattern>com.google.common</pattern>
                        <shadedPattern>com.example.shaded.guava</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### maven-enforcer-plugin

Guards rules that should never be broken. Put it in the parent POM.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.7.0</version>
    <executions>
        <execution>
            <id>enforce</id>
            <goals><goal>enforce</goal></goals>
            <configuration>
                <rules>
                    <requireMavenVersion><version>[3.9.6,)</version></requireMavenVersion>
                    <requireJavaVersion><version>[25,)</version></requireJavaVersion>
                    <dependencyConvergence/>          <!-- all paths must agree on versions -->
                    <requireUpperBoundDeps/>          <!-- never resolve lower than something requested -->
                    <banDuplicatePomDependencyVersions/>
                    <requirePluginVersions/>          <!-- every plugin version pinned -->
                    <bannedDependencies>
                        <excludes>
                            <exclude>commons-logging:commons-logging</exclude>
                            <exclude>log4j:log4j</exclude>
                            <exclude>junit:junit</exclude>
                        </excludes>
                    </bannedDependencies>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

`dependencyConvergence` is strict and noisy on big dependency graphs; `requireUpperBoundDeps` is the more practical choice for most applications.

### maven-dependency-plugin

```bash
mvn dependency:tree                                  # full tree
mvn dependency:tree -Dverbose                        # include omitted (conflicting) nodes
mvn dependency:tree -Dincludes=com.fasterxml.jackson.core
mvn dependency:analyze                               # used-but-undeclared / declared-but-unused
mvn dependency:resolve -Dclassifier=sources          # download sources
mvn dependency:copy-dependencies -DincludeScope=runtime -DoutputDirectory=target/lib
mvn dependency:go-offline                            # prefetch for offline / Docker layer caching
```

`dependency:analyze` is valuable: "used undeclared" means you rely on a transitive dependency you should declare directly; "unused declared" may be safe to remove (beware runtime-only and reflection usage).

### versions-maven-plugin

```bash
mvn versions:display-dependency-updates     # newer versions of your dependencies
mvn versions:display-plugin-updates         # newer plugin versions
mvn versions:display-property-updates       # for versions held in properties
mvn versions:set -DnewVersion=1.2.0 -DgenerateBackupPoms=false   # bump project version in all modules
mvn versions:use-latest-releases            # rewrite POM (review the diff!)
```

Automated alternatives: Dependabot and Renovate both understand Maven and Gradle.

### Other plugins you will meet

| Plugin | Purpose |
|---|---|
| `maven-resources-plugin` | Copies and filters resources (section 10) |
| `maven-source-plugin`, `maven-javadoc-plugin` | Attach `-sources.jar` / `-javadoc.jar` (needed for Central) |
| `maven-gpg-plugin` | Sign artifacts |
| `maven-install-plugin`, `maven-deploy-plugin` | Copy to local / remote repository |
| `maven-release-plugin` | Tag, bump versions and deploy (many teams prefer CI-driven releases) |
| `jacoco-maven-plugin` | Code coverage (`prepare-agent`, `report`, `check`) |
| `spotless-maven-plugin` | Code formatting |
| `maven-checkstyle-plugin`, `spotbugs-maven-plugin`, `maven-pmd-plugin` | Static analysis |
| `exec-maven-plugin` | Run a main class or external program (`mvn exec:java`) |
| `flatten-maven-plugin` | Write a cleaned POM for publishing (CI-friendly versions, section 12) |
| `openapi-generator-maven-plugin` | Generate clients/servers from OpenAPI specs |
| `jib-maven-plugin` | Build container images without Docker (see [Spring Core and Boot](05-spring-core-and-boot.md)) |
| `native-maven-plugin` (GraalVM) | Native images |
| `cyclonedx-maven-plugin` | SBOM generation (section 22) |

---

## 8. Maven: dependencyManagement and BOMs

### dependencyManagement

`<dependencyManagement>` declares **versions (and optionally scopes and exclusions) without adding dependencies**. When any module, or any transitive path, uses that artifact, the managed version applies. This is how you get one Jackson version across a 20-module build, and how you override a transitive version.

```xml
<!-- parent pom.xml -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.guava</groupId>
            <artifactId>guava</artifactId>
            <version>33.8.0-jre</version>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>42.7.15</version>
            <scope>runtime</scope>           <!-- default scope for children that omit it -->
        </dependency>
    </dependencies>
</dependencyManagement>

<!-- child pom.xml: no versions -->
<dependencies>
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
    </dependency>
</dependencies>
```

Rules of thumb:

- Versions belong in `dependencyManagement` of the parent (or a BOM), never scattered across modules.
- Managing a version **also overrides transitive occurrences**. This is the correct fix for "Maven picked an old version" (section 4).
- Putting `<scope>` in dependency management is legal but surprising for readers; many teams keep scope in the child.

### BOMs (Bill of Materials)

A **BOM** is a POM with `<packaging>pom</packaging>` that contains only a `<dependencyManagement>` section listing a family of artifacts with matching versions. You **import** it into your own `dependencyManagement`:

```xml
<dependencyManagement>
    <dependencies>
        <!-- Order matters: on duplicates, the first declaration wins -->
        <dependency>
            <groupId>com.fasterxml.jackson</groupId>
            <artifactId>jackson-bom</artifactId>
            <version>2.23.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>org.junit</groupId>
            <artifactId>junit-bom</artifactId>
            <version>6.1.3</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>testcontainers-bom</artifactId>
            <version>${testcontainers.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Common BOMs: `org.springframework.boot:spring-boot-dependencies` (manages hundreds of artifacts), `org.springframework.cloud:spring-cloud-dependencies`, `com.fasterxml.jackson:jackson-bom`, `org.junit:junit-bom`, `org.testcontainers:testcontainers-bom`, `io.netty:netty-bom`, `software.amazon.awssdk:bom`, `io.quarkus.platform:quarkus-bom`, `org.apache.camel.springboot:camel-spring-boot-bom`.

Precedence (highest first):

1. Versions written directly in a module's `<dependencies>`.
2. The module's own and inherited `<dependencyManagement>` entries.
3. Imported BOMs, in declaration order (first wins).
4. Maven's "nearest wins" for anything unmanaged.

So to override one artifact from the Spring Boot BOM, declare it explicitly in your `dependencyManagement` **before** or **instead of** relying on the import, or (with the Spring Boot parent) override the property it uses, for example `<jackson-bom.version>`.

### Parent POM vs BOM import

| | Parent (`<parent>`) | BOM import |
|---|---|---|
| What you inherit | Everything: properties, plugin config, dependency management, profiles | Only dependency versions |
| How many | One parent | As many BOMs as you like |
| Override versions | Override properties (`<jackson.version>`) | Declare explicitly before the import |
| Example | `spring-boot-starter-parent` | `spring-boot-dependencies` |

If your company already has a corporate parent POM, import the Spring Boot BOM rather than using `spring-boot-starter-parent` as parent; you then configure plugins (`spring-boot-maven-plugin` executions, resource filtering) yourself.

### Writing your own BOM

In multi-module libraries, publish a BOM listing your own modules so consumers can align them:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example.platform</groupId>
    <artifactId>platform-bom</artifactId>
    <version>2.3.0</version>
    <packaging>pom</packaging>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.example.platform</groupId>
                <artifactId>platform-core</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example.platform</groupId>
                <artifactId>platform-web</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

Keep a BOM free of a `<parent>` that carries third-party dependency management: an import brings in the BOM's whole effective `dependencyManagement`, including what it inherits, so consumers would silently receive your choice of Jackson or Netty versions along with your modules. Maven 4 adds a dedicated `bom` packaging (section 13).

---

## 9. Maven: multi-module projects

Two separate mechanisms are often combined:

- **Aggregation**: a POM with `<packaging>pom</packaging>` and a `<modules>` list. Running Maven on it builds all modules in dependency order (the **reactor**).
- **Inheritance**: a module declares `<parent>` and inherits configuration.

Usually the root POM does both.

### Layout

```text
inventory/
  pom.xml                     <- parent + aggregator
  inventory-domain/pom.xml
  inventory-persistence/pom.xml
  inventory-app/pom.xml
```

### Root POM

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example.inventory</groupId>
    <artifactId>inventory-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>inventory-domain</module>
        <module>inventory-persistence</module>
        <module>inventory-app</module>
    </modules>

    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- Sibling modules managed with the project version -->
            <dependency>
                <groupId>com.example.inventory</groupId>
                <artifactId>inventory-domain</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>com.example.inventory</groupId>
                <artifactId>inventory-persistence</artifactId>
                <version>${project.version}</version>
            </dependency>
            <!-- third-party BOM imports and versions here -->
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <!-- all plugin versions and shared configuration here -->
        </pluginManagement>
        <plugins>
            <!-- plugins that run in EVERY module, e.g. enforcer -->
        </plugins>
    </build>
</project>
```

### A child module

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.example.inventory</groupId>
        <artifactId>inventory-parent</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <!-- relativePath defaults to ../pom.xml -->
    </parent>

    <artifactId>inventory-persistence</artifactId>   <!-- groupId and version inherited -->

    <dependencies>
        <dependency>
            <groupId>com.example.inventory</groupId>
            <artifactId>inventory-domain</artifactId>   <!-- version from parent management -->
        </dependency>
    </dependencies>
</project>
```

### Working with the reactor

```bash
mvn verify                                   # whole build, modules ordered by dependencies
mvn -pl inventory-app -am verify             # app plus what it needs
mvn -pl inventory-domain -amd verify         # domain plus everything that depends on it
mvn -rf :inventory-app verify                # resume after fixing a failure
mvn -T 1C verify                             # parallel module builds
```

### Sharing test code between modules

Option 1, a **test-jar**: the producer attaches its test classes; the consumer depends on them with `<type>test-jar</type>` (and `<scope>test</scope>`). Simple but exports all test classes.

```xml
<!-- producer -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <executions>
        <execution>
            <goals><goal>test-jar</goal></goals>
        </execution>
    </executions>
</plugin>

<!-- consumer -->
<dependency>
    <groupId>com.example.inventory</groupId>
    <artifactId>inventory-domain</artifactId>
    <version>${project.version}</version>
    <type>test-jar</type>
    <scope>test</scope>
</dependency>
```

Option 2, a dedicated `inventory-test-support` module with normal `src/main/java` code (builders, fakes) that other modules depend on with `test` scope. Cleaner for anything sizeable. Gradle's equivalent is the `java-test-fixtures` plugin (section 16).

### CI-friendly versions

Maven 3.5+ allows `${revision}`, `${sha1}` and `${changelist}` in `<version>` so CI can set the version without editing files:

```xml
<version>${revision}</version>
<properties>
    <revision>1.0.0-SNAPSHOT</revision>
</properties>
```

```bash
mvn -Drevision=1.4.0 deploy
```

With Maven 3 you must also use `flatten-maven-plugin` so the **published** POM contains the resolved version instead of `${revision}`; Maven 4 does this itself (section 13).

### Module design tips

- Split modules by **dependency direction** (domain has no framework dependencies; adapters depend on domain), not by technical layer for its own sake.
- Avoid cycles; Maven refuses them ("The projects in the reactor contain a cyclic reference").
- Too many tiny modules slow the build and complicate releases. Packages plus an architecture test (ArchUnit) are often enough.

---

## 10. Maven: properties, resources and profiles

### Resource filtering

Filtering replaces `${...}` placeholders in resources with property values at build time:

```xml
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
            <includes>
                <include>build-info.properties</include>
            </includes>
        </resource>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>false</filtering>
            <excludes>
                <exclude>build-info.properties</exclude>
            </excludes>
        </resource>
    </resources>
</build>
```

```properties
# src/main/resources/build-info.properties
app.version=${project.version}
app.name=${project.name}
```

Filter only the files that need it: filtering binary files (fonts, keystores) corrupts them, and filtering Spring `application.yaml` clashes with Spring's own `${...}` placeholders (which is why `spring-boot-starter-parent` switches the Maven delimiter to `@...@`).

### Profiles

A **profile** is a named block of POM configuration that is applied only when activated.

```xml
<profiles>
    <!-- Activated explicitly: mvn -Pit verify -->
    <profile>
        <id>it</id>
        <build>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-failsafe-plugin</artifactId>
                    <executions>
                        <execution>
                            <goals><goal>integration-test</goal><goal>verify</goal></goals>
                        </execution>
                    </executions>
                </plugin>
            </plugins>
        </build>
    </profile>

    <!-- Activated automatically on CI (when the env variable CI is set) -->
    <profile>
        <id>ci</id>
        <activation>
            <property>
                <name>env.CI</name>
            </property>
        </activation>
        <properties>
            <surefire.rerunFailingTestsCount>1</surefire.rerunFailingTestsCount>
        </properties>
    </profile>

    <!-- Activated by OS or JDK -->
    <profile>
        <id>windows</id>
        <activation>
            <os><family>windows</family></os>
        </activation>
        <properties>
            <script.ext>.cmd</script.ext>
        </properties>
    </profile>
</profiles>
```

| Activation | Example |
|---|---|
| Explicit | `-Pit` (or `-P!it` to disable) |
| Property present / value | `<property><name>release</name><value>true</value></property>` |
| JDK version | `<jdk>[25,)</jdk>` |
| OS | `<os><family>unix</family></os>` |
| File exists / missing | `<file><exists>${basedir}/src/it</exists></file>` |
| Default | `<activeByDefault>true</activeByDefault>` (deactivated as soon as any other profile in the POM is activated, which surprises people) |

```bash
mvn help:active-profiles      # which profiles are on, and why
mvn help:all-profiles
```

### What profiles are not for

Do not use Maven profiles to build different artifacts per environment (`-Pprod` packaging a production `application.properties`). Build **one** artifact and configure it at runtime (environment variables, Spring profiles, Kubernetes ConfigMaps; see [Spring Core and Boot](05-spring-core-and-boot.md)). Profiles are for **build** variations: optional integration tests, release signing, native image compilation, OS-specific tooling.

---

## 11. Maven: wrapper, settings.xml, mirrors and CI

### Maven Wrapper

The wrapper pins the Maven version per project, so everyone (and CI) uses the same one without installing it.

```bash
mvn wrapper:wrapper -Dmaven=3.10.2      # generate mvnw, mvnw.cmd and .mvn/wrapper/
./mvnw verify                            # Linux/macOS
mvnw.cmd verify                          # Windows
```

```properties
# .mvn/wrapper/maven-wrapper.properties
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.10.2/apache-maven-3.10.2-bin.zip
```

Commit `mvnw`, `mvnw.cmd` and `.mvn/wrapper/maven-wrapper.properties`. The current wrapper (3.3.x) defaults to the `only-script` type, which needs no `maven-wrapper.jar`. Set `distributionSha256Sum` in the properties file to verify the download.

### The `.mvn/` directory

| File | Purpose |
|---|---|
| `.mvn/wrapper/maven-wrapper.properties` | Wrapper version and URL |
| `.mvn/maven.config` | Default command-line options, one per line (e.g. `-ntp`, `-T1C`) |
| `.mvn/jvm.config` | JVM options for Maven itself (e.g. `-Xmx2g`) |
| `.mvn/extensions.xml` | Core extensions (build cache extension, custom lifecycle participants) |

Its presence also marks the root of a multi-module build (`${maven.multiModuleProjectDirectory}`).

### settings.xml

User-level `~/.m2/settings.xml` (and a global one in `$MAVEN_HOME/conf`) holds **machine- or user-specific** settings that do not belong in the POM: credentials, mirrors, proxies, the local repository location.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0 https://maven.apache.org/xsd/settings-1.2.0.xsd">

    <!-- Route every repository request through the company repository manager -->
    <mirrors>
        <mirror>
            <id>company</id>
            <mirrorOf>*</mirrorOf>
            <url>https://nexus.example.com/repository/maven-public/</url>
        </mirror>
    </mirrors>

    <!-- Credentials are matched to repositories by id -->
    <servers>
        <server>
            <id>company</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
        <server>
            <id>company-releases</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
    </servers>

    <proxies>
        <proxy>
            <id>corp-proxy</id>
            <active>true</active>
            <protocol>https</protocol>
            <host>proxy.example.com</host>
            <port>8080</port>
            <nonProxyHosts>localhost|*.example.com</nonProxyHosts>
        </proxy>
    </proxies>
</settings>
```

Never put passwords in `pom.xml`. Use environment variables (as above) in CI, or Maven's password encryption (`mvn --encrypt-master-password`, `mvn --encrypt-password`) on developer machines.

### CI recipe

```bash
./mvnw -B -ntp -T 1C verify
```

- `-B` batch mode and `-ntp` keep logs readable.
- Cache `~/.m2/repository` between CI runs (key it on a hash of all `pom.xml` files).
- Do not cache your own SNAPSHOTs in that cache, or a stale module can be used.
- Use `-Dsurefire.failIfNoSpecifiedTests=false` when passing `-Dtest=` in multi-module builds.

### Speeding Maven up

| Technique | Effect |
|---|---|
| `-T 1C` | Parallel module builds (check plugins are thread-safe; Maven warns otherwise) |
| `-pl ... -am` | Build only what changed |
| Maven Daemon (`mvnd`) | Keeps a warm JVM between builds; drop-in for `mvn` |
| Maven Build Cache Extension | Reuses outputs of unchanged modules (local or remote cache); configure in `.mvn/extensions.xml` |
| `-o` with a warm cache | Skips remote checks |
| Fewer, larger modules | Less per-module overhead |
| Split slow ITs into Failsafe + a profile | Fast inner loop |

---

## 12. Maven: publishing artifacts

`mvn deploy` uploads the main artifact, its POM and attached artifacts (sources, javadoc, test-jar) to the repository declared in `<distributionManagement>`.

```xml
<distributionManagement>
    <repository>
        <id>company-releases</id>          <!-- credentials from settings.xml <server> with same id -->
        <url>https://nexus.example.com/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>company-snapshots</id>
        <url>https://nexus.example.com/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

Maven picks `snapshotRepository` when the version ends with `-SNAPSHOT`, otherwise `repository`.

### Publishing to Maven Central

Maven Central is operated by Sonatype. The legacy OSSRH (`oss.sonatype.org`) publishing service was shut down in 2025; new publishing goes through the **Central Publisher Portal** (`central.sonatype.com`). Requirements:

1. A verified **namespace** (your `groupId`, proven by owning the domain or a GitHub account such as `io.github.yourname`).
2. POM metadata: `name`, `description`, `url`, `licenses`, `developers`, `scm`.
3. `-sources.jar` and `-javadoc.jar` attached.
4. Every file **signed** with GPG (`.asc`) and checksummed.
5. Upload via the Portal API; Sonatype provides `central-publishing-maven-plugin` for Maven.

```xml
<profile>
    <id>release</id>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-source-plugin</artifactId>
                <version>3.4.0</version>
                <executions>
                    <execution><id>attach-sources</id><goals><goal>jar-no-fork</goal></goals></execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-javadoc-plugin</artifactId>
                <version>3.12.0</version>
                <executions>
                    <execution><id>attach-javadocs</id><goals><goal>jar</goal></goals></execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-gpg-plugin</artifactId>
                <version>3.2.8</version>
                <executions>
                    <execution><id>sign</id><phase>verify</phase><goals><goal>sign</goal></goals></execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.sonatype.central</groupId>
                <artifactId>central-publishing-maven-plugin</artifactId>
                <version>0.12.0</version>
                <extensions>true</extensions>
                <configuration>
                    <publishingServerId>central</publishingServerId>   <!-- token in settings.xml -->
                    <autoPublish>false</autoPublish>                   <!-- review in the Portal UI first -->
                </configuration>
            </plugin>
        </plugins>
    </build>
</profile>
```

```bash
./mvnw -B -Prelease -Drevision=1.4.0 deploy
```

Releases on Central are permanent: you cannot delete or overwrite a version. OSSRH was shut down on June 30, 2025; old `nexus-staging-maven-plugin` setups and `oss.sonatype.org` URLs no longer work. The plugin's defaults are `publishingServerId=central` (the `<server>` id in `settings.xml` holding your Portal user token) and `autoPublish=false`; with `autoPublish=true` you can add `<waitUntil>published</waitUntil>` to block until the release is live.

### Release process options

| Approach | How |
|---|---|
| `maven-release-plugin` | `release:prepare` (tags, bumps to next SNAPSHOT, commits) + `release:perform` |
| CI-driven with `${revision}` | Tag in Git; CI runs `deploy -Drevision=$TAG`; no version commits |
| JReleaser | Tool that handles signing, Central upload, GitHub releases, changelogs for Maven and Gradle |

---

## 13. Maven 4 notes

Maven 4 is the first major Maven release in over a decade. As of December 2026 it is still a release candidate (latest: 4.0.0-rc-7, September 2026); the Maven download page recommends 3.10.x for production. The core ideas, phases and POM format stay the same; the changes below are the ones you will notice (as described in "What's new in Maven 4" for rc-7).

| Change | What it means |
|---|---|
| Requires Java 17+ to **run** Maven | Your project can still target older Java with `release` |
| **Build POM vs consumer POM** | The POM you write can use new features; Maven deploys a Maven-3-compatible "consumer POM" as the artifact's POM and the full build POM next to it (`-build.pom`). Flattening the consumer POM is opt-in (`maven.consumer.pom.flatten=true`). CI-friendly versions (`${revision}`) are fully supported, so no more `flatten-maven-plugin` for them |
| Model version **4.1.0** | Opt in with `<modelVersion>4.1.0</modelVersion>` and namespace `http://maven.apache.org/POM/4.1.0` to use new features; `4.0.0` POMs keep working |
| `<subprojects>` | New name for `<modules>` (the old element still works) |
| Parent inference | In 4.1.0 POMs, `<parent/>` can omit coordinates when the parent is in the parent directory; children can omit their version and sibling dependency versions in the reactor |
| `bom` packaging | `<packaging>bom</packaging>` generates a proper BOM from a project |
| Lifecycle `before:` / `after:` hooks | Bind executions to e.g. `before:integration-test`, `after:package` |
| Resume with `-r` | Resume a failed build where it stopped without remembering `-rf :module` |
| Stricter validation | Duplicate dependencies, missing plugin versions and other warnings may become errors; `--fail-on-severity WARN` (`-fos`) fails the build on warnings |
| New resolver and API | Resolver 2.x; a new immutable plugin API, still marked experimental in 4.0.0 (plugin authors are advised to keep using the 3.x API). Most 3.x plugins still work, some old ones need updates |

Practical advice: keep building with Maven 3.10.x on `modelVersion 4.0.0` until your plugin stack is verified; try Maven 4 by switching the wrapper's `distributionUrl` on a branch.

---

## 14. Gradle: the model and the Kotlin DSL

Gradle builds are programs that configure a **graph of tasks**. Plugins add tasks (`compileJava`, `test`, `jar`) and conventions (source sets, default dependencies between tasks). When you run `./gradlew build`, Gradle works out which tasks `build` depends on, skips those whose inputs and outputs have not changed, and runs the rest, in parallel where possible.

### Files in a Gradle build

```text
my-app/
  settings.gradle.kts         <- which projects are in the build; plugin and dependency repositories
  build.gradle.kts            <- build script of the root project
  gradle.properties           <- Gradle and JVM flags, project properties
  gradle/
    libs.versions.toml        <- version catalog (section 17)
    wrapper/
      gradle-wrapper.jar
      gradle-wrapper.properties
  gradlew, gradlew.bat        <- wrapper scripts
  app/build.gradle.kts        <- subproject build script
```

### Build phases

| Phase | What happens | Why you care |
|---|---|---|
| Initialization | Reads `settings.gradle.kts`, decides which projects exist | Included builds and plugin management are set up here |
| Configuration | Runs every `build.gradle.kts` of the participating projects, creating and configuring tasks | Code here runs on **every** build, even `./gradlew help`; keep it cheap |
| Execution | Runs the selected tasks and their dependencies | Real work belongs in task actions |

The most common Gradle mistake is doing work (reading files, calling the network, computing versions from Git) at configuration time. Wrap it in a task action or a lazy `Provider` instead.

### Kotlin DSL vs Groovy DSL

New builds should use the **Kotlin DSL** (`*.gradle.kts`): it is the default in `gradle init` and Spring Initializr's Gradle-Kotlin option, it is statically typed, and IDEs give completion and navigation. Groovy (`build.gradle`) is still fully supported and you will read it in older projects.

| Groovy DSL | Kotlin DSL |
|---|---|
| `id 'java'` | `id("java")` or `java` |
| `implementation 'g:a:v'` | `implementation("g:a:v")` |
| `sourceCompatibility = '25'` | `java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }` |
| `test { useJUnitPlatform() }` | `tasks.test { useJUnitPlatform() }` |
| `ext.myVersion = '1.0'` | `val myVersion by extra("1.0")` (prefer version catalogs) |
| `task hello { doLast { ... } }` | `tasks.register("hello") { doLast { ... } }` |
| `"${project.version}"` | `"${project.version}"` (same string templates) |
| Single or double quotes | Double quotes only |

### Lazy configuration: properties and providers

Gradle's modern API is **lazy**. Task and extension properties are `Property<T>`, `ListProperty<T>`, `RegularFileProperty`, `DirectoryProperty`; values are `Provider<T>`s that are computed only when needed. This lets Gradle wire task outputs to other tasks' inputs and avoid configuring tasks that will not run.

```kotlin
// Since Gradle 8.2, the Kotlin DSL supports '=' assignment for Property types
tasks.jar {
    archiveBaseName = "inventory"                       // Property<String>
    destinationDirectory = layout.buildDirectory.dir("dist")   // Provider<Directory>
}

// Derive a value lazily from another
val versionFile = layout.buildDirectory.file("version.txt")
val upperName: Provider<String> = providers.provider { project.name.uppercase() }
```

Rules:

- Use `tasks.register(...)` (lazy) rather than `tasks.create(...)` (eager).
- Use `tasks.named("x")` or `tasks.withType<T>().configureEach {}` rather than `tasks.getByName` / `tasks.withType<T> {}` eager forms. In the Kotlin DSL, `tasks.test { }` and `tasks.jar { }` are generated lazy accessors.
- Use `layout.buildDirectory` rather than the deprecated `buildDir` property.
- Read environment variables and system properties through `providers.environmentVariable("X")` / `providers.gradleProperty("x")`, which the configuration cache can track.

### Running Gradle

```bash
./gradlew tasks                          # list tasks (add --all for every task)
./gradlew build                          # assemble + check (compile, test, jar)
./gradlew :app:test                      # a task in a subproject
./gradlew test --tests '*OrderServiceTest.cancels*'
./gradlew build -x test                  # exclude a task
./gradlew build --continue               # keep going after failures, report all
./gradlew clean build --refresh-dependencies
./gradlew help --task test               # documentation for a task
./gradlew build --scan                   # publish a Build Scan (asks for terms acceptance)
./gradlew build --offline
./gradlew -q dependencies --configuration runtimeClasspath
```

Task name abbreviations work: `./gradlew cJ` runs `compileJava` if unambiguous.

---

## 15. Gradle: Java projects and toolchains

### A complete single-project build

```kotlin
// settings.gradle.kts
rootProject.name = "inventory"

dependencyResolutionManagement {
    repositories {
        mavenCentral()
    }
}
```

```kotlin
// build.gradle.kts
plugins {
    application                       // adds 'run', start scripts, distributions; implies 'java'
}

group = "com.example"
version = "1.0.0-SNAPSHOT"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

application {
    mainClass = "com.example.inventory.Main"
}

dependencies {
    implementation(libs.jackson.databind)

    testImplementation(platform(libs.junit.bom))
    testImplementation(libs.junit.jupiter)
    testImplementation(libs.assertj.core)
    // Required since Gradle 9: the launcher is no longer provided implicitly
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<JavaCompile>().configureEach {
    options.encoding = "UTF-8"
    options.compilerArgs.addAll(listOf("-parameters", "-Xlint:all,-processing"))
}

tasks.test {
    useJUnitPlatform()
    testLogging {
        events("failed", "skipped")
        exceptionFormat = org.gradle.api.tasks.testing.logging.TestExceptionFormat.FULL
    }
}
```

(The `libs.*` accessors come from the version catalog in section 17.)

### Which Java plugin

| Plugin | Adds | Use for |
|---|---|---|
| `java` | Source sets, `compileJava`, `test`, `jar`, configurations | Base for any Java project |
| `java-library` | `api` and `compileOnlyApi` configurations | Libraries consumed by other projects |
| `application` | `run`, `installDist`, `distZip`, start scripts | Runnable command-line apps |
| `java-platform` | Publishing a BOM-like platform | Your own platform (section 17) |
| `java-test-fixtures` | `testFixtures` source set shared with other projects | Test builders and fakes |
| `jvm-test-suite` (applied by `java`) | Extra test suites (e.g. `integrationTest`) | Separating unit and integration tests |
| `org.springframework.boot` | `bootJar`, `bootRun`, `bootBuildImage` | Spring Boot apps, see [Spring Core and Boot](05-spring-core-and-boot.md) |

### Toolchains

A **toolchain** decouples the JDK that **runs Gradle** from the JDK that **compiles and tests your code**. With `languageVersion = 25`, Gradle finds an installed JDK 25 (or downloads one if a toolchain resolver plugin is configured) and uses it for `javac`, `javadoc` and `test` JVMs.

```kotlin
// settings.gradle.kts: allow automatic JDK downloads via the Foojay resolver
plugins {
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}
```

```kotlin
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
        vendor = JvmVendorSpec.ADOPTIUM       // optional
    }
}

// Compile with JDK 25 but target an older release (library supporting older runtimes)
tasks.withType<JavaCompile>().configureEach {
    options.release = 21
}
```

Gradle 9 itself requires Java 17 or newer to run. The Gradle compatibility matrix lists the first Gradle version that supports running on, or compiling for, each Java release: Java 25 needs Gradle 9.1.0 or newer (Java 26 needs 9.4.0).

### Source sets

A **source set** is a group of sources with its own compile classpath, runtime classpath and output: `main` and `test` by default.

```kotlin
// Prefer the jvm-test-suite API for extra test sets (section 16 and 18)
sourceSets {
    main {
        java.srcDir(layout.buildDirectory.dir("generated/sources/openapi/java"))
    }
}
```

---

## 16. Gradle: dependencies and configurations

### Declaring dependencies

```kotlin
dependencies {
    implementation("com.google.guava:guava:33.8.0-jre")        // string notation
    implementation(libs.jackson.databind)                       // version catalog (preferred)
    implementation(project(":inventory-domain"))                // another project in the build
    implementation(platform("org.springframework.boot:spring-boot-dependencies:4.2.0"))  // BOM
    compileOnly(libs.lombok)
    annotationProcessor(libs.lombok)
    runtimeOnly(libs.postgresql)
    testImplementation(testFixtures(project(":inventory-domain")))
    implementation(files("libs/vendor.jar"))                    // local file: avoid if possible
}
```

### Configurations: declarable, resolvable, consumable

Configurations play three roles, and understanding them explains Gradle's error messages:

| Role | Examples | Meaning |
|---|---|---|
| Declarable (buckets) | `implementation`, `api`, `runtimeOnly`, `testImplementation` | Where you declare dependencies |
| Resolvable | `compileClasspath`, `runtimeClasspath`, `testCompileClasspath`, `testRuntimeClasspath`, `annotationProcessor` | What Gradle resolves into files for tasks |
| Consumable | `apiElements`, `runtimeElements` | What this project offers to other projects |

`implementation` feeds both `compileClasspath` and `runtimeClasspath`; `runtimeOnly` feeds only `runtimeClasspath`; `api` additionally feeds `apiElements` so consumers compile against it.

```bash
./gradlew :app:dependencies --configuration runtimeClasspath
./gradlew :app:dependencyInsight --dependency jackson-databind --configuration runtimeClasspath
./gradlew :app:outgoingVariants
```

### Repositories in settings

Declare repositories once, centrally, and forbid projects from adding their own:

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

dependencyResolutionManagement {
    repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
    repositories {
        maven {
            name = "company"
            url = uri("https://nexus.example.com/repository/maven-public/")
            credentials(PasswordCredentials::class)   // reads companyUsername / companyPassword properties
        }
        // or simply: mavenCentral()
    }
}
```

`credentials(PasswordCredentials::class)` looks up the Gradle properties `<name>Username` and `<name>Password`, which you put in `~/.gradle/gradle.properties` or pass as `ORG_GRADLE_PROJECT_companyUsername` environment variables in CI. Never commit credentials.

Use `mavenLocal()` only for short local experiments: it makes builds depend on whatever happens to be in `~/.m2`.

### Rich versions and constraints

```kotlin
dependencies {
    // Constraints affect versions without adding a dependency (like Maven dependencyManagement)
    constraints {
        implementation("com.fasterxml.jackson.core:jackson-databind:2.23.0") {
            because("CVE fix; older versions come in transitively from lib-x")
        }
    }

    implementation("org.slf4j:slf4j-api") {
        version {
            strictly("[2.0, 3.0[")    // fail if anything forces a version outside this range
            prefer("2.0.20")
        }
    }
}
```

| Version declaration | Meaning |
|---|---|
| `"2.23.0"` | Required: at least this, can be upgraded by conflict resolution |
| `strictly("2.23.0")` | Exactly this; downgrades others; fails if incompatible |
| `require("2.23.0")` | Same as plain version |
| `prefer("2.23.0")` | Use if nothing else says otherwise |
| `reject("2.19.1")` | Never use this version |
| `"2.+"`, `"[2.0, 3.0)"` | Dynamic; non-reproducible unless you use dependency locking |

### Resolution strategy

```kotlin
configurations.configureEach {
    resolutionStrategy {
        failOnVersionConflict()                      // like Maven's dependencyConvergence
        cacheChangingModulesFor(0, "seconds")        // always re-check SNAPSHOTs
        // Last resort: force a version
        force("commons-io:commons-io:2.22.0")
        // Replace one module with another everywhere
        dependencySubstitution {
            substitute(module("commons-logging:commons-logging"))
                .using(module("org.slf4j:jcl-over-slf4j:2.0.20"))
        }
    }
}
```

### Capabilities: detecting "same classes, different coordinates"

```kotlin
dependencies {
    components {
        // Declare that both modules provide the same capability, so Gradle reports a conflict
        withModule("org.slf4j:log4j-over-slf4j") {
            allVariants { withCapabilities { addCapability("log4j", "log4j", id.version) } }
        }
    }
}
```

Gradle then fails with a capability conflict instead of silently putting both JARs on the classpath. Resolve it by removing one of them (an exclusion), or let Gradle choose with `configurations.configureEach { resolutionStrategy.capabilitiesResolution.withCapability("log4j:log4j") { selectHighestVersion() } }`. Many popular libraries now publish capabilities in their Gradle Module Metadata, so you get these conflicts reported without writing rules.

### Test fixtures

```kotlin
// inventory-domain/build.gradle.kts
plugins {
    `java-library`
    `java-test-fixtures`
}
// put builders/fakes in src/testFixtures/java
```

```kotlin
// inventory-app/build.gradle.kts
dependencies {
    testImplementation(testFixtures(project(":inventory-domain")))
}
```

### Separate integration tests with jvm-test-suite

```kotlin
testing {
    suites {
        val test by getting(JvmTestSuite::class) {
            useJUnitJupiter()                       // adds JUnit Jupiter and the launcher
        }
        register<JvmTestSuite>("integrationTest") {
            dependencies {
                implementation(project())           // depend on main code
                implementation(libs.assertj.core)
                implementation(libs.testcontainers.junit.jupiter)
            }
            targets.all {
                testTask.configure { shouldRunAfter(test) }
            }
        }
    }
}

tasks.check { dependsOn(testing.suites.named("integrationTest")) }
```

Sources go in `src/integrationTest/java`. Run with `./gradlew integrationTest`.

---

## 17. Gradle: version catalogs and platforms

### Version catalogs

A version catalog (`gradle/libs.versions.toml`) is the standard place to declare dependency coordinates and versions for the whole build. Gradle generates type-safe accessors (`libs.jackson.databind`) from it.

```toml
# gradle/libs.versions.toml
[versions]
jackson = "2.23.0"
junit = "6.1.3"
assertj = "3.27.7"
mockito = "5.25.0"
testcontainers = "2.0.5"
lombok = "1.18.48"
spring-boot = "4.2.0"
spotless = "8.12.0"

[libraries]
jackson-bom = { module = "com.fasterxml.jackson:jackson-bom", version.ref = "jackson" }
jackson-databind = { module = "com.fasterxml.jackson.core:jackson-databind" }    # version from BOM
jackson-annotations = { module = "com.fasterxml.jackson.core:jackson-annotations" }
junit-bom = { module = "org.junit:junit-bom", version.ref = "junit" }
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter" }
assertj-core = { module = "org.assertj:assertj-core", version.ref = "assertj" }
mockito-core = { module = "org.mockito:mockito-core", version.ref = "mockito" }
mockito-junit-jupiter = { module = "org.mockito:mockito-junit-jupiter", version.ref = "mockito" }
testcontainers-bom = { module = "org.testcontainers:testcontainers-bom", version.ref = "testcontainers" }
testcontainers-junit-jupiter = { module = "org.testcontainers:testcontainers-junit-jupiter" }
lombok = { module = "org.projectlombok:lombok", version.ref = "lombok" }
postgresql = { module = "org.postgresql:postgresql", version = "42.7.15" }

[bundles]
testing = ["junit-jupiter", "assertj-core", "mockito-core", "mockito-junit-jupiter"]

[plugins]
spring-boot = { id = "org.springframework.boot", version.ref = "spring-boot" }
spotless = { id = "com.diffplug.spotless", version.ref = "spotless" }
```

```kotlin
// build.gradle.kts
plugins {
    java
    alias(libs.plugins.spring.boot)
}

dependencies {
    implementation(platform(libs.jackson.bom))
    implementation(libs.jackson.databind)

    testImplementation(platform(libs.junit.bom))
    testImplementation(libs.bundles.testing)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
```

Naming: dashes, underscores and dots in aliases become dots in accessors (`jackson-databind` -> `libs.jackson.databind`). Keep aliases lowercase with dashes.

A catalog is **not** a platform: it only declares coordinates for you to use. It does not influence transitive versions. For that, use a platform or constraints.

### Platforms (BOMs in Gradle)

| Function | Behaviour |
|---|---|
| `platform(x)` | Imports a BOM / Gradle platform as **recommendations**: versions participate in conflict resolution (highest still wins) |
| `enforcedPlatform(x)` | Versions are forced (like `strictly`); overrides transitive versions, even downgrades. Do not use in published libraries |

```kotlin
dependencies {
    implementation(platform("org.springframework.boot:spring-boot-dependencies:4.2.0"))
    implementation("com.fasterxml.jackson.core:jackson-databind")   // no version needed
}
```

The Spring Boot Gradle plugin applies Boot's BOM for you when combined with `io.spring.dependency-management`, but plain `platform(...)` is the Gradle-native and recommended way; see [Spring Core and Boot](05-spring-core-and-boot.md).

### Your own platform

```kotlin
// platform/build.gradle.kts
plugins { `java-platform` }

javaPlatform { allowDependencies() }     // only if you also import other BOMs

dependencies {
    api(platform(libs.jackson.bom))
    constraints {
        api(project(":inventory-domain"))
        api(project(":inventory-persistence"))
        api(libs.postgresql)
    }
}
```

Projects then use `implementation(platform(project(":platform")))`. With `maven-publish`, a `java-platform` project publishes as a Maven BOM.

### Updating versions

Gradle has no built-in "show updates" task. Options: Renovate / Dependabot (both understand `libs.versions.toml`), or the community plugin `com.github.ben-manes.versions` (`./gradlew dependencyUpdates`).

---

## 18. Gradle: tasks

### Configuring existing tasks

```kotlin
tasks.jar {
    manifest {
        attributes(
            "Main-Class" to "com.example.inventory.Main",
            "Implementation-Version" to project.version,
        )
    }
}

tasks.withType<Test>().configureEach {
    useJUnitPlatform { excludeTags("slow") }
    maxParallelForks = (Runtime.getRuntime().availableProcessors() / 2).coerceAtLeast(1)
    jvmArgs("-XX:+EnableDynamicAgentLoading")
    systemProperty("user.timezone", "UTC")
}
```

### Registering a simple task

```kotlin
tasks.register("printVersion") {
    group = "help"
    description = "Prints the project version"
    val v = project.version.toString()        // capture at configuration time, not project itself
    doLast {
        println(v)
    }
}
```

Capturing plain values instead of referencing `project` inside `doLast` keeps the task compatible with the configuration cache (section 20).

### Built-in task types

```kotlin
tasks.register<Copy>("copyDocs") {
    from("docs")
    into(layout.buildDirectory.dir("site"))
    include("**/*.md")
}

tasks.register<Zip>("zipReports") {
    from(layout.buildDirectory.dir("reports"))
    archiveFileName = "reports.zip"
    destinationDirectory = layout.buildDirectory.dir("dist")
}

tasks.register<Exec>("gitDescribe") {
    commandLine("git", "describe", "--tags", "--always")
}
```

### A custom task class with declared inputs and outputs

Declaring inputs and outputs is what makes a task **incremental** (skipped when nothing changed: `UP-TO-DATE`) and **cacheable** (restored from the build cache: `FROM-CACHE`).

```kotlin
// buildSrc/src/main/kotlin/GenerateBuildInfo.kt  (or inside a convention plugin project)
import org.gradle.api.DefaultTask
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.provider.Property
import org.gradle.api.tasks.CacheableTask
import org.gradle.api.tasks.Input
import org.gradle.api.tasks.OutputFile
import org.gradle.api.tasks.TaskAction

@CacheableTask
abstract class GenerateBuildInfo : DefaultTask() {

    @get:Input
    abstract val appVersion: Property<String>

    @get:OutputFile
    abstract val outputFile: RegularFileProperty

    @TaskAction
    fun generate() {
        val file = outputFile.get().asFile
        file.parentFile.mkdirs()
        file.writeText("app.version=${appVersion.get()}\n")
    }
}
```

```kotlin
// build.gradle.kts
val generateBuildInfo = tasks.register<GenerateBuildInfo>("generateBuildInfo") {
    appVersion = project.version.toString()
    outputFile = layout.buildDirectory.file("generated/resources/build-info.properties")
}

// Wire the task OUTPUT as a resource directory: Gradle infers the task dependency
sourceSets.main {
    resources.srcDir(generateBuildInfo.map { it.outputFile.get().asFile.parentFile })
}
```

Input/output annotations: `@Input`, `@InputFile`, `@InputFiles`, `@InputDirectory`, `@Classpath`, `@OutputFile`, `@OutputDirectory`, `@Internal` (ignored), `@Nested`, plus `@PathSensitive(PathSensitivity.RELATIVE)` on file inputs so cache keys do not depend on absolute paths.

### Task dependencies and ordering

| API | Meaning |
|---|---|
| Wiring a task's output provider into another's input | Implicit dependency (preferred) |
| `dependsOn(otherTask)` | Run `otherTask` first, always |
| `finalizedBy(otherTask)` | Run `otherTask` after, even on failure (cleanup, reports) |
| `mustRunAfter(otherTask)` | Ordering only, if both are scheduled |
| `shouldRunAfter(otherTask)` | Soft ordering |

Lifecycle tasks from the `base` and `java` plugins: `assemble` (build outputs), `check` (all verification), `build` (`assemble` + `check`), `clean`.

---

## 19. Gradle: multi-project builds and convention plugins

### settings.gradle.kts

```kotlin
rootProject.name = "inventory"

pluginManagement {
    includeBuild("build-logic")          // convention plugins (see below)
}

dependencyResolutionManagement {
    repositoriesMode = RepositoriesMode.FAIL_ON_PROJECT_REPOS
    repositories { mavenCentral() }
}

include("inventory-domain", "inventory-persistence", "inventory-app")
```

Each included project has its own `build.gradle.kts`. Projects reference each other with `project(":inventory-domain")`, or with type-safe accessors `projects.inventoryDomain` after enabling `enableFeaturePreview("TYPESAFE_PROJECT_ACCESSORS")` in settings.

### Do not use `allprojects {}` / `subprojects {}`

Older builds put shared configuration in the root build script:

```kotlin
// Legacy pattern: avoid
subprojects {
    apply(plugin = "java")
    dependencies { "testImplementation"("org.junit.jupiter:junit-jupiter") }
}
```

This creates hidden coupling between projects, breaks project isolation (needed for parallel configuration), and gives no type-safe accessors. Use **convention plugins** instead: each project explicitly applies the conventions it wants.

### Convention plugins in an included build

```text
build-logic/
  settings.gradle.kts
  build.gradle.kts
  src/main/kotlin/
    inventory.java-conventions.gradle.kts
    inventory.library-conventions.gradle.kts
```

```kotlin
// build-logic/settings.gradle.kts
dependencyResolutionManagement {
    repositories { gradlePluginPortal(); mavenCentral() }
    versionCatalogs {
        create("libs") { from(files("../gradle/libs.versions.toml")) }   // share the catalog
    }
}
rootProject.name = "build-logic"
```

```kotlin
// build-logic/build.gradle.kts
plugins {
    `kotlin-dsl`                      // compiles precompiled script plugins
}

dependencies {
    // Third-party plugins your conventions apply must be dependencies here
    implementation("com.diffplug.spotless:spotless-plugin-gradle:8.12.0")
}
```

```kotlin
// build-logic/src/main/kotlin/inventory.java-conventions.gradle.kts
plugins {
    java
    id("com.diffplug.spotless")
}

java {
    toolchain { languageVersion = JavaLanguageVersion.of(25) }
}

// The generated 'libs' accessor is not available in precompiled plugins; use the extension API
val libs = extensions.getByType<VersionCatalogsExtension>().named("libs")

dependencies {
    testImplementation(platform(libs.findLibrary("junit-bom").get()))
    testImplementation(libs.findLibrary("junit-jupiter").get())
    testImplementation(libs.findLibrary("assertj-core").get())
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<JavaCompile>().configureEach {
    options.encoding = "UTF-8"
    options.compilerArgs.add("-parameters")
}

tasks.withType<Test>().configureEach {
    useJUnitPlatform()
}

spotless {
    java { palantirJavaFormat() }
}
```

```kotlin
// build-logic/src/main/kotlin/inventory.library-conventions.gradle.kts
plugins {
    id("inventory.java-conventions")
    `java-library`
}
```

```kotlin
// inventory-domain/build.gradle.kts
plugins {
    id("inventory.library-conventions")
}

dependencies {
    api(libs.jackson.annotations)
}
```

### buildSrc vs included build

| | `buildSrc/` | Included build (`build-logic/`) |
|---|---|---|
| Setup | Automatic, just create the directory | `includeBuild("build-logic")` in `pluginManagement` |
| Change impact | Any change invalidates the whole build configuration | Only affected projects |
| Reuse across repos | No | Can be published as a plugin later |
| Recommendation | Fine for small builds | Preferred for medium and large builds |

### Composite builds for local development

`includeBuild("../my-library")` in `settings.gradle.kts` substitutes the published `my-library` dependency with the local checkout. It is the Gradle replacement for `mvn install` of a library then rebuilding the app.

---

## 20. Gradle: performance (daemon, build cache, configuration cache)

```properties
# gradle.properties (committed)
org.gradle.jvmargs=-Xmx2g -XX:+UseParallelGC -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
```

| Feature | What it does | Notes |
|---|---|---|
| Daemon | Long-lived background JVM that keeps build state warm | On by default; `./gradlew --stop` to kill daemons |
| Incremental tasks | Skips tasks whose inputs/outputs are unchanged (`UP-TO-DATE`) | Requires declared inputs/outputs |
| Incremental Java compilation | Recompiles only affected classes | Default |
| Parallel execution | Runs tasks of different projects in parallel | `org.gradle.parallel=true` |
| Build cache | Stores task outputs keyed by inputs; reuses them across branches, clean builds, machines (`FROM-CACHE`) | Local by default; remote cache (Develocity, or an HTTP cache node) for CI and teams |
| Configuration cache | Caches the result of the configuration phase; skips running build scripts when nothing changed; runs tasks in parallel within a project | The **preferred mode** since Gradle 9; some third-party plugins are incompatible |
| File system watching | Keeps a virtual file system in memory between builds | Default on supported OSes |

### Configuration cache rules

The configuration cache serializes the task graph. Task actions therefore cannot touch `Project` or other build-model objects at execution time.

```kotlin
// Incompatible: 'project' used at execution time
tasks.register("bad") {
    doLast { println(project.version) }
}

// Compatible: capture a value or a Provider during configuration
tasks.register("good") {
    val version = providers.provider { project.version.toString() }
    doLast { println(version.get()) }
}
```

Run `./gradlew build --configuration-cache` and read the HTML report Gradle prints for problems. Use `--configuration-cache-problems=warn` to migrate gradually.

### Diagnosing slow builds

```bash
./gradlew build --scan               # Build Scan: timeline, cache misses, dependency resolution time
./gradlew build --profile            # local HTML profile in build/reports/profile
./gradlew build --dry-run            # which tasks would run
./gradlew build --info | grep "not up-to-date"
```

---

## 21. Gradle: wrapper and publishing

### The Gradle Wrapper

```bash
gradle wrapper --gradle-version 9.9.3 --distribution-type bin
./gradlew wrapper --gradle-version 9.9.3     # upgrade from an existing wrapper (run twice to update the scripts too)
```

```properties
# gradle/wrapper/gradle-wrapper.properties
distributionUrl=https\://services.gradle.org/distributions/gradle-9.9.3-bin.zip
distributionSha256Sum=<sha256 from gradle.org/release-checksums>
networkTimeout=10000
validateDistributionUrl=true
```

Commit `gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.jar` and `gradle-wrapper.properties`. In CI, `gradle/actions/wrapper-validation` (or `setup-gradle`, which includes it) verifies that the wrapper JAR is an official one. (9.9.3 was the current release in December 2026.)

### Upgrading Gradle major versions

1. Upgrade to the latest minor of the current major (e.g. 8.14.x).
2. Run `./gradlew build --warning-mode=all` and fix every deprecation; they become errors in the next major.
3. Upgrade the wrapper; update plugins (Spring Boot, Kotlin, Spotless) to versions that support the new Gradle.

Notable Gradle 9 changes: Java 17 required to run Gradle; configuration cache is the preferred mode of execution (encouraged, not yet on by default); Kotlin DSL on Kotlin 2.2; Gradle no longer loads test framework dependencies from its own distribution, so declare `junit-platform-launcher` as `testRuntimeOnly` (test suites with `useJUnitJupiter()` add it for you); long-deprecated APIs removed (convention objects, `project.exec`/`javaexec` in favour of `ExecOperations`/`providers.exec`). `buildDir` is deprecated (use `layout.buildDirectory`) but still present in 9.x. See the official upgrade guide for the full list.

### maven-publish

```kotlin
plugins {
    `java-library`
    `maven-publish`
    signing
}

java {
    withSourcesJar()
    withJavadocJar()
}

publishing {
    publications {
        create<MavenPublication>("mavenJava") {
            from(components["java"])
            pom {
                name = "Inventory domain"
                description = "Domain model for the inventory service"
                url = "https://github.com/example/inventory"
                licenses {
                    license {
                        name = "Apache-2.0"
                        url = "https://www.apache.org/licenses/LICENSE-2.0"
                    }
                }
                developers { developer { id = "jdoe"; name = "Jane Doe" } }
                scm { url = "https://github.com/example/inventory" }
            }
        }
    }
    repositories {
        maven {
            name = "company"
            val releases = uri("https://nexus.example.com/repository/maven-releases/")
            val snapshots = uri("https://nexus.example.com/repository/maven-snapshots/")
            url = if (version.toString().endsWith("SNAPSHOT")) snapshots else releases
            credentials(PasswordCredentials::class)
        }
    }
}

signing {
    // In CI: ORG_GRADLE_PROJECT_signingKey / signingPassword environment variables
    useInMemoryPgpKeys(providers.gradleProperty("signingKey").orNull,
                       providers.gradleProperty("signingPassword").orNull)
    sign(publishing.publications["mavenJava"])
}
```

```bash
./gradlew publishToMavenLocal          # for local testing only
./gradlew publish                      # to configured repositories
```

Gradle publishes both the `.pom` and the `.module` (Gradle Module Metadata) file.

For **Maven Central** via the Central Publisher Portal, Gradle has no first-party plugin. Common choices are the community plugin `com.vanniktech.maven.publish` or JReleaser; follow the Portal documentation for current options.

---

## 22. Supply chain: reproducibility, verification and SBOMs

Builds pull code from the internet and run it. Treat the build as part of your security surface.

### Reproducible builds

Two builds of the same commit should produce byte-identical artifacts, so anyone can verify a published binary.

| Concern | Maven | Gradle |
|---|---|---|
| Archive timestamps | `<project.build.outputTimestamp>` property | `tasks.withType<AbstractArchiveTask>().configureEach { isPreserveFileTimestamps = false; isReproducibleFileOrder = true }` |
| Tool versions | Wrapper + pinned plugin versions | Wrapper + plugin versions in catalog |
| Dependency versions | No version ranges; no SNAPSHOTs in releases | Avoid dynamic versions, or use dependency locking |
| JDK | Enforcer `requireJavaVersion`, toolchains | Toolchains |
| Check | `mvn artifact:compare` (maven-artifact-plugin) | Rebuild and compare checksums |

### Dependency locking (Gradle)

```kotlin
dependencyLocking { lockAllConfigurations() }
```

```bash
./gradlew dependencies --write-locks     # writes gradle.lockfile per project; commit it
```

### Dependency verification

Verifies checksums (and optionally PGP signatures) of every downloaded artifact against a committed file, so a compromised repository cannot swap a JAR.

```bash
./gradlew --write-verification-metadata sha256 help      # creates gradle/verification-metadata.xml
```

Maven has no built-in equivalent in 3.9; options include the `checksumPolicy` in repository configuration (fails on mismatched checksums against the repository's own checksum files), the resolver's trusted-checksums feature, and repository manager policies.

### Vulnerability scanning and SBOMs

| Task | Tool |
|---|---|
| Generate an SBOM (CycloneDX) | `org.cyclonedx:cyclonedx-maven-plugin`, Gradle plugin `org.cyclonedx.bom` |
| Scan dependencies for CVEs | OWASP Dependency-Check (Maven and Gradle plugins), Trivy/Grype on the SBOM or image, GitHub Dependabot alerts, Snyk |
| Automated update PRs | Renovate, Dependabot |
| Licence audit | `license-maven-plugin`, Gradle `com.github.jk1.dependency-license-report` |

Spring Boot can include a CycloneDX SBOM in the application and expose it via Actuator; see [Spring Core and Boot](05-spring-core-and-boot.md).

---

## 23. Maven-to-Gradle mapping

| Maven | Gradle (Kotlin DSL) |
|---|---|
| `pom.xml` | `build.gradle.kts` + `settings.gradle.kts` |
| `<groupId>`, `<version>` | `group = "..."`, `version = "..."` |
| `<artifactId>` | Project name (`rootProject.name` / directory name in `include(...)`) |
| `<packaging>jar</packaging>` | `plugins { java }` or `` `java-library` `` |
| `<packaging>pom</packaging>` (aggregator) | Root project with `include(...)` in settings |
| `<packaging>war</packaging>` | `plugins { war }` |
| `<modules>` | `include("a", "b")` in `settings.gradle.kts` |
| `<parent>` (shared config) | Convention plugins in `build-logic` |
| `<properties>` with versions | `gradle/libs.versions.toml` `[versions]` |
| `<maven.compiler.release>25` | `java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }` (or `options.release = 25`) |
| `<dependencyManagement>` | `constraints { }` or a `java-platform` project |
| BOM import (`<scope>import</scope>`) | `implementation(platform("g:a:v"))` |
| Scope `compile` | `implementation` (or `api` for public API types) |
| Scope `provided` | `compileOnly` |
| Scope `runtime` | `runtimeOnly` |
| Scope `test` | `testImplementation` / `testRuntimeOnly` |
| `<optional>true</optional>` | `compileOnly` plus documentation, or feature variants (`registerFeature`) |
| `<exclusions>` | `exclude(group = ..., module = ...)` |
| `annotationProcessorPaths` | `annotationProcessor(...)` |
| `<type>test-jar</type>` | `java-test-fixtures` + `testFixtures(project(":x"))` |
| `<repositories>` | `dependencyResolutionManagement { repositories { } }` |
| `settings.xml` `<mirror>` | Repository in `settings.gradle.kts` or an init script in `~/.gradle/init.d/` |
| `settings.xml` `<server>` credentials | `~/.gradle/gradle.properties` (`companyUsername=...`) |
| `<distributionManagement>` | `publishing { repositories { } }` |
| `<profiles>` | `if (providers.gradleProperty("x").isPresent)` in build logic, or separate tasks |
| `-D` user property | `-P` project property (`-Pfoo=bar`) |
| Plugin `<execution>` bound to a phase | Task with `dependsOn` / wired inputs |
| `mvn compile` | `./gradlew compileJava` (or `classes`) |
| `mvn test` | `./gradlew test` |
| `mvn verify` | `./gradlew check` / `./gradlew build` |
| `mvn package` | `./gradlew assemble` (or `jar`) |
| `mvn install` | `./gradlew publishToMavenLocal` (rarely needed; use composite builds) |
| `mvn deploy` | `./gradlew publish` |
| `mvn clean` | `./gradlew clean` |
| `mvn -pl x -am` | `./gradlew :x:build` (dependencies built automatically) |
| `mvn -o` | `./gradlew --offline` |
| `mvn -U` | `./gradlew --refresh-dependencies` |
| `mvn -T 1C` | `org.gradle.parallel=true` |
| `-DskipTests` | `-x test` |
| `mvn dependency:tree` | `./gradlew dependencies` |
| `mvn dependency:tree -Dverbose -Dincludes=...` | `./gradlew dependencyInsight --dependency ...` |
| `mvn help:effective-pom` | `./gradlew properties`, `./gradlew :x:dependencies`, Build Scan |
| Surefire | `test` task |
| Failsafe | `jvm-test-suite` `integrationTest` suite |
| `maven-shade-plugin` | `com.gradleup.shadow` plugin |
| `maven-enforcer-plugin` | `failOnVersionConflict()`, toolchains, custom checks |
| `exec:java` | `application` plugin `run` task |
| `mvnw` | `gradlew` |

### Migrating a Maven build

`gradle init` in a directory with a `pom.xml` converts it into a Gradle build (Kotlin DSL by default) including a version catalog. The result is a starting point: review scopes (`compile` becomes `implementation` or `api`), move shared configuration into convention plugins, replace plugin executions with Gradle plugins, and compare `dependencies` output against `mvn dependency:tree`, because conflict resolution differs (section 4).

---

## 24. Legacy you will still see

| Legacy | Recognise it by | Modern replacement |
|---|---|---|
| Apache Ant | `build.xml` with `<target>`s and `<javac>` tasks, JARs in `lib/` | Maven or Gradle; Ant tasks can be called from Gradle (`ant.importBuild`) during migration |
| Ant + Ivy | `ivy.xml` for dependencies | Maven or Gradle dependency management |
| Maven 2 | No plugin versions, `<reporting>` heavy POMs, `mvn site` everywhere | Maven 3.10 with pinned plugin versions |
| `<source>`/`<target>` 1.8 | `maven.compiler.source` / `target` properties | `maven.compiler.release` |
| `system` scope with `<systemPath>` | JARs committed into the repo | Upload to a repository manager, or `install:install-file` into a file-based repo |
| Groovy DSL | `build.gradle`, single quotes, `apply plugin: 'java'` | Kotlin DSL, `plugins { }` block |
| `compile`, `runtime`, `testCompile` configurations | Gradle builds older than 7.0 | `implementation`, `runtimeOnly`, `testImplementation` |
| `buildscript { dependencies { classpath ... } }` + `apply plugin:` | Old way to apply third-party plugins | `plugins { id(...) version ... }` or catalog `alias(...)` |
| `allprojects {}` / `subprojects {}` | Shared config in the root script | Convention plugins (section 19) |
| `ext { }` / `extra` properties for versions | `ext.springVersion = ...` | Version catalog |
| `io.spring.dependency-management` plugin | `dependencyManagement { imports { mavenBom(...) } }` in Gradle | Native `platform(...)` (the plugin still works and Boot docs still mention it) |
| `jcenter()` repository | Sunset by JFrog; read-only | `mavenCentral()` |
| `buildDir`, `project.exec`, `tasks.create` | Removed (`project.exec`) or deprecated | `layout.buildDirectory`, `ExecOperations` / `providers.exec`, `tasks.register` |
| OSSRH / `nexus-staging-maven-plugin` / `oss.sonatype.org` | Old Central publishing guides | Central Publisher Portal (section 12) |
| `mvn clean install` everywhere | Habit from single-module days | `mvn verify`; reactor resolves siblings |

---

## 25. Best practices

1. **Use the wrapper** (`mvnw` / `gradlew`) and commit it; never rely on a globally installed version.
2. **Pin every version**: dependencies, Maven plugins, Gradle plugins. No version ranges, no `+`, no `LATEST`.
3. **Centralise versions** in one place: parent `dependencyManagement` + BOM imports (Maven), version catalog + platforms (Gradle).
4. **Use BOMs** for library families (Jackson, JUnit, Netty, Spring) instead of individual versions.
5. **Compile with `release`** / toolchains, not `source`/`target` alone.
6. **Declare annotation processors explicitly** (required since JDK 23).
7. **Prefer `implementation` over `api`** in Gradle libraries; in Maven, keep dependencies minimal and use `dependency:analyze`.
8. **Fail on dangerous conflicts**: Enforcer `requireUpperBoundDeps` / `bannedDependencies`; Gradle `failOnVersionConflict()` or strict constraints for critical libraries.
9. **One artifact for all environments**; configure at runtime, not with build profiles.
10. **Separate unit and integration tests** (Surefire/Failsafe, Gradle test suites) so the inner loop stays fast.
11. **Route all repository access through a repository manager** in companies; declare repositories centrally (`settings.xml` mirror, `dependencyResolutionManagement`).
12. **Keep secrets out of build files**: environment variables, `~/.m2/settings.xml`, `~/.gradle/gradle.properties`.
13. **Gradle: keep configuration cheap and lazy** (`register`, providers, no I/O at configuration time); enable build cache and configuration cache.
14. **Gradle: convention plugins** instead of `subprojects {}`.
15. **Automate updates** with Renovate or Dependabot and generate an SBOM in CI.

---

## 26. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Maven picks an older transitive version ("nearest wins") | `NoSuchMethodError` at runtime | Manage the version in `dependencyManagement`; check with `dependency:tree -Dverbose` |
| Gradle silently upgrades a transitive dependency across a major version | Runtime incompatibility after adding an unrelated library | `dependencyInsight`; `strictly` / constraints; `failOnVersionConflict()` |
| Plugin versions not pinned in Maven | Build differs between machines; "version for ... is missing" warning | Pin in `pluginManagement`; Enforcer `requirePluginVersions` |
| Using `source`/`target` instead of `release` | Compiles fine, fails at runtime on older JVM with `NoSuchMethodError` | `maven.compiler.release` / `options.release` |
| Annotation processor on the classpath only (JDK 23+) | Lombok getters "cannot find symbol", MapStruct mappers not generated | `annotationProcessorPaths` / `annotationProcessor(...)` |
| Missing `junit-platform-launcher` on Gradle 9 | Tests fail to start: launcher / engine not found | `testRuntimeOnly("org.junit.platform:junit-platform-launcher")` or `useJUnitJupiter()` in test suites |
| `mvn install` habit with SNAPSHOTs | Another project uses a stale local SNAPSHOT | `mvn verify`; Gradle composite builds; avoid `mavenLocal()` |
| Release depending on SNAPSHOTs | Non-reproducible release | Enforcer `requireReleaseDeps`; release plugin checks |
| `<activeByDefault>` profile disappears | Configuration missing when another profile is activated | Activate by property instead |
| Filtering all resources | Corrupted binaries; Spring `${...}` placeholders replaced at build time | Filter only specific files; use `@...@` delimiters |
| `@{argLine}` without a defined `argLine` property | Forked test JVM fails: "Could not find or load main class @{argLine}" | Define `<argLine/>` default in properties |
| Passwords in `pom.xml` / `build.gradle.kts` | Credentials leaked in Git | `settings.xml` with env vars; `~/.gradle/gradle.properties`; CI secrets |
| Work at Gradle configuration time | Every command is slow, even `./gradlew help` | Move into task actions; use providers |
| `project` used inside `doLast` | Configuration cache errors | Capture values/providers during configuration |
| `subprojects {}` with plugin logic | Hidden coupling; poor performance; no accessors | Convention plugins in `build-logic` |
| `enforcedPlatform` in a published library | Consumers cannot upgrade dependencies | Use `platform()` in libraries |
| Two artifacts with the same classes (`log4j` and `log4j-over-slf4j`) | Random class picked; odd behaviour | Exclusions; Gradle capabilities; Enforcer `banDuplicateClasses` |
| Shaded JAR missing `META-INF/services` entries | `ServiceLoader` finds nothing; JDBC driver or SLF4J provider missing | `ServicesResourceTransformer` (Maven); `mergeServiceFiles()` (Shadow) |
| `-Dmaven.test.skip=true` in multi-module builds | Modules depending on a `test-jar` fail | Use `-DskipTests` |
| Committing `target/` or `build/` | Huge diffs, stale classes | `.gitignore` them |
| Using `mavenLocal()` as a regular Gradle repository | Builds depend on local machine state; partial artifacts break resolution | Remove it, or restrict with `content { includeGroup(...) }` |

---

## 27. Cheat sheet

```xml
<!-- Maven essentials -->
<properties>
    <maven.compiler.release>25</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
<dependencyManagement><dependencies>
    <dependency>
        <groupId>org.junit</groupId><artifactId>junit-bom</artifactId><version>6.1.3</version>
        <type>pom</type><scope>import</scope>
    </dependency>
</dependencies></dependencyManagement>
<dependencies>
    <dependency><groupId>org.postgresql</groupId><artifactId>postgresql</artifactId>
        <version>42.7.15</version><scope>runtime</scope></dependency>
    <dependency><groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId>
        <scope>test</scope></dependency>
</dependencies>
```

```bash
./mvnw -B -ntp verify                  # CI build
./mvnw -pl app -am verify              # one module plus its dependencies
./mvnw dependency:tree -Dverbose -Dincludes=com.fasterxml.jackson.core
./mvnw versions:display-dependency-updates
./mvnw help:effective-pom
mvn wrapper:wrapper -Dmaven=3.10.2
```

```kotlin
// Gradle essentials (build.gradle.kts)
plugins { `java-library` }
java { toolchain { languageVersion = JavaLanguageVersion.of(25) } }
dependencies {
    api(libs.jackson.annotations)
    implementation(platform(libs.jackson.bom))
    implementation(libs.jackson.databind)
    compileOnly(libs.lombok); annotationProcessor(libs.lombok)
    runtimeOnly(libs.postgresql)
    testImplementation(platform(libs.junit.bom))
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}
tasks.test { useJUnitPlatform() }
```

```bash
./gradlew build                        # assemble + check
./gradlew :app:test --tests '*OrderServiceTest'
./gradlew :app:dependencies --configuration runtimeClasspath
./gradlew :app:dependencyInsight --dependency jackson-databind
./gradlew build --scan
./gradlew wrapper --gradle-version 9.9.3
```

| Task | Maven | Gradle |
|---|---|---|
| Build and test | `./mvnw verify` | `./gradlew build` |
| Run one test | `-Dtest=Class#method` | `--tests 'Class.method'` |
| Skip tests | `-DskipTests` | `-x test` |
| Dependency tree | `dependency:tree` | `dependencies` |
| Why this version | `dependency:tree -Dverbose -Dincludes=g:a` | `dependencyInsight --dependency a` |
| Align a library family | BOM import | `platform(...)` |
| Force a transitive version | `dependencyManagement` | `constraints {}` / `strictly` |
| Fail on conflicts | Enforcer `requireUpperBoundDeps` | `failOnVersionConflict()` |
| Exclude a transitive dep | `<exclusions>` | `exclude(group, module)` |
| Annotation processor | `annotationProcessorPaths` | `annotationProcessor(...)` |
| Integration tests | Failsafe (`*IT`) | `jvm-test-suite` `integrationTest` |
| Fat JAR | Shade plugin | Shadow plugin |
| Shared build config | Parent POM | Convention plugins |
| Pin tool version | `mvnw` | `gradlew` |
| Find updates | `versions:display-dependency-updates` | Renovate / versions plugin |
| Publish | `deploy` | `publish` |
| SBOM | `cyclonedx-maven-plugin` | `org.cyclonedx.bom` |

---

## 28. Official references

- [Maven: Getting Started Guide](https://maven.apache.org/guides/getting-started/index.html)
- [Maven: Introduction to the Build Lifecycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [Maven: Introduction to the POM](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html)
- [Maven: Introduction to the Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
- [Maven: Introduction to Build Profiles](https://maven.apache.org/guides/introduction/introduction-to-profiles.html)
- [Maven: POM Reference](https://maven.apache.org/pom.html)
- [Maven: Settings Reference](https://maven.apache.org/settings.html)
- [Maven: Plugins index](https://maven.apache.org/plugins/index.html)
- [Maven Wrapper](https://maven.apache.org/tools/wrapper/)
- [Maven: CI Friendly Versions](https://maven.apache.org/guides/mini/guide-maven-ci-friendly.html)
- [Maven 4 (What's new)](https://maven.apache.org/whatsnewinmaven4.html)
- [Maven Enforcer: built-in rules](https://maven.apache.org/enforcer/enforcer-rules/index.html)
- [Gradle User Manual](https://docs.gradle.org/current/userguide/userguide.html)
- [Gradle: Building Java projects](https://docs.gradle.org/current/userguide/building_java_projects.html)
- [Gradle: Toolchains for JVM projects](https://docs.gradle.org/current/userguide/toolchains.html)
- [Gradle: Dependency management](https://docs.gradle.org/current/userguide/getting_started_dep_man.html)
- [Gradle: Version catalogs](https://docs.gradle.org/current/userguide/version_catalogs.html)
- [Gradle: Sharing build logic between subprojects (convention plugins)](https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html)
- [Gradle: Configuration cache](https://docs.gradle.org/current/userguide/configuration_cache.html)
- [Gradle: Build cache](https://docs.gradle.org/current/userguide/build_cache.html)
- [Gradle: The Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
- [Gradle: Maven Publish plugin](https://docs.gradle.org/current/userguide/publishing_maven.html)
- [Gradle: Migrating builds from Apache Maven](https://docs.gradle.org/current/userguide/migrating_from_maven.html)
- [Gradle: Compatibility matrix](https://docs.gradle.org/current/userguide/compatibility.html)
- [Gradle: Upgrading to Gradle 9](https://docs.gradle.org/current/userguide/upgrading_major_version_9.html)
- [Sonatype Central: Publishing requirements](https://central.sonatype.org/publish/requirements/)
- [Sonatype Central: Publishing with the Maven plugin](https://central.sonatype.org/publish/publish-portal-maven/)
- [JDK 25 javac tool reference](https://docs.oracle.com/en/java/javase/25/docs/specs/man/javac.html)
