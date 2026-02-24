## Cursor Cloud specific instructions

### Overview
Karate is a Java 8 / Maven multi-module web-services API testing framework by Intuit. All services (Spring Boot demo server, H2 database, WireMock) are embedded and start/stop automatically during tests — no external services required.

### JDK Requirement
This project requires a JDK 8 with JavaFX (the `karate-core` module has UI classes that depend on JavaFX). The VM uses **Liberica JDK 8 Full** installed at `/usr/lib/jvm/liberica-jdk8-full`. You must set `JAVA_HOME` before running Maven:

```
export JAVA_HOME=/usr/lib/jvm/liberica-jdk8-full
export PATH=$JAVA_HOME/bin:$PATH
```

OpenJDK 8 alone will not work because it lacks JavaFX (`jfxrt.jar`).

### Build and Test
Standard Maven commands from the repo root — see `pom.xml` for module list.

- **Build all (skip tests):** `mvn clean install -DskipTests`
- **Run all tests:** `mvn test` (stops at first module failure; use `-pl <module>` for individual modules)
- **Core module tests:** `mvn test -pl karate-core,karate-apache,karate-junit4,karate-testng` — all pass
- **Demo integration tests:** `mvn test -pl karate-demo` — starts an embedded Spring Boot server on a random port; 80/81 scenarios pass

### Known Pre-existing Test Failure
The `demo.schema.schema` scenario ("using a third-party lib and a schema file") fails across `karate-demo`, `karate-jersey`, `karate-mock-servlet`, and `karate-restdocs`. This is a pre-existing issue in the repository — the `SchemaUtils.isValid(json, schema)` assertion fails. It does not indicate an environment problem.

### Module Structure
10 modules defined in root `pom.xml`: `karate-core`, `karate-apache`, `karate-jersey`, `karate-junit4`, `karate-testng`, `karate-demo`, `karate-restdocs`, `karate-mock-servlet`, `karate-web`, `karate-archetype`. Feature test files live in `src/test/java` alongside Java runners (not `src/test/resources`).
