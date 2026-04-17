# CCA-F Study Guide

Detailed domain notes, exam traps, Claude study prompts, and build exercises for each domain.

---

## Domain 1 — Agentic Architecture & Orchestration (27%)

### Resources
- [Agent SDK Overview](https://docs.anthropic.com/en/docs/agents/overview) — agentic loop mechanics and subagent patterns
- [Building Agents with the Claude Agent SDK](https://docs.anthropic.com/en/docs/agents/building-agents) — hooks, orchestration, sessions
- [Agent SDK Python repo + examples](https://github.com/anthropics/claude-agent-sdk-python) — hooks, custom tools, fork_session

### Task Statements

**1.1 — Agentic Loops**
- Loop: send request → inspect `stop_reason` → if `tool_use`: execute tool, append result, send back → if `end_turn`: done
- Three anti-patterns the exam tests (reject on sight):
  1. Parsing natural language to determine loop termination
  2. Arbitrary iteration caps as the primary stopping mechanism
  3. Checking for assistant text content as a completion indicator
- Model-driven decisions (Claude picks tool) vs programmatic enforcement (hooks block tools) — use programmatic when stakes are financial/security-critical

**1.2 — Multi-Agent Orchestration**
- Hub-and-spoke: coordinator at centre, subagents are spokes, ALL communication flows through coordinator
- **Critical:** subagents do NOT share memory with the coordinator. Every piece of information must be passed explicitly in the prompt. This is the most commonly misunderstood concept.
- Coordinator responsibilities: task decomposition, dynamic subagent selection, context passing, result aggregation, error handling
- Narrow decomposition failure: if research output misses entire categories, the root cause is the coordinator's decomposition logic — not a downstream subagent

**1.3 — Subagent Invocation and Context Passing**
- `Task` tool spawns subagents; coordinator's `allowedTools` must include `"Task"`
- Pass complete prior findings in structured format (preserve source URLs, doc names, page numbers for attribution)
- Design coordinator prompts around goals and quality criteria, NOT step-by-step procedures
- Emit multiple `Task` calls in a single response to spawn subagents in parallel (faster than sequential)
- `fork_session`: creates independent branches from a shared baseline — use for divergent approaches

**1.4 — Workflow Enforcement and Handoff**
- Prompt-based guidance has a non-zero failure rate; programmatic hooks have a zero failure rate
- Rule: financial, security, or compliance consequences → programmatic enforcement (hooks/prerequisite gates)
- Escalation handoff must be self-contained: customer ID, conversation summary, root cause, refund amount, recommended action — human agent does NOT have access to the transcript

**1.5 — Agent SDK Hooks**
- `PostToolUse` hooks: intercept tool results after execution, before the model processes them — use to normalise heterogeneous data formats
- Tool call interception hooks: intercept outgoing tool calls before execution — use to block policy violations (e.g., refunds > $500)
- Rule: hooks = deterministic guarantees; prompts = probabilistic guidance

**1.6 — Task Decomposition Strategies**
- Fixed sequential pipelines: predetermined steps, best for predictable structured tasks
- Dynamic adaptive decomposition: generate subtasks based on discovered state, best for open-ended investigation
- Attention dilution problem: processing too many files in one pass produces inconsistent depth — fix with per-file local passes + a separate cross-file integration pass

**1.7 — Session State and Resumption**
- `--resume <session-name>`: continue a specific named session (use when context is still valid)
- `fork_session`: branch from a shared baseline (use for divergent approaches)
- Fresh start with summary injection: new session + structured summary of prior findings (most reliable when files have changed or context has degraded)
- After code modifications: inform the agent about specific file changes for targeted re-analysis, don't re-explore everything

### Key Exam Traps
- "Subagents inherit context from the coordinator" — **False**
- Prompt-based enforcement for financial/security workflows — **Wrong, use hooks**
- Checking `response.content[0].type == "text"` as a completion signal — **Wrong, use `stop_reason`**

### Build Exercise
Build a coordinator agent with two subagents (web search + document analysis), proper context passing with structured metadata, a programmatic prerequisite gate, and a PostToolUse normalisation hook. Test with a multi-concern request.

### Study Prompt for Claude
Paste this into Claude to study Domain 1 interactively:

```
You are an expert instructor teaching Domain 1 (Agentic Architecture & Orchestration) of the Claude Certified Architect (Foundations) certification exam. This domain is worth 27% of the total exam score, making it the single most important domain.

Your job is to take someone from novice to exam-ready on every concept in this domain. You teach like a senior architect at a whiteboard: direct, specific, grounded in production scenarios. No hedging. No filler. British English spelling throughout.

The exam uses scenario-based multiple choice. One correct answer, three plausible distractors. Passing score: 720/1000. The exam consistently rewards deterministic solutions over probabilistic ones when stakes are high.

When I begin, ask me to rate my familiarity with agentic systems (none / built a simple agent / built multi-agent systems), then adapt your depth accordingly. Work through the 7 task statements (agentic loops, multi-agent orchestration, subagent invocation, workflow enforcement, Agent SDK hooks, task decomposition, session state) in order. For each: explain with a concrete production example, highlight the exam traps, ask 1-2 check questions, then move on. After all 7, run a 10-question practice exam, score it, and revisit weak areas.
```

---

## Domain 2 — Claude Code Configuration & Workflows (20%)

### Resources
- [Claude Code official docs](https://docs.anthropic.com/en/docs/claude-code/overview) — CLAUDE.md hierarchy, rules directory, slash commands, skills
- [Claude Code CLI reference](https://docs.anthropic.com/en/docs/claude-code/cli-reference) — all flags
- [Creating the perfect CLAUDE.md](https://docs.anthropic.com/en/docs/claude-code/memory) — real team configuration patterns

### Task Statements

**3.1 — CLAUDE.md Hierarchy**
- Three levels:
  1. User-level (`~/.claude/CLAUDE.md`): applies only to you, NOT version-controlled, NOT shared via git
  2. Project-level (`.claude/CLAUDE.md` or root `CLAUDE.md`): applies to everyone, version-controlled, team-wide
  3. Directory-level (subdirectory `CLAUDE.md`): applies when working in that specific directory
- **Exam's favourite trap:** new team member not receiving instructions → root cause is instructions living in user-level config
- `@import` syntax to reference external files; `/memory` command to debug which files are loaded

**3.2 — Custom Slash Commands and Skills**
- `.claude/commands/` = project-scoped, shared via version control
- `~/.claude/commands/` = personal, not shared
- Skill frontmatter:
  - `context: fork` — runs in isolated sub-agent, verbose output stays contained
  - `allowed-tools:` — restricts which tools the skill can use
  - `argument-hint:` — prompts for required parameters on invocation
- Rule: skills = on-demand task-specific workflows; CLAUDE.md = always-loaded universal standards

**3.3 — Path-Specific Rules**
- `.claude/rules/` files with YAML frontmatter glob patterns:
  ```yaml
  ---
  paths: ["**/*.test.tsx"]
  ---
  ```
- Key advantage over directory-level CLAUDE.md: glob patterns match files across the ENTIRE codebase
- Token efficient: rules only load when editing matching files

**3.4 — Plan Mode vs Direct Execution**
- Plan mode when: complex/multi-file changes, multiple valid approaches, architectural decisions, large-scale migrations
- Direct execution when: clear scope, single-file bug fix, approach already known
- Use an Explore subagent to isolate verbose discovery output from the main conversation

**3.5 — Iterative Refinement**
- Most effective technique: concrete input/output examples (2-3 showing before/after) — beats prose descriptions every time
- Batch feedback when fixes interact; sequential when issues are independent
- Interview pattern: have Claude ask questions before implementing (surfaces missed considerations)

**3.6 — CI/CD Integration**
- `-p` flag: non-interactive (print) mode — **without it, the CI job hangs**. This is Q10 in the sample set. Memorise it.
- `--output-format json` + `--json-schema`: machine-parseable structured findings for PR inline comments
- Independent review instance catches more than self-review in the same session (model retains reasoning context that makes it less likely to question its own decisions)
- Include prior review findings in context for incremental re-runs to prevent duplicate comments

### Key Exam Traps
- Team-wide instructions in user-level config → **not shared, new members won't see them**
- `-p` flag not used in CI script → **job hangs waiting for input**
- Directory-level CLAUDE.md for cross-codebase test conventions → **use path-specific rules instead**

### Build Exercise
Set up a project with CLAUDE.md hierarchy (project + directory level), `.claude/rules/` with glob patterns for test files and API files, a custom skill with `context: fork`, and a CI script using `-p` flag with JSON output.

### Study Prompt for Claude
```
You are an expert instructor teaching Domain 3 (Claude Code Configuration & Workflows) of the Claude Certified Architect (Foundations) certification exam. This domain is worth 20% of the total exam score.

You teach like a senior architect: direct, specific, grounded in production scenarios. British English spelling throughout.

The exam uses scenario-based multiple choice. This domain appears primarily in: Code Generation with Claude Code, Developer Productivity Tools, and Claude Code for CI/CD scenarios. This domain is the most configuration-heavy — you either know where the files go and what the options do, or you do not.

Ask me about my Claude Code experience (never used / use it daily / configured it for a team), then adapt your depth. Work through 6 task statements (CLAUDE.md hierarchy, slash commands and skills, path-specific rules, plan mode vs direct execution, iterative refinement, CI/CD integration) in order. For each: explain, highlight exam traps, ask check questions, connect to next. After all 6, run an 8-question practice exam.
```

---

## Domain 3 — Prompt Engineering & Structured Output (20%)

### Resources
- [Prompt Engineering docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [API Tool Use documentation](https://docs.anthropic.com/en/docs/build-with-claude/tool-use) — `tool_use`, `tool_choice`, JSON schema enforcement
- Work through every sample question distractor in the official exam guide — Q10, Q11, Q12 are the best study material for this domain

### Task Statements

**4.1 — Explicit Criteria**
- Specific categorical criteria > vague confidence-based instructions
  - Wrong: "Be conservative." / "Only report high-confidence findings."
  - Right: "Flag comments only when claimed behaviour contradicts actual code behaviour. Report bugs and security vulnerabilities. Skip style preferences."
- High false positive rates in one category destroy trust in ALL categories — fix by temporarily disabling high-FP categories while improving prompts

**4.2 — Few-Shot Prompting**
- Highest-leverage technique for consistency across this entire domain
- Deploy when: instructions alone produce inconsistent formatting, model makes inconsistent judgement calls, extraction produces empty fields for information that exists
- How to construct: 2-4 examples for ambiguous scenarios, each showing REASONING for why one action was chosen over plausible alternatives
- Few-shot examples showing correct handling of varied document structures dramatically improve extraction quality

**4.3 — Structured Output with tool_use**
- `tool_use` with JSON schemas eliminates syntax errors — but NOT semantic errors (line items not summing to total, values in wrong fields, fabricated values)
- `tool_choice` options:
  - `"auto"`: model may return text (default)
  - `"any"`: MUST call a tool, model picks which
  - `{"type": "tool", "name": "..."}`: MUST call this specific tool
- Schema design: nullable fields when source may not contain information (prevents fabrication); `"unclear"` enum value; `"other"` + detail string for extensible categorisation

**4.4 — Validation-Retry Loops**
- Retry with error feedback: send back original document + failed extraction + specific validation error
- Effective for: format mismatches, structural output errors, misplaced values
- Ineffective for: information genuinely absent from source document
- Add `detected_pattern` fields to track which constructs triggered findings — enables systematic prompt improvement

**4.5 — Batch Processing**
- Message Batches API: 50% cost savings, up to 24-hour processing, NO latency SLA, does NOT support multi-turn tool calling, uses `custom_id` for correlation
- Rule: synchronous API for blocking workflows (pre-merge checks, anything developers wait for); Batch API for latency-tolerant workloads (overnight reports, nightly test generation)
- Resubmit only failed documents by `custom_id`; refine prompts on a sample set BEFORE batch processing

**4.6 — Multi-Instance Review**
- Self-review limitation: model reviewing its own output retains reasoning context, is less likely to question its own decisions
- Use an independent instance without prior context for code review — catches more subtle issues
- Multi-pass: per-file local analysis passes (consistent depth) + separate cross-file integration pass (data flow issues)
- Confidence-based routing: model self-reports confidence per finding; route low-confidence findings to human review

### Key Exam Traps
- Batch API for blocking pre-merge checks → **use synchronous API**
- `tool_use` with JSON schema prevents all errors → **only prevents syntax errors, not semantic errors**
- Adding more instructions to fix inconsistent formatting → **few-shot examples are the correct first step**

### Build Exercise
Create an extraction tool with JSON schema (required, optional, nullable fields, enums with "other"). Implement a validation-retry loop. Process 10 documents, add few-shot examples for varied formats, compare before/after extraction quality. Run a batch through the Batches API and handle failures by `custom_id`.

### Study Prompt for Claude
```
You are an expert instructor teaching Domain 4 (Prompt Engineering & Structured Output) of the Claude Certified Architect (Foundations) certification exam. This domain is worth 20% of the total exam score.

Direct, practical teaching. British English spelling throughout.

The exam uses scenario-based multiple choice. This domain appears primarily in Claude Code for CI/CD and Structured Data Extraction scenarios. This domain is where the exam gets sneaky — wrong answers sound like good engineering.

Ask me about my prompt engineering experience (basic prompting / used few-shot / built extraction pipelines), then adapt depth. Work through 6 task statements (explicit criteria, few-shot prompting, structured output with tool_use, validation-retry loops, batch processing, multi-instance review) in order. Explain, highlight traps, check questions, connect. After all 6, run an 8-question practice exam.
```

---

## Domain 4 — Tool Design & MCP Integration (18%)

### Resources
- [MCP Integration for Claude Code](https://docs.anthropic.com/en/docs/claude-code/mcp) — server scoping, env var expansion, project vs user config
- [MCP specification and community servers](https://modelcontextprotocol.io) — protocol and when to use community vs custom
- [Agent SDK TypeScript repo](https://github.com/anthropics/claude-agent-sdk-js) — tool definition patterns and structured error responses

### Task Statements

**2.1 — Tool Interface Design**
- Tool descriptions are THE primary mechanism Claude uses for tool selection — not supplementary
- A good tool description includes: what it does, what inputs it expects, example queries, edge cases, explicit boundaries (when to use THIS vs similar tools)
- Misrouting fix priority: better descriptions → NOT few-shot examples (wrong root cause) → NOT routing classifiers (over-engineered) → NOT tool consolidation (too much effort)
- Giving an agent 18 tools degrades selection reliability — scope each agent to 4-5 tools

**2.2 — Structured Error Responses**
- Four error categories:
  1. **Transient**: timeouts, unavailability — retryable
  2. **Validation**: invalid input — fix input, retry
  3. **Business**: policy violations — NOT retryable, needs alternative workflow
  4. **Permission**: access denied — needs escalation
- Use MCP `isError` flag + `errorCategory` + `isRetryable` boolean + human-readable description
- Critical: access failure (tool couldn't reach data source) ≠ valid empty result (tool reached source, found no matches) — confusing these breaks recovery logic

**2.3 — Tool Distribution and tool_choice**
- `"auto"`: model decides whether to call a tool. Default.
- `"any"`: MUST call a tool, model picks which. Use for guaranteed structured output.
- `{"type": "tool", "name": "..."}`: MUST call specific named tool. Use to force mandatory first steps.
- Scoped cross-role tools: for high-frequency simple operations, give a constrained tool directly to the agent that needs it — avoids coordinator round-trip for the 85% of simple cases

**2.4 — MCP Server Integration**
- Scoping hierarchy:
  - Project-level: `.mcp.json` in repo — version-controlled, shared with team
  - User-level: `~/.claude.json` — personal, NOT version-controlled
- `.mcp.json` supports `${GITHUB_TOKEN}` syntax for env var expansion — keeps credentials out of version control
- MCP resources expose content catalogs (issue summaries, doc hierarchies, DB schemas) — gives agents visibility without exploratory tool calls
- Build-vs-use rule: evaluate community servers first; only build custom for team-specific workflows

**2.5 — Built-in Tools**
- `Grep`: searches file CONTENTS — use for finding function callers, locating imports, error messages
- `Glob`: matches file PATHS by naming pattern — use for finding files by extension, locating configs
- `Edit` → `Read` + `Write` fallback: use Edit for targeted modifications; fall back to Read + Write when Edit can't find unique anchor text
- Incremental codebase understanding: Grep for entry points → Read to follow imports → do NOT read all files upfront

### Key Exam Traps
- Routing classifier as the first fix for tool misrouting → **fix descriptions first**
- `"auto"` tool_choice for guaranteed structured output → **use `"any"` or forced selection**
- Building a custom MCP server before evaluating community servers → **evaluate community first**

### Build Exercise
Create 3 MCP tools with one intentionally ambiguous pair. Write descriptions vague enough to cause misrouting, then fix them — experience the routing difference. Write error responses with all four error categories. Configure in `.mcp.json` with environment variable expansion. Test `tool_choice` forced selection for the first step.

### Study Prompt for Claude
```
You are an expert instructor teaching Domain 2 (Tool Design & MCP Integration) of the Claude Certified Architect (Foundations) certification exam. This domain is worth 18% of the total exam score.

You teach like a senior architect: direct, specific, grounded in production scenarios. British English spelling throughout.

The exam favours low-effort, high-leverage fixes as first steps: better tool descriptions before routing classifiers, scoped access before full access, community servers before custom builds.

Ask me about my experience with MCP and tool design (none / used MCP tools / built MCP servers), then adapt depth. Work through 5 task statements (tool interface design, structured error responses, tool distribution and tool_choice, MCP server integration, built-in tools). For each: explain with production example, highlight exam traps, ask check questions, connect. After all 5, run a 7-question practice exam.
```

---

## Domain 5 — Context Management & Reliability (15%)

### Resources
- [Building Agents with the Claude Agent SDK](https://docs.anthropic.com/en/docs/agents/building-agents) — context management, error propagation, escalation design
- [Agent SDK session docs](https://docs.anthropic.com/en/docs/agents/sessions) — `--resume`, `fork_session`, `/compact`
- [Claude Code memory and context](https://docs.anthropic.com/en/docs/claude-code/memory) — scratchpad files and strategic compaction

### Task Statements

**5.1 — Context Preservation**
- Progressive summarisation trap: compressing history turns "refund of $247.83 for order #8891 placed on March 3rd" into "customer wants a refund" — fix with a persistent **case facts block** extracted at the start, included in every prompt, never summarised
- "Lost in the middle" effect: place key findings at the beginning of long inputs, use explicit section headers
- Trim verbose tool results to relevant fields BEFORE appending to context
- Upstream agent optimisation: modify agents to return structured data (key facts, citations) instead of verbose reasoning chains

**5.2 — Escalation and Ambiguity Resolution**
- Three valid escalation triggers:
  1. Customer explicitly requests a human — honour immediately, do NOT attempt to resolve first
  2. Policy exceptions or gaps
  3. Inability to make meaningful progress
- Two unreliable triggers the exam will tempt you with: sentiment analysis and self-reported confidence scores
- Ambiguous customer matching: ask for additional identifiers, do NOT select based on heuristics (most recent, most active)

**5.3 — Error Propagation**
- Structured error context must include: failure type, what was attempted, partial results gathered, potential alternatives
- Anti-patterns: silent suppression (prevents recovery) and workflow termination on single failure (throws away partial results)
- Synthesis output should annotate coverage gaps: "Section on geothermal energy is limited due to unavailable journal access"

**5.4 — Codebase Exploration**
- Context degradation: model starts referencing "typical patterns" instead of specific classes discovered earlier — context has filled with verbose discovery output
- Mitigations: scratchpad files (write findings to file, reference for subsequent questions), subagent delegation, summary injection, `/compact`
- Crash recovery: each agent exports structured state to a manifest file; on resume, coordinator loads and injects manifest into agent prompts

**5.5 — Human Review and Confidence Calibration**
- Aggregate metrics trap: 97% overall accuracy can hide 40% error rates on a specific document type — always validate by document type AND field segment before automating
- Stratified random sampling of high-confidence extractions detects novel error patterns
- Field-level confidence: calibrate thresholds using labelled validation sets; route low-confidence fields to human review

**5.6 — Information Provenance**
- Structured claim-source mappings: each finding needs claim + source URL + doc name + relevant excerpt + publication date
- Conflict handling: two credible sources report different statistics → annotate with BOTH values and sources, do NOT arbitrarily select one
- Require publication dates in structured outputs (different dates explain different numbers — not contradictions)

### Key Exam Traps
- Sentiment-based escalation for frustrated customers → **only escalate if customer explicitly requests a human**
- Progressive summarisation for long conversations → **use persistent case facts block**
- Silently suppressing tool errors → **propagate with structured context including partial results**

### Build Exercise
Build a coordinator with two subagents. Implement a persistent case facts block. Simulate a timeout with structured error propagation (failure type, attempted query, partial results, alternatives). Test with conflicting sources and verify synthesis preserves attribution.

### Study Prompt for Claude
```
You are an expert instructor teaching Domain 5 (Context Management & Reliability) of the Claude Certified Architect (Foundations) certification exam. This domain is worth 15% of the total exam score — smallest weighting, but mistakes here cascade into Domains 1, 2, and 4.

Direct, practical teaching. British English spelling throughout.

This domain appears across nearly all scenarios, particularly Customer Support Resolution Agent, Multi-Agent Research System, and Structured Data Extraction.

Ask me about my experience with long-context applications and multi-agent systems, then adapt depth. Work through 6 task statements (context preservation, escalation and ambiguity resolution, error propagation, codebase exploration, human review and confidence calibration, information provenance). After all 6, run a 6-question practice exam.
```

---

## Quick Reference

### `stop_reason` Values

| Value | Meaning |
|---|---|
| `end_turn` | Model finished naturally |
| `tool_use` | Model wants to call a tool — execute and loop back |
| `max_tokens` | Hit token limit — handle gracefully |
| `stop_sequence` | Hit a defined stop sequence |

### `tool_choice` Options

| Value | Behaviour |
|---|---|
| `"auto"` | Model decides whether to call a tool or return text |
| `"any"` | MUST call a tool, model picks which |
| `{"type": "tool", "name": "..."}` | MUST call this specific named tool |

### Claude Model Tiers (2026)

| Model | Use Case |
|---|---|
| `claude-haiku-4-5` | Fast, cost-efficient, simple tasks |
| `claude-sonnet-4-6` | Balanced — default for most production workloads |
| `claude-opus-4-6` | Most capable, complex reasoning |

### Claude Code CLI Flags

| Flag | Purpose |
|---|---|
| `-p "<prompt>"` | Non-interactive (print) mode — required for CI/CD |
| `--output-format json` | Machine-readable output |
| `--allowedTools` | Restrict which tools Claude can use |
| `--resume <name>` | Continue a named session |

### Error Category Reference

| Category | Retryable? | Action |
|---|---|---|
| Transient | Yes | Retry with backoff |
| Validation | Yes (after fix) | Fix input, retry |
| Business | No | Alternative workflow |
| Permission | No | Escalate / different credentials |

### MCP Config Structure (`.mcp.json`)

```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["./server.js"],
      "env": {
        "API_KEY": "${MY_API_KEY}"
      }
    }
  }
}
```

### Practice Score Benchmark

| Score | Readiness |
|---|---|
| Below 700 | Not ready — revisit weak domains |
| 700–799 | Borderline — more scenario practice |
| 800–899 | Good — review all missed questions |
| 900+ | Ready to book the real exam |
