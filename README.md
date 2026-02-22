# utilitarian-ai

> Claude Code Skills and Agent for [Utilitarian Architecture](https://github.com/utilitarian-dev/architecture) — the Laravel pattern for Commands, Queries, and Actions.

Generate, review, refactor, and analyze UA code directly from your Claude Code chat.

---

## What This Is

A set of Claude Code **Skills** and an **Agent** that bring UA-awareness into your development workflow:

- **Generate** Commands, Queries, Actions, DTOs, and ValueObjects with correct structure
- **Review** code for UA compliance — Two-Phase Initialization, naming, responsibilities
- **Refactor** existing classes and methods to UA style
- **Explain** concepts and answer "when to use X vs Y" questions
- **Index** your project's operations for context-aware suggestions
- **Analyze** complex controllers and features with the `@ua-architect` agent

---

## Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/claude-code) installed and configured
- A Laravel project using [Utilitarian Architecture](https://github.com/utilitarian-dev/architecture)
- [utilitarian-laravel-toolkit](https://github.com/utilitarian-dev/utilitarian-laravel-toolkit) installed in your Laravel app

---

## Installation

Clone this repository and copy the `.claude/` directory into your Laravel project root:

```bash
git clone https://github.com/utilitarian-dev/utilitarian-ai.git
cp -r utilitarian-ai/.claude /path/to/your-laravel-project/
```

**If your project already has a `.claude/` directory**, merge the subdirectories individually:

```bash
cp -r utilitarian-ai/.claude/skills  /path/to/your-project/.claude/
cp -r utilitarian-ai/.claude/agents  /path/to/your-project/.claude/
cp -r utilitarian-ai/.claude/context /path/to/your-project/.claude/
```

Then open Claude Code in your Laravel project — the skills and agent are ready to use.

---

## Skills

Skills activate automatically based on what you type in Claude Code. No slash commands needed.

| Skill | Activates when you say... | What it does |
|-------|--------------------------|--------------|
| `ua-generate` | "create command", "new query", "generate action" | Generates a UA component with correct structure and Two-Phase Initialization |
| `ua-review` | "review this", "check my command", "does this follow UA" | Reviews PHP code for UA compliance with a structured checklist |
| `ua-refactor` | "refactor this", "convert to UA", "migrate this service" | Refactors a single class or method to UA style |
| `ua-explain` | "what is", "explain", "when to use", "difference between" | Explains UA concepts with focused code examples |
| `ua-index` | "build index", "update index", `/ua-index` | Builds or updates the project operations index |

### Examples

```
Create a command to publish a blog post with notification
```

```
Review this action for UA compliance: [paste code]
```

```
What's the difference between a Command and an Action?
```

```
Refactor this service method to UA style: [paste code]
```

```
/ua-index
```

---

## Agent

The `@ua-architect` agent handles complex, multi-file architectural work that requires reading
multiple files and understanding cross-class dependencies:

```
@ua-architect analyze this fat controller and design the UA structure
```

Use `@ua-architect` for:

- Refactoring fat controllers with multiple actions
- Designing a new feature from scratch with full UA decomposition
- Cross-codebase architectural audits
- Non-obvious Command vs Action decisions

> For single-file work (one class, one method), use the Skills above — they are faster
> and don't require a full project scan.

---

## Project Index

Skills and `@ua-architect` work best with an index of your existing operations.
Build it once after installing, then update it as you add new classes:

```
/ua-index
```

The index lives at `.claude/ua-index/` in your project and enables:

- **Duplicate detection** — warns before generating a class that already exists
- **Reuse suggestions** — "this query already exists, use it instead"
- **Context-aware review** — "this Action wraps a single Command — that's an anti-pattern"

---

## Related Projects

| Project | Purpose |
|---------|---------|
| [utilitarian-architecture](https://github.com/utilitarian-dev/architecture) | UA documentation: Manifesto, Chapters, Laravel guides |
| [utilitarian-laravel-toolkit](https://github.com/utilitarian-dev/utilitarian-laravel-toolkit) | Laravel package: base classes, buses, middleware |

---

## License

Apache 2.0 — see [LICENSE](LICENSE).
