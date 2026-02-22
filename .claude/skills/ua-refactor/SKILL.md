---
name: ua-refactor
description: >-
  Refactors a single PHP class or method to Utilitarian Architecture style. Activates
  when the user pastes code and asks to refactor it, convert it to UA, or migrate it
  to use Commands/Queries/Actions. For single file or method refactoring only.
  For whole-project or fat-controller analysis involving multiple files, use the
  @ua-architect agent instead.
---

# UA Refactor

Refactor a single class or method to Utilitarian Architecture style.

## When to Use This Skill vs @ua-architect

| Situation | Use |
|-----------|-----|
| Single class or method to refactor | This skill (`ua-refactor`) |
| Fat controller with multiple actions | `@ua-architect` (needs to analyze routes, models, dependencies) |
| Cross-file analysis (what calls what) | `@ua-architect` |
| Design new feature from scratch | `@ua-architect` |

## Process

1. **Check the index** — look for `.claude/ua-index/_domains.md`
2. Read or receive the code from the user
3. Identify what the code does (reads, writes, or orchestrates)
4. **Look up the domain** in the index — check what already exists
5. Propose a refactoring plan with new class names
6. Ask for confirmation if the decomposition is non-obvious
7. Generate the refactored code
8. **Update the index** — add new entries for created classes

## Index Check

At the start, check if `.claude/ua-index/_domains.md` exists:

**If missing:**
```
⚠️  UA index not found. Run `/ua-index` to enable reuse detection
(I won't know what Commands/Queries already exist in the project).
Proceeding with structural refactoring only.
```

**If found:**
- Detect the relevant domain(s) from the code being refactored
- Load `.claude/ua-index/{Domain}.md`
- Before proposing new classes, check the index:
  - **Already exists?** — "This operation already exists as `{ClassName}`, reuse it instead of creating a new one"
  - **Partial match?** — "Found `{ClassName}` which does X — consider extending or calling it"
  - **Cross-domain?** — if the code touches multiple domains, load all relevant domain files

## Analysis Questions

For each logical unit in the provided code, determine:
- **Does it write state?** → Command
- **Does it only read?** → Query
- **Does it orchestrate multiple operations or have complex logic?** → Action
- **Is there a single operation?** → Use Command/Query directly, no Action wrapper

## Refactoring Patterns

### Fat Method → Command + (optional) Action

**Before:**
```php
public function store(Request $request)
{
    $user = auth()->user();
    $order = Order::create([
        'user_id' => $user->id,
        'items' => $request->items,
    ]);
    Mail::to($user)->send(new OrderConfirmation($order));
    return response()->json($order, 201);
}
```

**After:**
```php
// app/Commands/Order/CreateOrderCommand.php
class CreateOrderCommand extends Command
{
    public function __construct(
        private readonly int $userId,
        private readonly array $items,
    ) {}

    protected function boot(/* OrderRepository $repo */): void
    {
        // inject dependencies
    }

    public function execute(): Order
    {
        return Order::create(['user_id' => $this->userId, 'items' => $this->items]);
    }
}

// app/Actions/Order/PlaceOrderAction.php (only if mail + create = multi-step workflow)
class PlaceOrderAction extends Action
{
    public function __construct(
        private readonly int $userId,
        private readonly array $items,
    ) {}

    protected function boot(Mailer $mail): void
    {
        $this->mail = $mail;
    }

    public function execute(): Order
    {
        $order = CreateOrderCommand::make(userId: $this->userId, items: $this->items)->dispatch();
        $this->mail->to($order->user)->send(new OrderConfirmation($order));
        return $order;
    }
}

// Controller (transport only)
public function store(Request $request): JsonResponse
{
    $order = PlaceOrderAction::make(
        userId: auth()->id(),
        items: $request->validated('items'),
    )->run();

    return response()->json($order, 201);
}
```

### Service Method → Query

**Before:**
```php
class OrderService
{
    public function getUserOrders(int $userId, string $status = 'all'): Collection
    {
        return Order::where('user_id', $userId)
            ->when($status !== 'all', fn($q) => $q->where('status', $status))
            ->with('items')
            ->get();
    }
}
```

**After:**
```php
// app/Queries/Order/GetUserOrdersQuery.php
class GetUserOrdersQuery extends Query
{
    public function __construct(
        private readonly int $userId,
        private readonly ?string $status = null,
    ) {}

    public function execute(): Collection
    {
        return Order::where('user_id', $this->userId)
            ->when($this->status, fn($q) => $q->where('status', $this->status))
            ->with('items')
            ->get();
    }
}

// Usage
$orders = GetUserOrdersQuery::make(userId: $userId, status: 'paid')->dispatch();
```

## Output Format

```
## Refactoring Plan

**What I found:** {brief description of current code responsibilities}

**Decomposition:**
- {ClassName} (Command/Query/Action) — {one-line rationale}
- {ClassName} (Command/Query/Action) — {one-line rationale}

---

## Generated Code

### {FilePath}
{complete file content}

### {FilePath}
{complete file content}

---

## Usage Example
{how to call the new code from a controller or action}
```

## Rules to Follow

- Two-Phase Initialization in every generated class
- `declare(strict_types=1)` in every file
- Readonly constructor parameters
- Explicit return types on all methods
- Action only when multiple operations or non-trivial logic
- Never wrap single Command/Query in Action
