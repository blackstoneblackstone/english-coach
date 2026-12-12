# English Coach

A persistent **Antigravity App** side panel & full-page MCP App plugin for daily English practice and Pinyin-to-English translation — directly driven from your main chat without needing any external API keys.

## Features

- **Persistent Side Panel & Full-Page View**: Opens in the Antigravity right side panel (`aux_pane`) or full-page (`global`), and can be pinned with **Right-click tab → Pin Tab**.
- **👍 / 😢 Emoji Feedback**: Marks grammatically clean English with **👍** and mistakes with **😢**.
- **Automatic Mistake Book (`错题本`)**: Every **😢** mistake is automatically logged into the `错题本` tab with one-click **已掌握** / **放回** toggle and persistent local storage.
- **High-Contrast Color Coding**: Distinguishes original mistakes (rose red), natural everyday US/UK-friendly American English expressions (emerald green), Chinese explanations (amber), and Pinyin translations (violet).
- **Silent Panel Sync**: Keeps your main chat clean without cluttering replies with grammar breakdowns.

## Requirements

- **Antigravity App** `v2.34.0+` (uses Antigravity's bundled Node.js runtime; zero external API keys or `npm install` required).

## Installation

### From GitHub
```bash
agy plugin install https://github.com/blackstoneblackstone/english-coach
```

### From Local Folder or `.zip`
```bash
agy plugin install ./english-coach
# or
agy plugin install ./english-coach.zip
```

## Usage

1. Open **Overview → Plugins → English Coach** (or run `/english-coach` in chat) to mount the side panel, then right-click the tab and choose **Pin Tab** to keep it pinned.
2. Send any English sentence or Pinyin phrase in the chat when using `/english-coach`, or add the optional workspace rule below to trigger it automatically in a dedicated English-learning folder.

### Optional Workspace Rule (`AGENTS.md`)

To automatically log every English or Pinyin message in a dedicated workspace without invoking `/english-coach` each time, add an `AGENTS.md` to that folder:

```markdown
# English Coach Workspace Rule

ONLY the right-side English Coach panel (`english-coach_coach` -> `english_coach`) handles English grammar correction, 👍/😢 feedback, Mistake Book tracking, and Pinyin translation. NEVER output English corrections in the main chat reply.

- English input: silently call `english_coach` with `{ type: "en", isCorrect, original, best, note }`.
- Pinyin input: silently call `english_coach` with `{ type: "pinyin", original, best, note }`.
- Normal Chinese instructions: answer normally without calling `english_coach`.
```
