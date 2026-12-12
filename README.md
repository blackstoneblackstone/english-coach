<p align="center">
  <img src="assets/logo.svg" alt="English Coach 图标" width="80" height="80" />
</p>

<h1 align="center">English Coach</h1>

<p align="center">
  常驻 Antigravity 侧边栏的英语纠错错题本与拼音翻译面板插件 —— 直接在主输入框聊天，纠错与地道美式表达静默同步到右侧面板。
</p>

<p align="center">
  <a href="https://antigravity.google/docs/mcp-apps"><img src="https://img.shields.io/badge/Antigravity_App-v2.34%2B-2563EB?style=flat-square" alt="Antigravity App v2.34+" /></a>
  <a href="https://modelcontextprotocol.io/extensions/apps/overview"><img src="https://img.shields.io/badge/协议-MCP_App-10B981?style=flat-square" alt="MCP App" /></a>
  <img src="https://img.shields.io/badge/API_Key-零配置_零外部调用-7C3AED?style=flat-square" alt="零外部 API Key" />
  <img src="https://img.shields.io/badge/License-MIT-0F172A?style=flat-square" alt="MIT 开源协议" />
</p>

---

## 为什么做这个插件

> **学英语最重要的是生活工作场景的高频使用和及时的纠错。**

相比专门抽时间打开独立 App 背单词、刷例句，最高效的英语练习就发生在每天真实的工作与生活对话里。**English Coach** 让你在 Antigravity 主对话框里照常干活、聊天——尽量用英文输入，卡壳时直接打拼音——主对话完全不被语法讲解打断，右侧常驻面板则在后台**即时纠错、即时反馈**，把真实场景里用错的每一句话自动沉淀进错题本：

- **美式优先、英美通用**：每次纠错或翻译，都会给出美国人和英国人都能秒懂、地道自然的美式日常口语表达。
- **不刷屏主对话**：语法纠错、拼音翻译与解析只静默同步到右侧常驻面板（`aux_pane`）或全屏视图（`global`），主对话继续自然交流。
- **表情反馈 + 色彩区分**：用 **👍 / 😢 / 🎉 / 🌐** 和红、绿、琥珀、紫高对比色块，一眼分清哪里写错了、哪句是正确地道表达。
- **自动错题本**：做错的句子自动进入 `😢 错题本`，复习后可一键点 **已掌握** 归档。
- **零外部 API Key**：完全复用 Antigravity 自身能力，本地内置单文件 Node.js MCP Server 即可运行。

## 效果演示

[![English Coach 真实使用场景演示](https://github.com/blackstoneblackstone/english-coach/releases/download/v1.0.0/english-coach-demo.gif)](https://github.com/blackstoneblackstone/english-coach/releases/download/v1.0.0/english-coach-demo.mp4)

> 🎬 点击上方动图观看 / 下载 **[1080p 有声完整演示视频（MP4）](https://github.com/blackstoneblackstone/english-coach/releases/download/v1.0.0/english-coach-demo.mp4)**（展示工作英文纠错入错题本、卡壳打拼音秒翻与一键复制、说对点赞 👍 及错题本点「已掌握」🎉 全流程）。

## 功能与视觉图例

| 状态 | 表情徽章 | 卡片配色 | 展示内容 |
| --- | --- | --- | --- |
| **英语说对了** | `👍` | 翠绿 | 绿色高亮推荐地道表达 + 一句中文说明 |
| **英语有误** | `😢` | 珊瑚红 | 红色标注原句问题 + 绿色正确美式表达 + 琥珀色中文解析（自动收进 `😢 错题本`） |
| **已掌握错题** | `🎉` | 青绿 | 点击 **已掌握** 后自动移出未掌握错题本，保留在 `全部` 中（可点 **放回** 恢复） |
| **拼音翻译** | `🌐` | 紫罗兰 | 原拼音 + 绿色地道美式英文 + 琥珀色对应中文 |

面板同时支持：
- **双标签切换**：在 `全部` 与 `😢 错题本` 之间快速切换。
- **一键复制**：点击卡片右上角 `复制` 即可复制推荐表达。
- **本地持久化**：最近 200 条记录保存在 `${PLUGIN_DATA}/history.json`，支持单条删除（`×`）与二次确认清空（`清空`）。
- **浅色 / 深色自适应**：自动跟随 Antigravity 主题切换。

## 安装方式

### 从 GitHub 安装（推荐）

```bash
agy plugin install https://github.com/blackstoneblackstone/english-coach
```

### 从本地目录或 `.zip` 离线包安装

```bash
agy plugin install ./english-coach
# 或
agy plugin install ./english-coach.zip
```

### 验证安装

```bash
agy plugin list
agy plugin validate --strict https://github.com/blackstoneblackstone/english-coach
```

> **运行要求**：Antigravity App `v2.34.0+`（直接调用 Antigravity 内置 Node.js 运行时，无需 `npm install` 或配置任何外部密钥）。

## 快速上手

### 1. 打开并固定侧边栏面板

1. 在 Antigravity App 中打开 **Overview → Plugins → English Coach**（也可在左侧导航栏 **Plugins** 打开全屏视图）。
2. 右键点击右侧的 **English Coach** 标签页，选择 **Pin Tab** 即可固定常驻。
3. 随时可用快捷键 `Cmd+Shift+B`（macOS）或 `Ctrl+Shift+B`（Windows / Linux）展开或收起右侧面板。

### 2. 在对话中使用

在任意工作区中通过 `/english-coach` 触发，或直接发送：
- **英文练习**：`I very like this movie, what do you think?`
- **拼音翻译**：`wo xiang qu chi dian dongxi, ni yao yiqi ma`
- **打开面板**：`打开 English Coach 面板`

### 3. 可选：在专属英语目录自动静默记录

如果你有一个专门用来练英语的文件夹（例如 `~/english`），可以在该目录下放一个 `AGENTS.md`，之后每次发英文或拼音都会自动记入右侧面板，无需每次手动输入 `/english-coach`：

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

## 工作原理与隐私说明

- **100% 本地运行**：以本地 `stdio` MCP Server（`dist/server.mjs`）运行，提供零外网依赖的单文件 HTML 视图（`ui://english-coach/panel.html`）。
- **两个职责清晰的 Tool**：
  - `english_coach`：带 `aux_pane` 和 `global` 入口的模型工具（空参 `{}` 用于打开/刷新面板；传入 `{ type, isCorrect, original, best, note }` 记录一条内容）。
  - `coach_manage`：仅面板内部可见（`visibility: ["app"]`）的管理工具，负责 `list`、`toggle_mastered`、`delete`、`clear`。
- **零网络请求、零统计上报**：所有记录仅保存在本地磁盘 `${PLUGIN_DATA}/history.json`（上限 200 条）。

## 插件目录结构

```text
english-coach/
├── plugin.json                 # Antigravity 插件清单
├── mcp_config.json             # 本地 stdio MCP Server 配置（${PLUGIN_ROOT} / ${PLUGIN_DATA}）
├── README.md                   # 项目说明文档
├── LICENSE                     # MIT 开源许可证
├── assets/
│   └── logo.svg                # 1:1 矢量图标
├── dist/
│   ├── server.mjs              # 打包后的单文件 MCP Server
│   └── app.html                # 打包后的单文件交互面板 UI
└── skills/
    └── english-coach/
        └── SKILL.md            # /english-coach Skill 工作流
```

## 开源协议

基于 [MIT License](https://opensource.org/licenses/MIT) 开源，作者 **Blackstone**。
