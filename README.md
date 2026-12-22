# Winter AI

[![Latest Version on Packagist](https://img.shields.io/packagist/v/flytachi/winter-ai.svg)](https://packagist.org/packages/flytachi/winter-ai)
[![Winter kernel](https://img.shields.io/badge/winter--kernel-%E2%89%A54.7-4f8cc9.svg)](https://packagist.org/packages/flytachi/winter-kernel)
[![Docs](https://img.shields.io/badge/docs-winterframe.net-4f8cc9.svg)](https://winterframe.net/en/docs/4.x/introduction)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-CLAUDE.md-d97757.svg)](#connecting-it-to-a-project)
[![Codex · Cursor](https://img.shields.io/badge/Codex%20%C2%B7%20Cursor-AGENTS.md-555.svg)](#connecting-it-to-a-project)
[![License](https://img.shields.io/badge/license-MIT-brightgreen.svg)](LICENSE)

### Guides for AI assistants — Claude Code, Codex, Cursor — writing applications on [Winter](https://winterframe.net).

An assistant asked to "study the framework" reads whatever files it happens to open and
fills the gaps with habits from other frameworks: its own folders, its own connection
pool, its own scheduler. These guides tell it, before it starts, how a Winter project is
laid out and what already exists — so it uses the framework instead of rewriting it.

The package is text only: Markdown, no PHP code. It goes in `require-dev` — needed while
developing, left out of a production image (`composer install --no-dev`).

```bash
composer require --dev flytachi/winter-ai
```

## What is inside

| File | What it tells the assistant |
| --- | --- |
| [`INDEX.md`](INDEX.md) | **the entry point:** which guides are required, which apply when, and the rules that always hold |
| [`base/architecture.md`](base/architecture.md) | where things go: the folders, how classes are named, and the layouts — by layer, by feature, modules, roots per client |
| [`base/knowledge-base.md`](base/knowledge-base.md) | what already exists — in the kernel, in the packages, in components and SDKs — and in which order to recommend it |
| [`base/conventions.md`](base/conventions.md) | how the code is written: a reference CRUD (entity → repository → request → service → controller), camelCase and snake_case, a thin controller, responses (`JsonSerializable`, `Dto/`), entities, services, errors, configs |
| [`base/code-style.md`](base/code-style.md) | how the code is formatted: comments, attributes, wrapping of calls and arrays |
| [`database/queries.md`](database/queries.md) | how queries are built: parameters, optional filters, results into a `Dto`, subqueries and CTEs, a heavy report in one pass per table, `cte()` for a source without a table |

`base/` is the reference, read always. Other folders hold detailed material on single
topics; the assistant reads them when `INDEX.md` or a guide from `base/` links to them.

## Connecting it to a project

An assistant reads by itself only a file in the project's root: `AGENTS.md` (Codex,
Cursor and most others) or `CLAUDE.md` (Claude Code). It does not look into `vendor/` on
its own. So the project's root gets a short `AGENTS.md` that makes it read `INDEX.md`, and
`CLAUDE.md` — a link to it, so both read the same text. `INDEX.md` decides the rest: the
project's file does not change when guides are added.

```markdown
# AGENTS.md

@vendor/flytachi/winter-ai/INDEX.md

Before any task, read `vendor/flytachi/winter-ai/INDEX.md` and every guide it marks as
required. It says how this framework is used here and which rules always hold.

## This project

- Namespace: `Main\` → `main/` (`composer.json`).
- Entry point: `bootstrap.php` — only extend it, never rewrite it.
- Console: `./call` (`./call help` — the list of commands).
```

```bash
ln -s AGENTS.md CLAUDE.md
```

Two lines do the same job for different assistants:

- `@vendor/flytachi/winter-ai/INDEX.md` — an import: **Claude Code** loads the file into
  every conversation by itself, without the model having to decide to;
- "Before any task, read …" — the instruction **Codex, Cursor** and the others follow; for
  them the `@` line is a plain path.

The project's own specifics — its namespaces, its modules, its decisions — go into its
`AGENTS.md`, under "This project": the package's guides are the same for every Winter
project, and where the two disagree, the project wins. `composer update` brings new
versions of the guides; the project's `AGENTS.md` keeps pointing at them.

## Versions

The guides describe the current versions of the Winter packages; what is newer than some
version is marked in the text ("since kernel 4.8.1"). With a kernel older than 4.7 the
package does not install (`conflict`).

## License

MIT — see [LICENSE](LICENSE).
