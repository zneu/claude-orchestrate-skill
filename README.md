# Claude Orchestrate Skill

**A Claude Code slash command (`/orchestrate`) that turns Claude into a disciplined sub-agent orchestrator** — supervising AI coding agents through short, bounded passes instead of one giant fire-and-forget prompt.

> Multi-agent orchestration for Claude Code: delegation, agent supervision, scope control, and plain-English status updates — in a single skill file.

## What it does

When you run `/orchestrate`, Claude stops being the bulk worker and becomes the executive. It breaks work into supervised passes — **locate → edit → test → review → fix** — and delegates each to the cheapest sub-agent model likely to succeed, inspecting the actual output (git status, the real diff, real check results) between passes instead of trusting agent narration.

Built to prevent the failure modes everyone hits with multi-agent AI coding:

- **Scope drift** — every child agent gets a strict contract: one objective, an exploration boundary, a changed-file ceiling, a time target, and explicit stop conditions.
- **Loops** — agents must stop and check in when they repeat searches, keep researching after finding the answer, or hit a permission denial. No retrying denied actions.
- **Lost work** — a timeout is a checkpoint, not a reset. Edits, logs, and findings are preserved and resumed, never re-discovered from scratch.
- **Wrong-worktree edits** — children verify their working directory before touching anything.
- **Model waste** — deliberate model routing: cheap models for mechanical work, mid-tier for ordinary implementation, expensive models only on evidence they're needed. Never a child on the same model as the orchestrator.
- **Jargon walls** — all user-facing updates are plain English: what we're doing, what changed, how it was checked, and open questions — written for a smart friend, not a fellow programmer.

## Install

Copy the skill into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/orchestrate
curl -fsSL https://raw.githubusercontent.com/zneu/claude-orchestrate-skill/main/skills/orchestrate/SKILL.md \
  -o ~/.claude/skills/orchestrate/SKILL.md
```

Or clone and copy:

```bash
git clone https://github.com/zneu/claude-orchestrate-skill.git
cp -r claude-orchestrate-skill/skills/orchestrate ~/.claude/skills/
```

For a single project instead of globally, put it in `.claude/skills/orchestrate/SKILL.md` inside the repo.

## Use

In any Claude Code session:

```
/orchestrate add rate limiting to the signup endpoint
```

Or bare `/orchestrate` to turn the mode on for whatever you delegate next. It stays active for the rest of the conversation until you say stop.

## How it works

The skill defines:

- **Separate passes** — inspect, edit, test, review/fix as supervision checkpoints, never one mega-prompt.
- **Child contracts** — every delegated prompt must state objective, boundaries, file ceiling, expected artifact, one focused check, a required short report, and stop conditions.
- **Prompt templates** — ready-made locate / implement / verify / fix prompts to append boundaries to.
- **Model routing rules** — capability tiers matched to work type, escalation only on concrete evidence, and a hard rule against cloning the orchestrator's own model.
- **Verification discipline** — the orchestrator reviews the actual diff and check results after every editing pass; success is never claimed on skipped or failed checks.
- **Plain-English reporting** — a standard status format: what we're doing, what changed, how it was checked, open questions.

The entire skill is one Markdown file: [`skills/orchestrate/SKILL.md`](skills/orchestrate/SKILL.md). No dependencies, no install scripts, no MCP servers.

## Why

Fire-and-forget agents produce confident wrong answers, sprawling diffs, and burned tokens. Supervision is what makes delegation cheap: short bounded passes, real artifact inspection, and preserved progress mean you can hand work to smaller, cheaper models and still trust the result.

## FAQ

**Does this work with Claude Code subscriptions and API keys?** Yes — it's a plain skill file; it uses whatever session you're already running.

**Does it require specific models?** No. Model names in the skill are capability tiers; it adapts to whatever your delegation tool exposes.

**Is this an official Anthropic project?** No, it's a community skill for Claude Code.

## Keywords

Claude Code skill · Claude slash command · Claude Code sub-agents · multi-agent orchestration · AI agent supervision · agent delegation · Claude Code agents · sub-agent orchestrator · agentic coding workflow · Claude Code SKILL.md · Claude Code custom commands · LLM orchestration · AI pair programming · model routing

## License

MIT — see [LICENSE](LICENSE).
