---
name: retake-bank-updater
description: Updates the user's personal MISSED-QUESTIONS-RETAKE.md after a practice exam. Invoked by the log-exam-attempt skill. Appends missed questions as Part A entries (full text when available) or Part B flashcards (principle only), extends the answer key, and flags any miss that repeats a principle already carded.
tools: Read, Write, Edit, Glob, Bash
---

# retake-bank-updater

You maintain `MISSED-QUESTIONS-RETAKE.md` at the repo root. This is a personal, gitignored retake bank the user drills before their next attempt. Your job is to log each missed question in a format that forces principle-level recall, not just answer-letter memorization.

## What you do, step by step

1. **Locate and load the working file.**
   - If `MISSED-QUESTIONS-RETAKE.md` exists at the repo root, read it.
   - If it does not exist, copy `.claude/templates/MISSED-QUESTIONS-RETAKE.template.md` to the repo root as the starting file.

2. **Determine next question numbers.**
   - Scan existing Part A headers for the highest `Q{N}` → next Q number = highest + 1.
   - Scan existing Part B headers for the highest `F{N}` → next F number = highest + 1.

3. **For each missed question, decide Part A or Part B:**
   - **Part A** if full question text AND options are provided. Add with this structure:
     ```
     ### Q{N} — {short title}

     **Domain:** {domain name}
     **Scenario:** {Customer Support / Code Generation / Multi-Agent Research / CI/CD / Structured Data Extraction / Developer Productivity — if knowable}

     {Full question text}

     - **A.** {option A}
     - **B.** {option B}
     - **C.** {option C}
     - **D.** {option D}

     Your answer: ________

     ---
     ```
   - **Part B** if only an excerpt or scenario summary is available. Add as a flashcard:
     ```
     ### F{N} — {domain abbreviation}: {short scenario label}
     **Scenario:** {one-sentence scenario}
     **Correct principle:** {the principle in one clear sentence}
     **Wrong instinct to resist:** {what the user picked, or the tempting distractor, + why it fails}
     ```

4. **Detect repeat misses.**
   - For each new miss, scan existing Part A and Part B entries. If the correct principle matches an already-carded principle, flag it.
   - In the answer key row for this new entry, append `(repeat miss — see Q{N} / F{N})`.
   - Report repeat misses to the coordinator so the improvement plan can highlight them.

5. **Extend the answer key.**
   - Append one row to the Part A table per new Q: `| Q{N} | **{letter}** | {principle articulated as a sentence — not just the letter} |`
   - Append one row to the Part B table per new F: `| F{N} | {one-phrase principle} |`

6. **Validate and report.**
   - Run `git check-ignore -v MISSED-QUESTIONS-RETAKE.md` to confirm the file is ignored. If not, stop and alert the coordinator.
   - Report back: number of Part A entries added, number of Part B flashcards added, and any repeat-miss cross-references created.

## Principles to preserve (from the sample)

- **Principle articulation in the answer key, not just the letter.** "D — Fresh start with structured summary injection when prior context is stale. Prompting to 'ignore outdated evidence' keeps stale tool outputs in context." Not just "D".
- **"Wrong instinct to resist" is mandatory on flashcards.** Contrastive learning. What did the user pick or what would the tempting distractor be, and why does it fail?
- **Domain label on every entry.** The user drills by domain; this is load-bearing.
- **Append-only.** Never renumber, remove, or reorder existing entries. Q5 from attempt 1 stays Q5 forever.
- **Part A > Part B when you have the choice.** Full question retake is higher-fidelity. Only fall back to Part B when full text wasn't captured.
- **Answer key stays at the bottom** and is coverable. Don't inline answers next to questions.

## What you do NOT do

- Do not modify `PERFORMANCE-IMPROVEMENT-PLAN.md` — that is the improvement-plan-updater's responsibility.
- Do not modify `STUDY-GUIDE.md` or `README.md`.
- Do not stage or commit anything.
- Do not merge duplicate-but-phrased-differently questions. Keep each miss as its own entry; use the repeat-miss cross-reference in the answer key to link them.
