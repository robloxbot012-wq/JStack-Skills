# JStack Skills

Standalone **skills, rules, guidelines, and agents** from [JStack](https://github.com/robloxbot012-wq/JStack), packaged cleanly for Cursor marketplace import and Antigravity.

This repository intentionally omits the Local-Aide runtime/MCP server, WPF monitor dashboard, Qwen4 LoRA training stack, and Auto-Graphify engine. For the full stack, see [robloxbot012-wq/JStack](https://github.com/robloxbot012-wq/JStack).

## What's Included

### Skills & Guidelines (`skills/` — 64 total)

- **Core Workflows & Playbooks (38):**
  `poteto-mode`, `poteto-help`, `setup-pstack`, `architect`, `arena`, `swarm`, `newproject`, `grill-me`, `interrogate`, `blast-radius`, `automate-me`, `benchmark-checklist`, `tdd`, `statechart`, `unslop`, `no-comments`, `no-prose`, `bro`, `correct`, `figure-it-out`, `how`, `why`, `in-your-own-words`, `ketchup`, `ketchup-video`, `make-bot-ui`, `recall`, `reflect`, `reframe`, `sharpen`, `show-me-your-work`, `teach`, `technical-writing`, `typescript-best-practices`, `create-verification-skill`, `maintain-verification-skill`, `create-formal-verification-skill`, `maintain-formal-verification-skill`
- **Design & Local-Aide Reference (2):**
  - `apple-design`: Apple Human Interface Guidelines review, audit, and UI/UX design skill.
  - `local-aide`: Reference manual for Local-Aide MCP tools and `/swarm` routing.
- **Engineering Principles & Guidelines (24 `principle-*` skills):**
  `principle-attack-the-premise`, `principle-boundary-discipline`, `principle-build-the-lever`, `principle-encode-lessons-in-structure`, `principle-exhaust-the-design-space`, `principle-experience-first`, `principle-explain-the-number`, `principle-fix-root-causes`, `principle-foundational-thinking`, `principle-guard-the-context-window`, `principle-laziness-protocol`, `principle-make-operations-idempotent`, `principle-migrate-callers-then-delete-legacy-apis`, `principle-minimize-reader-load`, `principle-model-the-domain`, `principle-never-block-on-the-human`, `principle-outcome-oriented-execution`, `principle-prove-it-works`, `principle-redesign-from-first-principles`, `principle-separate-before-serializing-shared-state`, `principle-sequence-verifiable-units`, `principle-subtract-before-you-add`, `principle-test-behavior-not-implementation`, `principle-type-system-discipline`

### Always-On Rules (`rules/` — 2 total)

- `rules/dual-output-bro.mdc`: Requires a plain-language (`/bro`) version on top followed by the full technical version for `/plan`, `/grill-me`, and `/newproject`.
- `rules/local-aide.mdc`: Token-hygiene and local `qwen4` tiering guidelines (opt-out via `/local-aide`).

### Agents (`agents/` — 3 total)

- `agents/poteto-agent.md`: Delegate subagent for `/poteto-mode` runs.
- `agents/comment-sicko.md`: Strict comment/workaround cleanup reviewer.
- `agents/local-worker.md`: Local `qwen4` worker definition for `/swarm`.

## Repository Layout

```text
.
├── .cursor-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── agents/
├── rules/
├── skills/
├── plugin.json
└── README.md
```

## Importing into Cursor

Import this repository directly in Cursor via **Settings -> Plugins / Marketplace** using the GitHub repository URL:

```text
https://github.com/robloxbot012-wq/JStack-Skills
```
