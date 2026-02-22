# Utilitarian Laravel Toolkit — API Reference

## Requirements

- PHP 8.3+, Laravel 11+
- Package: `utilitarian-dev/utilitarian-laravel-toolkit`

---

## Base Classes & Namespaces

| Class | Namespace | Extends |
|-------|-----------|---------|
| `Command` | `Utilitarian\Cqrs\Command` | `Operation` |
| `Query` | `Utilitarian\Cqrs\Query` | `Operation` |
| `Action` | `Utilitarian\Cqrs\Action` | `Operation` |
| `Operation` | `Utilitarian\Cqrs\Operation` | — |
| `Data` | `Utilitarian\Data\Data` | — |
| `ValueObject` | `Utilitarian\ValueObject\ValueObject` | — |

---

## Operation API (all types inherit)

```php
// Factory — fluent construction (preferred over new)
static::make(...$params): static

// Per-class middleware (override in subclass)
public function middleware(): array { return []; }

// Add runtime middleware (fluent, chainable)
public function withMiddleware(array|string|object $middleware): static

// Exclude middleware (fluent, chainable)
public function withoutMiddleware(array|string $middleware): static
```

---

## Command API

```php
use Utilitarian\Cqrs\Command;

class CreateOrderCommand extends Command
{
    public function __construct(
        private readonly int $userId,
        private readonly array $items,
    ) {}

    protected function boot(OrderRepository $repo): void
    {
        $this->repo = $repo;
    }

    public function execute(): Order
    {
        return $this->repo->create(['user_id' => $this->userId, 'items' => $this->items]);
    }
}

// Execution (two equivalent approaches)
$order = CreateOrderCommand::make(userId: 1, items: [...])->dispatch();
$order = CommandBus::execute(CreateOrderCommand::make(userId: 1, items: [...]));

// With runtime middleware
CreateOrderCommand::make(...)->withMiddleware(TransactionMiddleware::class)->dispatch();
```

---

## Query API

```php
use Utilitarian\Cqrs\Query;

class GetOrderQuery extends Query
{
    public function __construct(
        private readonly int $orderId,
    ) {}

    protected function boot(OrderRepository $repo): void
    {
        $this->repo = $repo;
    }

    public function execute(): Order
    {
        return $this->repo->findOrFail($this->orderId);
    }
}

// Execution
$order = GetOrderQuery::make(orderId: 42)->dispatch();
$order = QueryBus::execute(GetOrderQuery::make(orderId: 42));

// With caching (requires cacheKey() method on Query)
GetOrderQuery::make(42)->withMiddleware(CachingMiddleware::class)->dispatch();
```

---

## Action API

```php
use Utilitarian\Cqrs\Action;

class RegisterUserAction extends Action
{
    public function __construct(
        private readonly string $email,
        private readonly string $password,
    ) {}

    protected function boot(MailService $mail): void
    {
        $this->mail = $mail;
    }

    public function execute(): User
    {
        $user = CreateUserCommand::make(
            email: $this->email,
            password: $this->password,
        )->dispatch();

        $this->mail->sendWelcome($user);

        return $user;
    }
}

// Execution — ALWAYS run(), never dispatch()
$user = RegisterUserAction::make(email: '...', password: '...')->run();

// With middleware
RegisterUserAction::make(...)->withMiddleware(LoggingMiddleware::class)->run();
```

---

## Facades

```php
use Utilitarian\Facades\CommandBus;
use Utilitarian\Facades\QueryBus;

// CommandBus
CommandBus::execute(Command $command): mixed

// QueryBus
QueryBus::execute(Query $query): mixed
```

---

## Built-in Middleware

| Class | Namespace | Purpose | Required method |
|-------|-----------|---------|----------------|
| `TransactionMiddleware` | `Utilitarian\Cqrs\Middleware` | Wraps in DB transaction | — |
| `CachingMiddleware` | `Utilitarian\Cqrs\Middleware` | Caches Query results | `cacheKey(): string` on Query |
| `AuthorizationMiddleware` | `Utilitarian\Cqrs\Middleware` | Authorization check | `authorize(): bool` or `ability(): string` |
| `EventMiddleware` | `Utilitarian\Cqrs\Middleware` | Lifecycle events | — |
| `LoggingMiddleware` | `Utilitarian\Cqrs\Middleware` | Logs execution | — |
| `ValidationMiddleware` | `Utilitarian\Cqrs\Middleware` | Validates operation data | `rules(): array` |

**Global middleware config** (`config/utilitarian.php`):
```php
'cqrs' => [
    'query_middleware' => [],
    'command_middleware' => [],
    'action_middleware' => [],
],
```

---

## Data DTO

```php
use Utilitarian\Data\Data;
use Utilitarian\Data\Attributes\MapField;
use Utilitarian\Data\Attributes\MapTransform;

class OrderData extends Data
{
    public function __construct(
        public readonly int $userId,
        #[MapField('order_items')]          // map from different source key
        public readonly array $items,
        #[MapTransform('strtolower')]       // apply transformation on mapping
        public readonly string $status,
    ) {}
}

// Create from array (uses cached reflection)
$dto = OrderData::from($request->validated());
$dto = OrderData::from(['user_id' => 1, 'order_items' => [...], 'status' => 'ACTIVE']);

// Convert back to array
$array = $dto->toArray();
```

---

## ValueObject

```php
use Utilitarian\ValueObject\ValueObject;

class Email extends ValueObject
{
    protected static array $rules = ['required', 'email', 'max:255'];

    protected function __construct(private readonly string $value) {}

    public function value(): string { return $this->value; }
}

// Creation — validates, normalizes, throws InvalidArgumentException if invalid
$email = Email::make('user@example.com');
$value = $email->value(); // 'user@example.com'
$same = $email->equals(Email::make('user@example.com')); // true
```

---

## StateMachine

```php
use Utilitarian\StateMachine\HasStateMachine; // trait

// On Eloquent model
class Order extends Model
{
    use HasStateMachine;
}

// Transition
$order->transitionTo(OrderStatus::Shipped); // throws InvalidTransitionException if invalid

// For rules, enum implements canTransitionTo():
enum OrderStatus {
    case Pending, Paid, Shipped, Cancelled;

    public function canTransitionTo(self $new): bool
    {
        return match($this) {
            self::Pending => in_array($new, [self::Paid, self::Cancelled]),
            self::Paid    => $new === self::Shipped,
            default       => false,
        };
    }
}
```

---

## Artisan Commands

```bash
php artisan vendor:publish --tag=utilitarian-config   # publish config
php artisan migrate                                    # create states table
```
