# Winter AI — the entry point

You are working on a project on the Winter framework (`flytachi/winter-kernel`). Every task
starts from this file: what to read always, what to read when it applies, and the rules
that hold at all times.

The guides are next to this file, in `vendor/flytachi/winter-ai/`:

- `base/` — the reference: the core, read always;
- other folders — detailed material and examples on single topics. They are read when this
  index or a guide from `base/` links to them.

## Required — before any task

| Guide | About |
| --- | --- |
| `base/architecture.md` | where things go in a project and how classes are named |
| `base/knowledge-base.md` | what already exists in the kernel, packages, components and SDKs — and what to recommend first |
| `base/conventions.md` | how the code is written: a reference CRUD, names, controllers, responses, entities, services, errors, wiring |
| `base/code-style.md` | how the code is formatted: comments, attributes, wrapping of calls and arrays |

## When it applies

| Guide | Read it when |
| --- | --- |
| `database/queries.md` | you write a query beyond `findById`/`findBy`: a join, aggregates, a subquery, a CTE, a report |

## Rules that always hold

1. **The project comes before the guides.** The guides are the author's usual patterns and
   examples, not the only right way. If the project's `AGENTS.md` or its code does it
   otherwise, the project is right: it holds the project's own decisions. The examples show
   the shape and do not cover every case — load, locking, edge cases are decided for the
   task at hand, with the developer.
2. **Ask, do not invent.** A new folder, a new pattern, a choice between two ways, anything
   that is in neither the guides nor the project's code — stop and ask, one question at a
   time, with your recommendation.
3. **Do not rewrite what exists.** The kernel first, then packages, components and SDKs
   (`base/knowledge-base.md`).
4. **Do not install packages yourself.** A package is needed — propose `composer require …`,
   say why, and ask.
5. **The database schema only through entities.** Changed an entity — `call db snapshot`;
   do not create tables with SQL, do not edit an applied version.
6. **Change only what the task needs.** No refactoring, renaming or reformatting along the
   way in code the task does not touch. Noticed a problem or a good improvement nearby —
   propose it in words; do not make it unasked.
