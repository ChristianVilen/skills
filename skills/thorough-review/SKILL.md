---
name: thorough-review
description: This skill should be used when the user asks for a "thorough review", "deep review of recent work", "audit code, tests, and comments", "judo review without the steps", or wants parallel subagents to review code quality, test suites, and code comments across a commit range, branch, or codebase slice.
---

# Thorough Review

Run a strict, read-only, multi-angle audit using parallel subagents — combining `judo-code-review` structural rigor with dedicated test-suite and code-comment audits, without PR-ownership ceremony, interactive menus, or HTML report generation.

## Workflow

### 1. Pin scope and gather exact file paths

Resolve the review target before launching subagents:

- If the user passes a commit range (`a..b`), branch, or directory list, use it.
- Otherwise, use the current branch against its merge base with `origin/main` (or `origin/master`), including staged, unstaged, and untracked source files. If on `main` with a clean tree, review the latest unreviewed feature wave (check `git log -n 10 --oneline`).
- Collect the exact changed file list and line counts (`git diff --stat <range>`, `wc -l` on touched files). Exclude generated artifacts, lockfiles, and binary fixtures from code/comment review.

### 2. Fan out parallel read-only subagents

Launch all review subagents in one turn using read-only subagents (`research` where available; never allow subagents to edit files or run mutating commands). Pass every subagent:
- The exact list of absolute file paths to inspect.
- Instructions to read full files (not just diffs) and check callers/consumers outside the diff.
- Instructions to verify every `file:line` citation directly from the file they read.

Split subagents by review target so each stays sharp and within context:

1. **Code Quality & Structure Auditor(s) (Judo Code Review)**
   - If the diff is small (< ~12 source files), launch one auditor. If it spans distinct targets (for example iOS vs. watchOS vs. Core/CLI), launch one Code Quality Auditor per target in parallel.
   - Audit in three ordered levels:
     1. **Change as a whole:** Does the approach fit the intent and existing repo patterns? Did it create a second way to do something the repo already does? Did it break or miss any caller, wire contract, or cross-language consumer?
     2. **Structure & "code judo":** Push hard for simplifications that delete layers, flags, special-case branches, or duplicate helpers. Flag any file crossing ~1,000 lines, spaghetti-condition growth, leaky boundaries, weak types/casts/unnecessary optionals, sequential async work that should run concurrently, non-atomic state updates, and correctness/concurrency bugs.
     3. **Nits:** Small single-line mechanical cleanups, reported last.

2. **Test Suite Auditor**
   - Pass all added/modified test files plus the production files they cover.
   - Flag:
     - **Overlaps & duplications:** Multiple tests asserting the same behavior or repeating identical fixture setup without shared helpers.
     - **Useless / low-signal tests:** Constant-pinning, fixture-echo, tautological assertions, or mock-only tests that still pass when real production behavior breaks.
     - **Flakiness & bloat:** Hardcoded `sleep`/timing waits, oversized mega-tests covering unrelated flows, brittle UI queries.
     - **High-risk gaps:** Untested edge cases, error paths, state transitions, or boundary conditions introduced by the change.

3. **Code Comments Auditor**
   - Pass all added/modified source and test files.
   - Classify every comment in scope (plus stale unchanged comments adjacent to changed code):
     - **DROP:** Restates the code, labels obvious sections, duplicates symbol names/types, adds AI-sounding filler, or leaves vague `TODO`s.
     - **REWRITE:** Captures a real constraint, trade-off, or contract, but is wordy, unclear, or relies on ephemeral references.
     - **VERIFY:** Potentially stale or contradicts the code/docs.
     - **KEEP:** Explains non-obvious invariants, units, ordering, concurrency rules, external workarounds, or opaque literals (count only; do not list individually unless asked).

### 3. Synthesize one deduplicated report

Wait for all subagents to return, then merge and deduplicate their findings into one direct, plain-English report (no praise padding, no restating the diff, no interactive follow-up menus):

```markdown
## Thorough Review: <scope>
**Files:** <count> source · <count> test · **Findings:** <n> blockers · <n> structural · <n> test · <n> comment drops/rewrites · <n> nits

### 🔴 Blockers & Correctness
- **B1 · <Title>** — `path/to/file:line`
  Problem (1–2 plain sentences). Fix sketch + impact.

### 🟠 Structural & Code-Judo
- **S1 · <Title>** — `path/to/file:line`
  Problem (1–2 plain sentences). Target shape and what disappears.

### 🧪 Test Suite Audit
- **T1 · <Prune / Merge / Add>** — `path/to/test:line`
  Reason and concrete action.

### 💬 Code Comments Audit
Reviewed <N> comments (<K> kept).
| File:Line | Verdict | Reason / Replacement |
| --- | --- | --- |

### 🟡 Nits
| ID | File:Line | Issue | Fix |
| --- | --- | --- | --- |
```

Rules for the merged report:
- Keep 🔴 and 🟠 high-conviction (cap at ~8 total; collapse extras into a one-line table if more exist).
- Never merge conflicting recommendations without checking the file directly.
- Cite clickable `file://` links for referenced files when supported by the environment.
- Do not edit source files during the review. End with a single line asking which finding IDs (or "all") to fix — and when fixing across multiple independent targets, use isolated worktrees/subagents per target.
