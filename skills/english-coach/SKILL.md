---
name: english-coach
description: >-
  English mistake notebook & feedback coach: silently logs English checks
  (👍 when right, 😢 + Mistake Book when wrong, with everyday US/UK-friendly
  American English) and Pinyin translations to the persistent English Coach side
  panel via `english_coach`, without outputting corrections in the main chat.
---

# English Coach Workflow

**ONLY the English Coach side panel displays English corrections, 👍/😢 feedback, Mistake Book entries, and Pinyin translations. Never print grammar corrections in the main chat text.**

1. When the user sends English or Pinyin (or Pinyin mixed with English), call `english_coach` (server `english-coach_coach`) with:
   - `type`: `"en"` for English, `"pinyin"` for Pinyin
   - `isCorrect` (for `type: "en"`): `true` if grammatically correct (shows 👍), `false` if there is any mistake (shows 😢 and auto-adds to Mistake Book)
   - `original`: the user's original text
   - `best`: single best everyday spoken American English expression (clear to both US and UK speakers)
   - `note`: 1 short Chinese sentence (grammar fix explanation, praise when right, or decoded Chinese for Pinyin)
   - (If just opening the panel, call `english_coach` with `{}`.)
2. In the **main chat reply**, do NOT repeat the correction or explain grammar; simply reply naturally to the user's actual message (or `已记入 English Coach。` for a standalone Pinyin phrase).
