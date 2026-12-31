# trust-but-verify

A personal collection of agent skills for **scoped subagent orchestration**, **fast file-by-file diff walkthroughs**, **idiomatic Go and Kubernetes controller development**, and **high PR shipping confidence without reading every line of implementation**.

- **Quick diff walkthroughs (`diff-summary`)** — Summarizes uncommitted, staged, branch, commit, or PR diffs in execution-path order with graph-grounded blast radius, refactor-vs-behavior separation, falsifiable claims to challenge, and an optional rendered flow map on multi-layer diffs.

- **Authoring & delegation (`subagent-delegation`)** — Guides an orchestrating agent through asking which environment-appropriate subagent to use, locking shared contracts before fan-out, writing zero-history briefs with skill handoffs and test falsification, and gating diffs before acceptance.
- **PR & milestone verification (`trust-but-verify` + `go-test-audit`)** — Fans out **two fresh, independent subagents in parallel**:

1. **Test & Contract Auditor (`go-test-audit`)** — Reads the PR spec/docs and tests *before* implementation bodies to eliminate confirmation bias, maps invariants into a Contract Coverage Matrix, runs race/mutation checks (`go test -race`, `gremlins` / `gooze`), and tries to inject realistic sabotages that survive the test suite.
2. **5-Axis Implementation Reviewer (`agent-skills` `code-reviewer`)** — Dedicates its full context to Correctness, Readability, Architecture, Security, and Performance to catch ordering hazards, concurrency/TOCTOU bugs, API limits, and doc drift.

The coordinator then merges both reports into a single **Merge Confidence Brief** with deduplicated blockers, a combined verdict (`Trust & Merge`, `Fix Gaps Before Merge`, or `Full Manual Review Required`), and a short **"Where You Need to Look"** `file:line` list.

---

## Dependencies

### Required: [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills)

`trust-but-verify` layers on top of **`agent-skills`** and delegates its 5-axis implementation review pass to:

- `skills/code-review-and-quality/SKILL.md`
- `skills/code-simplification/SKILL.md` (used by `subagent-delegation` during parent diff gating)
- `agents/code-reviewer.md`

Install `agent-skills` first:

**Claude Code:**
```text
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

Or clone directly from [github.com/addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) for other harnesses.

> **Fallback behavior:** If `trust-but-verify` is run in an environment where `agent-skills` is not installed, Subagent B falls back to a built-in 5-axis Staff Engineer review (Correctness, Readability, Architecture, Security, Performance), but installing `addyosmani/agent-skills` is recommended for the full review rubric and severity conventions.

### Optional Go Verification Tools

For `go-test-audit` to run automated mutation testing alongside `go test -race`:

- **Go 1.25+** (for `testing/synctest` support)
- [`gremlins`](https://github.com/go-gremlins/gremlins) or [`gooze`](https://github.com/gooze-dev/gooze) for diff-scoped mutation testing

---

## Included Skills

| Skill | Path | Role |
| --- | --- | --- |
| **`diff-summary`** | [`skills/diff-summary/SKILL.md`](skills/diff-summary/SKILL.md) | Read-only execution-path diff walkthrough skill. Separates refactor noise from behavioral changes, traces caller blast radius, surfaces falsifiable claims to challenge, and renders an optional visual flow map on multi-layer diffs. |
| **`subagent-delegation`** | [`skills/subagent-delegation/SKILL.md`](skills/subagent-delegation/SKILL.md) | Model-agnostic orchestration workflow for asking which subagent to target, locking shared contracts, handing off scoped context and skills, enforcing test falsification, and gating subagent diffs. |
| **`trust-but-verify`** | [`skills/trust-but-verify/SKILL.md`](skills/trust-but-verify/SKILL.md) | Two-agent PR review orchestrator. Fans out a language-specific test auditor + `agent-skills` `code-reviewer` in parallel and synthesizes a unified Merge Confidence Brief with a System Orientation flow map and claims to challenge. |
| **`go-test-audit`** | [`skills/go-test-audit/SKILL.md`](skills/go-test-audit/SKILL.md) | Standalone Go test-quality specialist. Audits contract coverage, black-box `package foo_test` discipline, `errors.Is`/`errors.As`, `testing/synctest` (including the blocking-receive trap), `-race`, integration/E2E coverage, and sabotage resistance. |
| **`golang-expert`** | [`skills/golang-expert/SKILL.md`](skills/golang-expert/SKILL.md) | Idiomatic Go engineering guidelines (current through Go 1.27). Covers version gating, necessity ladder, package & interface design, error handling, concurrency, HTTP/DB/context lifecycle, and testing. |
| **`kubernetes-controller-craft`** | [`skills/kubernetes-controller-craft/SKILL.md`](skills/kubernetes-controller-craft/SKILL.md) | Control-plane correctness discipline for Kubernetes controllers and operators. Covers eight adversarial axes: cache footprint, reconciliation and convergence, watches, scale, status correctness, ownership and deletion, API/security boundaries, and verification suite selection. |

*(Additional language specialists such as `rust-test-audit` can be added under `skills/` and wired into `trust-but-verify`.)*

---

## Installation

### Per-repository (`.agents/skills/` — Antigravity, Codex, T3 Code, Claude Code)

Copy the skill directories into your repository's `.agents/skills/` folder:

```bash
mkdir -p .agents/skills
cp -r skills/diff-summary skills/subagent-delegation skills/trust-but-verify skills/go-test-audit skills/golang-expert skills/kubernetes-controller-craft .agents/skills/
```

### Global install

- **Claude Code:**
  ```bash
  mkdir -p ~/.claude/skills
  cp -r skills/diff-summary skills/subagent-delegation skills/trust-but-verify skills/go-test-audit skills/golang-expert skills/kubernetes-controller-craft ~/.claude/skills/
  ```
- **Antigravity / Gemini:**
  ```bash
  mkdir -p ~/.gemini/config/skills
  cp -r skills/diff-summary skills/subagent-delegation skills/trust-but-verify skills/go-test-audit skills/golang-expert skills/kubernetes-controller-craft ~/.gemini/config/skills/
  ```
- **Codex:**
  ```bash
  mkdir -p ~/.codex/skills
  cp -r skills/diff-summary skills/subagent-delegation skills/trust-but-verify skills/go-test-audit skills/golang-expert skills/kubernetes-controller-craft ~/.codex/skills/
  ```

---

## Usage

- **File-by-file diff summary:**
  > *"Use `diff-summary` on my current changes (or `main..HEAD`)."*

- **Delegated implementation:**
  > *"Use `subagent-delegation` to implement the backend and mobile changes."*
- **Full two-agent PR review:**
  > *"Run `trust-but-verify` on PR #140 (or my current branch against `main`)."*
- **Standalone Go test audit:**
  > *"Run `go-test-audit` on `pkg/controller/praxis`."*
- **Kubernetes controller design or review:**
  > *"Use `kubernetes-controller-craft` to review this reconciler and watch wiring."*

### Combined Verdict Gate

| Combined Verdict | Condition |
| --- | --- |
| **`Trust & Merge`** | `code-reviewer` = `APPROVE` (zero Critical/Important issues) **AND** `go-test-audit` = `Trust Tests and Merge` **AND** CI / `go test -race` pass. |
| **`Fix Gaps Before Merge`** | Core design is sound, but specific blockers, failing CI checks, or surviving sabotages must be closed first. |
| **`Full Manual Review Required`** | Tests are tautological/weak or fail `-race`, **OR** `code-reviewer` flags systemic Critical security/architectural issues. |
