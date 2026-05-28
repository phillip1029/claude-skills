# claude-skills

Personal Claude Code skills (slash commands).

## Skills

### `/ctx` — Token efficiency check

Reports context window fill, identifies top token consumers, flags expensive
patterns (whole-file reads, large stdout dumps), and recommends when to
`/compact` — using thresholds tuned for **plan budget conservation**, not
just avoiding the 200k session cap.

The key insight: context size × turns = plan tokens burned. A 100k context
over 10 turns costs ~1M input tokens. Compact early to keep each turn cheap.

| Fill | Recommendation |
|---|---|
| < 30% | ✅ Lean — continue |
| 30–50% | ⚠️ Compact soon — after this task |
| > 50% | 🔴 Compact now — before next turn |

## Installation

Skills live in the Claude Code skills plugin directory. The repo is symlinked
in so edits here are reflected immediately without copying.

```bash
SKILLS_DIR="$HOME/Library/Application Support/Claude/local-agent-mode-sessions/skills-plugin/<plugin-uuid>/<session-uuid>/skills"
mkdir -p "$SKILLS_DIR/ctx"
ln -sf "$HOME/Dropbox/Github/claude-skills/ctx/SKILL.md" "$SKILLS_DIR/ctx/SKILL.md"
```

Replace the UUIDs with the ones from your Claude installation (find them via
`find "$HOME/Library/Application Support/Claude" -name "SKILL.md" | head -1`).
