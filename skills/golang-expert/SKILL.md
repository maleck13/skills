---
name: golang-expert
description: >-
  Use when writing, reviewing, debugging, or refactoring Go code — any `.go` file,
  `go.mod`, Go package, CLI, library, or HTTP/database service. Covers version gating,
  idiomatic simplicity, package & interface design, concurrency, error handling,
  modern stdlib, HTTP/context lifecycle, and testing. Current through Go 1.27.
---

# Idiomatic Go

Distilled engineering guidelines for writing clear, minimal, safe, and idiomatic Go.

## 1. Check the Module's Go Version Floor First

Before recommending or writing any version-gated feature, read the `go` directive in `go.mod` (and any `//go:build` constraint on the target file).

- Never use a language or stdlib feature newer than the module's floor.
- Never raise `go.mod`'s `go` directive merely for a convenience helper without explicit user approval.
- Never flag an idiom as obsolete if the module's floor cannot reach its replacement, and never emit pre-1.22 workarounds (like `v := v` loop captures) when the floor allows the modern form.
- Run `go vet ./...` (or `go test ./...`, which includes `stdversion` on Go 1.27+) to catch stdlib symbols newer than the floor. Remember `stdversion` only checks stdlib symbols—gate language features (`new(expr)`, range-over-func, etc.) by hand.

### Quick Version-Floor Cheat Sheet

| Floor | Key Feature | Legacy Fallback Below Floor |
| :--- | :--- | :--- |
| Go 1.21 | `slog`, `slices`, `maps`, `cmp`, `errors.Join`, `sync.OnceValue`, `clear`, `min`/`max` | `log`, custom loops/helpers |
| Go 1.22 | Per-iteration loop variables; `net/http` `ServeMux` method/path patterns (`GET /items/{id}`); `math/rand/v2`; `range n` | `v := v` capture; `r.Method` switch |
| Go 1.23 | `iter` (range-over-func), `slices`/`maps` iterator helpers | Slice materialization |
| Go 1.24 | `os.Root` directory confinement; `t.Context()`; `go.mod` `tool` directive; `omitzero` JSON tag | Manual `context.WithCancel` + `t.Cleanup` |
| Go 1.25 | `sync.WaitGroup.Go`; `testing/synctest` | Manual `wg.Add(1)` / `defer wg.Done()` |
| Go 1.26 | `errors.AsType[T](err)`; `new(expr)` pointer construction | `var t T; errors.As(err, &t)`; `v := expr; &v` |
| Go 1.27 | `stdversion` enabled by default in `go test`; GA `goroutineleak` pprof profile; `uuid` package; `encoding/json/v2` (stricter defaults); generic methods; nested struct literal selectors | Run `go vet ./...` explicitly; `encoding/json` v1; external UUID dep |

## 2. Core Principles & Necessity Ladder

**Core principles:**
- **Clear over clever:** Linear, obvious control flow; omit `Get` prefixes on getters (`User(id)` / `LookupUser(id)`).
- **Make the zero value useful:** Types like `sync.Mutex` and `bytes.Buffer` work without constructors.
- **Return early, keep the happy path left:** Handle errors and edge cases immediately; avoid `else` after `return`.
- **Fix root causes:** Search callers before editing; one guard where callers converge beats patching each call site.
- **Name accepted ceilings:** Record deliberate simplifications inline (e.g., `// limit: whole-table lock; shard by key if throughput matters`).

**Necessity ladder** — stop at the first rung that holds (after reading the relevant code):
1. **Does this need to exist?** Skip speculative abstractions ("we'll want it later").
2. **Does the repo already have it?** Reuse existing helpers, types, or patterns.
3. **Does the standard library do it?** Prefer `net/http`, `slog`, `slices`/`maps`/`cmp`, `errors.Join`, `//go:embed`, `os.Root`, `sync.OnceValue`.
4. **Does the toolchain/platform do it?** Prefer DB constraints/unique indexes, build tags, `go.mod` `tool` directive over custom code/scripts.
5. **Is it already in `go.mod`?** Reuse existing dependencies before adding new ones; don't add a module for a few lines of code.
6. **Can it be one line?** Write the one line.
7. **Only then, the minimum that works** — no single-impl interfaces, single-product factories, or unused config knobs.

**Never cut:** trust-boundary validation, error checks that prevent data loss, security controls, resource cleanup (`defer`), concurrency safety (mutexes/locks), or tests for non-trivial logic.

## 3. Package & API Design

- **Start flat, split by domain — not layers:** Small tools/services can live at module root (`main.go` + cohesive files). When distinct domains emerge (e.g., `auth/`, `billing/`, `jobs/`, `store/`, `httpapi/`), keep packages one level deep.
  - Reject Java/Spring layer folders (`service/`, `repository/`, `controller/`, `domain/`) and grab-bags (`utils/`, `helpers/`, `common/`).
  - Imports point strictly one way (no cycles; nothing imports `main`).
  - Keep tightly coupled pieces together (e.g., HTTP handlers + their embedded templates).
- **Use `internal/` purposefully:** For libraries, use at most one level (`internal/store`) to prevent external imports. For applications, `internal/` is optional—skip it in small single-binary apps, keep it when you already have it or want compiler-enforced boundaries between subsystems.
- **When to split a file or god struct:** Split when testing one concern forces booting unrelated subsystems, when one mutex guards unrelated state, or when imports/fields partition cleanly. Always move state and its mutex together with unexported fields.
- **Interfaces:**
  - Discover, don't design upfront—write concrete types first.
  - Define interfaces in the **consumer** package, not the implementing package.
  - **Accept interfaces, return structs** (smallest input interface needed, concrete return type).
- **Libraries:** Prefer a primary domain struct (`db, err := store.Open(...)`) with stateless methods over package-level globals or passing config structs to every function.
- **Functional options:** Use `type Option func(*Server)` only when a constructor has multiple genuinely optional parameters. Use `new(expr)` (Go 1.26+) for optional pointer fields.

## 4. Error Handling

- Handle errors explicitly as values; wrap with context for what failed (`fmt.Errorf("loading user %s: %w", id, err)`), not stack traces.
- Define sentinel errors once at package level (`var ErrNotFound = errors.New("not found")`). Never create ad-hoc `errors.New("not found")` at return sites.
- Match wrapped errors with `errors.Is` (never `==` or string matching).
- Extract typed errors with `errors.AsType[T](err)` on Go 1.26+ or `errors.As(err, &target)` below Go 1.26.
- Aggregate multiple independent errors with `errors.Join`.

## 5. Concurrency & Resource Safety

- **Never start a goroutine without a clear exit condition** (typically `ctx.Done()` or a closed channel).
- **Bounded concurrency:** Prefer `golang.org/x/sync/errgroup` with `SetLimit(n)` when already in `go.mod` or when errors/cancellation matter; avoid rigid hand-rolled worker pools.
- **Simple fan-out without errors:** Use `sync.WaitGroup.Go` (Go 1.25+) or standard `Add`/`Done` below Go 1.25.
- **Coordinate with channels, protect state with mutexes.** Never copy a `sync.Mutex` or hold a DB transaction/lock across an external HTTP call.
- On Go 1.27+, inspect `pprof.Lookup("goroutineleak")` when diagnosing blocked/leaked goroutines. Note it is reachability-based and cannot detect blocks reachable from globals or runnable goroutines.

## 6. HTTP, Context, Database & Logging

- **Context propagation:** Pass `ctx context.Context` as the first parameter for I/O, RPC, and cancellable work. Never store `context.Context` in a struct.
- **Explicit HTTP timeouts:** Never use `http.DefaultClient` or bare `http.ListenAndServe` in production—set `http.Client{Timeout: ...}` and server `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout`, plus graceful shutdown via `signal.NotifyContext`.
- **Bound untrusted input:** Wrap request/response bodies with `http.MaxBytesReader` or `io.LimitReader`. Always close `resp.Body` and check `resp.StatusCode`.
- **File path safety:** For untrusted paths on Go 1.24+, use `os.Root` for traversal-resistant confinement (it guards against `..`/symlink escapes and Windows reserved device names like `CON`, `NUL`, `COM1`).
- **Database hygiene:** Close `rows` with `defer rows.Close()`, check `rows.Err()`, use parameterized queries exclusively, and roll back uncommitted transactions with `defer tx.Rollback(ctx)`.
- **Logging:** Prefer structured `log/slog` (Go 1.21+); never log secrets, tokens, or PII.

## 7. Testing & Verification

- **Table-driven tests:** Group related cases in a slice of structs and run each with `t.Run`.
- **Real seams over mocks:** Prefer small consumer interfaces + simple in-memory fakes and `net/http/httptest` over heavy mock frameworks.
- **Lifecycle helpers:** Use `t.TempDir()`, `t.Setenv()`, `t.Cleanup()`, and `t.Context()` (Go 1.24+).
- **No tautological tests:** Every new test must exercise the changed production code and **fail** if the production change is reverted.
- **Standard verification gate:** Run `go vet ./...`, `go test -race ./...`, and `go build ./...` (or the target binary) before reporting completion.
