# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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

[Unreleased]: https://github.com/flytachi/winter-ai/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/flytachi/winter-ai/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/flytachi/winter-ai/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/flytachi/winter-ai/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/flytachi/winter-ai/releases/tag/v1.0.0
