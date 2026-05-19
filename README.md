# FlowStream Agent Master Rules

> **A methodology for Director-supervised AI coding.**
> Distilled from the real production sprints of FlowStream-V2 (Sprint 41I → 42B → live G0 codex bridge test, May 2026).

This repo contains a complete, ready-to-deploy set of operating rules for any AI coding agent — Claude Code, Cursor, Windsurf, Codex CLI, Gemini, or terminal-based models. The goal: keep the AI agent productive *and* tightly bounded, so it never silently drifts your codebase.

---

## What's in this repo

| File | What it is |
|---|---|
| [`FlowStream_Agent_Master_Rules.md`](./FlowStream_Agent_Master_Rules.md) | The canonical rule set. Paste this into your agent's system prompt / rules file. |
| [`FlowStream_Agent_Master_Rules_Guide.html`](./FlowStream_Agent_Master_Rules_Guide.html) | A standalone, bilingual (EN/HE) visual guide explaining the methodology. Double-click to open in any browser. No external dependencies. |

---

## Why this exists

Modern AI coding agents are *capable* but *statistical*. Without explicit boundaries they drift: they refactor what they were not asked to refactor, commit work without review, fix imaginary bugs while ignoring real ones, and quietly erode the trust between human architects and AI executors.

This rule set encodes the operating discipline that prevented every one of those failure modes across more than a dozen real sprints — zero scope violations, zero rollbacks, zero unauthorized edits to core files.

---

## The four pillars

| Pillar | What it means |
|---|---|
| **Separation of Powers** | The Director (human) owns architecture and approvals. The Agent (AI) owns syntax and mechanics. No role overlap. |
| **Canonical Approvals** | Every Stage opens with an explicit written authorization listing exactly which files may be edited, created, or forbidden. No approval, no Stage. |
| **Selfchecks** | Every change ships with a runnable verification script that proves the Hard Blocks held — files, contracts, and forbidden surfaces — before commit is even discussed. |
| **Stop Points** | After every Stage the agent halts completely. No "small follow-up." The next Stage requires its own canonical approval. |

---

## How to use it

### 1 · Drop the rules into your agent

Open `FlowStream_Agent_Master_Rules.md` and paste it into:

- **Claude Code** → top of `CLAUDE.md` at the repo root.
- **Cursor** → `.cursorrules` in the project root.
- **Windsurf** → the workspace system prompt.
- **Codex CLI / terminal agents** → as the first system message of each session.

### 2 · Watch the first three Stages closely

The agent will instinctively try to widen scope on its first few runs. Push back. After three clean Stages, the discipline becomes self-reinforcing.

### 3 · Use the HTML guide to explain it to others

Open `FlowStream_Agent_Master_Rules_Guide.html` in any browser. Bilingual EN/HE, dark-mode, self-contained. Use it to onboard teammates or stakeholders to the methodology.

---

## The Canonical Approval template

Every Stage opens with a message that has this exact structure:

```
מאשר Stage <ID> בלבד לפי scope זה. עצור אחרי דוח.

Stage <ID> — <human-readable name>
מטרה: <one-paragraph goal>

Files allowed to create:
- <path>

Files allowed to edit (additive/refactor only):
- <path>

Files forbidden to edit:
- <path>

Implementation constraints:
1. <constraint>

Forbidden actions:
- <forbidden action>

Required output:
- <deliverable>

Stop point:
<exact stop condition>
```

If any block is missing, the agent stops and asks. No improvisation.

---

## Proven results

Across the full FlowStream-V2 Sprint 41 + 42 cycle:

- ✅ **0** unauthorized edits to core untouchable files (6 `.py` modules + 14 locked UI assets)
- ✅ **12+** clean Stages, each independently reviewable and commit-able in 5 minutes
- ✅ **~70%** token savings versus an unscoped agent session for equivalent deliverables
- ✅ **100%** of commits passed scope verification before merge
- ✅ **First successful real-bridge test** of a live Codex CLI invocation through the system

---

## License

MIT — see [`LICENSE`](./LICENSE).

---

## Provenance

Authored May 2026 by Aviv (Director / System Architect of FlowStream-V2) in collaboration with the Claude Agent SDK. The methodology was extracted from live sprints; every claim above was verified against actual commit history before being written down.

Pull requests welcome if you have field experience deploying this on a real project and want to contribute refinements.
