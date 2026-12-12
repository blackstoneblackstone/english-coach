<p align="center">
  <img src="assets/logo.svg" alt="English Coach logo" width="80" height="80" />
</p>

<h1 align="center">English Coach</h1>

<p align="center">
  A persistent Antigravity side panel &amp; MCP App plugin for silent English grammar correction, Mistake Book tracking, and Pinyin-to-English translation — driven straight from your main chat.
</p>

<p align="center">
  <a href="https://antigravity.google/docs/mcp-apps"><img src="https://img.shields.io/badge/Antigravity_App-v2.34%2B-2563EB?style=flat-square" alt="Antigravity App v2.34+" /></a>
  <a href="https://modelcontextprotocol.io/extensions/apps/overview"><img src="https://img.shields.io/badge/Protocol-MCP_App-10B981?style=flat-square" alt="MCP App" /></a>
  <img src="https://img.shields.io/badge/API_Keys-Zero_Required-7C3AED?style=flat-square" alt="Zero API Keys" />
  <img src="https://img.shields.io/badge/License-MIT-0F172A?style=flat-square" alt="License: MIT" />
</p>

---

## Overview

**English Coach** turns your Antigravity main chat into a distraction-free English & Pinyin practice space. Instead of cluttering the conversation with grammar explanations, the agent silently logs every check into a persistent side panel (`aux_pane`) or full-page view (`global`):

- **Natural US/UK-friendly American English** — every correction or translation highlights the single most natural everyday spoken American English expression that both American and British speakers immediately understand.
- **Unmistakable visual feedback** — emoji badges (`👍` / `😢` / `🎉` / `🌐`) paired with color-coded blocks let you spot errors and good phrasing at a glance.
- **Automatic Mistake Book (`😢 错题本`)** — mistakes are collected automatically so you can review them later and mark items as mastered (`已掌握`).
- **Zero external API keys** — powered by the Antigravity agent itself and a self-contained local Node.js MCP server.

## Features & Visual Legend

| State | Badge | Card Theme | What Gets Highlighted |
| --- | --- | --- | --- |
| **Correct English** | `👍` | Emerald Green | Green recommended/natural expression + short Chinese note |
| **English Mistake** | `😢` | Coral Rose | Rose-red erroneous original + green corrected US expression + amber note (auto-saved to `😢 错题本`) |
| **Mastered Mistake** | `🎉` | Calm Teal | Marked via one-click `已掌握`; stays in `全部` and can be restored with `放回` |
| **Pinyin Input** | `🌐` | Violet | Original Pinyin + green everyday US English translation + amber Chinese meaning |

Additional panel controls:
- **Two-tab view**: switch between `全部` and `😢 错题本`.
- **One-click copy** on any recommended expression.
- **Local persistence**: stores up to 200 entries in `${PLUGIN_DATA}/history.json` with single-item delete (`×`) and two-step confirm clear (`清空`).
- **Theme-aware**: adapts cleanly to Antigravity Light and Dark themes.

## Installation

### From GitHub (Recommended)

```bash
agy plugin install https://github.com/blackstoneblackstone/english-coach
```

### From Local Folder or `.zip`

```bash
agy plugin install ./english-coach
# or
agy plugin install ./english-coach.zip
```

### Verify Installation

```bash
agy plugin list
agy plugin validate --strict https://github.com/blackstoneblackstone/english-coach
```

> **Requirements**: Antigravity App `v2.34.0+` (uses Antigravity's bundled Node.js runtime; no `npm install` or external credentials required).

## Quick Start

### 1. Open & Pin the Panel

1. In Antigravity App, open **Overview → Plugins → English Coach** (or open **Plugins** in the left sidebar for the full-page view).
2. Right-click the **English Coach** tab on the right and choose **Pin Tab** to keep it pinned.
3. Toggle the side panel anytime with `Cmd+Shift+B` (macOS) or `Ctrl+Shift+B` (Windows/Linux).

### 2. Practice in Chat

- Invoke `/english-coach` in any workspace, or click one of the starter prompts on the plugin detail page:
  - **English check**: `I very like this movie, what do you think?`
  - **Pinyin translation**: `wo xiang qu chi dian dongxi, ni yao yiqi ma`
  - **Open panel**: `打开 English Coach 面板`

### 3. Optional: Auto-Log in a Dedicated English Workspace

If you keep a dedicated folder for practicing English (for example, `~/english`), add an `AGENTS.md` file there so every English or Pinyin message updates the panel automatically without having to type `/english-coach`:

```markdown
# English Coach Workspace Rule

In this workspace, **ONLY the right-side English Coach panel** (`english-coach_coach` -> `english_coach`) handles English grammar correction, 👍/😢 feedback, Mistake Book tracking, and Pinyin translation. **NEVER output English corrections or grammar explanations in the main chat reply.**

## 1. User sends English
- Silently call `english_coach` with `{ type: "en", isCorrect, original, best, note }`:
  - `isCorrect`: `true` if grammatically correct with no spelling/wording errors (shows 👍); `false` if there is any mistake (shows 😢 and auto-adds to the Mistake Book).
  - `best`: single best everyday spoken American English expression easily understood by both US and UK speakers.
  - `note`: 1 short Chinese sentence explaining the fix (or `"语法完全正确，地道自然"` when correct).
- Respond naturally to the user's actual message in chat without mentioning grammar mistakes.

## 2. User sends Pinyin (or Pinyin mixed with English)
- Silently call `english_coach` with `{ type: "pinyin", original, best, note }` where `note` is the decoded Chinese meaning.
- Respond naturally to their meaning (or reply `已记入 English Coach。` for a standalone phrase).

## When NOT to call `english_coach`
- Normal Chinese instructions or questions about files, code, or Antigravity: answer normally without calling `english_coach`.
```

## How It Works & Privacy

- **100% Local Execution**: Runs as a local `stdio` MCP server (`dist/server.mjs`) serving a single-file, zero-dependency HTML view (`ui://english-coach/panel.html`).
- **Two Scoped Tools**:
  - `english_coach` — model-callable tool with `aux_pane` and `global` entrypoints (`{}` opens/refreshes the panel; passing `{ type, isCorrect, original, best, note }` logs an entry).
  - `coach_manage` — `visibility: ["app"]` helper used only by the panel UI (`list`, `toggle_mastered`, `delete`, `clear`).
- **Zero Network Calls & Zero Telemetry**: Your practice history is stored solely on disk at `${PLUGIN_DATA}/history.json` (capped at 200 entries).

## Plugin Layout

```text
english-coach/
├── plugin.json                 # Antigravity plugin manifest
├── mcp_config.json             # Stdio MCP server definition (${PLUGIN_ROOT} / ${PLUGIN_DATA})
├── README.md                   # Documentation & Marketplace overview
├── LICENSE                     # MIT License
├── assets/
│   └── logo.svg                # 1:1 vector icon
├── dist/
│   ├── server.mjs              # Bundled MCP server
│   └── app.html                # Self-contained single-file MCP App UI
└── skills/
    └── english-coach/
        └── SKILL.md            # /english-coach skill workflow
```

## License

Released under the [MIT License](https://opensource.org/licenses/MIT) by **Blackstone**.
