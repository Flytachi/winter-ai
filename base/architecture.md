# Architecture: where things go

How folders are laid out in a Winter project and how classes are named. Placement only;
how the code itself is written — `conventions.md`, how it is formatted — `code-style.md`.

In the examples the project's namespace is `Main\` → the folder `main/` (`composer.json`,
`autoload.psr-4`). A project may have its own — check its `composer.json`.

The tree, the rules and the folders below are the default layout — by layer. A project may
be laid out by feature, split into modules, or have roots per client: see
[Layouts](#layouts).

## The tree

```
project/
├── bootstrap.php              ← entry point: static, the developer only extends it
└── main/
    ├── Cmd/                   ← console commands
    ├── Config/                ← every config: DB, Redis, #[Configuration], #[Bean], …Configurer
    ├── Controllers/           ← HTTP controllers, by meaning; 1–2 middlewares
    ├── Dto/                   ← enums, helper objects, contexts
    ├── Entities/              ← entities (tables)
    ├── Exceptions/            ← custom errors
    ├── Middlewares/           ← middlewares, when there are 3 or more
    ├── Repositories/          ← repositories (DB) and Redis stores
    ├── Requests/              ← incoming parameters
    ├── Responses/             ← outgoing: responses and views
    ├── Services/              ← business logic — a free zone
    ├── Threads/               ← processes, daemons, scheduled tasks; Sockets/ for WebSockets
    └── Utils/                 ← portable global helpers, when there are many
```

Folders are created when they are needed: no empty ones in advance.

## General rules

1. **The meaning picks the folder, not the URL.** They usually match, but an endpoint that
   is about orders goes in `Orders/` even if its path is different (`/order/test`).
2. **Shared goes in the folder's root, specific goes in a subfolder.** A class used by many
   or inherited from (`Requests/ListRequest`, `Dto/PageDto`) sits in the root of its
   folder. A class of one area sits in that area's subfolder (`Requests/Orders/…`).
3. **A subfolder appears when one area has more than two classes.** 1–2 classes — flat;
   more — a folder by meaning (`Entities/Storage/`).
4. **The subfolder is plural, the class is singular:** `Orders/OrderController`. Inside an
   area's folder a class does not repeat the area's prefix: `Orders/ClientController`, not
   `Orders/OrderClientController`. The exception is the resource's own class:
   `Orders/OrderController`.
5. **Do not invent new top-level folders.** If a class fits none of the folders in the
   tree — ask.
6. **One name for one thing.** Do not add synonyms for existing folders: `Utils/`, not
   `Shared/`, `Support/`, `Helpers/`; `Cmd/`, not `Console/`, `Commands/`; enums go in
   `Dto/`, not `Enums/`; `Middlewares/`, not `Middleware/`.

## Folders

### `Controllers/`

- A plain resource — one class in the root: `Controllers/ProductController.php`.
- A resource with sub-sections — a folder for the resource, holding the resource's own
  controller and one controller per sub-section:

  ```
  Controllers/Orders/
  ├── OrderController.php      ← /orders
  ├── ClientController.php     ← /orders/client
  └── UserController.php       ← /orders/user
  ```
- 1–2 middlewares sit right in `Controllers/` (`Controllers/AuthMiddleware.php`). With
  more than three, all of them move to `main/Middlewares/`.
- Suffixes: `Controller`, `Middleware`.

### `Requests/`

- The incoming parameters of a request. Suffix `Request`, resource first:
  `OrderCreateRequest`.
- If create and update hardly differ — one `OrderRequest`; if they differ a lot —
  separate `OrderCreateRequest`, `OrderUpdateRequest`.
- Shared and base ones (`ListRequest`) — in the root of `Requests/`.

### `Dto/`

- Enums, helper objects, contexts.
- **No `Dto` suffix:** `OrderDetail`, `OrderStatus` (an enum), `OrderClientList`. The
  `Dto` suffix only when the name clashes with an entity (`Entities/Order` →
  `Dto/OrderDto`).
- A subfolder when one area has several such classes (`Dto/Orders/`).
- Shared ones (`PageDto`) — in the root of `Dto/`.

### `Responses/`

- Outgoing responses: suffixes `Response`, `View` (`OrderResponse`, `OrderView`).
- Usually 1–2 classes, flat.

### `Entities/`

- Entities without a suffix: `Order`, `Product`.
- Ideally flat. More than two entities of one area — a folder for the area:
  `Entities/Storage/{Item, ItemBatch, ItemReserve}`.

### `Repositories/`

- Mirrors `Entities/`, folders included: `Entities/Storage/Item` →
  `Repositories/Storage/ItemRepository`.
- Suffix `Repository`.
- Redis stores go here too.
- Several databases (rare): `Repositories/{Master,Slave}/…`, the class
  `{Object}SlaveRepository` (`Repositories/Slave/OrderSlaveRepository`).

### `Services/`

- **A free zone:** the layout may be followed or not. The `Service` suffix is preferred,
  not required.
- Separate business operations — separate services (`CheckoutService`,
  `OrderExportService`).
- `OrderService` usually also takes the CRUD of the `Order` entity.
- A helper that belongs to the business logic goes here. Frequent global helpers, when
  there are many, go in `Utils/`.

### `Threads/`

- Processes, daemons, scheduled tasks; WebSockets in `Threads/Sockets/`.
- Ideally flat; a folder only when one area has several classes.
- Suffixes: `Process`, `Daemon`, `Socket`.

### `Config/`

- All configs in one folder: databases (`…DbConfig`), Redis (`…RedisConfig`),
  `#[Configuration]` classes with `#[Bean]`, `…Configurer`.

### `Cmd/`, `Exceptions/`, `Utils/`

- `Cmd/` — the project's own console commands. A command is run by its class, dots for
  backslashes: `./call sc main.cmd.reindex` → `Main\Cmd\Reindex`.
- In a large project the commands may move to a root folder `cmd/` with a namespace of its
  own, `"Cmd\\": "cmd/"` — shorter to type: `./call sc cmd.reindex`. The developer decides.
- `Exceptions/` — custom exceptions; flat or in folders, both are fine.
- `Utils/` — portable global helpers, when there are many.

### `bootstrap.php`

The entry point in the project's root. Static: the developer only extends it, never
rewrites it.

## Names at a glance

| What | Folder | Suffix | Example |
| --- | --- | --- | --- |
| HTTP controller | `Controllers/` | `Controller` | `Orders/ClientController` |
| Middleware | `Controllers/` (1–2), `Middlewares/` (3+) | `Middleware` | `AuthMiddleware` |
| Incoming parameters | `Requests/` | `Request` | `OrderCreateRequest` |
| Helper object, enum | `Dto/` | — (`Dto` on a clash with an entity) | `OrderStatus` |
| Response | `Responses/` | `Response`, `View` | `OrderView` |
| Entity | `Entities/` | — | `Order` |
| Repository | `Repositories/` | `Repository` | `OrderRepository` |
| Service | `Services/` | `Service` (preferred) | `CheckoutService` |
| Process, daemon | `Threads/` | `Process`, `Daemon` | `OrderSyncProcess` |
| WebSocket | `Threads/Sockets/` | `Socket` | `ChatSocket` |
| Config | `Config/` | `DbConfig`, `RedisConfig`, `Configurer` | `MainDbConfig` |
| Console command | `Cmd/` | — | |

## Layouts

As in Java Spring and ASP.NET Core, a project is laid out **by layer** or **by feature**,
and a large one is split **into modules**; on top of any of them, a project serving several
clients may have **a root per client**.

**The developer chooses the layout.** The assistant reads it from the code already there
and follows it; with no code yet, it asks. One layout per project, never mixed — a module
may have its own inside. The assistant does not change the layout by itself: if it thinks
the project has outgrown it, it proposes and asks.

### By layer — the default

The tree at the top of this guide: `main/Controllers/`, `main/Services/`,
`main/Repositories/`…

### By feature

One folder per feature, holding everything of it:

```
main/
├── Order/                     ← few classes: flat
│   ├── Order.php              ← the entity
│   ├── OrderRepository.php
│   ├── OrderService.php
│   ├── OrderController.php
│   └── OrderCreateRequest.php
├── Client/                    ← many classes: layers inside
│   ├── Controllers/
│   ├── Services/
│   ├── Repositories/
│   └── Entities/
├── Config/
└── Utils/
```

- Few classes — flat. Many — the same layer folders inside as in the layout by layer.
- A feature's folder is singular (`Order/`), as the package `order` in Spring.
- What every feature shares (`Config/`, `Utils/`, `Exceptions/`) — in the root of `main/`.

## A modular project

A large project is split into modules.

### Roots by role

```
project/
├── bootstrap.php
├── main/                      ← the foundation: config, auth, shared base classes, Utils/
│   ├── Config/
│   ├── Auth/
│   └── Utils/
├── module/                    ← business areas, one folder each
│   ├── Sale/
│   │   ├── Controllers/
│   │   ├── Entities/
│   │   ├── Repositories/
│   │   ├── Requests/
│   │   ├── Services/
│   │   └── Dto/
│   ├── Client/
│   └── Expense/               ← a small module may be flat:
│       ├── Expense.php        ←   the entity
│       └── ExpenseRepository.php
├── integration/               ← clients of external APIs
├── reports/                   ← an area important enough to be a root of its own
├── cmd/                       ← console commands, when typing main.cmd.… gets long
└── resources/                 ← templates, static files
```

- **`main/`** — the application's foundation, shared by every module: `Config/`, auth,
  base classes, `Utils/`.
- **`module/`** — business areas, one folder per area.
- **`integration/`** — clients of external APIs (payments, SMS, messengers). One file per
  service; a folder when a service has several classes (`integration/Telegram/`).
- **A root of its own** goes to a part that matters by itself and is clearly bigger than a
  module: reports (`reports/`), audit, auth. The developer decides.
- Each root has its own namespace in `composer.json`:

  ```json
  "autoload": {
      "psr-4": {
          "Main\\": "main/",
          "Module\\": "module/",
          "Integration\\": "integration/",
          "Reports\\": "reports/"
      }
  }
  ```

### Inside a module

- **A module is a "small `main/`":** the same folders and the same rules as a plain
  project (the "Folders" section above). Plural folders (`Controllers/`, `Entities/`,
  `Repositories/`), entities without a suffix.
- A small module (2–3 classes) may be flat: `module/Expense/{Expense, ExpenseRepository}`.
- A module is named after its area, singular: `module/Sale/`, `module/Client/`.

### Links between modules

- **Avoid strong links between modules.** A module may rely on `main/` and
  `integration/`.
- When a module needs another module — through that module's service, not through its
  entities and repositories.
- **Strongly linked modules are merged into one.** If `Sale` keeps reaching into the
  insides of `Payment`, they are one module.

## Roots by client: `api/`, `dash/`, `web/`

When different clients use the application — an external API, an admin dashboard, a
site — each gets a root of its own next to `main/`:

```
project/
├── main/      ← the foundation: entities, repositories, core services, config — and its own controllers
├── api/       ← a specific API (a mobile app, partners): controllers, their DTOs, sometimes services
├── dash/      ← the admin dashboard: the same
└── web/       ← the site: the same
```

- A client's root holds what only that client needs: `Controllers/`, `Requests/`,
  `Responses/`, sometimes `Services/`. The folders are named as in `main/`.
- The foundation — entities, repositories, shared services — the client roots take from
  `main/`; they do not copy it into their own.
- Dependencies go one way: the clients rely on `main/`, `main/` knows nothing of them, and
  the clients know nothing of each other. What two of them need goes into `main/`.
- Not `main/Api/`, but a root with a namespace of its own: `"Api\\": "api/"`,
  `"Dash\\": "dash/"`, `"Web\\": "web/"`.
- `main/` may have controllers of its own too.
