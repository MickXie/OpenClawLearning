# OpenClaw 學習歷程紀錄

> 這是我使用 [OpenClaw](https://openclaw.dev)（AI 自主助理框架）的完整學習與設置紀錄。
> 從零開始安裝、客製化設定、安裝 40+ 個 skills，打造成我的全方位個人 AI 助理。

---

## 關於這個專案

**目標：** 把 OpenClaw 打造成涵蓋設計、影片剪輯、程式、加密貨幣、生活助理的全方位自主 AI 助理。

**時間軸：** 2026 年 3 月 28 日開始設置 → 2026 年 4 月 5 日完成客製化

**版本：** OpenClaw v2026.4.2

**核心理念：** 讓想法變成現實的強大助力 — 讓 AI 真的幫我做事，不只是回答問題。

---

## 目錄

- [什麼是 OpenClaw](#什麼是-openclaw)
- [安裝流程](docs/01-installation.md)
- [基礎設定](docs/02-configuration.md)
- [Multi-Agent 架構](docs/03-multi-agent.md)
- [Skills 完整清單](docs/04-skills.md)
- [自動化工作流程](docs/05-automation.md)
- [自訂腳本](docs/06-custom-scripts.md)
- [Agent 人格設定](docs/07-agent-identity.md)
- [學到的東西 & 坑](docs/08-lessons-learned.md)
- [設定檔參考](configs/)

---

## 什麼是 OpenClaw

OpenClaw 是一個可自行架設的 AI 自主助理框架，特色：
- 透過 **Telegram Bot** 隨時隨地控制你的 AI
- 支援安裝各種 **Skills**（技能擴充包）
- 可以真正執行系統指令、操作瀏覽器、管理 Google 服務
- 完全本地運行，資料不離開你的電腦
- 支援多個 AI 模型（透過 OpenRouter 切換）

和普通 AI 聊天的最大差別：**它真的會幫你做事**，不只是說說。

---

## 我的設置亮點

| 項目 | 內容 |
|------|------|
| 版本 | OpenClaw v2026.4.2 |
| 安裝 Skills 數量 | 40 個 |
| 主要模型 | Gemini 2.5 Flash（省錢快速）|
| 程式 Agent 模型 | Claude Sonnet 4.6 |
| 研究 Agent 模型 | Gemini 2.5 Pro |
| 控制介面 | Telegram Bot |
| Google 整合 | Gmail / Calendar / Drive / Sheets / Docs |
| 自動化 | 每日科技早報、記憶壓縮 Cron |
| 執行權限 | `security=full, ask=off`（完全自主）|
| 開機自動啟動 | Windows Scheduled Task |

---

## 快速導覽

```
openclaw-learning-journal/
├── README.md                    # 你在這裡
├── docs/
│   ├── 01-installation.md       # 安裝步驟
│   ├── 02-configuration.md      # 核心設定
│   ├── 03-multi-agent.md        # 多 Agent 架構
│   ├── 04-skills.md             # 所有 Skills 說明
│   ├── 05-automation.md         # Cron / 自動化
│   ├── 06-custom-scripts.md     # 自訂腳本
│   ├── 07-agent-identity.md     # Agent 人格設定
│   └── 08-lessons-learned.md    # 坑與心得
├── configs/
│   ├── openclaw.json.example    # 設定檔範本（已遮蔽敏感資訊）
│   └── gateway.cmd.example      # Gateway 啟動腳本
└── scripts/
    ├── daily_news.py            # 每日科技早報腳本
    └── make_news_pdf.py         # PDF 生成腳本
```

---

## 聯絡 / 關於我

大學生，對 AI 工具、自動化、加密貨幣有興趣。
這個 repo 是我的學習過程紀錄，也是我給自己的一份技術作品集。
