---
name: ua-explain
description: >-
  Explains Utilitarian Architecture concepts, patterns, and rules. Activates when
  the user asks "what is", "explain", "when to use", "why", "how does", "difference between"
  regarding UA concepts: Two-Phase Initialization, Command vs Query vs Action, middleware,
  ValueObject, DTO, StateMachine, directory structure, naming conventions, or any
  "should I use X or Y" question about Utilitarian Architecture.
---

# UA Explain

Answer questions about Utilitarian Architecture concepts clearly and concisely.

## Documentation Source

For questions that go beyond the built-in concept map below, fetch up-to-date examples via Context7 MCP:
- Library ID: `/utilitarian-dev/utilitarian-architecture`
- Query with the specific concept the user asked about (e.g., `"StateMachine transitions"`, `"middleware rules"`)

## Response Rules

- **Maximum 300 words** for the explanation (be concise)
- Always include **1-2 code examples** (short, focused on the concept)
- Answer the actual question — don't explain unrelated concepts
- For "when to use X vs Y" questions, use a decision table

## Concept Map

Use these explanations as starting points, then adapt to the specific question:

### Two-Phase Initialization
Split into: constructor (business params) → `boot()` (DI) → `execute()` (logic).
Why: constructor creates clean value objects; boot() gets called by the Bus/run() via `app()->call()`, enabling testability without service locators; execute() stays pure business logic.

### Command vs Query vs Action

| Concept | Purpose | Execute via |
|---------|---------|-------------|
| Command | Write state (create/update/delete) | `->dispatch()` |
| Query | Read state, no side effects | `->dispatch()` |
| Action | Orchestrate multiple steps + business logic | `->run()` |

Decision rule:
- Single write → Command
- Single read → Query
- Multiple operations OR complex logic OR conditional branching → Action
- Single Command/Query in an Action → **never, use directly**

### When NOT to Use Commands/Queries
Simple CRUD without business rules: use Eloquent directly.
`User::find($id)` is better than `GetUserQuery` when there's no logic to encapsulate.

### Middleware Rules
Middleware is for **infrastructure concerns only**: transactions, authorization, logging, caching, events.
Never put business logic, domain validation, or conditional workflow branching in middleware.

### Directory Structure
Group by domain (`Order/`), not by CRUD. Singular names. Max 2 levels.

```
app/
├── Actions/Order/
├── Commands/Order/
└── Queries/Order/
```

### ValueObject vs Primitive
Use ValueObject when primitive obsession causes bugs — e.g., when an email string flows unchecked through multiple layers. Skip it when primitives work fine. ValueObject validates on creation (fail fast) and guarantees correctness by type.

### Data (DTO) vs Array
Use `Data` class when you need a typed transfer object between layers with explicit property names. Skip when an array or Eloquent model is sufficient.

### StateMachine
For Eloquent models needing state management with optional transition rules. Use `HasStateMachine` trait. Enum implements `canTransitionTo()` for validated transitions.

## Format

Answer the specific question, then show a minimal code example:

```
{Direct answer to the question in 1-3 sentences}

{Decision table or rule list if applicable}

{Code example — minimal, focused on the concept being explained}

{When to skip / trade-offs, if relevant}
```
