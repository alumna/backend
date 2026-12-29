# Alumna for Avant

A minimalist, service-oriented backend framework for [Avant](https://github.com/avant-lang/avant), inspired by Service Oriented Architecture (SOA) and designed around three ideas: simplicity, explicitness, and performance.

## Backend can be simple

```avant
import std.time
import alumna { App, Context, Record, Schema, ServiceError, timestamp }

fn main {
  msg_schema = Schema.new()
    .str("body", min_length: 1, max_length: 500)
    .str("author", default: "anon")
    .bool("read", required: false)

  auth = (ctx: Context): ServiceError? {
    if (ctx.headers.get("authorization") ?? "") == "Bearer my-secret" {
      nil
    } else {
      ServiceError.unauthorized()
    }
  }

  app = App.new()
    .cors(origins: ["*"])
    .logger()
    .rate_limit(100, window: time.minutes(1))
    .memory("/messages", schema: msg_schema) (s) {
      s.before(auth)
      s.before(timestamp(["created_at"]), on: :create)
    }
    .action("/health", on: :find) (ctx: Context): Record | ServiceError {
      _ = ctx
      ["status": "ok"]
    }

  app.listen(3000)
}
```

When a `schema:` is attached to a mounted service (`.memory`, `.sqlite`, or `.mount`), Alumna automatically appends validation on `:create`, `:update`, and `:patch` after your service `before` rules—you do not need to register a separate `validate` rule manually.

---

## Table of Contents

- [Philosophy](#philosophy)
- [Status](#status)
- [Installation](#installation)
- [Core Architecture](#core-architecture)
- [1. Services](#1-services)
  - [HTTP Routing Mapping](#http-routing-mapping)
  - [Non-CRUD Actions and Method Overrides](#non-crud-actions-and-method-overrides)
  - [Querying](#querying)
  - [Query Limit Caps](#query-limit-caps)
  - [Database Adapters](#database-adapters)
  - [Static File Serving](#static-file-serving)
  - [Writing a Custom Adapter](#writing-a-custom-adapter)
  - [Inter-Service Communication](#inter-service-communication)
- [2. Schemas](#2-schemas)
  - [Ways to Define a Schema](#ways-to-define-a-schema)
  - [Nested Fields (Objects and Arrays)](#nested-fields-objects-and-arrays)
  - [Default Values and Nullability](#default-values-and-nullability)
  - [Indexes and Unique Constraints](#indexes-and-unique-constraints)
  - [Conditional Requirements](#conditional-requirements)
  - [Strict Validation and Read-Only Fields](#strict-validation-and-read-only-fields)
  - [Pluggable Formats and Constraints](#pluggable-formats-and-constraints)
- [3. Rules](#3-rules)
  - [Defining Rules](#defining-rules)
  - [Execution Order and Hooks](#execution-order-and-hooks)
  - [After Commit](#after-commit)
  - [Targeting Methods with `on:`](#targeting-methods-with-on)
  - [Several Rules at Once](#several-rules-at-once)
  - [The Rule Context](#the-rule-context)
  - [Headers, Params, and Views](#headers-params-and-views)
  - [Sharing State with `ctx.store`](#sharing-state-with-ctxstore)
- [4. Built-in Rules](#4-built-in-rules)
  - [Validation](#validation)
  - [Timestamp](#timestamp)
  - [CORS](#cors)
  - [Logger](#logger)
  - [Rate Limiter](#rate-limiter)
  - [Cache](#cache)
  - [Session](#session)
  - [JWT](#jwt)
- [5. Server Configuration and Multi-threading](#5-server-configuration-and-multi-threading)
  - [Multi-threading and Event Loops](#multi-threading-and-event-loops)
  - [Unix Sockets and Local Providers](#unix-sockets-and-local-providers)
  - [WebSockets](#websockets)
  - [Graceful Shutdown](#graceful-shutdown)
  - [Trusted Proxies](#trusted-proxies)
- [6. Mail](#6-mail)
  - [Message](#message)
  - [Send](#send)
  - [Send After a Write](#send-after-a-write)
  - [MemoryMailer](#memorymailer)
- [Developer Experience](#developer-experience)
- [Full Example](#full-example)
- [Serialization](#serialization)
- [Testing](#testing)
- [Benchmarks](#benchmarks)
- [Examples](#examples)
- [Architecture and Module Layout](#architecture-and-module-layout)
- [Design Decisions and Trade-offs](#design-decisions-and-trade-offs)
- [Contributing](#contributing)
- [License](#license)

---

## Philosophy

Most backend frameworks ask you to learn their entire architecture before you can write a single working endpoint. Alumna takes the opposite approach: the whole model fits in your head at once. There is no dependency injection container, no decorator metadata, and no hidden resolver chain—every moving piece is visible and explicit at the registration site.

Alumna inherits Avant's core strengths: ahead-of-time LLVM compilation into a single self-contained binary, compile-time `const class` immutability and `sync.Mutex` isolation across multi-threaded event loops, and C-class HTTP throughput with a fraction of the memory footprint.

---

## Status

The core framework is complete and thoroughly tested (`177/177` assertions across 5 suites):

- **Core:** HTTP REST, native WebSockets, mtime-cached static file serving (`app.static_dir`), the four-phase rule pipeline (`before`, `after`, `after_commit`, `on_error`), immutable schemas, typed queries, JSON and MessagePack content negotiation, graceful shutdown, periodic jobs, and trusted-proxy resolution.
- **Built-in persistence:** thread-safe `MemoryService` and production WAL `SqliteService` (with concurrent read-only WAL reader pool, expression indexes, and SQL pushdown).
- **Built-in rules & stores:** `validate`, `timestamp`, `cors`, `logger`, `rate_limit` (`MemoryRateLimitStore`), `cache` (`MemoryCache`), `Session` (`MemorySessionStore`), and HS256 `jwt` (`jwt_encode` / `jwt_verify`), plus the `Mailer` port (`Mail`, `MemoryMailer`, `MailError`).
- **Store ports:** `Service`, `Cache`, `SessionStore`, `RateLimitStore`, `Connections`, and `Mailer` are clean, closure-backed `const class` ports ready for external adapters (such as Redis, NATS, MongoDB, SMTP, or SES).

---

## Installation

Add `alumna` to your project's `avant.toml`:

```toml
[dependencies]
alumna = { git = "https://github.com/alumna/backend.git" }
```

Fetch dependencies with `avant fetch`, then import from the single `alumna` facade:

```avant
import alumna { App, Context, Record, Schema, ServiceError }
```

*Requires Avant `0.83.0` or later.*

---

## Core Architecture

Alumna revolves around three decoupled concepts:

1. **Services:** Uniform data adapters exposing six CRUD methods (`find`, `get`, `create`, `update`, `patch`, `remove`) plus `options` (reserved for CORS preflights), mounted onto URL paths as RESTful HTTP and WebSocket endpoints.
2. **Schemas:** Immutable `const class` declarations of data shapes used for strict input validation, coercion, defaults, and database index blueprints.
3. **Rules:** Single-responsibility functions (`fn(Context): ServiceError?`) that run in a flat, deterministic pipeline across `before`, `after`, `after_commit`, and `on_error` phases.

---

## 1. Services

Instead of writing manual controllers and routes, mount a service onto a path and Alumna wires HTTP REST verbs and WebSocket frames automatically.

```avant
app = App.new()
  .memory("/messages", schema: msg_schema) (s) {
    s.before(auth)
    s.after(add_request_id)
  }
```

### HTTP Routing Mapping

| HTTP Verb | Path | Service Method | Default Success Status |
| --- | --- | --- | ---: |
| `GET` | `/users` | `:find` | `200` |
| `GET` | `/users/:id` | `:get` | `200` |
| `POST` | `/users` | `:create` | `201` |
| `PUT` | `/users/:id` | `:update` | `200` |
| `PATCH` | `/users/:id` | `:patch` | `200` |
| `DELETE` | `/users/:id` | `:remove` | `204` |
| `OPTIONS` | `/users` or `/users/:id` | `:options` | `204` |

Route and method resolution run before request body decoding, so unknown routes (`404`) and disallowed methods (`405`) never spend CPU decoding untrusted payloads. Root-mounted services (`"/"`) also resolve `/:id` cleanly.

### Non-CRUD Actions and Method Overrides

For RPC-style or health/auth endpoints that do not need full CRUD, use `app.action(path, on:)` with a trailing handler block. Handlers return a single `Record` (serialized as a JSON/MessagePack object, even for `on: :find`), and requests with any other verb automatically receive `405 Method Not Allowed`:

```avant
app = App.new()
  .action("/health", on: :find) (ctx: Context): Record | ServiceError {
    _ = ctx
    ["status": "ok"]
  }
  .action("/login", on: :create) (ctx: Context): Record | ServiceError {
    // authenticate ctx.data and return token
    ["token": jwt_encode(["sub": "42"], secret)?]
  }
```

To customize one or more methods of an existing service (such as `MemoryService` or `SqliteService`) without rewriting all six methods, chain `with_find`, `with_get`, `with_create`, `with_update`, `with_patch`, `with_patch_where`, or `with_remove`:

```avant
base = Service.memory(schema: user_schema)
custom = base.with_get((ctx: Context): Record? | ServiceError {
  // custom read logic
  nil
})
app = App.new().mount("/users", custom)
```

### Querying

Alumna parses URL query strings into `ctx.query`, supporting comparison operators and nested dot-notation:

```text
GET /users?age[$gte]=18&status[$in]=active,pending&billing.plan=pro&$limit=10&$skip=5&$sort=age:-1&$select=name,age
```

**Supported operators:** `$eq` (default), `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$regex`, `$exists`, `$contains`, plus disjunctive `$or[0][field]=val&$or[1][score][$gte]=10` groups.

Because URL parameters arrive as strings, `ctx.query().typed_filters(schema)` and `ctx.query().typed_or_groups(schema)` coerce filter values against your schema into native Avant types (`Int`, `Float64`, `Bool`, `Time`, `String`), returning `400 Bad Request` on malformed values or invalid regex patterns. Invalid `$limit`, `$skip`, `$or` indices, or `$sort` directions also return `400`. For programmatic or unit-test queries, pass `query_entries:` to `Context.new(...)` or chain `ctx.with_query(...)`.

Distributed cache backends can inspect Alumna cache keys structurally via `alumna.parse_cache_key(key)` (`CacheKeyKind`: `:get`, `:find`, `:fgen`, `:other`) without duplicating length-prefix parsing. Services can also expose atomic conditional patches via `svc.patch_where(ctx, conds)` (implemented natively on `MemoryService` and `SqliteService`).

### Query Limit Caps

Configure optional global pagination guardrails on `App`:

```avant
app = App.new()
  .default_query_limit(50)
  .max_query_limit(200)
```

- If the client omits `$limit` and `default_query_limit` is set, that default applies.
- If `default_query_limit` is unset and `max_query_limit` is set, `max_query_limit` applies as a safe upper bound so unpaginated requests cannot dump unbounded tables.
- If a client requests a `$limit` above `max_query_limit`, it is clamped to the cap. `$limit=0` is valid and returns an empty list.
- Negative limits are rejected as a `BuildError` at `app.compile()`.

### Database Adapters

- **`MemoryService` (`app.memory`):** Built-in thread-safe in-memory adapter using `sync.Mutex` with optimistic versioned CAS on `patch`, single/compound unique constraints, `$unset`, and canonical integer IDs (`"1"`, `"2"`, ...).
- **`SqliteService` (`app.sqlite` / `SqliteService.open`):** Built-in persistent SQLite adapter backed by Avant's vendored SQLite (`std.sqlite`). Configures WAL mode (`PRAGMA journal_mode=WAL`, `PRAGMA synchronous=NORMAL`), caches prepared CRUD statements, pools concurrent `PRAGMA query_only=ON` WAL reader connections (`read_conns: Int = 4`, up to `16`) for named file-backed databases, creates SQLite expression indexes from schema traits, enforces indexed uniqueness checks, and pushes `WHERE` / `ORDER BY` / `LIMIT` / `OFFSET` directly into SQL.

```avant
app = App.new()
  .sqlite("/users", "app.db", table: "users", schema: user_schema) (s) {
    s.before(timestamp(["created_at"]), on: :create)
  }
```

Call `compiled.create_indexes()` at boot (or `sq.create_indexes()` directly) to materialize schema indexes in SQLite. `MemoryService.create_indexes()` is a no-op.

### Static File Serving

Mount static asset directories with `app.static_dir(...)` (`StaticMount`), featuring nanosecond `fs.mtime_ns`-validated caching, case-insensitive MIME detection (`mime_type_for`), `HEAD` `Content-Length` preservation, path-traversal / `.` / `//` blocking (`403`), and RFC 9110 `Accept-Encoding` (`gzip`/`x-gzip`, `q=0`, `Vary: Accept-Encoding`) `.gz` sidecar negotiation:

```avant
app = App.new()
  .static_dir("/static", "./public", precompressed: true, max_entries: 256, max_file_bytes: 4194304)
  .memory("/messages", schema: msg_schema)
```

- Stale `.gz` sidecars older than the plain file (or orphaned `.gz` files without a plain counterpart) are never served.
- Files larger than `max_file_bytes` are served uncached rather than failing.
- Missing files and trailing slashes fall through cleanly to mounted API routes (so mounting at `"/"` never shadows API services).
- Note: matching POSIX `std.fs`, file lookups follow symlinks placed inside `root_dir`.

### Writing a Custom Adapter

Build any custom database adapter by constructing a `Service` (`const class`) with six closures and an optional `schema`, `create_indexes_fn`, and `close_fn`:

```avant
fn my_service(schema: Schema): Service {
  Service.new(
    schema: schema,
    find_fn: (ctx: Context): Array(Record) | ServiceError {
      _ = ctx.query.typed_filters(schema)?
      []
    },
    get_fn: (ctx: Context): Record? | ServiceError {
      _ = ctx.id
      nil
    },
    create_fn: (ctx: Context): Record | ServiceError { ctx.data },
    update_fn: (ctx: Context): Record | ServiceError { ctx.data },
    patch_fn: (ctx: Context): Record | ServiceError { ctx.data },
    remove_fn: (ctx: Context): Void | ServiceError { nil }
  )
}
```

### Inter-Service Communication

Services communicate in-memory through `ctx.call(...)` without HTTP overhead while still executing the target service's full schema validation and rule pipelines:

```avant
audit_rule = (ctx: Context): ServiceError? {
  _ = ctx.call("/audit", :create, data: ["action": "updated", "target_id": ctx.id]) else _ {
    return ServiceError.internal("Audit failed")
  }
  nil
}
```

- **Dynamic paths:** `ctx.call("/users/123", :patch, data: ["role": "admin"])` automatically extracts the resource ID (`"123"`).
- **Query params & store extras:** Pass optional `params:` and `store:` records; `store:` overlays a shallow copy of the parent `ctx.store` for that call only without mutating the parent context.
- **Internal provider:** `ctx.provider` is set to `:internal`, allowing auth and cache rules to distinguish internal calls from external HTTP/WebSocket traffic.

---

## 2. Schemas

A `Schema` is an immutable `const class` that validates payloads, coerces compatible types (ISO-8601 strings to `Time`, int arrays to `Bytes`), injects defaults, and declares database indexes. Because every chained method returns a new immutable `Schema`, no separate `.build()` step is needed.

### Ways to Define a Schema

Alumna provides two ways to declare fields on a `Schema`:

**1. Typed shorthand methods (shortest — recommended):**

```avant
user_schema = Schema.new()
  .str("name", min_length: 2, max_length: 100)
  .str("email", format: :email, unique: true)
  .int("age", min: 0.0, max: 150.0)
  .bool("admin", required: false)
```

**2. Explicit `.field(name, kind, ...)` form:**

```avant
user_schema = Schema.new()
  .field("name", :str, min_length: 2, max_length: 100)
  .field("email", :str, format: :email, unique: true)
  .field("age", :int, min: 0.0, max: 150.0)
  .field("admin", :bool, required: false)
```

**Supported `FieldType` values:** `:str`, `:int`, `:float`, `:bool`, `:time`, `:bytes`, `:any`, `:hash`, `:array`.

### Nested Fields (Objects and Arrays)

Nest schemas using `.hash(name, sub: ...)`, `.array_of(name, of: ...)`, and `.array_schema(name, sub: ...)`:

```avant
billing_schema = Schema.new()
  .str("plan", min_length: 1)
  .str("card_last_four", min_length: 4, max_length: 4)

member_schema = Schema.new()
  .str("email", format: :email)
  .str("role", one_of: ["owner", "member"])

org_schema = Schema.new()
  .str("name", min_length: 1)
  .hash("billing", sub: billing_schema)
  .array_of("tags", of: :str, min_length: 1, max_length: 10)
  .array_schema("members", sub: member_schema)
```

Validation errors report explicit dot and bracket paths (for example `"billing.plan"` or `"members[0].email"`).

### Default Values and Nullability

Use `default:` for static values or `default_fn:` for runtime-computed values; both are injected on `:create` when omitted by the client:

```avant
import std.time

user_schema = Schema.new()
  .str("email", format: :email)
  .str("status", default: "active")
  .time("created_at", read_only: true, default_fn: (): AnyData { time.now() })
```

By default, explicit `null` values are rejected even on optional (`required: false`) fields. Opt in per field with `nullable: true`:

```avant
profile_schema = Schema.new()
  .str("username")
  .str("bio", required: false, nullable: true)
```

### Indexes and Unique Constraints

Mark individual fields (including nested `.hash` fields) with `unique: true`, `indexed: true`, or `partial: true` (requires `unique: true`), or declare single/compound indexes at the schema level with `.index(...)`:

```avant
membership_schema = Schema.new()
  .str("user_id")
  .str("organization_id")
  .str("email", unique: true)
  .str("phone", unique: true, required: false, partial: true)
  .str("role")
  .index(["user_id", "organization_id"], unique: true)
  .index("role")
```

Both `MemoryService` and `SqliteService` reject duplicate unique values with `422 Unprocessable Entity` (`"already exists"`).

### Conditional Requirements

Use `required_on:` to require fields only on specific methods (by default, `required: true` applies to `:create` and `:update`, while `:patch` allows partial payloads):

```avant
post_schema = Schema.new()
  .str("title", required_on: [:create, :update], min_length: 1)
  .str("body", required_on: [:create])
```

### Strict Validation and Read-Only Fields

Schemas are **strict by default**: unknown fields are rejected with `422` (`"is not allowed"`). Opt out with `Schema.new(strict: false)` (cascades to nested sub-schemas). Top-level `"$unset"` on `:patch` is recognized by strict validation while blocking attempts to unset fields required on `:update`/`:patch`.

Mark server-managed fields with `read_only: true`:

```avant
account_schema = Schema.new()
  .str("id", read_only: true)
  .str("email", format: :email)
  .time("created_at", read_only: true)
```

Read-only fields are rejected if supplied by clients on write operations, are waived from client `required` checks, and remain freely writable by internal rules and adapters.

### Pluggable Formats and Constraints

- **Built-in formats (`format:`):** `:email`, `:url`, `:uuid`, `:object_id` (24 hex characters).
- **Custom per-field formats (`custom_format:`):** Thread-safe with no global mutable registry:

```avant
hex_color = CustomFormat.new(
  "hex_color",
  (v: String): Bool { v.size == 7 && v.starts_with("#") },
  "must be a #RRGGBB hex color"
)
product_schema = Schema.new().str("color", custom_format: hex_color)
```

- **Additional constraints:** `min_length:` / `max_length:` (UTF-8 character count on strings; element count on arrays), `min:` / `max:` (numeric bounds on `:int` and `:float`), `one_of:` (allowed string values), and `pattern:` (regex validated at schema creation time).

---

## 3. Rules

A `Rule` is a function `fn(Context): ServiceError?`. Returning `nil` continues the pipeline; returning a `ServiceError` halts execution and jumps straight to the error phase.

### Defining Rules

Define reusable rules as functions or variables, or pass inline lambdas directly:

```avant
fn require_auth(ctx: Context): ServiceError? {
  if (ctx.headers.get("authorization") ?? "").starts_with("Bearer ") {
    nil
  } else {
    ServiceError.unauthorized()
  }
}

app = App.new()
  .memory("/items", schema: item_schema) (s) {
    s.before(require_auth, on: :write)
    s.after((ctx: Context): ServiceError? {
      ctx.http.set_header("X-Powered-By", "Alumna")
      nil
    })
  }
```

### Execution Order and Hooks

Rules attach to either `App` (global) or a service configuration block (`s`) in four phases:

1. `app.before` rules
2. `s.before` rules
3. **Service method** (`find`, `get`, `create`, `update`, `patch`, `remove`) — *skipped if a `before` rule sets `ctx.result`*
4. `s.after` rules
5. `app.after` rules
6. `s.after_commit` rules — *only if the service method actually ran*
7. `app.after_commit` rules

If any rule or service method returns a `ServiceError`, execution jumps immediately to:

8. `s.on_error` rules
9. `app.on_error` rules

All pipelines are compiled and frozen into `const class CompiledApp` at `app.compile()` / `app.listen()`.

### After Commit

Use `after_commit` for side effects that must run only after a real service method succeeded (never on a cache hit or `before` short-circuit, and never on error):

```avant
app = App.new().after_commit((ctx: Context): ServiceError? {
  // publish event or send notification after durable write
  _ = ctx
  nil
}, on: :mutate)
```

A successful `:remove` (`Result.none`, HTTP `204`) still runs `after_commit`. If an `after_commit` rule returns a `ServiceError`, the error pipeline runs, but the adapter write is already committed.

### Targeting Methods with `on:`

`on:` (`ScopeSpec`) accepts a single `Method`, a `Scope` shorthand, or an array of them:

| Value | Methods Matched |
| --- | --- |
| `:find`, `:get`, `:create`, `:update`, `:patch`, `:remove`, `:options` | That specific method |
| `:read` | `find`, `get` |
| `:write` | `create`, `update`, `patch` |
| `:mutate` | `create`, `update`, `patch`, `remove` |
| `:all` (default) | All methods *except* `:options` |
| `[:find, :get]` | Any listed methods or scopes |

`:options` is excluded from `:all` by design so authentication and validation rules never block CORS preflights.

### Several Rules at Once

Register arrays of rules in pipeline order with `before_all`, `after_all`, `after_commit_all`, and `on_error_all` on both `App` and `ServiceConfig`:

```avant
s.before_all([sessions.rule(), require_auth], on: :write)
```

### The Rule Context

| Field | Access | Description |
| --- | --- | --- |
| `ctx.method` | `pub get` | Current `Method` (`:find`, `:get`, `:create`, `:update`, `:patch`, `:remove`, `:options`) |
| `ctx.http_method` | `pub get` | Raw HTTP verb (`"GET"`, `"POST"`, etc.) |
| `ctx.path` | `pub get` | Normalized service path |
| `ctx.id` | `pub get` | Target resource ID (`""` when absent) |
| `ctx.provider` | `pub get` | `Provider` enum: `:rest`, `:local`, `:websocket`, or `:internal` |
| `ctx.remote_ip` | `pub get` | Resolved client IP (respecting trusted proxy configuration) |
| `ctx.headers` / `ctx.params` | `pub get` | Non-mutating request header and query views |
| `ctx.query` | `pub` | Parsed `Query` (filters, `limit`, `skip`, `sort`, `select`) |
| `ctx.data` | `pub` | Parsed request body `Record` |
| `ctx.result` | `pub` | `Result` ADT (`Result.one(rec)`, `Result.many(rows)`, `Result.none`) |
| `ctx.error` | `pub` | Captured `ServiceError?` in `on_error` rules |
| `ctx.store` | `pub` | Per-request `Record` scratchpad for application state |
| `ctx.http` | `pub get` | `HttpOverrides` (`status`, `set_header`, `add_cookie`, `location`) |

Foundational metadata fields use Avant's `pub get` read-only fields, so downstream rules can read them safely without being able to spoof or mutate routing state.

### Headers, Params, and Views

`ctx.headers` (`HeadersView`, case-insensitive) and `ctx.params` (`ParamsView`, case-sensitive) keep an in-memory overlay so mutations are immediately visible to downstream rules and services without mutating the underlying HTTP request. To send headers back to the client, write to `ctx.http.set_header(name, value)`.

### Sharing State with `ctx.store`

`ctx.store` is a per-request `Record` (`Hash(String, AnyData)`) reserved strictly for application data (such as authenticated user claims). Internal framework state (`session_id`, `req_t0`, `cache_hit`, `cache_fgen`) lives in dedicated typed fields on `Context` rather than magic string keys in `ctx.store`.

---

## 4. Built-in Rules

### Validation

When a `schema:` is passed to `.memory`, `.sqlite`, or `.mount`, Alumna automatically appends `validate(schema)` on `:write` (`:create`, `:update`, `:patch`) after your service `before` rules. When you need rules to run *after* schema validation (such as domain checks on validated fields or injecting `read_only: true` timestamps), call `s.validate()` at the exact point you want it—doing so places validation there and disables the trailing auto-validation so it never runs twice (pass `validate: false` to disable validation entirely):

```avant
app.memory("/customers", schema: customer_schema) (s) {
  s.before(auth)                                    // runs before validation
  s.validate()                                      // runs schema validation here
  s.before(check_document, on: :write)              // runs after schema validation
  s.before(timestamp(["created_at"]), on: :create)  // safely injects read_only fields
}
```

Validation failures return `422 Unprocessable Entity` with per-field details.

### Timestamp

Injects the current UTC `time.Time` into one or more fields of `ctx.data`:

```avant
s.before(timestamp(["created_at"]), on: :create)
s.before(timestamp(["updated_at"]), on: :write)
```

### CORS

Configure CORS globally in a single call (automatically hooked on both `:all` and `:options` preflights):

```avant
app = App.new().cors(
  origins: ["https://app.example.com"],
  credentials: true,
  max_age: time.hours(24)
)
```

Wildcard `origins: ["*"]` combined with `credentials: true` is rejected at `app.compile()` with a `BuildError`.

### Logger

Logs requests with monotonic elapsed time (`remote_ip "METHOD /path" status duration_ms`) across `before`, `after`, and `on_error` phases:

```avant
app = App.new().logger()
// Or with a custom sink:
app = App.new().logger((line: String) { eputs(line) })
```

### Rate Limiter

Fixed-window rate limiting with `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` headers, returning `429 Too Many Requests` with a standard `Retry-After` header when exceeded (skipping `:options` preflights, and returning `500` on backing `StoreError`):

```avant
app = App.new().rate_limit(100, window: time.minutes(1))
```

Pass `key_fn:` to key by user or route instead of `ctx.remote_ip`, or pass a shared `store: RateLimitStore` (such as `MemoryRateLimitStore.new(window)` or a custom Redis-backed store) to share counters across rules or processes.

### Cache

Attach record and list caching to any service with `s.cache(...)`:

```avant
c = Cache.memory()
app = App.new().memory("/posts", schema: post_schema) (s) {
  s.cache(c, ttl: time.seconds(30))
}
```

For lower cache memory usage and faster serialization (for example with Redis), pass `format: :msgpack` and an optional adaptive LZ4 compression threshold `compress_above:` (in bytes):

```avant
app = App.new().memory("/posts", schema: post_schema) (s) {
  s.cache(c, ttl: time.seconds(30), format: :msgpack, compress_above: 256)
}
```

- **`get` caching:** Keyed by `alumna:get:<path>:<id>`. Writes populate/update the key; `remove` deletes it; misses fill via `set_nx` so concurrent writes are never overwritten.
- **`find` caching:** Keyed by `alumna:find:<generation>:<path>:<query-fingerprint>` using an order-invariant query hash and a non-TTL generation counter (`alumna:fgen:<path>`) bumped on every write.
- **Format & adaptive LZ4:** Defaults to `format: :json` (`compress_above: 0`) so values stay human-inspectable. Setting `format: :msgpack` encodes records as compact binary MessagePack; setting `compress_above: N` (e.g., `256`) wraps payloads `>= N` bytes with raw LZ4 whenever compression shrinks the entry, skipping compression on small or incompressible values.
- **Internal calls:** Skipped on reads by default (`skip_providers: [:internal]`) while internal writes still update keys and bump generations.
- **Store errors:** Backing `StoreError` returns `500` rather than silently falling through.

### Session

Cookie-based sessions backed by `SessionStore` (`MemorySessionStore` built in, or custom remote store):

```avant
store = SessionStore.memory(default_ttl: time.hours(24))
sessions = Session.new(store, secure: true)

app = App.new()
  .session(sessions)
  .action("/login", on: :create) (ctx: Context): Record | ServiceError {
    _ = sessions.start(ctx, ["user_id": "42"])?
    ["ok": true]
  }
```

- Use the same `Session` instance for `app.session(sessions)` / `s.session(sessions)` and `sessions.start` / `sessions.rotate` / `sessions.stop` so cookie name (`alumna.sid`), `HttpOnly`, `SameSite`, `Path`, and `Secure` stay consistent.
- When `required: true`, missing or empty session cookies return `401 "Missing session"`, while present but unknown, expired, or corrupt cookies return `401 "Invalid or expired session"`.
- Missing cookie -> `401 "Missing session"`; unknown/expired session -> `401 "Unauthorized"`; backing `StoreError` -> `500`. `:internal`, `:local`, and `:options` are skipped by default.

### JWT

Zero-dependency HS256 JWT verification backed by Avant's hardware-accelerated `std.crypto.hmac_sha256`:

```avant
app = App.new()
  .action("/login", on: :create) (ctx: Context): Record | ServiceError {
    _ = ctx
    exp = time.now().add(time.hours(1)).unix_secs()
    ["token": jwt_encode(["sub": "42", "exp": exp], secret)?]
  }
  .memory("/messages", schema: msg_schema) (s) {
    s.jwt(secret, iss: "my-app", aud: "api", leeway: time.seconds(5))
  }
```

Rejects `alg: none`, non-HS256 algorithms, null/expired `exp`, future `nbf`, mismatched `iss`/`aud`, and empty secrets (`BuildError` at compile time). Skips `:internal`, `:local`, and `:options` by default.

---

## 5. Server Configuration and Multi-threading

Start the server with `app.listen(...)` (binds to `0.0.0.0:3000` by default). `app.listen(...)` compiles the app, creates database indexes, and panics with a clear message if configuration or socket binding fails; for typed `BuildError` handling (custom startup logs or exit codes), call `app.compile()` and `compiled.listen(...)` directly:

```avant
app.listen(
  3000,
  host: "0.0.0.0",
  unix_socket: nil,
  loops: 4,
  shutdown_timeout: time.seconds(10)
)
```

### Multi-threading and Event Loops

Because `CompiledApp`, `Service`, `Schema`, and `Rule` are Avant `const class` values, `CompiledApp` is shared directly across multi-threaded epoll event loops (`loops: N`, defaulting to logical CPU count when `0`) with zero locking on routing or rule dispatch. Compile with `avant compile --release` for full optimization.

### Unix Sockets and Local Providers

Serve HTTP over TCP and a `0600`-permissioned Unix domain socket simultaneously (pass `port: 0` if binding an ephemeral TCP port alongside `unix_socket:`):

```avant
app.listen(3000, unix_socket: "/tmp/alumna.sock")
```

Requests arriving via the Unix socket automatically receive `ctx.provider == :local`, allowing JWT and session rules to bypass external auth for local administrative tooling.

### WebSockets

The HTTP server accepts WebSocket upgrades on the same port with `ctx.provider == :websocket`. Handshake headers (`Authorization`, `Cookie`) are carried onto every frame, and each socket maintains a persistent `ctx.store` with its `connection_id`.

Send JSON frames targeting any mounted service:

```json
{"id":"1","method":"find","path":"/posts","params":{"$limit":10}}
{"id":"2","method":"get","path":"/posts","resource_id":"12"}
{"id":"3","method":"create","path":"/posts","data":{"title":"Hi"}}
```

Use `Connections` (`MemoryConnections` by default) to push messages to individual sockets (`send` / `send_bytes`) or pub/sub topics (`watch` / `unwatch` / `send_topic` / `send_topic_bytes`). Binary WebSocket frames use a 1-byte MessagePack envelope (`0x00` raw MessagePack, `0x01` LZ4-compressed MessagePack when `>= 256` bytes and smaller than raw via `msgpack.encode_envelope` / `msgpack.decode_envelope`). Frames exceeding `app.max_body_size(...)` (default `1 MiB`, applied to both wire size and decompressed LZ4 size) receive status `413`.

### Graceful Shutdown

`app.listen(...)` traps `SIGINT` and `SIGTERM`, closes open WebSockets, stops accepting new connections, drains active HTTP requests up to `shutdown_timeout`, waits for periodic jobs to finish, runs `on_stop` hooks once in reverse (LIFO) registration order, and closes all mounted services (including SQLite writer and WAL reader connections).

```avant
app = App.new()
  .every(time.seconds(15), () {
    // periodic background work (sleeps first, stops cleanly on shutdown)
  })
  .on_stop(() {
    // cleanup hook (runs once in LIFO order)
  })
```

### Trusted Proxies

Configure how `ctx.remote_ip` resolves `Forwarded`, `X-Forwarded-For`, and `X-Real-IP`:

- Default (`:none`): Never trust proxy headers; always use the immediate socket peer IP.
- `app.trust_proxies(:all)`: Trust proxy headers from any peer (useful for local development).
- `app.trust_proxies(:cidrs, cidrs: ["10.0.0.0/8", "fd00::/8"])`: Walk right-to-left through trusted IPv4/IPv6 CIDR hops only. Invalid CIDRs fail fast as a `BuildError` at `app.compile()`.

---

## 6. Mail

Mail is a store-neutral port (`Mail`, `Mailer`, `MemoryMailer`, `MailError`). Build validated messages with `Mail.build(...)` and send them through any `Mailer`.

### Message

| Field | Type | Rule |
| --- | --- | --- |
| `from` | `String` | Required, non-blank, no CR/LF |
| `to` | `String \| Array(String)` | Required, non-empty, no blank addresses or CR/LF |
| `subject` | `String` | Required, non-blank, no CR/LF |
| `text` | `String` | Required, non-empty |
| `html` | `String?` | Optional HTML body |
| `reply_to` | `String?` | Optional; if provided, must be non-blank with no CR/LF |

```avant
mail = Mail.build(
  from: "noreply@example.com",
  to: ["a@example.com", "b@example.com"],
  subject: "Welcome",
  text: "Hello",
  html: "<p>Hello</p>",
  reply_to: "reply@example.com"
)?
```

CR/LF characters in header fields (`from`, `to`, `subject`, `reply_to`) are rejected with `MailError` to prevent SMTP header injection.

### Send

`mailer.send(mail)` returns `Void | MailError`. Map failures to `ServiceError.internal` when an HTTP request should fail:

```avant
_ = mailer.send(mail) else e {
  return ServiceError.internal(e.message())
}
```

### Send After a Write

Invoke `mailer.send(mail)` inside an `after_commit` rule (`on: :mutate`) so emails are only dispatched after the database write succeeds.

### MemoryMailer

`MemoryMailer.new()` stores immutable copies of delivered messages under a `sync.Mutex` for tests and local development. Inspect them via `mailer.delivered()`.

---

## Developer Experience

- **Typed deep lookups (`dig_*`):** Read nested `Record` paths safely using dot-notation with `dig`, `dig_str`, `dig_int`, `dig_float`, `dig_bool`, `dig_time`, `dig_bytes`, `dig_record`, and `dig_array` (for example `status = dig_str(ctx.data, "user.status") ?? "pending"`).
- **Concise `ServiceError` constructors:** `bad_request`, `unauthorized`, `forbidden`, `not_found`, `method_not_allowed`, `conflict`, `payload_too_large`, `unprocessable`, `too_many_requests`, and `internal` (with optional `details: Record`).
- **Centralized `BuildError`:** Invalid app configuration (duplicate mount paths, wildcard CORS + credentials, empty JWT secret, negative limits, invalid CIDRs) is collected and returned as a single `BuildError` from `app.compile()`.

---

## Full Example

```avant
import std.time
import alumna { App, Context, Record, Schema, ServiceError, timestamp }

fn main {
  user_schema = Schema.new()
    .str("name", min_length: 2, max_length: 100)
    .str("email", format: :email, unique: true)
    .int("age", min: 0.0)

  post_schema = Schema.new()
    .str("title", required_on: [:create, :update], min_length: 1, max_length: 200)
    .str("body", required_on: [:create, :update], min_length: 1)
    .str("user_id", indexed: true)
    .time("created_at", read_only: true)

  auth = (ctx: Context): ServiceError? {
    if (ctx.headers.get("authorization") ?? "") == "Bearer my-secret" {
      nil
    } else {
      ServiceError.unauthorized()
    }
  }

  app = App.new()
    .cors(origins: ["*"])
    .logger()
    .sqlite("/users", "app.db", table: "users", schema: user_schema) (s) {
      s.before(auth)
    }
    .sqlite("/posts", "app.db", table: "posts", schema: post_schema) (s) {
      s.before(auth)
      s.before(timestamp(["created_at"]), on: :create)
    }

  app.listen(3000, loops: 4)
}
```

---

## Serialization

Alumna supports JSON (`application/json`, default) and MessagePack (`application/msgpack`) out of the box, negotiating format per request via `Content-Type` and `Accept` headers (override the default with `app.default_serializer(:msgpack)`). Both codecs reject non-finite floats (`NaN`, `±Inf`), encode `Time` as ISO-8601 strings in JSON, and pass `Bytes` natively in MessagePack.

---

## Testing

Alumna ships a zero-socket testing toolkit (`alumna/testing.av`, re-exported from `alumna`) that runs through the exact production router and rule engine in memory:

- **Testing rules in isolation:** `run_rule(my_rule, build_ctx("/users", :create, headers: ...))`
- **Testing HTTP applications:** `client = AppClient.from_app(app)?`, then `client.get(...)`, `client.post(...)`, `client.put(...)`, `client.patch(...)`, `client.delete(...)`, `client.request(...)` (with optional `provider: :local` and `peer:` for testing Unix sockets and trusted proxies).
- **Testing WebSockets:** `ws = SocketClient.open(compiled)`, then `ws.call(:create, "/posts", data: ...)` (JSON text), `ws.call_binary(:create, "/posts", data: ...)` (binary MessagePack + LZ4), and `ws.pop_pushed()`.
- **Testing custom adapters:** `run_adapter_suite(t, "MyAdapter", () { my_service(sc) })` verifies CRUD, query operators, unique constraints, `$unset`, and concurrency parity against `MemoryService` and `SqliteService`.

Run the repository's full formatting, example, README, and test suite check:

```sh
avant test
avant format . --check
sh tools/check-examples.sh
```

---

## Benchmarks

Measured on Linux x86-64 (release build via `avant compile --release`, `0` non-2xx errors across all runs):

### SQLite 10,000-Row Filtered + Sorted + Paginated `find`

Query: `tier=gold & score[$gte]=90000 & $sort=score:-1 & $skip=5 & $limit=10` over 10,000 rows (`27.7 MiB` peak RSS):

| Mode | Avg Latency / Query | Relative Speed |
| --- | --- | --- |
| `SqliteService` (expression index + SQL pushdown) | `70 µs` | `1.0×` (baseline) |
| `SqliteService` (unindexed SQL pushdown) | `8,620 µs` | `123×` slower |
| In-memory full-scan fallback (non-pushable filter) | `22,618 µs` | `323×` slower |

### Cross-Language HTTP CRUD Benchmark (`wrk -t4 -c64`, 4 Worker Threads)

All five servers implement the same `/messages` JSON CRUD API with schema validation (`body` required, 1–500 UTF-8 characters; `author` defaulting to `"anon"`) and canonical integer IDs:

#### In-Memory Mode

| Language / Framework | CREATE (req/s) | READ (req/s) | UPDATE (req/s) | DELETE (req/s) | Peak RSS (`VmHWM`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Avant (`avant-alumna`)** | **`117,149`** | **`166,646`** | **`110,496`** | **`168,131`** | **`62.3 MiB`** |
| C (`epoll` + `SO_REUSEPORT`) | `178,260` | `192,059` | `182,475` | `154,269` | `62.8 MiB` |
| Rust (`axum` 0.8 + `tokio`) | `112,384` | `134,318` | `120,672` | `110,095` | `84.7 MiB` |
| Go (`fiber` v2) | `102,796` | `135,468` | `106,378` | `124,195` | `101.4 MiB` |
| Crystal (`kemal` 1.15) | `103,609` | `104,982` | `99,414` | `104,914` | `131.6 MiB` |

#### SQLite Mode (WAL + `synchronous=NORMAL`)

| Language / Framework | CREATE (req/s) | READ (req/s) | UPDATE (req/s) | DELETE (req/s) | Peak RSS (`VmHWM`) |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Avant (`avant-alumna`)** | **`24,938`** | **`105,144`** | **`39,243`** | **`42,006`** | **`12.7 MiB`** |
| C (`epoll` + `libsqlite3`) | `21,555` | `70,033` | `47,415` | `22,699` | `6.8 MiB` |
| Crystal (`kemal` + `libsqlite3`) | `16,980` | `46,381` | `27,158` | `21,576` | `27.3 MiB` |
| Rust (`axum` + `rusqlite`) | `13,897` | `32,255` | `17,066` | `14,003` | `9.9 MiB` |
| Go (`fiber` + `go-sqlite3`) | `10,630` | `31,043` | `11,933` | `12,876` | `19.6 MiB` |

### 8-Core High-Concurrency Benchmark (`wrk -t8 -c512`, 8 Worker Threads)

Server pinned to 8 cores (`taskset -c 0-7`) and load generator pinned to 8 separate cores (`taskset -c 8-15`), `0` errors:

| Workload | `avant-alumna` (req/s) | Notes |
| --- | ---: | --- |
| Static file (`app.static_dir`, `.gz` sidecar) | `157,327` | mtime-validated cache, `Vary: Accept-Encoding` |
| `MemoryService` `GET /:id` | `354,811` | full router + rule pipeline + JSON serialization |
| `MemoryService` `POST /` | `138,961` | schema validation + timestamp + ID generation |
| `MemoryService` `PATCH /:id` | `100,735` | partial update + schema validation |
| `SqliteService` `GET /:id` (4 WAL readers) | `167,818` | concurrent `PRAGMA query_only=ON` reader pool |

### Cache Format Comparison (`alumna.cache` over Redis 7)

Measured with `alumna-redis` (`bench/bench_cache_formats.av`, 1,000 cached `:get` records + 200 cached 50-record `:find` pages = 1,201 Redis keys, median of 3 rounds against live Docker `redis:7-alpine`):

| Cache Format | `:get` Hit (ops/s) | `:find` 50-Rec Hit (ops/s) | `:find` Entry Size | Redis Dataset Delta (1,201 keys) | Client Peak RSS |
| --- | ---: | ---: | ---: | ---: | ---: |
| `:json` (default, `compress_above: 0`) | 9,289 | 1,983 | 15,981 B | 3.65 MiB (1.00×) | 9.95 MiB |
| `:msgpack` (`compress_above: 0`) | 9,205 (-0.9%) | **2,456 (+23.9%)** | 14,123 B (-11.6%) | 3.21 MiB (-12.0%) | 9.77 MiB |
| `:msgpack` + LZ4 (`compress_above: 256`) | 8,537 (-8.1%) | **2,512 (+26.7%)** | **1,885 B (-88.2%)** | **0.87 MiB (-76.2%, 4.20× less RAM)** | 10.36 MiB |

`:json` stays human-inspectable in `redis-cli` and fastest for tiny single-record `:get` hits; `:msgpack` + `compress_above: 256` trades ~8% on small `:get` hits for **4.20× less Redis RAM** and **+26.7% faster** multi-record `:find` cache hits.

---

## Examples

Runnable examples live in `examples/`:

- [examples/messages.av](examples/messages.av) — Validated CRUD service with CORS, logging, and timestamp injection.
- [examples/jwt.av](examples/jwt.av) — JWT issuance via `app.action("/login")` and protected routes via `s.jwt(...)`.
- [examples/session.av](examples/session.av) — Cookie-based sessions with `Session.start`, `Session.rotate`, and `Session.stop`.
- [examples/user_posts.av](examples/user_posts.av) — Multi-service SQLite Users + Posts API with unique email, indexed `user_id`, and author attachment.

---

## Architecture and Module Layout

The public surface is re-exported through [alumna.av](alumna.av), backed by focused modules under `alumna/`:

- `alumna/types.av` — `AnyData`, `Record`, `dig_*` path helpers, and deep cloning.
- `alumna/json_codec.av` & `alumna/msgpack.av` — JSON and MessagePack codecs with strict non-finite float rejection and content negotiation.
- `alumna/error.av` — `ServiceError` (with HTTP status mapping), `StoreError`, and `BuildError`.
- `alumna/formats.av` & `alumna/schema.av` — Built-in formats, `CustomFormat`, immutable `Schema`, coercion, defaults, `$unset`, and indexes.
- `alumna/context.av` — `Context` (`pub get` metadata, typed internal fields), `Method`, `Phase`, `Scope`, `Provider`, `Result` ADT, `HeadersView`, `ParamsView`, `HttpOverrides`, and `Cookie`.
- `alumna/query.av` — Query parser, limit caps, typed filter coercion, and order-invariant cache fingerprints.
- `alumna/engine.av` — Deterministic `before` -> service -> `after` -> `after_commit` -> `on_error` rule engine and `ctx.call(...)`.
- `alumna/service.av` & `alumna/sqlite.av` — `Service`, `MemoryService`, and WAL `SqliteService` (concurrent reader pool, expression indexes, SQL pushdown).
- `alumna/static.av` — `StaticMount` and `app.static_dir(...)` mtime-validated static file server.
- `alumna/rules.av` — Built-in rules (`validate`, `timestamp`, `cors`, `logger`, `rate_limit`, `cache`, `Session`, `jwt_rule`).
- `alumna/cache.av`, `alumna/connections.av`, `alumna/mail.av`, `alumna/trust.av` — `Cache`, `Connections`, `Mailer`, and CIDR-aware proxy trust.
- `alumna/router.av` & `alumna/app.av` — Segment-aware router, fluent `App`, `CompiledApp`, and `App.listen(...)` lifecycle.
- `alumna/testing.av` — `AppClient`, `SocketClient`, `run_rule`, `build_ctx`, and `run_adapter_suite`.

---

## Design Decisions and Trade-offs

- **Rules instead of implicit middleware:** Every hook declares an explicit phase (`before`, `after`, `after_commit`, `on_error`) and explicit method scope (`on:`), making the execution path visible at registration time.
- **No hidden resolvers:** Payload transformations live in explicit `after` rules on `ctx.result`, keeping control flow easy to trace and debug.
- **Typed `AnyData` & `Result` ADT:** Services, rules, and codecs operate on native Avant values and `Result` (`one`/`many`/`none`) without intermediate DOM wrappers, keeping JSON and MessagePack serialization fast and format-agnostic.
- **Value errors (`ServiceError`, `StoreError`, `MailError`, `BuildError`):** Expected error paths return lightweight error values through Avant unions rather than unwinding stacks or panicking.
- **Flat routing:** Services mount at top-level resource paths (`/posts?user_id=123`) for fast O(1) routing and predictable cache invalidation.
- **Compile-time thread safety:** `const class` immutability and `sync.Mutex` isolation eliminate data races across multi-threaded event loops at compile time.

See [DIVERGENCES.md](DIVERGENCES.md) for a detailed comparison of intentional improvements over the original Crystal Alumna implementation.

---

## Contributing

Contributions are welcome. The repository uses a three-tier verification strategy: bottom-up unit tests (`tests/unit/`), top-down HTTP/WebSocket API tests (`tests/api/`), and parallel mutation testing on core modules (`--mutate --mutate-min`).

Run the fast check script for formatting, examples, and tests:

```sh
git clone https://github.com/alumna/backend
cd avant-alumna
sh tools/check-examples.sh
```

Run all three tiers (including `--coverage --coverage-full-lines` and `--mutate`) with:

```sh
sh tools/verify.sh
```

---

## License

MIT
