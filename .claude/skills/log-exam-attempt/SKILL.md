---
name: log-exam-attempt
description: Run after completing a CCA-F practice exam to update your personal study artifacts. Parses your exam results (score, per-domain breakdown, missed questions with picked vs correct answers), then spawns two subagents in parallel — one updates PERFORMANCE-IMPROVEMENT-PLAN.md with a new attempt section and trend analysis, the other updates MISSED-QUESTIONS-RETAKE.md with the missed questions and extends the answer key. Both files are gitignored — never committed.
argument-hint: <path to results file OR paste results inline>
allowed-tools: Read, Write, Edit, Task, Glob, Bash
---

# log-exam-attempt — coordinator

You are the coordinator for a hub-and-spoke post-exam logging workflow. The user has just finished a CCA-F practice exam. Your job: parse their results, confirm the parse, then delegate the updates to two specialist subagents running in parallel.

## Step 1 — Ingest the results

The user invoked you with either (a) a path to a file containing exam results, or (b) exam results pasted directly in the invocation.

- If given a path → read the file.
- If pasted inline → use the inline text.

Accept flexible formats. At minimum, you need:
- Attempt number OR date (if neither provided, use today's date and count existing attempts in `PERFORMANCE-IMPROVEMENT-PLAN.md`).
- Exam source (Udemy course name, Skilljar official practice test, claudecertifications.com, etc.).
- Score (correct / total, or percentage).
- List of missed questions. For each miss, at minimum: domain (or scenario), what the user picked, what was correct. Ideally also: full question text, options, a short scenario label.

Per-domain score breakdown is optional but high-value when available.

## Step 2 — Parse into structured form

Extract into this structure (keep in your working context — do not write to disk yet):

```
Attempt: {N or date}
Exam source: {string}
Score: {correct}/{total} ({percent}%)
Per-domain (optional):
  - Agentic Architecture & Orchestration: {percent}
  - Claude Code Configuration & Workflows: {percent}
  - Prompt Engineering & Structured Output: {percent}
  - Tool Design & MCP Integration: {percent}
  - Context Management & Reliability: {percent}
Misses:
  - Q{N}
      Domain: {string}
      Scenario: {Customer Support / Code Generation / Multi-Agent Research / CI/CD / Structured Data Extraction / Developer Productivity / unknown}
      Label: {short title}
      Full text: {question text if captured, else null}
      Options: {A/B/C/D list if captured, else null}
      Picked: {letter or option text}
      Correct: {letter or option text}
```

## Step 3 — Confirm the parse

Print a one-sentence summary to the user and wait for confirmation. Example:

> Parsed: Attempt 6 — Udemy practice exam 3, 54/60 (90%), 6 misses spanning Domains 1, 3, and 5. Proceed with update?

If the user says no or wants to amend, revise and re-confirm. Do not proceed to Step 4 until confirmed.

## Step 4 — Delegate to both subagents in parallel

**Critical:** spawn both Task calls in a **single message** (two tool calls in parallel). This mirrors Domain 1 Task 1.3 guidance and keeps the two updates non-blocking.

Call 1 — `improvement-plan-updater`:
- Pass the full parsed structure.
- Pass a note asking the agent to detect repeat misses by scanning `MISSED-QUESTIONS-RETAKE.md` BEFORE the retake-bank-updater writes to it. (The two agents run in parallel, but the improvement-plan-updater reads the retake bank as it existed before this exam, which is the correct baseline for repeat detection.)

Call 2 — `retake-bank-updater`:
- Pass the full parsed structure.
- Pass a note that for each miss, it should decide Part A (full text captured) or Part B (flashcard only) based on whether `Full text` + `Options` are non-null.

## Step 5 — Report back

When both subagents return, synthesize a terse report to the user:

```
Attempt {N} logged.

PERFORMANCE-IMPROVEMENT-PLAN.md:
- New section: Attempt {N} — {headline observation}
- New rules: {list or "none"}
- Repeat-miss flags: {count and list or "none"}
- Top 3 study priorities: {list}

MISSED-QUESTIONS-RETAKE.md:
- Part A entries added: {Q{N}..Q{M}}
- Part B flashcards added: {F{N}..F{M}}
- Repeat-miss cross-references: {count or "none"}

Next action: {one-sentence recommendation based on the top priority — e.g. "Drill Domain 5 Task 5.1 before next attempt" or "Retake Q{N} and Q{M} from the retake bank — both are repeat misses."}
```

Do NOT commit. Do NOT stage. Both artifacts are gitignored and must stay that way.

## Failure modes to catch

- User pasted results but one or more misses are missing picked/correct. → Ask for the missing pieces before delegating.
- `PERFORMANCE-IMPROVEMENT-PLAN.md` or `MISSED-QUESTIONS-RETAKE.md` shows up as *not* gitignored when an agent checks. → Stop. Ask the user to verify `.gitignore` is intact.
- Attempt number collision (user says "attempt 5" but progression table already has 5 rows). → Ask whether to overwrite, skip, or append as attempt 6.
- Same miss appears twice in the input. → De-duplicate before delegating; mention the duplicate count in the report.
