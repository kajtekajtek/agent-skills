---
name: bug-investigation
description: Use when something is broken or behaves unexpectedly and the cause is unknown — a bug ticket or customer report, a production or staging error (Bugsnag, logs, a metric spike), a failing job, or a regression after a deploy — and the root cause must be found before a fix can be planned. Not for exploring a new design, comparing approaches, or checking whether an idea is feasible (use superpowers:brainstorming), nor for planning a known feature or refactor (use feature-planner).
---

# Bug investigation

## When to use

- Something is **broken or behaves unexpectedly** and the **cause is unknown**: a bug ticket, a customer report, a production/staging error, a failing job, a regression.
- It arrives as a **Jira key** (e.g. `PLAT-440`), a monitoring link, or a description in chat.

Not this skill:
- Exploring a new design, comparing approaches, or a feasibility spike → **superpowers:brainstorming**; once the approach is chosen → **feature-planner**.
- A test you just broke locally, with the repro in hand → **superpowers:systematic-debugging**.

## Core principle

**Investigate first, fix last.** Do not jump to a fix while the problem is still poorly understood — that is the failure mode this skill exists to prevent. Exhaust what *you* can determine from the code and available evidence, form hypotheses, and propose a fix only once you are genuinely confident about the cause. Until then, the deliverable is the investigation itself plus a clear list of what still needs to be learned.

## Where the report goes

The report is your reply in the conversation, shaped by the template below.

If the user asks for a file: write the full current report to `{KEY}.md` (or a short kebab-case slug such as `ecosio-timeout-investigation.md`) in the repo's gitignored scratch directory (e.g. `./tmp/`, check `.gitignore`) if it has one, else the repo root, and keep that file updated on every later round. If they want it shared, ask where it should go (Jira comment, Confluence page) rather than choosing yourself.

## Workflow

1. **Clarify input**
   - A ticket key: its summary, description, and any attached logs/repro steps are the starting evidence.
   - **Ask up front only what blocks you from starting at all** (which repo, which of two systems). Everything else — repro steps, environments, log access — is often answerable from the code; what genuinely isn't goes into **Open Questions & Information to Gather**, put to the user once, at the end. Don't speculate, and don't ask for what you can find in the code.

2. **Jira** — fetch the ticket with the `twg` CLI (see the **twg** skill); fall back to the Atlassian MCP connector if twg fails. If neither works, ask the user to paste the ticket body.

3. **Delegate the heavy exploration** — the biggest token cost in this skill, and none of it needs to live in your context once it has produced a conclusion.

   Split the investigation into independent questions (one per code path, one for "what changed", one for the monitoring sample, one per candidate subsystem) and dispatch each to a subagent — `Explore` for locating code, `general-purpose` when it must run commands or read deeply. Run independent ones concurrently in a single message. Investigate directly only when the question is a one-shot lookup you already know the file for.

   Give each subagent the problem statement, its one question, and this required return shape (final message only, nothing else):

   ```
   {
     "findings": ["<fact> — evidence: <path/File.kt:120 | commit sha | event id>"],
     "ruled_out": ["<what was considered> — <why it's eliminated>"],
     "still_unknown": ["<what it could not determine from the repo>"]
   }
   ```

   Keep the conclusions and evidence anchors; let the file dumps, diffs, and raw JSON stay in the subagent.

   Production evidence (Bugsnag events, logs, query results) can carry personal customer data: follow the personal-data policy in CLAUDE.md before pulling it, and have subagents return technical ids (event, request, invoice) and counts, never personal fields or customer ids. This applies to logs the user pastes, too.

4. **Investigation moves** — the ones that pay off most, roughly in order:
   - Read `README.md` or project docs if unfamiliar with the repo.
   - **Ask "what changed?" first.** For anything that used to work, this is usually the whole answer: compare first-seen timestamp against deploys/releases, then `git log`/`git blame` the suspect paths. Cheap, and it either hands you the cause or eliminates a regression outright.
   - **Trace the relevant code paths** end to end: entry points, the functions/modules involved, error handling, edge cases.
   - **Prefer an executable check over reasoning.** A failing test, a throwaway script, or a read-only production lookup (**reepay-metabase:metabase-lookup**, **reepay-observability:reepay-cloudwatch-logs** for a request id) settles in one run what a paragraph of inference only makes plausible. Record the command and its output as evidence; throwaway scripts and tests go in the session scratchpad or are deleted afterwards, not left in the repo. Reasoning about reproduction is the fallback when nothing is runnable.
   - **When the primary evidence is a monitoring aggregate** (a Bugsnag error, a log pattern, a metric spike): one occurrence is not the whole story. Sample many, characterize the distribution, and test whether it's one bug or several before committing to a root cause — see `references/monitoring-evidence.md`.
   - For a bug that reproduces but resists explanation, **superpowers:systematic-debugging** is the sharper tool — use it, then bring its result back here.

5. **Form hypotheses only when the evidence supports them.** A hypothesis belongs in the report only if you can point to evidence for it; if nothing rises to that bar yet, say so and lean on **Open Questions & Information to Gather**. For each hypothesis you keep, name the **cheapest observation that would discriminate it from the others** and make that your next investigation step — a ranked list is an investigation order, not a summary. Note what you ruled out and why.

6. **Know when to stop.** Stop investigating and write the report when either:
   - the remaining unknowns can only be resolved by the user or the environment (production logs, access, an external system's behavior, a product decision); or
   - two consecutive investigation steps produce nothing that changes the hypothesis ranking.

   A well-evidenced "here are the two candidates and the one log line that separates them" is a complete deliverable. Do not keep digging to avoid an incomplete-looking report.

7. **Fix proposal — only when confident.** Fill **Fix Proposal** with real steps only once the cause is confidently understood. Otherwise mark it *blocked pending investigation* and point to the open questions that unblock it.

8. **Resuming** — when the user comes back with answers, logs, or a repro:
   - Run whatever new checks the evidence calls for (delegated as in step 3), then fold it into the findings, re-rank or eliminate hypotheses (dead ones move to *Ruled out* with the reason), and drop answered open questions.
   - Reply with the updated **Status** and **TL;DR**, then only the sections that changed.
   - Re-check step 7: newly-resolved questions are usually what unblocks the fix.
   - If a file was written earlier, update it in place.

## Report template

```markdown
# [ticket key / problem name]

**Status**: Investigating | Root cause identified | Blocked on [what]
**TL;DR**: [one line — where this stands]

## Problem

[Expected vs. actual, when/where it occurs — one or two lines when the user already knows it.]

**Impact & scope**: how often, who/what is affected, since when (first-seen vs. release/deploy). Write "unknown" rather than guessing.

## Findings

- **Checked**: code paths, files/modules, git history, tests, data examined.
- **Found**: concrete facts, each anchored to evidence — `path/File.kt:120`, a commit sha, an event id, or the command run and its output.
- **Ruled out**: what was considered and eliminated, and why.

## Hypotheses

[Ranked most→least likely, each with evidence for / against and the cheapest observation that would confirm or refute it.
If none are evidence-backed yet: "None yet — see Open Questions & Information to Gather".]

## Open Questions & Information to Gather

[Only what you cannot determine yourself, each with who can resolve it: logs/stack traces/metrics (which, from where), repro steps, environment/config details, external system behavior or access, decisions that block a fix.]

## Fix Proposal

[Confident: high-level steps and components to touch; **blast radius**; **how it's verified** — the check that fails now and passes after the fix. If the fix needs a plan of its own, hand off to **feature-planner** or plan mode.
Not confident: **Blocked pending investigation** — resolve the open questions first.]

## References

[Only real ones: relevant docs, Confluence pages, the offending commit or PR. Omit the section if there are none.]
```

## Quality checks

- [ ] The report opens with **Status** and **TL;DR**.
- [ ] A file exists only if the user asked for one.
- [ ] **Impact & scope** is filled in or explicitly marked unknown — not guessed.
- [ ] Heavy exploration was delegated to subagents — raw file dumps and diffs aren't sitting in the main conversation.
- [ ] Every finding is anchored to concrete evidence (path/line, commit, event id, or command output) and reflects real work, not a restatement of the problem.
- [ ] **Hypotheses** are evidence-backed and ranked — none listed speculatively.
- [ ] Findings that rest on a **monitoring aggregate** reflect a sampled distribution and say whether it's one bug or several.
- [ ] **Open Questions** lists only what the agent genuinely cannot determine itself.
- [ ] **Fix Proposal** is present only when the cause is confidently understood, stays high level, and says how the fix is verified.
