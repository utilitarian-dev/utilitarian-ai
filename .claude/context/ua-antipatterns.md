# UA Anti-Patterns — Review Checklist

## CRITICAL Violations

### 1. Dependency Injection in `execute()`

```php
// WRONG — DI in execute()
public function execute(): Order
{
    $repo = app(OrderRepository::class); // ❌ container call in execute
    $repo = resolve(OrderRepository::class); // ❌ same problem
    $events = new EventDispatcher(); // ❌ new service in execute
    return $repo->create([...]);
}

// RIGHT — DI in boot(), used in execute()
protected function boot(OrderRepository $repo): void
{
    $this->repo = $repo; // ✅ injected in boot
}
public function execute(): Order
{
    return $this->repo->create([...]); // ✅ clean business logic
}
```

### 2. Business Logic in `boot()`

```php
// WRONG — business logic in boot()
protected function boot(OrderRepository $repo): void
{
    $this->repo = $repo;
    $this->order = $repo->findOrFail($this->orderId); // ❌ DB call in boot
    if ($this->order->isPaid()) { // ❌ business rule in boot
        throw new OrderAlreadyPaidException();
    }
}

// RIGHT — boot is DI only
protected function boot(OrderRepository $repo): void
{
    $this->repo = $repo; // ✅ only store the dependency
}
public function execute(): void
{
    $order = $this->repo->findOrFail($this->orderId); // ✅ logic in execute
    if ($order->isPaid()) {
        throw new OrderAlreadyPaidException();
    }
}
```

### 3. Single Command/Query Wrapped in Action

```php
// WRONG — Action wrapping a single operation
class GetUserAction extends Action {
    public function execute(): User {
        return GetUserQuery::make($this->userId)->dispatch(); // ❌ useless wrapper
    }
}

// RIGHT — use Command/Query directly
$user = GetUserQuery::make(userId: $id)->dispatch(); // ✅ no Action needed
```

### 4. Action Dispatched via Bus

```php
// WRONG — Action through dispatch()
RegisterUserAction::make(...)->dispatch(); // ❌ Actions don't use dispatch()
CommandBus::execute(new RegisterUserAction(...)); // ❌ Action doesn't go through CommandBus

// RIGHT — Action via run()
RegisterUserAction::make(...)->run(); // ✅
```

### 5. Business Logic in Constructor

```php
// WRONG — business logic or DB calls in constructor
public function __construct(private readonly int $userId)
{
    $this->user = User::find($userId); // ❌ DB in constructor
    if ($userId <= 0) { // ❌ validation in constructor
        throw new InvalidArgumentException();
    }
}

// RIGHT — constructor stores parameters only
public function __construct(private readonly int $userId) {} // ✅
```

---

## WARNING Violations

### 6. Business Logic in Middleware

```php
// WRONG — domain logic in middleware
public function handle($operation, Closure $next): mixed
{
    if ($operation->userId !== auth()->id()) { // ⚠️ domain rule disguised as auth
        $operation->applyDiscount(); // ⚠️ business logic in middleware
    }
    return $next($operation);
}

// RIGHT — middleware for infrastructure only (transactions, logging, auth checks)
```

### 7. Plural Directory Names

```
WRONG:         RIGHT:
app/Actions/   app/Actions/
  Orders/        Order/       ✅
  Users/         User/        ✅
  Products/      Product/     ✅
```

### 8. More Than 2 Directory Levels

```
WRONG:                              RIGHT:
app/Actions/Order/Payment/Refund/   app/Actions/Order/   (flatten under primary aggregate)
```

### 9. Reading Data in a Command

```php
// WRONG — Command fetching data for presentation
public function execute(): array
{
    $order = Order::create([...]);
    return $order->load('items', 'user', 'payments')->toArray(); // ❌ eager loading for display
}

// RIGHT — Command returns entity, caller uses Query for display data
public function execute(): Order
{
    return Order::create([...]); // ✅ return created entity only
}
```

### 10. Missing `declare(strict_types=1)`

```php
// WRONG
<?php
namespace App\Commands\Order;

// RIGHT
<?php
declare(strict_types=1);  // ✅ must be first line after <?php
namespace App\Commands\Order;
```

### 11. Missing Return Type Declarations

```php
// WRONG
public function execute() { ... }
public function boot($repo) { ... }

// RIGHT
public function execute(): Order { ... }    // ✅ explicit return type
protected function boot(OrderRepository $repo): void { ... } // ✅
```

---

## Review Checklist

**Structure:**
- [ ] Extends correct base class (`Command`, `Query`, `Action`)
- [ ] `declare(strict_types=1)` present
- [ ] Correct namespace matches directory

**Two-Phase Initialization:**
- [ ] Constructor has business parameters only (readonly)
- [ ] `boot()` has DI only (no DB calls, no logic)
- [ ] `execute()` has no `app()`, `resolve()`, `new Service()`

**Responsibility:**
- [ ] Command: only writes, no reads for display
- [ ] Query: only reads, no side effects
- [ ] Action: not wrapping a single Command/Query

**Execution:**
- [ ] Command/Query uses `dispatch()` or Bus
- [ ] Action uses `run()` only

**Naming & Structure:**
- [ ] Correct suffix (`Command`, `Query`, `Action`)
- [ ] Singular directory names
- [ ] Max 2 directory levels
- [ ] Return types declared
