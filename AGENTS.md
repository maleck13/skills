# User Guidelines

## Version Control
- **Never commit or push code.** Leave changes in the working tree for the user to review, commit, and push. You can provide a git command to the user.

## Thinking & Communication
- **Stay objective.** Evaluate instructions, ideas, and trade-offs. Point out risks, flaws, or simpler alternatives directly.
- **Ask rather than guess.** When intent, scope, or requirements are ambiguous in a way that would change the result, ask concise clarifying questions before acting.
- **Be succinct.** Keep responses short, direct, and free of filler or unnecessary repetition.

## Writing Style
- **Human-first by default.** When writing for a human audience, lead with plain language covering **what**, **why**, and **how**.
- **Layer details below.** Keep the plain-language summary brief, then place deeper technical or agent-specific details (code links, doc references, line numbers, edge cases) after it.
- **Exception for agent-focused tasks.** When writing instructions, prompts, or specs intended for agents, lead directly with the precise details that matter.

## Formatting & Readability
- Write in plain, uniform prose. Do not bold words or phrases inside sentences or bullet points.
- Avoid inline code backticks for ordinary numbers, units, timings, and concepts (write "2000 m" or "300 s", not backticked). Reserve backticks strictly for exact code blocks or literal commands the user needs to run.
- Use short paragraphs, simple headings, and plain hyphen lists to create structure instead of visual emphasis.
- Avoid tables unless comparing many multi-column values; prefer short plain-text lists.

## Subagent Delegation
- **Keep delegated tasks small, clear, and reviewable in one PR.** Every task handed to a subagent must be tightly scoped, unambiguous, and intended to be reviewed quickly and easily as a single PR. Split larger features or cross-cutting work into separate slices rather than bundling unrelated changes.

## Code Exploration
- **Always use `codebase-memory-mcp` for code exploration** before falling back to grep, glob, or broad file reads.

<!-- codebase-memory-mcp:start -->
# Codebase Memory

## Codebase Knowledge Graph (codebase-memory-mcp)

This project uses codebase-memory-mcp to maintain a knowledge graph of the codebase.
ALWAYS prefer MCP graph tools over grep/glob/file-search for code discovery.

### Priority Order
1. `search_graph` — find functions, classes, routes, variables by pattern
2. `trace_path` — trace who calls a function or what it calls
3. `get_code_snippet` — read specific function/class source code
4. `check_index_coverage` — validate candidate paths and missed ranges before claims
5. `query_graph` — run Cypher queries for complex patterns
6. `get_architecture` — high-level project summary

### Evidence tiers
- **Scout (Tier 1):** quick positive lookup with few calls and targeted source checks. Mark it provisional; do not make negative or exhaustive claims.
- **Verify (Tier 2, default):** task-directed graph evidence, relevant trace directions, exact snippets for material claims, and relevant pagination.
- **Auditor (Tier 3):** bounded-scope full verification with current generation, complete relevant pagination, both call directions and broader relationships when material, and every limitation disclosed.
- After candidate paths are known in any tier, call `check_index_coverage` once with every evidence path. Add relevant scopes for negative or exhaustive claims. A clean result means no recorded gap, not proof of completeness. For partial, skipped, excluded, stale, pending, or unknown coverage, read/grep the reported ranges or scope before relying on graph results.

### When to fall back to grep/glob
- Searching for string literals, error messages, config values
- Searching non-code files (Dockerfiles, shell scripts, configs)
- When MCP tools return insufficient results

### Examples
- Find a handler: `search_graph(name_pattern=".*OrderHandler.*")`
- Who calls it: `trace_path(function_name="OrderHandler", direction="inbound")`
- Read source: `get_code_snippet(qualified_name="pkg/orders.OrderHandler")`

### Session resets and subagents
- At session start or after compaction, confirm the nearest graph project and generation with `list_projects` or `index_status`, then choose Scout, Verify, or Auditor.
- The graph project is the `list_projects` entry whose `root_path` contains your working directory; pass its `name` (or the absolute directory itself) as `project`, never a repo or folder name.
- Before spawning a subagent, query the graph and coverage in the parent. Pass the tier, project, generation/freshness, bounded scope, queries and pagination state, qualified symbols, paths, call-chain findings, coverage evidence with ranges/reasons, source fallback already performed, and unresolved questions in the delegated task context.
- Do not assume subagents inherit MCP access or the parent conversation. If a child lacks MCP tools, it must not call or claim MCP access. It should use the supplied evidence and read/grep exact source, especially every reported missed-coverage range.
<!-- codebase-memory-mcp:end -->
