# trust-but-verify

A personal collection of agent skills for **scoped subagent orchestration**, **fast file-by-file diff walkthroughs**, **idiomatic Go and Kubernetes controller development**, and **high PR shipping confidence without reading every line of implementation**.

- **Quick diff walkthroughs (`diff-summary`)** — Summarizes uncommitted, staged, branch, commit, or PR diffs in execution-path order with graph-grounded blast radius, refactor-vs-behavior separation, falsifiable claims to challenge, and an optional rendered flow map on multi-layer diffs.
- **Authoring & delegation (`subagent-delegation`)** — Guides an orchestrating agent through asking which environment-appropriate subagent to use, locking shared contracts before fan-out, writing zero-history briefs with skill handoffs and test falsification, and gating diffs before acceptance.
- **PR & milestone verification (`trust-but-verify` + `go-test-audit`)** — Fans out **two fresh, independent subagents in parallel**:

1. **Test & Contract Auditor (`go-test-audit`)** — Reads the PR spec/docs and tests *before* implementation bodies to eliminate confirmation bias, maps invariants into a Contract Coverage Matrix, runs race/mutation checks (`go test -race`, `gremlins` / `gooze`), and tries to inject realistic sabotages that survive the test suite.
2. **5-Axis Implementation Reviewer (`agent-skills` `code-reviewer`)** — Dedicates its full context to Correctness, Readability, Architecture, Security, and Performance to catch ordering hazards, concurrency/TOCTOU bugs, API limits, and doc drift.

The coordinator then merges both reports into a single **Merge Confidence Brief** with a combined verdict (`Trust & Merge`, `Fix Gaps Before Merge`, or `Full Manual Review Required`), a **System Orientation** execution-path map (with an optional rendered flow diagram on multi-layer PRs), deduplicated blockers, and a **"Where You Need to Look & Claims to Challenge"** `file:line` list.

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

### Optional MCP Servers

All MCP servers below are optional; every skill degrades cleanly to targeted source reads and CLI commands when they are not configured.

- **Go LSP (`gopls mcp`)** — Used by `diff-summary` and `trust-but-verify` in Go repos for exact type-checked references, interface implementations, and test-only-caller dead-code checks without stdlib unresolved-call noise.
  - Install: `go install golang.org/x/tools/gopls@latest`
  - MCP stdio command: `$(go env GOPATH)/bin/gopls mcp` (e.g., `~/go/bin/gopls` with args `["mcp"]`)
- **GitHub Remote MCP (`https://api.githubcopilot.com/mcp/`)** — Used by `diff-summary` and `trust-but-verify` to read PR metadata, diffs, review threads, CI check runs, and failing job logs directly. (Use `https://api.githubcopilot.com/mcp/readonly` if you want a strictly read-only toolset.)
  - Auth header: `Authorization: Bearer <GITHUB_PAT>`
  - Recommended fine-grained PAT repository permissions: `Contents` (Read), `Pull requests` (Read, or Read and write), `Checks` (Read), `Actions` (Read), `Commit statuses` (Read), and `Issues` (Read).
- **Code graph (`codebase-memory-mcp`)** — Used by `diff-summary` and `trust-but-verify` across languages to trace inbound callers and blast radius before summarizing diffs.

### Optional CLI Tools

- **GitHub CLI (`gh`)** — Fallback when targeting a GitHub PR by number or URL (`gh pr view` / `gh pr diff`) without a GitHub MCP server.
- **Go verification tools (for `go-test-audit`):**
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

## Installation (New Machine)

### 1. Clone the repository

```bash
git clone https://github.com/maleck13/skills.git ~/projects/skills
```

### 2. Global install via symlinks (recommended)

Symlinking from one local checkout ensures a single `git pull` keeps every harness on the machine in sync without stale copies.

Run the commands for whichever harnesses you use on that machine (T3 Code automatically picks up skills from the directory of whichever provider it runs: `~/.gemini/config/skills` for Antigravity, `~/.claude/skills` for Claude Code, and `~/.codex/skills` for Codex):

```bash
SKILLS_REPO="$HOME/projects/skills"

# Antigravity / Gemini (and T3 Code using Antigravity)
mkdir -p ~/.gemini/config/skills
for s in "$SKILLS_REPO"/skills/*; do ln -sfn "$s" ~/.gemini/config/skills/"$(basename "$s")"; done

# Claude Code
mkdir -p ~/.claude/skills
for s in "$SKILLS_REPO"/skills/*; do ln -sfn "$s" ~/.claude/skills/"$(basename "$s")"; done

# Codex
mkdir -p ~/.codex/skills
for s in "$SKILLS_REPO"/skills/*; do ln -sfn "$s" ~/.codex/skills/"$(basename "$s")"; done
```

Start a new thread (or restart your agent session) so the harness reloads the skill catalog.

To update later on any machine:

```bash
git -C ~/projects/skills pull
```

*(If a new skill directory was added upstream, re-run the `for` loop above to create its symlink.)*

### Per-repository install (`.agents/skills/`)

If you want to vendor skills directly into a single project instead of installing globally:

```bash
TARGET_REPO="/path/to/your-repo"
mkdir -p "$TARGET_REPO/.agents/skills"
cp -r ~/projects/skills/skills/* "$TARGET_REPO/.agents/skills/"
```

---

## Usage

- **Execution-path diff walkthrough:**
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
