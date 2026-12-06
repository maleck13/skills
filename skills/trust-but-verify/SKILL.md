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

- **For a GitHub PR URL/number:** Fetch PR metadata (title, description, base/head refs, file list), CI check statuses (plus failing job logs if any checks are red), and the PR diff (excluding generated lockfiles or `*.pb.go` / `*_gen.go` boilerplate from noise, while keeping filenames visible so the Test Auditor confirms exclusion).
- **For a local branch/diff:** Capture `git diff <base>...HEAD`, changed file list, and current test/CI status.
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

### 3. Synthesize the Merge Confidence Brief

Once both subagents complete, merge their reports into one concise, decision-ready brief:

1. **Combined Merge Verdict** — Apply this strict gating rule:
   - **`Trust & Merge`** — Code Reviewer = `APPROVE` (zero Critical/Important issues) **AND** Test Auditor = `Trust Tests and Merge` **AND** required CI checks pass (append `(provisional — pending local go test -race)` if tests could not be executed locally).
   - **`Fix Gaps Before Merge`** — Core design is sound, but specific Critical/Important issues, failing CI checks, or surviving sabotages must be addressed first.
   - **`Full Manual Review Required`** — Test Auditor = `Manual Code Review Required` (weak/tautological tests or `-race` failure) **OR** Code Reviewer flags systemic Critical security/architectural defects.
2. **High-Confidence Blockers (Agreed by Both Agents)** — Deduplicated items flagged independently by *both* subagents (highest signal; fix first).
3. **Implementation & Architecture Findings (Code Reviewer)** — Unique Critical/Important findings not covered by the test audit (ordering/concurrency races, API limits, security, doc drift).
4. **Test-Trust & Sabotage Gaps (Test Auditor)** — Compact Contract Coverage summary + unique surviving sabotages and missing test contracts that prevent trusting the suite.
5. **Where You Need to Look** — Exact `file:line` shortlist of the areas the human reviewer should inspect directly (explicitly noting which parts of the PR are already backed by strong tests + clean implementation review and can be skimmed).

## Gotchas

- **Never collapse both roles into one subagent turn on large PRs:** Single-context two-pass reviews dilute attention and tend to drop subtle ordering or implementation checks on Pass 2. Always fan out two separate fresh subagents.
- **Never run in the authoring session:** If the agent that wrote the code runs the review, contract-first verification breaks.
- **Keep calibration honest:** When both subagents pass a clean PR, award **`Trust & Merge`** cleanly — do not invent blockers during synthesis.
