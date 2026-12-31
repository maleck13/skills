---
name: trust-but-verify
description: >-
  Orchestrate a two-agent PR confidence review that pairs a language-specific
  test-contract audit (e.g., go-test-audit) with a 5-axis implementation code
  review (e.g., agent-skills code-reviewer) in two fresh parallel subagents.
  Use when the user asks to trust-but-verify a PR or diff, evaluate shipping
  confidence without reading every line of implementation, or run a combined
  test-audit and code review before merging.
---

# Trust But Verify (Two-Agent PR Review Orchestrator)

Build high shipping confidence on a PR or diff without needing to read every line of implementation manually by dispatching **two fresh, independent subagents in parallel** and synthesizing their findings into a single merge brief.

Why two separate subagents instead of one:
- **Zero confirmation bias on tests:** The Test Auditor reads specs/contracts and tests *before* implementation bodies, catching tautological tests, no-op assertions, and surviving sabotages that implementation-first reviewers gloss over.
- **Zero attention dilution on code:** The Code Reviewer dedicates its full context to Correctness, Readability, Architecture, Security, and Performance — catching ordering hazards, concurrency/TOCTOU bugs, API limits, and doc drift that a test-focused audit misses.

## When to Use

- Evaluating whether a PR or large AI-authored diff can be safely merged without full line-by-line human review.
- Auditing a PR that changes both production code and tests across unit, integration, or E2E layers.
- Producing a short, prioritized **"Where You Need to Look"** list when a PR is not yet ready to merge.

## Steps

### 1. Gather Shared PR Context (Coordinator)

Before spawning subagents, collect the shared inputs once so both agents review the exact same snapshot:

- **For a GitHub PR URL/number:** Prefer GitHub MCP or harness PR tools (falling back to `gh`) to fetch PR metadata (title, description, base/head refs, file list), CI check statuses (plus failing job logs if any checks are red), and the PR diff (excluding generated lockfiles or `*.pb.go` / `*_gen.go` boilerplate from noise, while keeping filenames visible so the Test Auditor confirms exclusion).
- **For a local branch/diff:** Capture `git diff <base>...HEAD`, changed file list, and current test/CI status.
- **Coordinator-only blast-radius & refactor separation (do NOT pass to Subagent A):** Note any large mechanical refactor commits/file splits separately from behavioral changes, and ground caller blast radius before synthesis—preferring `gopls` MCP in Go repos for exact type-checked references and dead-code checks, and using a code graph like `codebase-memory-mcp` (`check_index_coverage` + inbound `trace_path`) when available—so the coordinator can build an accurate orientation map during synthesis.
- Detect the primary language(s) in the diff to select the right Test Auditor skill:
  - **Go (`*.go`):** `go-test-audit`
  - *(Extensible: add `rust-test-audit`, `ts-test-audit`, etc. as they are created.)*

### 2. Fan Out Two Fresh Subagents in Parallel

Spawn **two independent subagents simultaneously** with clean contexts (never reuse the authoring session):

1. **Subagent A — Test & Contract Auditor**
   - **Skill:** Load and strictly follow the language-specific test-audit skill (e.g., `go-test-audit/SKILL.md`).
   - **Brief:** Review the PR/diff strictly contract-first (PR description + docs/interfaces → test files → implementation sabotage check + `go test -race` / mutation commands). Return the exact 4-section output: `Contract Coverage Matrix`, `Sabotage Findings` (including `Production Defects Surfaced`), `High-Value Test Additions`, and `Shipping Confidence Verdict`.
2. **Subagent B — Implementation Code Reviewer**
   - **Skill/Persona:** Load and follow `agent-skills` `code-review-and-quality` + `code-reviewer` (if installed); otherwise conduct a full 5-axis Staff Engineer review across **Correctness, Readability, Architecture, Security, and Performance** with `Critical` / `Important` / `Suggestion` severity labels and `APPROVE` / `REQUEST CHANGES` verdict.
   - **Brief:** Review the full PR diff and CI status for implementation bugs, ordering/concurrency hazards, resource/API limits, security boundaries, architectural fit, and documentation alignment.

Do **not** let Subagent A and Subagent B see each other's outputs before completing.

Include this finding requirement in **both subagent briefs**, alongside the invoked skills' output requirements:

> For each issue, explain **user impact**, **technical detail**, and **how to fix it**. Start with who is affected, the triggering conditions, and the observable consequence in plain language. Then cite the exact `file:line` and explain the cause and supporting evidence. Recommend a concrete correction and the test or check that would verify it. For a test gap or surviving sabotage, describe the regression that could escape detection; do not present it as a confirmed production defect. State when impact is inferred or unknown, and do not invent user harm for maintenance-only issues.

Apply this priority rubric in **both subagent briefs and the coordinator's synthesis**:

- Base priority on the consequence for users: affected workflow, seriousness of harm, likelihood under realistic conditions, number of users affected, and ability to recover or work around it. Explain the priority in one plain-language sentence using the available evidence; leave unknown factors explicit.
- **Critical:** Credible risk of severe harm such as data loss, unauthorised access, or loss of an essential service with no practical recovery or workaround. Rare triggers do not automatically lower severe, irreversible risks.
- **Important:** A supported workflow fails, produces incorrect results, or suffers material degradation under realistic conditions, with meaningful user impact.
- **Suggestion:** Limited inconvenience, maintenance improvements, or defence against speculative regressions without evidence of material user impact. Identify maintenance-only benefits directly.
- A technical category (race, security, architecture, missing test) does not establish priority by itself. For test gaps, assess the user consequence of the regression that could escape and the evidence that this is a realistic risk, rather than the amount of missing coverage.
- Keep confidence separate from priority. Agreement by both agents strengthens confidence in a finding; it does not increase its user impact. A well-supported issue found by only one agent can still be the highest-priority blocker.

### 3. Synthesize the Merge Confidence Brief

Once both subagents complete, merge their reports into one concise, decision-ready brief:

Preserve **user impact → technical detail → fix and verification** for every reported issue, including deduplicated blockers and test gaps. Keep each finding compact, but do not reduce it to a technical label or file reference. If a subagent omits required detail, obtain clarification or fill it from verified evidence; explicitly mark anything still unknown.

1. **Combined Merge Verdict** — Apply this strict gating rule:
   - **`Trust & Merge`** — Code Reviewer = `APPROVE` (zero Critical/Important issues) **AND** Test Auditor = `Trust Tests and Merge` **AND** required CI checks pass (append `(provisional — pending local go test -race)` if tests could not be executed locally).
   - **`Fix Gaps Before Merge`** — Core design is sound, but specific Critical/Important issues, failing CI checks, or surviving sabotages must be addressed first.
   - **`Full Manual Review Required`** — Test Auditor = `Manual Code Review Required` (weak/tautological tests or `-race` failure) **OR** Code Reviewer flags systemic Critical security/architectural defects.
2. **System Orientation (Mental-Model Sync)** — Keep the reviewer cognizant of how the codebase evolved, even when the PR earns **`Trust & Merge`**:
   - Separate mechanical refactor noise (pure file splits, renames, generated churn) from behavioral changes and state what takes effect immediately at runtime versus any dormant wiring awaiting a follow-up PR.
   - Summarize the change in **execution-path order** (entry points / callers -> core orchestration or domain logic -> storage, cache, or external boundaries), citing exact `file:line` links and any cross-layer caller seams uncovered by graph traces or Subagent B.
   - **Optional visual flow map (multi-layer or mixed-refactor PRs only):** When the PR crosses multiple architectural layers or mixes a large mechanical refactor with behavioral fixes, and the active harness provides `html_preview` + `html_render`, render a compact tabbed HTML execution-path and boundary diagram (following `html_render` theme rules, verified via `html_preview` first, with clickable GitHub `blob/<head-sha>/<path>#L<line>` links when reviewing a GitHub PR or pushed commit while keeping local T3 Code file links in the Markdown brief, and without restating the diagram in prose). Skip the visual on simple single-layer PRs to keep cost and latency low.
3. **Findings Ranked by User Impact** — One deduplicated list across implementation defects and test gaps, highest priority first. For each finding, include its priority and impact-based rationale, technical detail, fix and verification, and whether it came from one or both agents. Clearly identify merge blockers; put Suggestions after Critical/Important issues.
4. **Test-Trust & Sabotage Summary** — Compact Contract Coverage summary and verification results, referencing ranked findings for surviving sabotages and missing contracts rather than repeating them.
5. **Where You Need to Look & Claims to Challenge** — Exact `file:line` shortlist ordered by user impact, stating which user workflow each area puts at risk, plus 2–3 falsifiable behavioral claims or caller-contract assumptions worth sanity-checking even when tests pass (explicitly noting which parts of the PR are already backed by strong tests + clean implementation review and can be skimmed).

## Gotchas

- **Never collapse both roles into one subagent turn on large PRs:** Single-context two-pass reviews dilute attention and tend to drop subtle ordering or implementation checks on Pass 2. Always fan out two separate fresh subagents.
- **Never pass the coordinator's orientation map or implementation walkthrough to Subagent A:** Subagent A must stay strictly contract-first (PR specs/docs -> tests -> implementation sabotage). Keep orientation synthesis in the coordinator after both subagents complete.
- **Never run in the authoring session:** If the agent that wrote the code runs the review, contract-first verification breaks.
- **Keep calibration honest:** When both subagents pass a clean PR, award **`Trust & Merge`** cleanly — do not invent blockers during synthesis.
