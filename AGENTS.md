# vaadin-boot-example-maven-tomcat — AGENTS.md

## What this is

A demo project showing the possibility of running a Vaadin app from an
embedded Tomcat, as a simple `main()` method. Uses [Vaadin Boot](https://github.com/mvysny/vaadin-boot). Requires Java 21+.

Both the development and production modes are supported. Also, the project
demoes packaging itself into a zip file containing
a list of jars and a runner script.

## Promises

- **No Spring, no app server.** A plain `main()` starts Vaadin through Vaadin Boot in an embedded Tomcat: no Spring, no WAR, no external container.
- **Ships as plain jars plus a runner script**, as a zip/tar.gz, never a fat jar.
- **A minimal starter.** People clone it as a project base, so every feature beyond demoing boot and packaging is something they have to delete.

## Design docs

| File | Owns | Loaded |
|---|---|---|
| `README.md` | the pitch, the live demo, the sibling projects | — |
| `AGENTS.md` (this) | promises, invariants, the module map, conventions, commands | every turn |
| doc comments | what one symbol does and why it is shaped so | at the symbol |

Every fact lives in exactly one of these; the others link to it.

## Invariants

- **`src/main/resources/webapp/ROOT` stays.** Vaadin Boot finds the web root through that resource and refuses to start without it.
- **`vaadin-dev` stays `<optional>` in the pom and excluded in `src/main/assembly/zip.xml` and in `.env`'s `-DexcludeArtifactIds`.** Dev mode exists only while it is on the classpath, so neither the zip nor a buildpack build may carry it.
- **A move or rename of `Main` or its package reaches `src/main/scripts/app`, the `Procfile`, the pom's `exec-maven-plugin` `mainClass` and `MainViewTest`'s `autoDiscoverViews`.** Nothing compiles those strings, so a miss shows only when the zip, the buildpack's app, `exec:java` or the tests start.

## Module map

- `src/main/java/com/vaadin/starter/skeleton/` — the whole app, one package; `Main` is the entry point.
- `src/main/resources/webapp/` — static files served from the web root (`styles.css`) and the `ROOT` marker.
- `src/main/resources/META-INF/resources/icons/icon.png` — the PWA icon, outside `webapp/` because the production build looks for it on the classpath only (Vaadin Boot README, "PWA icon").
- `src/main/assembly/zip.xml`, `src/main/scripts/app` — the distribution: `lib/` with every runtime jar, `bin/app` building the classpath from it.
- `src/test/java/com/vaadin/starter/skeleton/` — the browserless tests.
- `Dockerfile` — two stages: builds the tar.gz, then runs `bin/app` on port 8080; the build and run commands are in its header.
- `Procfile`, `system.properties`, `.env` — what a Heroku buildpack reads, v-herd.app's included ([Shepherd's guide](https://mvysny.github.io/shepherd-traefik/user/prepare-your-repo.html)): `.env` copies the runtime jars into `target/dependency/`, and the `Procfile` starts `Main` on them and the project's jar.

## Conventions

- **Java 21 through `maven.compiler.release`.** The README promises "Requires Java 21+", so the release stays 21 whatever JDK builds it.
- **Logging: SLF4J into `slf4j-simple`**, levels in `src/main/resources/simplelogger.properties`; quiet a chatty library with its own logger line, not the root level.
- **Nullability is annotated** with JetBrains `@NotNull` / `@Nullable` on public signatures.
- **No custom frontend files under `src/main/frontend/`**, not even `index.html`: the build then reuses Vaadin's pre-built production bundle and never runs npm or fetches Node.

## Commands

- `./mvnw -C test` — the browserless tests; no browser, no server.
- `./mvnw -C package` — the tests, then `target/vaadin-boot-example-maven-1.0-SNAPSHOT-zip.zip` and `.tar.gz`; unpack one and run `bin/app`.
- `./mvnw -C compile exec:java` — dev mode on http://localhost:8080; running `Main` from the IDE does the same.
- `design/verify_design_tripwires.sh` — the doc-layer checks.
- CI (`.github/workflows/maven.yml`, on push and pull request): `./mvnw -C -B -e -V clean install` on JDK 21 and 25, and the doc-layer checks in a job of their own.

## Skills this project follows

- **Vaadin Boot app:** a plain `main()` boots Vaadin, no Spring or DI, static files under `webapp/`; the `vaadin-boot-app` skill has the rules.
- **Browserless tests:** Karibu-Testing on JUnit 5 — routes discovered once, a fresh `MockVaadin` per test, never a started Tomcat; the `karibu-testing` skill has the API.
- **Component-oriented:** a view is a self-sufficient component that calls its services directly, no MVP layers; the `cop` skill has the rules.

## Maintenance of this file

Loaded every turn; cap 34 KB. Over it, in this order:
delete what has no home — status, history, class lists, what the code already says; trim
each line to its fact plus one clause and send the explanation home — why →
`design/decisions.md`, how across symbols → `design/architecture.md`, how in one symbol →
its doc comment, what upstream does → `design/research.md`; only then a module's own
`AGENTS.md`, peripheral modules first, never the core. Never paraphrase a lazy entry into a
line here. `design/verify_design_tripwires.sh` checks the cap and the cites.
