---
name: ua-review
description: >-
  Reviews PHP code for Utilitarian Architecture compliance. Activates when the user
  wants to review, check, verify, audit, or get feedback on code written for
  Utilitarian Architecture; when they share a file path or paste code and ask if
  it follows UA; or when they mention "code review", "UA compliance", "check my command",
  "review my action", "does this follow UA".
---

# UA Review

Perform a structured review of PHP code for Utilitarian Architecture compliance.

## Process

1. **Check the index** — look for `.claude/ua-index/_domains.md`
2. Read the file (if a path is provided) or use the code from the conversation
3. Identify the component type (Command / Query / Action / other)
4. Run through the checklist below
5. Output a structured report

## Index Check

At the start, check if `.claude/ua-index/_domains.md` exists:

**If missing:**
```
⚠️  UA index not found. Run `/ua-index` to enable context-aware review
(duplicate detection, dependency analysis). Proceeding with structural review only.
```

**If found:**
- Detect the domain from the file's namespace or path
- Load `.claude/ua-index/{Domain}.md`
- During review, also check:
  - **Duplicate detection:** is there another operation with the same or very similar name in the index?
  - **Action context:** if reviewing an Action, does it only wrap a single Command/Query that exists in the index? (anti-pattern)
  - **Missing reuse:** if the Action re-implements something that already exists as a separate Command/Query in the index, flag it

## Review Checklist

### CRITICAL — Must Fix

**Two-Phase Initialization:**
- [ ] `boot()` contains ONLY dependency injection (type-hinted services) — no DB calls, no logic
- [ ] `execute()` contains NO `app()`, `resolve()`, `new SomeService()`, or container calls
- [ ] Constructor contains business parameters only (no service injection)

**Responsibility:**
- [ ] Command: only writes state, does NOT fetch data for presentation purposes
- [ ] Query: only reads data, has NO side effects (no writes, no events from `execute()`)
- [ ] Action: orchestrates multiple steps — NOT wrapping a single Command or Query

**Execution method:**
- [ ] Command/Query uses `->dispatch()` or Bus — NOT `->run()`
- [ ] Action uses `->run()` — NOT `->dispatch()`, NOT through any Bus

**Middleware:**
- [ ] No business logic inside middleware (only: auth, transactions, logging, caching, events)

### WARNING — Should Fix

**PHP style:**
- [ ] `declare(strict_types=1)` present (must be first line after `<?php`)
- [ ] All properties are `readonly` in constructor
- [ ] Explicit return types on all methods (including `boot(): void`, `execute(): Type`)
- [ ] Explicit method visibility (`public`, `protected`, `private`)

**Naming:**
- [ ] Class name uses correct suffix (`Command`, `Query`, `Action`)
- [ ] Command verb is imperative (`Create`, `Update`, `Delete`, `Publish`, `Send`)
- [ ] Query starts with `Get` (known entity) or `Find` (search)
- [ ] Action: single verb for one-step, `{Verb}And{Verb}` for multi-step

**Structure:**
- [ ] Namespace matches directory (e.g., `App\Commands\Order` for `app/Commands/Order/`)
- [ ] `extends` correct base class (`Command`, `Query`, `Action` from `Utilitarian\Cqrs\`)
- [ ] Directory is singular (`Order/`, not `Orders/`)

## Output Format

```
**Summary:** PASS / NEEDS WORK / FAIL

**Component:** {detected type and class name}

**Violations:**
- [CRITICAL] {description} → {fix}
- [WARNING] {description} → {fix}

**Positive observations:**
- {what is done correctly}

**Suggested fix:**
{Only show this section if there are CRITICAL violations — provide the corrected key code sections}
```

## Rating Criteria

- **PASS** — no CRITICAL violations, at most 1-2 WARNING
- **NEEDS WORK** — 1-2 CRITICAL violations OR 3+ WARNING violations
- **FAIL** — 3+ CRITICAL violations OR fundamental misuse of the pattern

## Common Patterns to Catch

**DI in execute() (CRITICAL):**
```php
// WRONG
public function execute(): Order {
    $repo = app(OrderRepository::class); // ← flag this
    $repo = resolve(OrderRepository::class); // ← and this
    $service = new NotificationService(); // ← and this
}
```

**Business logic in boot() (CRITICAL):**
```php
// WRONG
protected function boot(OrderRepository $repo): void {
    $this->repo = $repo;
    $this->order = $repo->findOrFail($this->orderId); // ← flag this
    if ($this->order->isPaid()) { ... } // ← and this
}
```

**Useless Action wrapper (CRITICAL):**
```php
// WRONG — Action containing only one Command or Query
public function execute(): User {
    return GetUserQuery::make($this->userId)->dispatch(); // ← single operation, no Action needed
}
```

**Action dispatched (CRITICAL):**
```php
// WRONG
SomeAction::make(...)->dispatch(); // ← Actions use run()
CommandBus::execute(new SomeAction(...)); // ← Actions don't go through Bus
```

**Missing strict_types (WARNING):**
```php
<?php
// ← no declare(strict_types=1) here
namespace App\Commands\Order;
```

**Query with side effects (CRITICAL):**
```php
// WRONG — Query should be read-only
public function execute(): Collection {
    $result = Order::where(...)->get();
    event(new QueryExecuted()); // ← side effect in Query
    Log::info('query ran'); // ← acceptable if via LoggingMiddleware, not here
    return $result;
}
```
