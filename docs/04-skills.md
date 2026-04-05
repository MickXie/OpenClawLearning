# 04 — Skills 完整清單

總共安裝了 **40 個 Skills**，分為以下幾大類。

Skills 是透過 ClawHub 安裝的擴充套件，每個 Skill 提供特定能力給 Agent。

---

## 生活助理類

### gog — Google 服務整合
最常用的 Skill。整合 Gmail、Calendar、Drive、Sheets、Docs。

**我的設定：**
- 帳號：`xiexiaom29@gmail.com`
- 環境變數：`GOG_ACCOUNT=xiexiaom29@gmail.com`

**實際使用：**
- 查今日行程：「查一下我今天有什麼行程」
- 發郵件：「幫我發信給...」
- 在 Drive 存檔案

**注意（踩過的坑）：**
- Windows 上直接用 `gog.exe` 會有 PowerShell 引號問題
- 必須用 wrapper 腳本 `gog.bat` 來呼叫
- 多行 body 必須用 `--body-file`，不能直接用 `\n`

---

### summarize — 智能摘要
**用途：** 摘要 URL、YouTube 影片、文件內容

**實際使用：**
- 「幫我摘要這篇文章：[URL]」
- 「這部 YouTube 影片在說什麼：[URL]」

---

### mission-control — 任務管理看板
**用途：** 管理任務、追蹤待辦事項

---

### weather — 天氣查詢
**用途：** 查詢天氣預報

---

## 影片剪輯類

### ffmpeg-video-editor — 自然語言轉 FFmpeg
**用途：** 用中文說你要做什麼，AI 自動生成並執行 FFmpeg 指令

**需要：** FFmpeg 安裝並加入 PATH（或用 wrapper）

**實際使用：**
- 「把這個 MKV 轉成 MP4」
- 「從影片第 10 秒截取 30 秒」
- 「把兩個影片合在一起」

**我的設定：** 使用 `scripts/ffmpeg.bat` wrapper，因為 gateway.cmd 不一定有 FFmpeg PATH

---

### video-edit — AI 影片增強
**用途：** 背景移除、色彩校正、升解析度

---

### video-subtitles — 字幕生成與翻譯
**用途：** 自動生成字幕，支援多種語言（包括 Hebrew/English）

---

### video-download — 影片下載
**用途：** 從 YouTube 等 1800+ 網站下載影片

**底層工具：** yt-dlp（使用 `scripts/yt-dlp.bat` wrapper）

---

### ai-subtitle-generator — AI 多語言字幕生成
**用途：** 用 AI 生成更精確的多語言字幕

---

### ai-video-script — AI 影片腳本
**用途：** 幫你生成影片腳本、分鏡說明、畫面提示

---

## 程式設計類

### github — GitHub CLI 整合
**用途：** 管理 Issues、PR、查看 CI/CD 狀態

**實際使用：**
- 「看一下我的 repo 有什麼 open issues」
- 「幫我建立一個 PR」

---

### debug-methodology — 系統性 Debug
**用途：** 提供系統化的 debug 方法論，不亂猜，有條理地找問題

---

### coding-agent — 委派程式任務
**用途：** 把程式任務委派給專門的 coding agent（Claude Code 等）

---

## 設計類

### image — 圖片處理
**用途：** 調整大小、壓縮、格式轉換、批次處理

---

### image-edit — AI 圖片增強
**用途：** 去背、修復、超解析度

---

### superdesign — 前端設計指南
**用途：** 幫你設計美觀現代的 UI，提供設計規範

---

### oracle — Oracle CLI 最佳實踐
**用途：** Prompt engineering + 推理工具的最佳實踐

---

### design-assets — 設計素材
**用途：** 圖示、favicon、調色盤、批次圖片轉換

---

## 加密貨幣類

### caravo — 外部服務整合
**用途：** 整合 200+ 外部服務（天氣、SEO、社群媒體、金融等）

**設定：** 
- API Key: `crv_...`（已設為系統環境變數 `CARAVO_API_KEY`）
- 帳戶餘額 $0，免費工具可用，付費工具需先儲值

---

### polymarket-paper-trader — 預測市場模擬交易
**用途：** Polymarket 紙上交易練習，不需真實資金，練習預測市場策略

---

### trading-research — 市場分析
**用途：** Binance 技術分析、市場數據、DCA 規劃

**需要：** Python 3.13
**腳本位置：** `skills/trading-research/scripts/`

---

### crypto-trading-bot — 自動交易 Bot
**用途：** 開發自動交易 Bot（Pine Script、CCXT API）

---

## 自主執行類

### autonomous-tasks — 自驅任務執行器
**用途：** 讀取目標 → 自動生成子任務 → 執行 → 記錄進度

這是讓 AI 真正「自主工作」的核心 Skill。

---

### plan — 智能規劃
**用途：** 自動判斷何時該規劃、何時直接執行，追蹤結果

---

### autonomous-execution — 端對端自主執行
**用途：** 複雜任務的端對端自主執行，含安全邊界

---

### agent-architect — 高層目標分解
**用途：** ARCHITECT 模式：把高層目標分解成可執行的步驟，再委派執行

---

### agent-guardrails — Iron Laws 安全護欄
**用途：** 確保 Agent 行為的安全性，防止「假裝完成」等問題

**Iron Laws（三大鐵律）：**
1. **No Proof = Didn't Happen** — 沒有工件（stdout、檔案路徑、ID）就不算完成
2. **Never Fake Completion** — 嚴禁假裝成功，不確定就直說
3. **Verify Before Acting** — 行動前先驗證，修改設定先備份

---

### clawflows — 工作流程自動化
**用途：** 定義複雜的多步驟工作流程

---

## 記憶優化類

### memory-compression-system — 記憶壓縮
**用途：** 整合記憶管理 + 極限上下文壓縮，讓長對話不超出 Token 限制

**Cron 設定：** 每 6 小時自動執行一次壓縮

---

### openclaw-memorybox — 三層記憶組織
**用途：** MEMORY.md 三層組織架構，保持記憶精簡有序

---

### memory-manager — 記憶管理器
**用途：** 壓縮偵測、自動快照、語義搜尋

---

### memory-hygiene — 記憶清理
**用途：** 記憶向量庫清理優化（使用 LanceDB）

---

### openclaw-token-optimizer — Token 用量優化
**用途：** 優化 Token 用量與 API 成本，包括模型路由、心跳優化

---

## 自主學習類

### self-improving — 自我改進
**用途：** 自我反思 + 學習 + 記憶組織，讓 Agent 隨使用而進化

---

### agent-task-tracker — 任務追蹤
**用途：** 任務狀態管理，自動追蹤進度

---

### agent-deep-research — 深度研究
**用途：** 使用 Gemini Interactions API 進行深度研究

---

### capability-evolver — 能力進化
**用途：** 讓 Agent 自動學習新能力、改進自身

---

## AI 輔助工具類（Baoyu 系列）

### baoyu-comic-2 — 漫畫生成
**用途：** 生成漫畫格式的內容

### baoyu-image-gen-2 — 圖片生成
**用途：** AI 圖片生成

### baoyu-post-to-weibo-2 — 微博發文
**用途：** 自動發布到微博

### baoyu-slide-deck-2 — 簡報生成
**用途：** 自動生成簡報

---

## 搜尋類

### tavily — Tavily 搜尋引擎
**用途：** 高品質網路搜尋，用 API Key 確保穩定

---

### lightrag — 輕量 RAG
**用途：** 本地文件的 RAG（Retrieval-Augmented Generation）搜尋

---

## Skills 安裝數量統計

| 類別 | 數量 |
|------|------|
| 生活助理 | 4 |
| 影片剪輯 | 5 |
| 程式設計 | 3 |
| 設計 | 5 |
| 加密貨幣 | 4 |
| 自主執行 | 5 |
| 記憶優化 | 5 |
| 自主學習 | 3 |
| Baoyu 系列 | 4 |
| 搜尋 | 2 |
| **合計** | **40** |
