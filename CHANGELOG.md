# Alumna for Avant Changelog

## 0.5.0 - 2026-12-29

### Added

* **WebSocket binary MessagePack + selective LZ4 framing (`alumna/msgpack.av`, `alumna/app.av`, `alumna/connections.av`, `alumna/testing.av`):**
  * Added `msgpack.encode_envelope` and `msgpack.decode_envelope` (`0x00` raw MessagePack, `0x01` LZ4-compressed MessagePack when raw size `>= 256` bytes and compression strictly shrinks the payload), enforcing strict `max_uncompressed` limits (`413 Payload Too Large` on oversized wire or LZ4 payloads; `400` on corrupt frames).
  * Added `CompiledApp.ws_process_binary` and binary WebSocket dispatch in `mount_server` sharing the exact same `ws_dispatch_frame` pipeline as JSON text frames, keeping JSON text frames as default and 100% backward-compatible.
  * Added `Connections.send_topic_bytes` / `MemoryConnections.send_topic_bytes` for lock-free binary topic fan-out (with a backward-compatible default closure parameter on `Connections.new`).
  * Added `SocketClient.send_raw_binary` and `SocketClient.call_binary` for in-memory binary WebSocket testing.

### Changed

* **`Session.rule` error distinction (`alumna/rules.av`):** returns `401 "Missing session"` when no session cookie (or an empty cookie) is sent, and `401 "Invalid or expired session"` when a non-empty cookie is present but missing, expired, or corrupt.
* Updated `README.md` repository URLs to `github.com/alumna/backend`.

## 0.4.0 - 2026-12-22

### Added

* **Binary MessagePack & adaptive LZ4 caching (`alumna/rules.av`, `alumna/msgpack.av`, `alumna/app.av`):** added `CacheFormat` (`:json` default, `:msgpack`) and `compress_above: Int = 0` to `alumna.cache(...)` and `ServiceConfig.cache(...)`. Payloads at or above `compress_above` are compressed with raw `std.lz4` whenever compression shrinks the entry, with a 64 MiB decompression cap and automatic eviction on corrupt or mismatched frames. Added `msgpack.decode_records`.
* **Structured cache key parsing (`alumna/cache.av`):** added `CacheKeyKind`, `ParsedCacheKey`, and `parse_cache_key` for deterministic, length-prefixed service cache key parsing by external cache adapters (such as Redis Cluster hash-tagging).
* **Extended query operators (`alumna/query.av`, `alumna/service.av`, `alumna/sqlite.av`):** added `$regex`, `$exists`, `$contains`, and `$or` with full parity across `MemoryService` and `SqliteService` plus safe regex length validation and order-invariant query fingerprinting.
* **Conditional atomic updates (`alumna/service.av`, `alumna/sqlite.av`):** added `Service.patch_where` / `patch_where_fn` for optimistic concurrency and precondition-guarded patches across adapters.
* **Context query ergonomics (`alumna/context.av`):** added `Context(query_entries:)` constructor support and `Context.with_query(...)`.
* **CI workflow (`.github/workflows/ci.yml`):** added GitHub Actions CI running format checks, example type-checks, unit tests with coverage, and full API/E2E tests on every push and PR to `master`.

### Performance

* **Redis cache format comparison (`alumna-redis`, 1,000 `:get` keys + 200 50-record `:find` pages, median of 3 rounds):** `format: :msgpack, compress_above: 256` reduces Redis dataset RAM by **76.2% (4.20×)** (`3.65 MiB` → `0.87 MiB`) and improves 50-record `:find` cache hit throughput by **+26.7%** (`1,983` → `2,512 ops/s`) over `:json`.

### Changed

* Updated `alumna/rules.av` to emit `Retry-After` on `429 Too Many Requests`, returned plain JSON objects for singleton `app.action(..., on: :find)` endpoints, and adopted Avant v0.86.0 `Buf.push_i32_le` for LZ4 cache headers.

## 0.3.0 - 2026-12-20

### Added

* **Static file serving (`alumna/static.av`, `App.static_dir`):** added `StaticMount` and `app.static_dir(prefix, dir, precompressed:, max_entries:, max_file_bytes:)` with nanosecond `fs.mtime_ns`-validated in-memory caching, case-insensitive MIME detection (`mime_type_for`), `HEAD` `Content-Length` preservation, RFC 9110 `Accept-Encoding` (`gzip`/`x-gzip`, `q=0`, `Vary: Accept-Encoding`) `.gz` sidecar negotiation with stale/orphaned sidecar protection, path-traversal / `.` / `//` blocking, uncached serving for files above `max_file_bytes`, and root-mount fallthrough to API routes.
* **Concurrent SQLite WAL reader pool (`alumna/sqlite.av`):** added `read_conns: Int = 4` (capped at `16`) to `SqliteService.open(...)`, pooling independent `PRAGMA query_only=ON` WAL reader connections dispatched round-robin via `sync.AtomicInt` for named file-backed databases (falling back to the writer for `:memory:`, `file::memory:*`, `""` private temp databases, and `read_conns <= 0`), closed cleanly in `SqliteService.close()`.

### Performance

* **Zero-closure routing & JSON response fast path (`alumna/app.av`, `alumna/router.av`):** replaced the per-request route-resolution closure in `CompiledApp.handle_http` with `CompiledApp.resolve_service` and routed `:json` responses directly through `http.Response.json`.
* **8-core high-concurrency benchmarks (`wrk -t8 -c512`, 8 worker threads, `0` errors):** `app.static_dir` (`.gz` sidecar) `157,327 req/s`, `MemoryService GET /:id` `354,811 req/s`, `MemoryService POST /` `138,961 req/s`, `MemoryService PATCH /:id` `100,735 req/s`, and `SqliteService GET /:id` (4 WAL readers) `167,818 req/s`.

### Changed

* Updated `README.md` with `StaticMount` / `app.static_dir(...)`, concurrent SQLite WAL reader documentation, and 8-core benchmark tables, and expanded `tests/test_security_hardening_and_lifecycle.av` (177/177 assertions across 5 suites).

## 0.2.0 - 2026-12-19

### Added

* Single-import public facade (`alumna.av`) using `pub import` re-exports backed by focused internal modules under `alumna/`.
* Trailing-lambda DSL for service configuration (`app.memory("/messages", schema: sc) (s) { ... }`), non-CRUD action endpoints (`app.action("/health", on: :find) (ctx) { ... }`), and single-method service overrides (`Service.with_find`/`with_get`/`with_create`/`with_update`/`with_patch`/`with_remove`).
* Full `App.listen(...)` production lifecycle with `SIGINT`/`SIGTERM` graceful drain, optional `0600` Unix domain socket (`provider: :local`), periodic `app.every(Duration)` jobs, and idempotent LIFO `on_stop` hooks.
* Persistent WAL `SqliteService` with `PRAGMA synchronous=NORMAL`, cached prepared statements, SQLite expression/unique/compound/partial indexes, indexed SQL uniqueness checks, and SQL `WHERE`/`ORDER BY`/`LIMIT`/`OFFSET` pushdown with `MemoryService` parity.
* `BuildError` centralized configuration validation at `app.compile()`, `Result` ADT (`one`/`many`/`none`), `Provider` enum, `std.time.Duration` across all timeouts/TTLs/windows, `pub get` read-only `Context` metadata, and typed internal context fields (`session_id`, `req_t0`, `cache_hit`, `cache_fgen`).
* `DIVERGENCES.md` and `tools/check-examples.sh` (verifying formatting, all examples, README Quick Start, and the full test suite).

### Performance

* **In-Memory CRUD (`wrk -t4 -c64`, 4 threads):** zero-allocation `HeadersView.from_http`, lazy `HttpOverrides`, direct Hash iteration in `msgpack`, atomic `apply_patch_record`, single-encode `create`/`update`, and optimistic versioned CAS `MemoryService.patch` lifted throughput to `117,149 req/s` CREATE (+28%), `166,646 req/s` READ (+7%), `110,496 req/s` UPDATE (+24%), and `168,131 req/s` DELETE at `62.3 MiB` peak RSS.
* **SQLite CRUD (`wrk -t4 -c64`, 4 threads):** cached prepared statements, `PRAGMA synchronous=NORMAL`, and single-encode JSON ID splicing lifted throughput to `24,938 req/s` CREATE (+58%), `105,144 req/s` READ (+111%), `39,243 req/s` UPDATE (+75%), and `42,006 req/s` DELETE (+33%) at `12.7 MiB` peak RSS.
* **SQLite 10,000-row filtered+sorted+paginated `find`:** `70 µs/query` with expression indexes + SQL pushdown vs. `22,618 µs/query` full-scan fallback (`323×` faster).

### Fixed

* Hardened MessagePack non-finite float encoding, `HeadersView` case-insensitivity, root-mounted `/:id` routing, 204/302 empty `Content-Type`, `X-Forwarded-For` 2048-byte cap and no-fallthrough to `X-Real-IP`, strict `$sort` parsing, `Schema` ISO-8601/Bytes coercion and UTF-8 character length checks, `$unset` with `required_on`, `Session.rotate` failure safety, route-before-body-decode, WS frame validation, and SQLite `$ne`/`$nin` NULL three-valued logic.
