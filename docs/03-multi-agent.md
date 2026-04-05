# 03 — Multi-Agent 架構

## 概念說明

OpenClaw 支援多個 Agent 並行運作，每個 Agent 有獨立的：
- 工作目錄（workspace）
- 使用的 AI 模型
- 身份設定（名稱）

這讓不同任務可以用最適合的模型處理。

---

## 我的三個 Agent

### 1. main — 主助理（XiaomOpenClaw）

```json
{
  "id": "main",
  "default": true,
  "workspace": "C:\\Users\\Xiaom\\.openclaw\\workspace",
  "identity": {"name": "XiaomOpenClaw"},
  "model": {
    "primary": "openrouter/google/gemini-2.5-flash",
    "fallbacks": ["openrouter/google/gemini-2.5-pro"]
  }
}
```

**用途：** 日常助理、Telegram 聊天、生活管理、查詢
**模型：** Gemini 2.5 Flash（便宜、夠快）
**特色：** 這是我最常用的 Agent，負責接收所有 Telegram 訊息

---

### 2. coder — 程式助理（CoderAgent）

```json
{
  "id": "coder",
  "workspace": "C:\\Users\\Xiaom\\.openclaw\\workspace-coder",
  "identity": {"name": "CoderAgent"},
  "model": {
    "primary": "openrouter/anthropic/claude-sonnet-4.6"
  }
}
```

**用途：** 寫程式、debug、程式碼審查、GitHub 操作
**模型：** Claude Sonnet 4.6（程式碼品質最佳）
**特色：** 有獨立的 workspace，避免程式相關檔案污染主助理

---

### 3. researcher — 研究助理（ResearchAgent）

```json
{
  "id": "researcher",
  "workspace": "C:\\Users\\Xiaom\\.openclaw\\workspace-researcher",
  "identity": {"name": "ResearchAgent"},
  "model": {
    "primary": "openrouter/google/gemini-2.5-pro"
  }
}
```

**用途：** 深度研究、長文分析、market research、複雜問題
**模型：** Gemini 2.5 Pro（超長上下文，深度分析強）
**特色：** 配合 `agent-deep-research` skill 進行深入研究

---

## Multi-Agent 架構圖

```
你（Telegram）
      ↓
  main agent（XiaomOpenClaw）
  ├── 日常任務 → 直接處理
  ├── 程式任務 → 委派給 coder agent
  └── 研究任務 → 委派給 researcher agent

coder agent（CoderAgent）
  └── Claude Sonnet 4.6 處理程式

researcher agent（ResearchAgent）
  └── Gemini 2.5 Pro 深度研究
```

---

## Agent 模型選擇原則

| 任務類型 | 使用 Agent | 模型 | 原因 |
|---------|-----------|------|------|
| 聊天、查詢、生活助理 | main | Gemini Flash | 快速省錢 |
| 寫程式、debug | coder | Claude Sonnet | 程式碼最強 |
| 深度研究、長文 | researcher | Gemini Pro | 長上下文 |
| 複雜多步驟任務 | main + autonomous | Gemini Flash | 自主規劃執行 |

---

## 與原版的差異

**原版預設：** 只有一個 Agent，用 Claude（Anthropic 直連）

**我的設定：**
- 三個專門化 Agent
- 全走 OpenRouter（可切換任意模型）
- 根據任務類型自動選擇最適合的模型
- 節省成本：日常任務用 Flash，重要任務才用 Pro/Sonnet

---

## 可用的 AI 模型列表

在我的設定中定義了以下模型可供切換：

```json
"models": {
  "openrouter/google/gemini-2.5-flash": {"alias": "Gemini 2.5 Flash"},
  "openrouter/google/gemini-2.5-pro": {"alias": "Gemini 2.5 Pro"},
  "openrouter/anthropic/claude-sonnet-4.6": {"alias": "Claude Sonnet 4.6"},
  "openrouter/x-ai/grok-4.20": {"alias": "Grok 4.20"}
}
```

---

## Workspace 結構

每個 Agent 有自己的 workspace：

```
~/.openclaw/
├── workspace/              ← main agent 的工作目錄
│   ├── AGENTS.md           ← 行為規則（最重要！）
│   ├── SOUL.md             ← Agent 人格設定
│   ├── USER.md             ← 關於我的資訊
│   ├── TOOLS.md            ← 工具使用備忘
│   ├── HEARTBEAT.md        ← 心跳排程設定
│   ├── memory/             ← 每日記憶日誌
│   ├── skills/             ← 安裝的 skills
│   └── scripts/            ← 自訂腳本
├── workspace-coder/        ← coder agent 的工作目錄
└── workspace-researcher/   ← researcher agent 的工作目錄
```
