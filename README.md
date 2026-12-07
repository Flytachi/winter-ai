# flytachi/winter-ai

Guides for AI assistants (Claude Code, Codex, Cursor) writing applications on
[Winter](https://winterframe.net): where things go, which package does what, how the code
is written. Without them an assistant guesses — and writes as it would in another
framework.

The package is text only, no PHP code. It goes in `require-dev`: needed while developing,
left out of a production image (`composer install --no-dev`).

```bash
composer require --dev flytachi/winter-ai
```

## What is inside

| File | About |
| --- | --- |
| `architecture.md` | where things go and how classes are named |
| `knowledge-base.md` | what the kernel, the packages, the components and the SDKs already do |

## Connecting it to a project

An assistant reads by itself only a file in the project's root: `AGENTS.md` (Codex,
Cursor) or `CLAUDE.md` (Claude Code). It does not look into `vendor/`. So the project's
root needs a short `AGENTS.md` pointing at the package's guides, and `CLAUDE.md` — a link
to it:

```markdown
# AGENTS.md

A project on the Winter framework (`flytachi/winter-kernel`).

## Read before a task

| File | When |
| --- | --- |
| `vendor/flytachi/winter-ai/architecture.md` | always: where things go and how classes are named |
| `vendor/flytachi/winter-ai/knowledge-base.md` | before writing infrastructure: what already exists |

## This project

- Namespace: `Main\` → `main/` (`composer.json`).
- Entry point: `bootstrap.php` — only extend it, never rewrite it.
```

```bash
ln -s AGENTS.md CLAUDE.md
```

The project's own specifics go into its `AGENTS.md`: the package's guides are the same for
every Winter project.

## Versions

The guides describe the current versions of the Winter packages. What is newer than some
version is marked in the text ("since kernel 4.8.1"). With a kernel older than 4.7 the
package does not install (`conflict`).
