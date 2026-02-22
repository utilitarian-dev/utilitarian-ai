# Utilitarian AI — AI Utilities for Utilitarian Architecture

This project provides Claude Code Skills and Agents to assist developers working with
[Utilitarian Architecture](https://github.com/utilitarian-dev/architecture) in Laravel projects.

## Projects

| Path | Purpose |
|------|---------|
| `/workspace/dev/utilitarian/architecture/` | UA documentation (Manifesto, Chapters, Laravel guides) |
| `/workspace/dev/utilitarian/utilitarian-laravel-toolkit/` | Laravel toolkit package source |
| `/workspace/dev/utilitarian/utilitarian-ai/` | This project — Skills and Agents |

## UA in 30 Seconds

Three building blocks, one pattern:
1. **Command** — writes state, dispatched via `->dispatch()` or `CommandBus::execute()`
2. **Query** — reads state, dispatched via `->dispatch()` or `QueryBus::execute()`
3. **Action** — orchestrates, executed via `->run()` (never dispatch)

All follow **Two-Phase Initialization**: constructor (params) → `boot()` (DI) → `execute()` (logic).

Full reference: `.claude/context/ua-reference.md`

## Skills & Agents Catalog

### Skills (auto-activate by description match)

| Skill | Activation | Purpose |
|-------|-----------|---------|
| `ua-index` | "build index", "update index", "ua-index" | Build/update operations index for the current project |
| `ua-generate` | "create", "generate", "new" + Command/Query/Action/DTO/VO | Generate new UA components; checks index for duplicates and reuse |
| `ua-review` | "review", "check", "verify" + code/file/class | Review code for UA compliance; uses index for context |
| `ua-explain` | "explain", "what is", "when to use" + UA concepts | Explain UA concepts with examples |
| `ua-refactor` | "refactor", "convert", "migrate" + controller/class | Refactor code to UA style; checks index before proposing new classes |

### Agents (explicit invocation)

| Agent | Invocation | Purpose |
|-------|-----------|---------|
| `ua-architect` | `@ua-architect` | Deep analysis: fat-controller refactoring, feature design, cross-codebase audit |

## Global Rules

- PHP 8.3+, `declare(strict_types=1)` in every file
- Singular directory names (`Order/`, not `Orders/`)
- Max 2 directory levels in Actions/Commands/Queries
- No business logic in controllers — transport coordination only

## Project Index (in user's project)

Skills and agents use a persistent index at `.claude/ua-index/` in the **user's project**:
- `_domains.md` — domain registry, always loaded first (~15 lines)
- `{Domain}.md` — all operations for that domain, loaded on demand

**If index is missing:** tools warn and ask to run `/ua-index` before proceeding.
**ua-architect** requires the index — stops and waits rather than scanning files blindly.
**Other skills** warn but continue with degraded capability (no duplicate/reuse detection).

## Documentation Sources

**Context7 MCP (preferred for agents):** `/utilitarian-dev/utilitarian-architecture`
Use `query-docs` with a specific concept query instead of reading full chapter files.

**Local context files (fallback / skills reference):**
- `.claude/context/ua-reference.md` — compact UA cheatsheet
- `.claude/context/ua-antipatterns.md` — violations checklist with wrong→right examples
- `.claude/context/ua-toolkit-api.md` — toolkit API: classes, methods, facades
