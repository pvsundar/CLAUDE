# CLAUDE.md

Project memory and operating instructions for Claude Code working in the
`pvsundar/claude` repository.

## Purpose

This repository (`pvsundar/CLAUDE`) is the root workspace for Claude Code
sessions that coordinate across `sundar`'s GitHub projects. It holds the
canonical session docs that track work in progress, recent history, and the
handoff state between sessions.

## Canonical session documents

These four files must be kept in sync every session. They are the single
source of truth for "what's going on":

| File            | Purpose                                                   |
|-----------------|-----------------------------------------------------------|
| `CLAUDE.md`     | Project memory, conventions, and pointers (this file).    |
| `SESSION-LOG.md`| Append-only history of sessions, one entry per session.   |
| `HANDOFF.md`    | Live state handoff for the *next* session to pick up.     |
| `TASKS.md`      | Rolling task list: open, in-progress, and recently done.  |

### Update protocol

At the start of every session:
1. Read all four files above.
2. Read the referenced handoff under `CLAUDE-SKILLS-AGENTS-MEMORY/memory/context/`
   if one is cited in `HANDOFF.md`.

At the end of every session:
1. Append a dated entry to `SESSION-LOG.md`.
2. Overwrite `HANDOFF.md` with the current live state for the next session.
3. Reconcile `TASKS.md` (move completed items to "Done", add new items).
4. Update `CLAUDE.md` only if conventions, pointers, or scope changed.

## Branch conventions

- Session doc updates go on branches named
  `claude/update-session-docs-<shortid>`.
- Never push directly to `main`. Open a PR only when the user explicitly asks.
- All development and final pushes go to the branch assigned for the session.

## GitHub scope

Claude Code in this repository is restricted to the `pvsundar/claude` repo
via MCP GitHub tools. Other repositories (including
`CLAUDE-SKILLS-AGENTS-MEMORY`) cannot be read or written from this session;
content from them must be supplied by the user as inline context or imported
into this repo first.

## Cross-repo references

Handoff documents from sibling repos may be referenced by path, e.g.:

- `CLAUDE-SKILLS-AGENTS-MEMORY/memory/context/handoff-YYYY-MM-DD-<slug>.md`

When cited, record the reference in `HANDOFF.md` so the next session knows to
request its contents.
