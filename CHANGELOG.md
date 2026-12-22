# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **No comma after the last element of an array** on several lines either
  (`base/code-style.md`), as after the last argument or parameter since 1.5.0. Every
  example in `base/` and `database/` follows it. An example in `base/conventions.md` that
  passed an array and a condition on one line is wrapped by the rule of 1.5.0.

## [1.5.0] — 2026-12-22

### Added

- **A reference CRUD** — the first section of `base/conventions.md`: one whole example, a
  product, in five files (entity, repository, request, service, controller), each with why
  it is so and a link to the section in detail, and what the API answers — `201`, `200`
  with `{meta, data}`, `422`, `404`, `409`, `204`. Deleting a product that orders refer to
  is a rule of the service (`mustHaveNoOrders()`, `409`), not a `500` from the foreign key.
- **Wrapping** in `base/code-style.md`: two or more parameters with attributes — each on
  its own line, `): ResponseEntity {` on the closing line; a call with an array and another
  argument (`update([...], Qb::eq(...))`) — each argument on its own line.

### Changed

- **No comma after the last argument or parameter** of a list on several lines
  (`base/code-style.md`); an array keeps it. Every example in `base/` and `database/`
  follows it.

## [1.4.0] — 2026-12-22

### Added

- **Responses** in `base/conventions.md`, continued: the response code for each action
  (`ok()`, `created()`, `noContent()`, `accepted()`), the object returned whole and read
  anew after a write, no `Location` header; errors in the response — `422` from the kernel,
  `404` with `NotFoundException`, `409` with `ClientError`; lists page by page through
  `Wrapper::paginator` as `{meta, data}`, a plain array only for what will not grow; dates
  in ISO 8601 — in `jsonSerialize()`, in a `Dto` factory, with a property hook in a `Dto`
  filled by a query.
- **Entities and repositories** in `base/conventions.md`, continued: a whole entity — the
  order of the properties, `id` left `null` for the database, a default value on the
  property and `#[DefaultVal]` only for a database expression, a date the database sets; an
  enum in a column as a string (`->value`) with `#[CheckEnum]`; money as `Decimal` and a
  string; the repository — `#[Singleton]` (safe, ppa keeps a query's state per coroutine),
  `@extends Repository<X>`, the table in the plural, no properties holding query data; a
  simple query in the service, a frequent or complex one as a method of the repository.
- **Services** in `base/conventions.md`, continued: the service class — `#[Singleton]`, no
  properties holding request data, no knowledge of HTTP; another service's data and actions
  through that service, not its repository, dependencies one way; a rule as a private method
  named after it (`mustBeNew()`), throwing `ClientError`; a transaction — opened by the
  scenario method, no nesting, covering the repositories of the same database config,
  checks before and the reading after, nothing long inside; a note that a transaction alone
  does not stop a parallel request.
- **`database/queries.md`** — a new guide, listed in `INDEX.md` under "When it applies": how
  a query is built with the ppa builder. Values only as parameters (`Qb`, `binding()` with
  `CDOBind`); optional filters as `null` inside `Qb::and`; a set of fields into a class from
  `Dto/`, quoted camelCase names, a zero of money with its type; subqueries and CTEs on an
  object of their own, not on the injected singleton; a heavy report — one CTE per source,
  each table read once, joined with `LEFT JOIN`, instead of a subquery per row;
  `MainDbConfig::cte()` for a quick test and for a source without a table
  (`generate_series`, `VALUES`), the repository for a query that stays; a query for one
  database marked in its comment.

### Changed

- The examples of `Product::jsonSerialize()` and `OrderListItem` give `createdAt` in
  ISO 8601.

## [1.3.0] — 2026-12-21

### Added

- **Requests and validation** in `base/conventions.md`: the request class (a `readonly`
  class when every field is `readonly`); a field without `?` and without a default is
  already required, so no `#[Required]` on it; one request for create and update; an action
  gets its own small request; the filters of a list as a `#[RequestQuery, Valid]` request,
  with `Qb::and` skipping the filters not given; a nested object, validated without
  `#[Valid]`, with a cross-field `#[Assert]`; `#[ListOf]` with `@param list<…>`, the
  elements checked before the list; `#[Assert]` methods referenced as
  `self::class . '::method'`; the border — the request checks the shape, the service checks
  the database.

### Changed

- The `#[Required]` on a non-nullable field without a default is gone from the examples in
  `base/conventions.md` and `base/code-style.md`: such a field is required as it is.

## [1.2.0] — 2026-12-10

### Added

- **`base/conventions.md`** — how code is written in a Winter project, by the author's
  reference code: camelCase in code and snake_case at the database, with the border in the
  service; a thin controller, one line per action; responses — `JsonSerializable` on the
  entity for another shape of the same entity, a class in `Dto/` for a set of data of its
  own (filled by a query or assembled with `from()`); a default value on an entity only when
  it is real; foreign keys with `#[ForeignRepo]`; `find()` / `get()`, create through the
  entity, update through the model or with an array of the changed columns; errors thrown by
  the service, the response built by the kernel; `#[Autowired]` and the names of injected
  properties; a simple DB / Redis config and how to extend it.
- **`base/code-style.md`** — how code is formatted: no `strict_types`; comments only for
  what the code does not show, annotations kept, the element type of a collection always
  written; attributes on their own lines; wrapping of calls by meaning and length; arrays.
- Both guides are required in `INDEX.md`.

### Changed

- **`INDEX.md`, rule 1** — the guides are the author's usual patterns, not the only right
  way: the project's own code and decisions come first, and the examples do not cover load,
  locking or edge cases — those are decided for the task, with the developer.

## [1.1.0] — 2026-12-09

### Added

- **`architecture.md`: layouts, as in Java Spring and ASP.NET Core** — by layer (the
  default), by feature (one folder per feature, flat while it has few classes, layer folders
  inside when it has many), modules; and roots per client (`api/`, `dash/`, `web/`): the
  controllers, DTOs and sometimes services of one client next to `main/`, relying on it,
  knowing nothing of each other. The developer chooses the layout; the assistant reads it
  from the code and follows it, and asks when there is none yet.

### Changed

- **`architecture.md`: `Resp/` is `Responses/`** — a full word, plural, as every other folder
  (`Controllers/`, `Requests/`, `Repositories/`).

## [1.0.0] — 2026-12-09

### Added

- **`INDEX.md`** — the entry point a project's `AGENTS.md` / `CLAUDE.md` makes the assistant
  read: the guides required before any task, the ones that apply when, and six rules that
  always hold (the project comes before the guides; ask, do not invent; do not rewrite what
  exists; do not install packages yourself; the schema only through entities; change only
  what the task needs, propose the rest).
- **`base/architecture.md`** — where things go in a Winter project: the folders under `main/`
  and what each holds, the general rules (meaning over URL, shared in a folder's root,
  a subfolder past two classes, one name for one thing), a table of names and suffixes,
  and a modular project — roots by role (`main/`, `module/`, `integration/`, a root for an
  important area, `cmd/`), the inside of a module, the links between modules.
- **`base/knowledge-base.md`** — what already exists, in the order to look for it and to
  recommend it: the kernel, packages, components (services and the frontend), SDKs; what
  to use for each need, with its documentation page; what not to write on your own.

[Unreleased]: https://github.com/flytachi/winter-ai/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/flytachi/winter-ai/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/flytachi/winter-ai/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/flytachi/winter-ai/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/flytachi/winter-ai/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/flytachi/winter-ai/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/flytachi/winter-ai/releases/tag/v1.0.0
