---
name: ua-index
description: >-
  Builds or updates the UA operations index for the current project. Activates when
  the user says "build index", "update index", "rebuild index", "index project",
  "ua-index", or when another skill reports "Index not found". Scans app/Commands,
  app/Queries, app/Actions, app/Models and writes a compact index to
  .claude/ua-index/ organized by domain.
---

# UA Index

Build or update the operations index for the current Laravel project.

The index lives at `.claude/ua-index/` in the **user's project** (current working directory).

## Determine Mode

Check the user's request:
- **"rebuild"** or first run (no `_domains.md`) → **Full build**
- **"update {Domain}"** or called after ua-generate/ua-refactor → **Incremental update**

---

## Full Build Process

### Step 1 — Scan file structure

Use Glob to find all relevant PHP files:
```
app/Commands/**/*Command.php
app/Queries/**/*Query.php
app/Actions/**/*Action.php
app/Models/*.php
app/Data/**/*Data.php
app/ValueObjects/**/*.php
```

Group files by domain directory (second path segment after Commands/Queries/Actions).
Example: `app/Commands/Order/CreateOrderCommand.php` → domain `Order`.

Files directly in `app/Commands/` (no subdirectory) → domain `Root`.

### Step 2 — Extract info from each file

For each Command/Query/Action file, read it and extract:
- **Class name** (from `class X extends`)
- **Namespace**
- **Constructor params** — name + type for each `private readonly` property
- **boot() dependencies** — type-hinted params of `boot()`
- **execute() return type** — from `public function execute(): Type`
- **For Actions only** — scan `execute()` body for `::make(` or `new X` calls to find used Commands/Queries

For Model files, extract:
- **Relations** — `hasMany`, `belongsTo`, `hasOne`, `belongsToMany` method names + target
- **HasStateMachine** — if trait is used, note the state enum if visible

For Data/ValueObject files, extract:
- **Class name**, **namespace**, **constructor properties**

### Step 3 — Write index files

Create `.claude/ua-index/` directory if needed.

#### `_domains.md` — entry point (always written last)

```markdown
# UA Index
Last updated: {date}
Project: {detected app namespace or "App"}

| Domain | File | Commands | Queries | Actions | Models |
|--------|------|----------|---------|---------|--------|
| Order  | `.claude/ua-index/Order.md`  | 3 | 2 | 1 | 1 |
| User   | `.claude/ua-index/User.md`   | 2 | 1 | 2 | 1 |
```

#### `{Domain}.md` — one per domain

```markdown
# {Domain} Domain

## Commands

### {ClassName}
- Path: `app/Commands/{Domain}/{ClassName}.php`
- Constructor: `param1: Type, param2: Type`
- Returns: `ReturnType`
- boot(): `ServiceA, ServiceB`

## Queries

### {ClassName}
- Path: `app/Queries/{Domain}/{ClassName}.php`
- Constructor: `param: Type`
- Returns: `ReturnType`
- boot(): `RepositoryA`

## Actions

### {ClassName}
- Path: `app/Actions/{Domain}/{ClassName}.php`
- Constructor: `param: Type`
- Returns: `ReturnType`
- boot(): `ServiceA`
- Uses: `CommandA`, `QueryB`

## Models

### {ModelName}
- Path: `app/Models/{ModelName}.php`
- Relations: `hasMany(OrderItem)`, `belongsTo(User)`
- StateMachine: `{EnumName}` (if HasStateMachine trait detected)

## Data / ValueObjects

### {ClassName}
- Path: `app/Data/{Domain}/{ClassName}.php`
- Type: Data | ValueObject
- Properties: `prop1: Type, prop2: Type`
```

### Step 4 — Report

After writing all files, output a summary:
```
UA index built successfully.

Indexed {N} domains: {Domain1}, {Domain2}, ...
  Commands: {total}
  Queries:  {total}
  Actions:  {total}
  Models:   {total}

Files written to .claude/ua-index/
Run `/ua-index` again after adding new operations.
```

---

## Incremental Update Process

When called after `ua-generate` creates a new file, or user says "update Order index":

1. Read the new/modified PHP file
2. Extract info (same as Step 2 above)
3. Read the existing `{Domain}.md`
4. Add or replace the entry for that class
5. Update the count in `_domains.md`

**Do not re-scan the entire project** — only touch the affected domain file.

---

## Edge Cases

- **No `app/Commands` directory found** — ask: "Is this a Laravel project with UA structure? Expected directories: app/Commands, app/Queries, app/Actions"
- **Empty domain** (directory exists but no files) — skip, don't create an empty domain file
- **Nested beyond 2 levels** (e.g., `app/Commands/Order/Payment/`) — index as domain `Order` with a path note
- **File exists but can't parse** (unusual structure) — add a `⚠️ Could not parse` note for that file and continue
