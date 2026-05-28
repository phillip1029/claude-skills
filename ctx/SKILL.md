---
name: ctx
description: >
  Token efficiency check for Claude Code sessions. Use this skill whenever
  the user types /ctx, asks "how full is my context?", wants to conserve
  their plan usage / token budget, asks whether to compact, or is about to
  start a large task (many file reads, big refactor, long debug session).
  Also invoke proactively at natural break points between tasks, since
  compacting early keeps each subsequent turn cheap and directly reduces
  plan token consumption.
---

Report the current context state as a terse, actionable summary focused
on **plan budget**, not just session overflow. The real cost of a large
context is that every token in it is charged on every subsequent turn.
Keeping context lean is the primary lever for staying within usage limits.

## Key insight to convey

Context window fill × remaining turns = plan tokens burned.
A 100k context over 10 turns costs ~1M input tokens.
A 20k context over those same 10 turns costs ~200k — same work, 5× cheaper.
Compact early, not just when overflow is imminent.

## What to report

**Fill line** — tokens used, capacity, and percentage. Claude Code shows
this in the bottom-right corner; use that figure.

**Top consumers** — scan the session and list the 3–5 biggest items:
- Large file reads (filename + approximate line count)
- Repeated reads (same file read more than once — pure waste)
- Long tool outputs (command + output size)
- Extended conversation threads (number of turns)

**Efficiency flags** — call out any expensive patterns spotted:
- Whole-file reads where `codegraph_search` / `codegraph_node` would have sufficed
- Large stdout dumped in full instead of piped through `grep` / `head`
- Stale context from a completed task being carried into a new one

**Recommendation** — pick exactly one, using the tighter thresholds
appropriate for conserving plan budget:

| Fill    | Label           | Action                                                        |
|---------|-----------------|---------------------------------------------------------------|
| < 30%   | ✅ Lean         | Good. Keep using codegraph over Read for upcoming work.       |
| 30–50%  | ⚠️ Compact soon | Finish the current task, then compact before the next one.   |
| > 50%   | 🔴 Compact now  | Run `/compact` before continuing — each turn is getting expensive. |

Note: these thresholds are tighter than the session-overflow thresholds
(60–80%) because the goal is plan budget, not just avoiding the 200k cap.

## Format

Keep the entire output to 20 lines or fewer. Lead with the fill line,
then top consumers, then any efficiency flags, then recommendation.
Omit sections with nothing meaningful to say.

## Example

```
Context: 38k / 200k (19%) ✅ Lean

Top consumers:
  • src/api/routes.py — full read (~400 lines, ~2.5k tokens)
  • npm install output — large stdout (~180 lines)
  • This conversation — 8 turns

Efficiency flags:
  ⚡ routes.py was read in full — codegraph_node would cost ~10× less next time

No action needed now. Before the next task, consider /compact to start lean.
```

Stay terse. One recommendation, not a menu. If lean, say so and stop.
