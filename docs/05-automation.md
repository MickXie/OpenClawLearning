# 05 — 自動化工作流程

OpenClaw 支援兩種自動化方式：**Cron Jobs** 和 **Heartbeat**。

---

## Cron Jobs

Cron 是精確時間排程，適合獨立、定時、需要精確執行的任務。

### Cron Job 1：每日科技早報

```json
{
  "name": "daily-tech-news",
  "schedule": "0 8 * * *",
  "timezone": "Asia/Taipei",
  "message": "Run the daily news script via exec..."
}
```

**執行時間：** 每天早上 8:00（台灣時間）
**做什麼：**
1. 執行 `daily_news.py` Python 腳本
2. 腳本用 Tavily 搜尋當日科技新聞
3. 生成 PDF 格式的早報
4. 用 gog（Gmail）發送到我的信箱

**發送目標：** 發送到 mick.xie.club@gmail.com
**通知：** 透過 Telegram 回報結果

這是我做的第一個完整自動化工作流，把「每天看新聞」這件事完全外包給 AI。

---

### Cron Job 2：記憶壓縮

```json
{
  "name": "memory-compression",
  "schedule": "0 */6 * * *",
  "staggerMs": 300000
}
```

**執行時間：** 每 6 小時一次（有 5 分鐘隨機偏移避免同時衝突）
**做什麼：**
1. 執行 `memory-compression-system` skill 的壓縮腳本
2. 把過長的對話記憶壓縮成精簡版本
3. 避免 Token 用量超出限制

**為什麼需要：** OpenClaw 的記憶是存在文件裡的，用久了會越來越大，
自動壓縮可以確保每次對話都在 Token 預算內。

---

## Heartbeat 系統

Heartbeat 是輪詢機制，Agent 定期接收「心跳」訊號，可以批次處理多項檢查。

### 我的 HEARTBEAT.md 設定

```markdown
每次 heartbeat 選 1-2 項執行（省 token）：

優先級順序：
1. 記憶壓縮（每 4 小時）
2. 加密貨幣監控（市場時段）
3. 日曆提醒（每天早上）
4. 待辦追蹤（下午）

靜默條件：
- 台灣時間 23:00–08:00
- 剛檢查過 <30 分鐘
- 無新資訊 → 回 HEARTBEAT_OK
```

**Heartbeat vs Cron 的選擇原則：**

| 情境 | 用什麼 |
|------|--------|
| 精確時間（8:00 AM 整）| Cron |
| 多項批次檢查 | Heartbeat |
| 需要對話上下文 | Heartbeat |
| 獨立任務，不需對話 | Cron |
| 時間可以漂移 | Heartbeat |

---

## 通知系統

完成任務後，Agent 會：
1. 透過 Telegram 發送結果
2. 觸發 Windows 桌面通知（`notify.ps1`）

```powershell
# notify.ps1 — 在工作列顯示通知
Add-Type -AssemblyName System.Windows.Forms
$notify = New-Object System.Windows.Forms.NotifyIcon
$notify.Icon = [System.Drawing.SystemIcons]::Information
$notify.BalloonTipTitle = "OpenClaw"
$notify.BalloonTipText = "任務完成"
$notify.Visible = $true
$notify.ShowBalloonTip(3000)
```

---

## 開機自動啟動流程

```
電腦開機
  ↓
Windows Task Scheduler 觸發
  ↓
執行 gateway.cmd
  ↓
OpenClaw Gateway 啟動（port 18789）
  ↓
Telegram Bot 上線
  ↓
Agent 就緒，開始接收訊息
```

失敗重試：最多 10 次，確保 Gateway 一定會啟動。

---

## 自動化工作流的設計想法

這些自動化讓 OpenClaw 從「需要我主動問才有用」變成「主動幫我工作的助理」：

1. **早報** — 每天不需要自己找新聞，AI 幫你整理好直接發到信箱
2. **記憶壓縮** — 讓 AI 自己管理自己的記憶，不需要我操心 Token 問題
3. **Heartbeat** — AI 定期主動檢查有沒有重要事項，而不是等我問

這是「被動工具」和「主動助理」最大的差別。
