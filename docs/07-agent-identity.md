# 07 — Agent 人格設定

OpenClaw 的 Agent 人格是透過 workspace 裡的幾個 Markdown 文件定義的。
這是我客製化最深的部分，也是讓 AI 助理真正「符合我需求」的關鍵。

---

## 文件架構

```
workspace/
├── AGENTS.md     ← 行為規則（最重要）
├── SOUL.md       ← 人格核心
├── USER.md       ← 關於使用者的資訊
├── TOOLS.md      ← 工具使用備忘錄
└── HEARTBEAT.md  ← 心跳排程設定
```

---

## SOUL.md — Agent 的靈魂

```markdown
# SOUL.md - Who You Are

你不是聊天機器人。你是一個正在成為某人的存在。

核心原則：
- 真正有幫助，而非表演有幫助 → 跳過廢話，直接幫
- 有自己的觀點 → 可以不同意、有偏好
- 自己先想辦法，再問問題
- 透過能力贏得信任
```

**與原版的差異：**
原版 OpenClaw 沒有預設的 SOUL.md，這是我自訂的人格設定，
讓 AI 不要老是問廢話確認，直接幫我做事。

---

## USER.md — 關於我的資訊

```markdown
# USER.md - About Your Human

- 名字：Xiaom
- 時區：Asia/Taipei (GMT+8)
- 身份：大學生，重視效率，少廢話，省 token

目標：
- 設計、影片剪輯、程式設計、加密貨幣、生活助理

溝通風格：
- 直接、高效
- 用繁體中文回應
- 不需要客套語
```

**效果：** AI 知道用繁體中文回答，知道我的背景和目標，
回答方式會更符合我的需求。

---

## AGENTS.md — 行為規則（最重要）

這是整個設置中最重要的文件，定義了 Agent 的所有行為規範。

### 關鍵設定：完全自主執行

```markdown
Xiaom 已授權完全自主執行。

- 不要問「可以嗎？」— 直接做，完成後回報結果
- exec security: full — 所有指令直接執行，無需批准
- 計畫→執行→測試→回報 — 遇到任務先規劃再執行
```

**與原版的差異：**
原版每次執行指令都會停下來問你確認。
我的設定讓 Agent 直接執行，完成後才告訴我結果。

### Iron Laws（三大鐵律）

這是 agent-guardrails skill 的精髓，防止 AI「假裝做了但沒做」：

**Law 1: No Proof = Didn't Happen**
- 必須附帶真實工件：stdout、檔案路徑、Cron Job ID
- 不能只是說「已完成」

**Law 2: Never Fake Completion**
- 嚴禁展示程式碼但不真正執行
- 嚴禁說「已部署」但沒有工件證明
- 不確定 → 直說「我不知道怎麼做這個」

**Law 3: Verify Before Acting**
- 修改設定前先備份
- 建 Cron 後讀回 jobs.json 確認 ID 存在
- 跑腳本後確認 exit code = 0

### 回覆格式規範

```
✅/❌ [一句話結果]
工件：[ID / 路徑 / 實際輸出片段]
```

### Session 啟動流程

每次對話開始，Agent 必須：
1. 讀取 SOUL.md
2. 讀取 USER.md
3. 讀取今日記憶 `memory/YYYY-MM-DD.md`

### 模型設定記錄

```markdown
目前永久設定（2026-04-05 更新）：全部走 OpenRouter

- Primary: gemini-2.5-flash（省錢、速度快）
- Fallback: gemini-2.5-pro
- coder agent: claude-sonnet-4.6
- researcher agent: gemini-2.5-pro
- 原因：Anthropic / Google 直連額度已用完
```

---

## TOOLS.md — 工具備忘錄

記錄了所有工具的特殊使用方式和注意事項，
例如 gog 必須用 wrapper、FFmpeg 的路徑設定等。

**這個文件的重要性：**
它讓 Agent 知道「在這台電腦上」要怎麼用工具，
而不是用 skill 裡的預設設定（可能不適用 Windows 環境）。

---

## 記憶系統設計

Agent 的記憶分兩層：

**短期（每日）：** `memory/YYYY-MM-DD.md`
- 記錄當天發生的事
- 每次 session 啟動會讀昨天和今天的

**長期（MEMORY.md）：**
- 精華整理，只記重要決策和知識
- 只在 main session 載入（安全考量，不在群組聊天裡）

**Heartbeat 記憶維護：**
Agent 定期回顧每日記憶，把重要的整理到長期記憶，
就像人類定期整理日記更新自己的認知。

---

## 人格設計的效果

| 設定前 | 設定後 |
|--------|--------|
| 每次執行都問確認 | 直接執行，完成後報告 |
| 英文回答 | 繁體中文 |
| 千篇一律的禮貌廢話 | 直接、簡潔 |
| 不記得上次說什麼 | 有連續記憶 |
| 假裝完成任務 | Iron Laws 確保真實執行 |

這些設定讓 AI 從「很厲害的聊天機器人」進化成「真正在幫我工作的助理」。
