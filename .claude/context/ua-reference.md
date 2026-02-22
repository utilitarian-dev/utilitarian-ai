# Utilitarian Architecture — Compact Reference

## Three Building Blocks

| Type | Suffix | Execution | Base Class | Responsibility |
|------|--------|-----------|------------|----------------|
| Command | `Command` | `->dispatch()` or `CommandBus::execute()` | `Utilitarian\Cqrs\Command` | Write only: create, update, delete |
| Query | `Query` | `->dispatch()` or `QueryBus::execute()` | `Utilitarian\Cqrs\Query` | Read only: fetch, filter, aggregate — no side effects |
| Action | `Action` | `->run()` — never dispatch | `Utilitarian\Cqrs\Action` | Orchestrate Commands/Queries + business logic |

**Critical distinctions:**
- Command/Query → Bus (`dispatch()`). Action → direct (`run()`).
- Action never dispatched through a Bus. Command/Query never called via `run()`.
- Never wrap a single Command or Query in an Action.

---

## Two-Phase Initialization

```php
<?php

declare(strict_types=1);

namespace App\Actions\Order;

use Utilitarian\Cqrs\Action;

class CreateAndNotifyOrderAction extends Action
{
    // Phase 1: Business parameters — immutable, no type-hint for services
    public function __construct(
        private readonly int $userId,
        private readonly array $items,
    ) {}

    // Phase 2: DI phase — called automatically via app()->call() before execute()
    // Inject services here, NOT in constructor, NOT in execute()
    protected function boot(
        OrderRepository $orders,
        NotificationService $notifications,
    ): void {
        $this->orders = $orders;
        $this->notifications = $notifications;
    }

    // Phase 3: Business logic ONLY — no app(), no resolve(), no container calls
    public function execute(): Order
    {
        $order = CreateOrderCommand::make(
            userId: $this->userId,
            items: $this->items,
        )->dispatch();

        $this->notifications->send($order);

        return $order;
    }
}

// Call site
$order = CreateAndNotifyOrderAction::make(userId: 1, items: [...])->run();
```

**Rules:**
- Constructor: business parameters only, readonly properties
- `boot()`: dependency injection only, no business logic
- `execute()`: business logic only, no `app()`, no `resolve()`, no `new Service()`

---

## Decision Table

| Situation | Use |
|-----------|-----|
| Simple CRUD, no business rules | Eloquent directly (`User::find($id)`) |
| Single read operation | Query |
| Single write operation | Command |
| Multiple steps, business rules, orchestration | Action |
| Single Command/Query wrapped in Action | **Never** |

---

## Directory Structure

```
app/
├── Actions/
│   └── Order/          # singular, max 2 levels
│       └── CreateAndNotifyOrderAction.php
├── Commands/
│   └── Order/
│       └── CreateOrderCommand.php
└── Queries/
    └── Order/
        └── GetOrderQuery.php
```

**Rules:**
- Singular directory names: `Order/`, not `Orders/`
- Max 2 levels deep: `Actions/Order/` — OK; `Actions/Order/Payment/` — too deep
- Group by domain/feature, not by CRUD
- Cross-domain operations: place under primary aggregate
- Infrastructure: `{DataSource}/{Entity}/` (e.g., `Airtable/Order/`)

---

## Naming Conventions

| Type | Pattern | Examples |
|------|---------|---------|
| Command | `{Verb}{Noun}Command` | `CreateOrderCommand`, `PublishPostCommand`, `DeleteUserCommand` |
| Query | `Get{Noun}Query` (known) | `GetOrderQuery`, `GetPublishedPostsQuery` |
| Query | `Find{Noun}Query` (search) | `FindOrdersByUserQuery`, `FindActiveUsersQuery` |
| Action (single verb) | `{Verb}{Noun}Action` | `PublishPostAction`, `RegisterUserAction` |
| Action (multi-step) | `{Verb}And{Verb}{Noun}Action` | `CreateAndNotifyOrderAction`, `ValidateAndPublishPostAction` |

---

## Middleware Rules

**Allowed (infrastructure concerns):**
- Authorization checks (`AuthorizationMiddleware`)
- DB transactions (`TransactionMiddleware`)
- Caching (`CachingMiddleware`)
- Logging (`LoggingMiddleware`)
- Audit trails
- Lifecycle events (`EventMiddleware`)

**Not allowed in middleware:**
- Business rule validation
- Domain logic
- Conditional workflow branching

**Execution order:** Global (config) → Per-class (`middleware()`) → Runtime (`withMiddleware()`)

---

## Supporting Constructs (Optional)

**DTO (`Data`):** Transfer data between layers.
```php
use Utilitarian\Data\Data;

class OrderData extends Data {
    public function __construct(
        public readonly int $userId,
        #[MapField('order_items')] public readonly array $items,
    ) {}
}
$dto = OrderData::from($request->validated());
```

**ValueObject:** Domain primitive with guaranteed invariants.
```php
use Utilitarian\ValueObject\ValueObject;

class Email extends ValueObject {
    protected static array $rules = ['email', 'max:255'];
    protected function __construct(private readonly string $value) {}
    public function value(): string { return $this->value; }
}
$email = Email::make('user@example.com'); // throws if invalid
```

**StateMachine:** State management for Eloquent models.
```php
use Utilitarian\StateMachine\HasStateMachine; // trait on model
$order->transitionTo(OrderStatus::Shipped);  // throws InvalidTransitionException if not allowed
```
