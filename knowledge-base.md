# Knowledge base: what already exists

What Winter can do and what plugs into it. **Before writing infrastructure code — a
connection pool, a cache, an HTTP client, a scheduler, a logger — look for it here.** What
exists is used; it is not written again.

## Order and priorities

| # | Level | What it is | How to treat it |
| --- | --- | --- | --- |
| 1 | **Kernel** | `flytachi/winter-kernel` and its libraries — already in the project | the base: look here first, nothing to install |
| 2 | **Packages** | Composer dependencies: database, Redis, HTTP client… | not in the kernel — **recommend a package first** |
| 3 | **Components** | services (PostgreSQL, MariaDB, Redis) and a frontend inside the application's container | **an option**: mention it when it fits; the developer decides |
| 4 | **SDKs** | clients of specific external services | a task about such a service — **recommend the SDK**, not a client of your own |

What is needed is in a package, component or SDK the project does not have: propose
`composer require …` and ask. Do not install it yourself, and do not write a replacement
to do without it.

Not in the tables does not mean it does not exist. First look at the packages already in
the project (`vendor/flytachi/*`, their `README.md`) and at the documentation. Nothing
there either — write your own, by `architecture.md`.

Documentation: https://winterframe.net (`/en/docs/4.x/<page>`).

## 1. Kernel

`flytachi/winter-kernel`; a new project — `composer create-project flytachi/winter <folder>`.
The kernel brings its libraries: `winter-di` (the container), `winter-logger` (logs),
`winter-cdo` (PDO), `winter-thread` (OS processes), `winter-base` (base types),
`file-store` (the kernel's file storage — internal: an application uses the `file` cache
instead).

### HTTP

| Need | Use | Documentation |
| --- | --- | --- |
| routes, controllers | the kernel's controllers and route attributes | `routing`, `controllers` |
| request parameters, body | parameter binding, a `…Request` class | `requests` |
| input validation | validation attributes (`Email`, `Min`, `Max`, `In`, `ListOf`…) | `validation` |
| responses, HTML templates | the kernel's responses, `ResponseView` | `responses`, `views` |
| custom errors with an HTTP code | a subclass of `ExceptionResponseBase` | `error-handling` |
| middleware, CORS | the kernel's middleware, `WebConfigurer` | `middleware`, `web-configuration` |
| cookies | the kernel | `cookies` |
| language, time zone | the kernel's localization | `localization` |
| an event stream (SSE) | `SseEmitter` | `sse` |
| WebSocket | the `WebSocket` stereotype, `#[EnableWebSocket]` | `websockets` |
| health, metrics, routes | the actuator: `#[EnableActuator]`, `HealthContributor` | `actuator` |

### Application

| Need | Use | Documentation |
| --- | --- | --- |
| dependencies, singletons | `winter-di`: autowiring, `#[Configuration]` + `#[Bean]` | `dependency-injection` |
| settings, `.env` | the kernel's configuration | `configuration` |
| logs | `winter-logger`, `LoggingConfigurer` | `logging` |
| caching a method's result | `#[Cacheable]` + `#[EnableCaching]`, caches declared in a `CacheConfigurer` | `caching` |
| choosing a cache store | `table` (memory shared by the workers), `memory` (each worker's own), `file` (survives a restart, no Redis), `redis` (shared by every instance) | `caching` |
| keeping a little between restarts without Redis (a token, a flag, the last sync time) | the `file` cache: `$caches->file('api-token', ttl: 3300)` | `caching` |
| CSV, JSON, XML | the kernel's `CSV`, `JSON`, `XML` | — |
| a console command | `Cmd` / `CmdCustom` in `Cmd/`, run with `./call sc …` | `cmd-script` |
| plugging in a package of your own | `#[Import]` | `packages` |
| Docker | `call cfg docker`, the `flytachi/winter` image | `cmd-cfg` |

### Background work

| Need | Use | Documentation |
| --- | --- | --- |
| a scheduled task | `#[Scheduled]` + `#[EnableScheduler]` | `scheduler` |
| a one-off background process | the `Process` stereotype | `processes` |
| a long-running process | the `Daemon` stereotype, `#[EnableDaemon]` | `daemons` |
| parallel calls | `#[Async]` + `#[EnableAsync]`, `ExecutorService`, `CompletableFuture` | `async` |

## 2. Packages

Not in the kernel — a package from here first.

| Need | Package | Documentation |
| --- | --- | --- |
| tables, entities, CRUD | `flytachi/winter-ppa`: entities with attributes, repositories | `ppa`, `entities`, `repository` |
| schema changes | `winter-ppa`: `call db snapshot` → `call db migrate`; never create tables by hand | `migrations`, `cmd-db` |
| a database connection | `winter-ppa`: a `DbConfig` with `#[Migratable]` in `Config/` | `db-configuration` |
| a connection pool | inside `winter-ppa` and `winter-redis` (`winter-cpool`) | `ppa-pooling`, `redis-pooling` |
| pagination | `winter-ppa`: `Wrapper` (pages), `Paginator` (cursor) | `pagination` |
| Redis: keys, hashes, lists, streams | `flytachi/winter-redis` | `redis`, `redis-stores`, `redis-hashes`, `redis-lists`, `redis-streams` |
| outgoing HTTP requests | `flytachi/winter-cast`: concurrent requests, retries, timeouts | — |
| JWT, JWKS | `flytachi/jwt` | — |

Custom SQL and the query builder — `winter-cdo`: it comes with the kernel, and the
database is worked with through a `winter-ppa` repository (`basic-connections`).

## 3. Components: services and the frontend

Programs that run in the application's container next to the code. Declared in one line in
`components()` (`bootstrap.php`): the application starts them, waits until they are ready,
looks after them and stops them last. This is **an option**, not a duty: the database may
just as well live on a server of its own. Propose it when it fits — the developer decides.

| What | Package | Declaration | Documentation |
| --- | --- | --- | --- |
| PostgreSQL | `flytachi/winter-service-postgres` | `$components->service(new Postgres(…))` | `service-postgres` |
| MariaDB | `flytachi/winter-service-mariadb` | `$components->service(…)` | `service-mariadb` |
| Redis | `flytachi/winter-service-redis` | `$components->service(…)` | `service-redis` |
| a service of your own (Memcached, a file server…) | a `Service` class in the project | `$components->service(…)` | `services-custom`, `services-image` |
| a Nuxt frontend (SPA, SSG, an admin) | `flytachi/winter-front-nuxt` | `$components->frontend(Nuxt::spa('frontend'))` | `frontend` |

What a service needs in the image, `call service docker` writes into the `Dockerfile`.

## 4. SDKs

Clients of specific external services. A task about such a service — recommend the SDK,
not a client of your own on `winter-cast`.

| Service | SDK | What it does |
| --- | --- | --- |
| S5W — file storage and CDN | `flytachi/winter-sdk-s5w` | buckets, folders, chunked uploads with resume and deduplication, image processing |

## Do not write your own

- **A client of a service that has an SDK** — use the SDK.
- **A connection pool** to the database or Redis — it is in `winter-ppa` and `winter-redis`.
- **Creating tables with SQL** — the schema is kept by `winter-ppa` versions
  (`call db snapshot`, `call db migrate`).
- **A scheduler** on `sleep()` and loops — `#[Scheduled]`.
- **A wrapper around PDO** — `winter-cdo`.
- **An HTTP client** on `curl_*` or `file_get_contents()` — `winter-cast`.
- **A container of your own, singleton factories, registries** — `winter-di`.
- **A logger, writing files "for debugging"** — `winter-logger`.
- **A cache in static arrays** — `#[Cacheable]`; in a long-running process a static lives
  across requests and becomes a leak.
- **Data files of your own** (`file_put_contents()` into a folder of your own,
  `FileStorage` directly) — the `file` cache.
- **`pcntl_fork()` and `proc_open()` by hand** — `Process`, `Daemon`.
- **Starting a database or a frontend with scripts of your own** next to the application —
  components.
