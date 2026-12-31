---
name: diff-summary
description: >-
  Summarize git code changes as an execution-path walkthrough with blast radius,
  falsifiable claims to challenge, and an optional visual flow map. Use when
  the user asks to summarize a diff, explain what changed in each file, or walk
  through uncommitted changes, staged changes, branch changes, a commit, or a
  PR diff before reviewing the code line by line.
---

# Diff Summary

Produce a concise, human-first, execution-path walkthrough of a git diff so the reviewer builds an accurate mental model of how the system changed, separates refactor noise from behavioral changes, and knows which assumptions to challenge before reading every hunk.

This skill is strictly read-only. Never modify files, stage or unstage changes, or run mutating git commands.

## When to Use

- The user opens a diff and wants an agent to explain what changed and how execution flows through it.
- The user asks for a quick walkthrough of uncommitted changes, staged changes, a branch diff, a commit, or a PR.
- The user wants to separate mechanical refactor noise from real behavioral edits and spot cross-layer caller seams.

## Steps

### 1. Resolve the Diff Scope

Determine which diff to inspect using this priority order:

1. Explicit scope from the user:
   - Commit or range (e.g., `HEAD~1..HEAD`, `<sha>`, `main..HEAD`)
   - Staged only (`git diff --cached`) or unstaged only (`git diff`)
   - Specific file or directory path
   - GitHub PR URL or number (prefer GitHub MCP or harness PR tools for metadata, diff, and CI check status; fall back to `gh pr view` + `gh pr diff`)
2. Default when no scope is specified:
   - Check `git status --short`.
   - If there are staged, unstaged, or untracked non-ignored files, summarize all uncommitted changes relative to `HEAD` (including untracked files, clearly marked as new/untracked). Note if changes are split between staged and unstaged only when relevant.
   - If the working tree is clean, detect the repository default branch (`git symbolic-ref refs/remotes/origin/HEAD`, falling back to `main` or `master`) and summarize `git diff -M <base>...HEAD`.
   - If already on the default branch with a clean working tree, fall back to the latest commit (`git show -M HEAD`) and state this explicitly.

If there are no changes to summarize, say so directly and stop.

### 2. Inspect the Diff and Trace Blast Radius

Gather the overview, patch, and caller context in minimal calls:

- Run `--name-status -M` and `--stat` first so every changed, added, deleted, renamed, and untracked file is accounted for.
- Separate mechanical refactors (pure file splits, moves, renames, constant extractions) and low-signal generated files (lockfiles, `*.pb.go`, `*_gen.go`, snapshots, binary assets) from behavioral changes.
- Inspect the actual hunks (`git diff -M ...`, plus reading untracked files) for all non-generated behavioral files. Never guess behavior from filenames or diff stats alone.
- Ground execution order and blast radius with compiler or code-graph tooling when available:
  - In Go repositories, prefer `gopls` MCP when available for exact type-checked references, interface implementations, and distinguishing production callers from test-only callers.
  - When a code graph like `codebase-memory-mcp` is available, check index coverage on changed files (`check_index_coverage`), read exact source directly whenever a file is stale, partial, or unindexed, and trace inbound callers (`trace_path` inbound) for key modified interfaces, store methods, or exported functions to identify which entry points reach the change, whether upstream callers are wired yet, and whether any caller contract diverges from the new implementation.
  - When neither `gopls` nor a code graph is available, read only the targeted caller sites needed to confirm how changed code connects to the rest of the system.
- Keep it fast and cost-effective: run in a single pass without spawning subagents unless the diff spans more than 25 non-generated behavioral files.

### 3. Optional Visual Flow Map (Multi-Layer or Mixed-Refactor Diffs Only)

To keep latency and token cost low, default to text-only on small or single-layer diffs. Generate a visual map only when:

- The diff crosses multiple architectural layers (for example, HTTP/CLI -> domain/reconciler -> storage/cache),
- The diff mixes a large mechanical refactor with targeted behavioral fixes, or
- The user explicitly asks for a diagram or visual.

How to render the visual:

- When T3 Code's `html_preview` and `html_render` tools are available:
  - Build a compact, self-contained HTML page with 2 to 3 focused tabs (for example: Execution Paths / Pipeline, Mode Comparison or Refactor vs Behavior, and Seam / Boundary Alerts).
  - When the diff corresponds to a GitHub PR or pushed remote commit, make file badges, symbols, and finding locations clickable external links (`https://github.com/<owner>/<repo>/blob/<head-sha>/<path>#L<line>` and the PR `/files` URL) with `target="_blank" rel="noopener noreferrer"`. Keep local T3 Code absolute-path file links in the Markdown walkthrough below, since `file://` and local path links inside `html_render` frames do not open T3 Code's files viewer.
  - Follow `html_render` theme rules strictly: use `:root` CSS variables rather than fixed colors, leave `html`, `body`, and the outer container transparent with no outer card/border, avoid `vh` or `height: 100%`, and prevent mid-word wrapping on code identifiers.
  - Always check the page with `html_preview` first, inspect the screenshot for layout or wrapping issues, then call `html_render` with the measured `contentHeight`. Do not announce or restate the rendered visual in your reply text.
- In text-only harnesses (without `html_render`): include a brief Mermaid `flowchart` block only when it genuinely clarifies multi-layer flow.

### 4. Write the Walkthrough

Keep the output concise, direct, and easy to scan in plain prose (short paragraphs, simple headings, plain hyphen lists, no filler, no bold inside sentences or bullet points).

Include these sections in order:

1. Scope and bottom line
   - State the exact scope, branch/commit reference, and total file count (plus the rough split between mechanical refactor and behavioral changes when relevant).
   - Follow with 2 to 4 plain sentences explaining what actually changes at runtime today versus any dormant wiring awaiting a follow-up slice.

2. Execution-path walkthrough
   - Order changes by causal execution flow (entry points / initialization -> core orchestration or domain logic -> storage, cache, or external boundaries -> tests) rather than alphabetically by filename.
   - Use clickable markdown links with absolute paths and exact line numbers or ranges matching the active harness convention.
   - Under each logical step or file, write 1 to 3 short plain bullets covering what changed behaviorally, why it changed (noting explicitly if intent is inferred), and any concrete risk or seam flag. Skip boilerplate "no risks found" bullets.

3. Claims to challenge
   - List 2 to 4 falsifiable behavioral claims the diff relies on (such as cross-layer caller hash/type contracts, nil-safety or fallback paths, stale status behavior on early errors, AAD or invariant locks, or cache/API-server load trade-offs).
   - Pair each claim with exact `file:line` evidence so the reviewer actively tests assumptions instead of passively skimming syntax. Omit or keep to 1 item if the diff is genuinely trivial.

4. Mechanical refactors, generated, and boilerplate (include only when applicable)
   - Compact summary listing pure file splits, lockfiles, generated code, or binary assets with their status and churn so nothing in the diff is silently hidden.

## Guardrails

- Ground every claim in the actual patch or read source. If a file is truncated, unindexed, or binary, say so rather than guessing.
- Never fabricate risks or claims to challenge on clean, straightforward edits.
- Keep the walkthrough tight enough that reading it builds a clearer mental map faster than reading the raw diff alone.
