---
name: ua-generate
description: >-
  Generates Utilitarian Architecture components. Activates when the user wants to
  create, generate, or scaffold a new Command, Query, Action, DTO (Data), or ValueObject
  for a Laravel project using Utilitarian Architecture. Also activates when the user
  mentions "new command", "new query", "new action", "create command", "generate action",
  or asks to write a UA-style class.
---

# UA Generate

Generate Utilitarian Architecture components with correct structure, naming, and Two-Phase Initialization.

## Process

1. **Check the index** — look for `.claude/ua-index/_domains.md` in the current project
2. **Identify type** from the user's request (Command/Query/Action/Data/ValueObject)
3. **Extract domain** from the class name (e.g., `CreateOrderCommand` → domain `Order`)
4. **Look up the domain** in the index — load `{Domain}.md` to see what already exists
5. **Ask clarifying questions** if type or parameters are unclear
6. **Generate file** with correct structure in the correct location
7. **Show execution example** after generation
8. **Update the index** — add the new class entry to `{Domain}.md` and update count in `_domains.md`

## Index Check

At the start, check if `.claude/ua-index/_domains.md` exists:

**If missing:**
```
⚠️  UA index not found.
Run `/ua-index` to build the project index before generating,
so I can check what already exists and suggest reuse.

Proceeding without index — I won't be able to detect duplicates
or suggest existing operations you could reuse.
```
Then continue with generation anyway.

**If found:**
- Read `_domains.md` to get the domain list
- Read `.claude/ua-index/{Domain}.md` for the relevant domain
- Before generating, check: does the requested class already exist?
  - **If exact match found:** "This class already exists at `{path}`. Do you want to modify it instead?"
  - **If similar found** (same domain, similar verb/noun): mention it — "Found similar: `{ClassName}` at `{path}`. Is that what you need, or should I create a new one?"
  - **If reusable operations found:** mention them in the generated code as candidates to call

## Clarifying Questions (ask if unclear)

Before generating, confirm:
- **Type:** Command / Query / Action / Data / ValueObject?
- **Class name:** What should it be called? (apply naming rules below)
- **Parameters:** What constructor parameters does it need?
- **Dependencies:** What services need injection via `boot()`? (optional)
- **Return type:** What does `execute()` return?
- **Middleware:** Any middleware needed (transactions, auth, caching)?

## Naming Rules

| Type | Pattern | Good examples |
|------|---------|---------------|
| Command | `{Verb}{Noun}Command` | `CreateOrderCommand`, `PublishPostCommand`, `DeleteUserCommand` |
| Query (known entity) | `Get{Noun}Query` | `GetOrderQuery`, `GetPublishedPostsQuery` |
| Query (search) | `Find{Noun}Query` | `FindOrdersByUserQuery`, `FindActiveUsersQuery` |
| Action (single) | `{Verb}{Noun}Action` | `RegisterUserAction`, `PublishPostAction` |
| Action (multi-step) | `{Verb}And{Verb}{Noun}Action` | `CreateAndNotifyOrderAction` |
| DTO | `{Noun}Data` | `OrderData`, `CreateOrderData` |
| ValueObject | `{Noun}` (domain concept) | `Email`, `Money`, `OrderSlug` |

## File Location Rules

```
app/
├── Actions/{Domain}/     ← singular domain name
├── Commands/{Domain}/
└── Queries/{Domain}/
```

Examples:
- `CreateOrderCommand` → `app/Commands/Order/CreateOrderCommand.php`
- `GetPublishedPostsQuery` → `app/Queries/Post/GetPublishedPostsQuery.php`
- `RegisterUserAction` → `app/Actions/User/RegisterUserAction.php`
- `OrderData` → `app/Data/Order/OrderData.php` (or `app/Commands/Order/` if scoped to a command)
- `Email` ValueObject → `app/ValueObjects/Email.php` (or domain-specific path)

## PHP Templates

### Command

```php
<?php

declare(strict_types=1);

namespace App\Commands\{Domain};

use Utilitarian\Cqrs\Command;

class {ClassName} extends Command
{
    public function __construct(
        private readonly {type} ${param},
    ) {}

    protected function boot({Service} $service): void
    {
        $this->service = $service;
    }

    public function execute(): {ReturnType}
    {
        // business logic here
    }
}
```

**Execution reminder:**
```php
// Both work — pick one style and be consistent
${result} = {ClassName}::make({params})->dispatch();
${result} = CommandBus::execute({ClassName}::make({params}));

// With middleware
{ClassName}::make({params})->withMiddleware(TransactionMiddleware::class)->dispatch();
```

### Query

```php
<?php

declare(strict_types=1);

namespace App\Queries\{Domain};

use Utilitarian\Cqrs\Query;

class {ClassName} extends Query
{
    public function __construct(
        private readonly {type} ${param},
    ) {}

    protected function boot({Repository} $repo): void
    {
        $this->repo = $repo;
    }

    public function execute(): {ReturnType}
    {
        // read-only logic here
    }
}
```

**Execution reminder:**
```php
${result} = {ClassName}::make({params})->dispatch();
${result} = QueryBus::execute({ClassName}::make({params}));
```

### Action

```php
<?php

declare(strict_types=1);

namespace App\Actions\{Domain};

use Utilitarian\Cqrs\Action;

class {ClassName} extends Action
{
    public function __construct(
        private readonly {type} ${param},
    ) {}

    protected function boot({Service} $service): void
    {
        $this->service = $service;
    }

    public function execute(): {ReturnType}
    {
        // orchestration + business logic here
    }
}
```

**Execution reminder:**
```php
// Actions use run() — NEVER dispatch()
${result} = {ClassName}::make({params})->run();

// With middleware
{ClassName}::make({params})->withMiddleware(LoggingMiddleware::class)->run();
```

### Data (DTO)

```php
<?php

declare(strict_types=1);

namespace App\Data\{Domain};

use Utilitarian\Data\Data;

class {ClassName} extends Data
{
    public function __construct(
        public readonly {type} ${param},
    ) {}
}
```

**Usage:**
```php
$dto = {ClassName}::from($request->validated());
$array = $dto->toArray();
```

### ValueObject

```php
<?php

declare(strict_types=1);

namespace App\ValueObjects;

use Utilitarian\ValueObject\ValueObject;

class {ClassName} extends ValueObject
{
    protected static array $rules = ['required', '{validation_rule}'];

    protected function __construct(private readonly string $value) {}

    public function value(): string
    {
        return $this->value;
    }
}
```

**Usage:**
```php
$vo = {ClassName}::make($rawValue); // throws InvalidArgumentException if invalid
$raw = $vo->value();
$same = $vo->equals({ClassName}::make($otherValue));
```

## Two-Phase Initialization Rules

Always verify the generated code follows these rules:

1. **Constructor** — business parameters only, all `readonly`
2. **`boot()`** — type-hinted services only, assign to `$this->property`, no DB calls, no logic
3. **`execute()`** — business logic only, NO `app()`, NO `resolve()`, NO `new Service()`

## After Generation

Always show:
1. The complete generated file content
2. The correct file path
3. A brief execution example appropriate for the type
4. Any important notes (e.g., "Don't forget to add TransactionMiddleware if this operation must be atomic")
