# JStack-Skills

Unified **skills (67 total), rules, guidelines, agents, and native Prompt Translator v2** packaged cleanly for **Cursor** (Local, Remote-SSH/WSL, and Cloud) and **Antigravity**.

> **Part of the 4-Repo AI Stack:**
> 1. **[local-aide-server](https://github.com/robloxbot012-wq/local-aide-server)** — Windows Server PC optimization (RAM cleanup, zero-sleep/PCIe power tuning, LAN firewall, health diagnostics)
> 2. **[local-aide](https://github.com/robloxbot012-wq/local-aide)** — 5-slot native C++ `llama-server` engine, MCP server, token-saving hooks, 5-slot WPF Monitor & nightly LoRA trainer
> 3. **[JStack-Skills](https://github.com/robloxbot012-wq/JStack-Skills)** *(this repo)* — Unified skills, rules, agents, `/bro`, `/newproject`, `/grill-me` & Prompt Translator for Cursor & Antigravity
> 4. **[graphify](https://github.com/robloxbot012-wq/graphify)** — Deterministic AST codebase knowledge graph

## What's Included

### Skills & Guidelines (`skills/` — 67 total)

- **Core Workflows & Playbooks (39):**
  `poteto-mode`, `poteto-help`, `setup-pstack`, `persistent`, `architect`, `arena`, `swarm`, `newproject`, `grill-me`, `interrogate`, `blast-radius`, `automate-me`, `benchmark-checklist`, `tdd`, `statechart`, `unslop`, `no-comments`, `no-prose`, `bro`, `correct`, `figure-it-out`, `how`, `why`, `in-your-own-words`, `ketchup`, `ketchup-video`, `make-bot-ui`, `recall`, `reflect`, `reframe`, `sharpen`, `show-me-your-work`, `teach`, `technical-writing`, `typescript-best-practices`, `create-verification-skill`, `maintain-verification-skill`, `create-formal-verification-skill`, `maintain-formal-verification-skill`
- **Design & Local-Aide Reference (2):**
  - `apple-design`: Apple Human Interface Guidelines review, audit, and UI/UX design skill.
  - `local-aide`: Reference manual for Local-Aide MCP tools and `/swarm` routing.
- **Engineering Principles & Guidelines (24 `principle-*` skills):**
  `principle-attack-the-premise`, `principle-boundary-discipline`, `principle-build-the-lever`, `principle-encode-lessons-in-structure`, `principle-exhaust-the-design-space`, `principle-experience-first`, `principle-explain-the-number`, `principle-fix-root-causes`, `principle-foundational-thinking`, `principle-guard-the-context-window`, `principle-laziness-protocol`, `principle-make-operations-idempotent`, `principle-migrate-callers-then-delete-legacy-apis`, `principle-minimize-reader-load`, `principle-model-the-domain`, `principle-never-block-on-the-human`, `principle-outcome-oriented-execution`, `principle-prove-it-works`, `principle-redesign-from-first-principles`, `principle-separate-before-serializing-shared-state`, `principle-sequence-verifiable-units`, `principle-subtract-before-you-add`, `principle-test-behavior-not-implementation`, `principle-type-system-discipline`

### Always-On Rules (`rules/` — 3 total)

- `rules/dual-output-bro.mdc`: Requires a plain-language (`/bro`) version on top followed by the full technical version for `/plan`, `/grill-me`, and `/newproject`.
- `rules/local-aide.mdc`: Token-hygiene and local `qwen4` tiering guidelines (opt-out via `/local-aide`).
- `rules/prompt-translator.mdc`: Automatically reads pre-translated technical instructions via the `prompt-translator` MCP server in Cursor.

### Agents (`agents/` — 3 total)

- `agents/poteto-agent.md`: Delegate subagent for `/poteto-mode` runs.
- `agents/comment-sicko.md`: Strict comment/workaround cleanup reviewer.
- `agents/local-worker.md`: Local `qwen4` worker definition for `/swarm`.

### Native Prompt Translator (`prompt-translator/`, `hooks/hooks.json`, `.mcp.json`, `hooks.json`)

Zero-dependency Node.js prompt translation layer wired natively for both hosts:
- **Cursor (Local, Remote-SSH/WSL, and Cloud):** `.cursor-plugin/plugin.json` registers `hooks/hooks.json` (`beforeSubmitPrompt`) and `.mcp.json` (`prompt-translator` MCP server) via `${CURSOR_PLUGIN_ROOT}`, paired with `rules/prompt-translator.mdc`.
- **Antigravity:** Root `hooks.json` registers `PreInvocation` using a plugin-relative path (`node ./prompt-translator/src/cli/hook-antigravity.mjs`).
- **Remote / Cloud Endpoint:** On LAN, connects to local Ollama (`qwen4-35b-a3b:iq4xs`). In Cursor Cloud or Remote-SSH/off-LAN, set `LOCAL_AIDE_URL` (or `PROMPT_TRANSLATOR_OLLAMA_URL`) and `LOCAL_AIDE_TOKEN` as environment variables/secrets; if unreachable or locked out (quiet hours / LoRA training), it fails open and falls back to the active editor model.
- Prefix any prompt with `/raw ` to bypass translation.

## Repository Layout

```text
.
├── .cursor-plugin/
│   ├── marketplace.json
│   └── plugin.json
├── .mcp.json
├── agents/
├── hooks/
│   └── hooks.json
├── hooks.json
├── prompt-translator/
├── rules/
├── skills/
├── plugin.json
└── README.md
```

## Setup Across All Cursor Modes

### 1. Cursor Cloud Mode (Marketplace / Plugin Import)
Import this repository directly in Cursor via **Settings -> Plugins / Marketplace** using:

```text
https://github.com/robloxbot012-wq/JStack-Skills
```

- `.cursor-plugin/plugin.json` automatically wires `hooks/hooks.json` (`beforeSubmitPrompt`), `.mcp.json` (`prompt-translator` MCP), all 64 `skills/`, 3 `rules/`, and 3 `agents/`.
- **With remote `qwen4` tunnel:** Add `LOCAL_AIDE_URL` (or `PROMPT_TRANSLATOR_OLLAMA_URL`) and `LOCAL_AIDE_TOKEN` under **Cursor Dashboard -> Cloud Agents -> Secrets**. `prompt-translator` automatically skips LAN probes in Cloud Mode and calls your HTTPS tunnel directly.
- **Without a remote tunnel:** Cloud Mode skips dead LAN timeouts (`<50ms`) and hands off cleanly to the active cloud model via `get_translated_prompt`.

### 2. Cursor Local Mode (Windows)
```powershell
git clone https://github.com/robloxbot012-wq/JStack-Skills.git
cd JStack-Skills
node scripts/install-cursor.mjs --verify
```

### 3. Cursor on Ubuntu / Linux (Local, WSL, or Remote-SSH)
Requires Node.js v22+ (optional clipboard packages: `wl-clipboard` on Wayland or `xclip`/`xsel` on X11):

```bash
git clone https://github.com/robloxbot012-wq/JStack-Skills.git
cd JStack-Skills
node scripts/install-cursor.mjs --verify
# Optional: point off-LAN Ubuntu machines to your HTTPS Ollama tunnel:
# node scripts/install-cursor.mjs --remote-url https://your-tunnel.example.com --remote-token YOUR_TOKEN --verify
```
