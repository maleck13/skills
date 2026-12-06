---
name: go-test-audit
description: >-
  Audit Go test quality, assertion strength, concurrency safety, and contract
  coverage across unit, integration, and E2E layers. Use when the user asks to
  audit Go tests, review Go test quality, verify test contracts, run a sabotage
  or mutation check on Go tests, or evaluate whether a Go test suite catches
  real bugs.
---

# Go Test Audit

Audit the real bug-catching value of a Go test suite across unit, integration, and E2E layers. Focus on whether tests enforce business contracts and kill realistic regressions rather than relying on line coverage.

> **Standalone or orchestrated:** Can be invoked directly to audit Go tests, or dispatched as the test-audit subagent inside the `trust-but-verify` two-agent PR review workflow.

## When to Use

- Auditing a PR, diff, or existing Go package for test quality and assertion strength.
- Verifying whether test contracts are strong enough to reduce line-by-line implementation review.
- Reviewing AI-generated Go code and tests for tautological assertions, white-box coupling, or over-mocking.
- Running or preparing diff-scoped race and mutation checks (`go test -race`, `gremlins`, `gooze`).

## Steps

### 1. Extract the Contract Before Reading Implementation Bodies

Read the PR description, spec, doc comments, exported types, interfaces, constructors, sentinel/typed errors, HTTP/gRPC schemas, or CLI flags **before** reading function implementation bodies. List:

- Core invariants and state transitions (including **terminal states** like `Void`, `Expired`, `Closed`, or `Canceled` that must reject further mutations).
- Exported error contracts (sentinel errors, custom error types, wrapped causes).
- Boundary conditions (zero values, `nil`/empty slices or maps, negative/zero limits, exact `<` vs `<=` thresholds, `context.Context` cancellation/deadlines).
- Concurrency guarantees (thread safety, idempotency, locking/atomicity expectations).
- Cross-boundary contracts (DB schemas, JSON/wire serialization tags, HTTP status/headers, external API payloads).

Skip generated files matching `// Code generated .* DO NOT EDIT\.`, `*_gen.go`, `*.pb.go`, `sqlc`, or `mockgen` outputs.

### 2. Interrogate Each Test Layer

Audit the test files against the extracted contract. Flag concrete Go anti-patterns:

- **Unit Layer:**
  - **White-box coupling:** Flag public-API tests living in `package foo` instead of black-box `package foo_test` when they reach into unexported fields or helpers instead of exercising exported behavior.
  - **Weak assertions:** Flag `err == nil` / `assert.NoError` checks that fail to assert returned values or resulting state transitions (including verifying persistence via public getters after mutations).
  - **Weak or brittle error checks:** Flag shallow `err != nil` / `assert.Error` checks that omit `errors.Is` / `errors.As` verification against exported errors, and flag brittle `err.Error() == "..."` string equality checks.
  - **Tautological mocks:** Flag mocks that stub out the unit's own internals or only assert call choreography instead of observable contract outcomes.
  - **Missing boundaries & terminal states:** Flag single happy-path tests lacking table-driven boundary cases (zero, negative, empty, exact threshold) or failing to verify that terminal states reject subsequent transitions.
  - **Fuzzing opportunity:** Recommend `go test -fuzz` when testing parsers, decoders, serializers, or non-trivial input validators.
- **Integration Layer:**
  - Flag over-mocked I/O boundaries (e.g., scripted SQL mocks or fake `http.RoundTripper` / HTTP clients that bypass real serialization/query behavior) where `httptest.NewServer`, local test DBs, or `testcontainers-go` should verify schema drift, transaction rollbacks, wire round-trips, status/header handling, and `context.Context` cancellation/timeout propagation.
  - Check whether **new capabilities actually added integration-layer tests** rather than merely updating existing integration tests to keep them passing (especially when the PR claims integration coverage or introduces cross-component / API-server / storage interactions).
- **E2E, Concurrency & Time Layer:**
  - Flag happy-path-only flows missing auth/permission rejections, malformed inputs, or concurrent request coverage.
  - Flag skipped E2E/integration specs (`t.Skip` / `Skip(...)`) and discarded runtime health signals (e.g., dropped container restart counts or ignored helper errors) when they leave a claimed contract unverified end-to-end — record the unverified gap explicitly in the Contract Coverage Matrix.
  - Flag arbitrary `time.Sleep` calls or wall-clock polling loops. In Go 1.25+, recommend `testing/synctest` (`synctest.Test` / `synctest.Wait`) to test timers, retries, expiration, deadlines, and goroutine leaks deterministically in a fake-clock bubble.
  - **`testing/synctest` blocking-receive trap:** When `synctest` is already used, check whether tests perform a bare blocking channel receive (`<-done`) right after `synctest.Wait()` to verify timing or prompt cancellation. Blocking on a bubble channel allows `synctest` to silently fast-forward fake time if a goroutine finishes late; prefer a non-blocking `select { case err := <-done: ... default: t.Fatal(...) }` or asserting `time.Since(start)` equals the expected virtual duration.
  - Verify concurrent contracts are actually exercised with parallel goroutines under `-race`.

### 3. Execute Local Verification and Sabotage Check

When shell access is available, run verification directly on the target package(s) rather than guessing:

1. **Race & test run:** Run `go test -race -count=1 <pkg>` and inspect failures or race detector reports.
2. **Coverage check (diagnostic only):** Run `go test -cover <pkg>` to spot completely untouched branches, never as proof of safety.
3. **Mutation check (automated if installed, otherwise mental sabotage):**
   - If `gremlins` is installed, run `gremlins unleash --diff <base-ref>` (or `gooze --diff` if `gooze` is installed). Watch two `gremlins` traps: an empty diff falls back to mutating the whole repo, and `gremlins` only mutates covered lines, so always inspect `NOT COVERED` alongside `LIVED`.
   - Otherwise, perform a concrete **Sabotage Check**: inspect the implementation bodies and try to inject 3 to 5 realistic bugs that would **still pass** the existing test suite (e.g., flipping `<` to `<=`, dropping an error check or rollback, ignoring `ctx.Err()`, removing a `sync.Mutex` lock, skipping a state update, or swapping two fields). Cite the exact `file:line` and explain why the tests fail to catch each bug. Also provide the exact diff-scoped `gremlins` / `gooze` command the user can run locally.
   - If the existing suite kills every realistic sabotage you attempt (and `-race` passes), state that explicitly — do **not** invent contrived or generated-code mutations just to populate the list.
4. **Surface real production defects separately:** If contract inspection reveals an existing bug in production code (not merely an untested path), call it out explicitly under **Production Defects Surfaced** inside `## Sabotage Findings` so it is not buried in test advice.

### 4. Output a Shipping Confidence Verdict

Present the audit in this exact four-section structure:

1. `## Contract Coverage Matrix` — Table mapping each extracted invariant to enforcing test(s) (`Unit` / `Integration` / `E2E` / `Missing`) and assertion strength.
2. `## Sabotage Findings` — Concrete bugs that would currently survive the test suite (with `file:line` and why they survive), any **Production Defects Surfaced**, plus `go test -race` and mutation-tool results.
3. `## High-Value Test Additions` — Exact missing test cases prioritized by risk (or `None required` when contracts are solid).
4. `## Shipping Confidence Verdict` — Choose exactly one:
   - **`Trust Tests and Merge`** — Contracts are enforced with strong black-box assertions, `-race` passes, and realistic sabotages are caught; implementation review can be light.
   - **`Add Missing Contracts First`** — Core test structure is sound, but specific high-risk contract gaps listed above must be closed before trusting the suite.
   - **`Manual Code Review Required`** — Tests are too weak, white-box coupled, over-mocked, tautological, or fail `-race`.
   - **Provisional rule:** If `go test -race` could not be executed in this environment (e.g., static-only PR review or sandbox block), append `(provisional — pending local go test -race)` to `Trust Tests and Merge` so runtime verification is not mistakenly assumed.

## Gotchas & Calibration

- **Never equate line coverage with contract safety:** 90%+ coverage with shallow assertions (`err == nil`, white-box helper checks, unverified side effects) still fails this audit.
- **Exclude generated code:** Ignore `// Code generated ... DO NOT EDIT.`, `*_gen.go`, `*.pb.go`, `sqlc`, and `mockgen` files in audit findings and mutation scope.
- **Keep recommendations proportional:** Do not demand E2E tests for pure domain logic that belongs in fast unit tests, and do not demand unit mocks for DB/HTTP calls that belong in integration tests.
- **Calibrate fairly on strong suites:** When a package uses black-box `package foo_test`, verifies return values and state transitions, checks exported errors with `errors.Is`/`errors.As`, tests boundaries, handles time deterministically (`testing/synctest` or injected clock), passes `go test -race`, and kills realistic sabotages, award **`Trust Tests and Merge`**.
