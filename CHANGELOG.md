# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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

[Unreleased]: https://github.com/flytachi/winter-ai/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/flytachi/winter-ai/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/flytachi/winter-ai/releases/tag/v1.0.0
