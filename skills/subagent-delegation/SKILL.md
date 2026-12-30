---
name: subagent-delegation
description: >-
  Orchestrate coding, refactoring, and test tasks through delegated subagents
  across any model or harness. Use when splitting implementation across
  subagents, writing self-contained briefs with scoped context and skill
  handoffs, enforcing test falsification, and gating subagent diffs before
  acceptance.
---

# Subagent Delegation

Delegate small, clear slices that can be reviewed quickly and easily in one PR, without losing architectural coherence, leaking context across modules, or accepting tautological AI tests. The orchestrator owns cross-module contracts, brief quality, diff review, and user communication; subagents execute isolated slices.

## When to Use

- Delegating feature work, refactors, or test additions to one or more coding subagents.
- Coordinating multi-stack or multi-module changes where shared wire, API, or type contracts must stay in lockstep.
- Working in repositories with scoped area guides or constraints files that subagents will not auto-load.

## Steps

### 1. Confirm Target Subagent & Execution Mode

Subagent runners, providers, and isolation capabilities vary across environments. Before spawning the first coding subagent:

1. Discover the available delegation targets in the current environment (e.g., native subagent tools, configured external runners/providers, worktree isolation options) and check whether the repository's `AGENTS.md` suggests a default.
2. Unless the user already specified the target subagent for this task, **ask the user which subagent/runner to use**, listing the available choices in this environment (along with isolation mode if concurrent edits could collide).
3. Respect availability limits strictly: if a chosen runner fails or rejects work due to capacity or quota, report the block to the user rather than silently switching to a different model or runner.

### 2. Lock Contracts & Partition Scope (Parent)

Before writing any child brief:

- **Lock shared contracts first:** Define or update shared schemas, JSON payloads, native bridge records, public interfaces, or type contracts in the parent (or freeze them explicitly in the brief) before fanning out area-specific children.
- **Small, clear, single-PR-reviewable slices:** Every task handed to a subagent must be small, unambiguous, and intended to be reviewed quickly and easily in one PR. Scope each delegated run to one cohesive area, module, stack, or layer rather than handing an entire cross-cutting feature to one child. Split multi-layer work bottom-up into thin, single-concern slices (~1–5 files each: pure core + unit tests → bridge/module wiring → OS service/UI) so each diff stays focused, verifiable, and easy to review.
- **Cap concurrency:** Limit parallel coding subagents (typically 1–2 at a time when sharing local build, test, or database resources) to avoid lock contention and machine thrashing.

### 3. Write a Self-Contained Brief

Delegated subagents start with **zero parent conversation history** and do not reliably inherit repo-root skill catalogs or nested `AGENTS.md` files. Include all five elements in every coding brief:

1. **Scoped context loading:** Name the exact area `AGENTS.md` (if present), `CONSTRAINTS.md` (if present), and target files to read. Explicitly instruct the child to read **only** its area's guide rather than scanning unrelated stacks.
2. **Skill handoff & gap flagging:** Select the matching domain and workflow `SKILL.md` path(s) from the parent's skill catalog and instruct the child to read them before editing (or inline the essential rules if the child's sandbox cannot read paths outside the repo). If no skill covers the child's stack or testing domain, flag the gap explicitly to the user and in the brief instead of silently omitting it.
3. **Strict ownership boundaries:** List files/directories owned, files/APIs off-limits, and state explicitly: no unasked commits, no unrelated refactors, and no touching pre-existing untracked files.
4. **Unambiguous test expectations & falsification rule:** Specify the concrete test seam or existing test file/pattern to extend (or grant explicit permission to skip adding unit tests when existing integration/E2E suites cover the path). Always include the falsification rule:
   > Every new test must exercise changed production code and **must fail** if the production change is reverted (verify this before reporting). Never add a unit test that only exercises a mocked stub or library primitive in isolation. If no clean falsifying test is warranted, add none and state what existing suites prove and what gap remains.
5. **Verification & return contract:** List exact lint, unit, integration, and build commands for that area. Require the child to return: files changed, falsification verification result, and exact pass/fail command output.

### 4. Gate Before Accepting (Parent)

Never accept subagent work based on its summary alone:

1. **Inspect full diff:** Review `git diff` and `git status` across all changed and untracked files.
2. **Actively run `code-simplification` and `code-review-and-quality` after every subagent:** Execute `code-simplification` (do not wait until the end of a milestone) alongside `code-review-and-quality` on the diff (or perform an equivalent structured check if those skills are not installed). Audit correctness, security, maintainability, emerging tech debt, dead code, unnecessary nesting, duplicate logic/effects, file bloat, and readability for both humans and future agents.
3. **Audit test falsification, cross-slice seams & proportionality:** Verify that every new test genuinely fails if the production change is reverted, reject tautological assertions and disproportionate mock-heavy harnesses, and check cross-slice seams and lifecycle hooks (shared locks across entry points, real stores vs. test doubles, permissions/throttling, teardown/cleanup) that isolated slice tests often mock away.
4. **Send fixes back to the subagent unless very small:** Default to sending review, simplification, or test findings back to the subagent rather than fixing them in the parent session or carrying tech debt forward. Fix findings directly in the parent session only when the change is very small (for example, a typo or trivial one-line cleanup). Re-run affected checks after the final edit.
5. **Milestone verification (optional):** At PR or milestone boundaries across multiple delegated slices, run `trust-but-verify` for an independent two-agent audit.

## Gotchas

- **Never pair competing test nudges:** Asking a child to both "keep it minimal" and "verify end-to-end wiring" invites synthetic unit tests. Name the exact layer and seam instead.
- **Never trust nested auto-discovery:** Subagents launched from a workspace root often miss nested `<area>/AGENTS.md` files unless you pass the exact path.
- **Never leak parent-only secrets or assumptions:** Keep briefs self-contained without assuming the child saw prior terminal output, design rationale, or earlier failed attempts.
