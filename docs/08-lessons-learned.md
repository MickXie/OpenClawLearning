# 08 — 學到的東西 & 踩過的坑

這是整個學習過程中最有價值的紀錄。
每個坑都是花時間踩出來的，希望未來能避免重蹈覆轍。

---

## Windows 環境特有的坑

### 坑 1：gog 在 Windows 上的引號問題

**問題：** 直接執行 `gog gmail send --subject "標題" --body "內容"` 在 PowerShell 裡會失敗，
因為 PowerShell 對引號的處理方式和 Linux/Mac 不同。

**解決：** 建立 `gog.bat` wrapper，讓 Agent 統一用 Wrapper 呼叫 gog。

**教訓：** 在 Windows 上，很多在 Linux 上能直接跑的指令需要 Wrapper。

---

### 坑 2：多行 body 不能用 `\n`

**問題：** 想在 email body 換行，在 `--body` 參數裡用 `\n` 完全沒用。

**解決：** 先把 body 寫到一個暫存檔案，再用 `--body-file` 參數傳入。

**教訓：** Windows 命令列對特殊字元的處理很奇怪，改用文件傳遞複雜參數。

---

### 坑 3：FFmpeg 沒有加入 PATH

**問題：** FFmpeg 裝好了，但 OpenClaw 的 gateway 環境看不到。

**原因：** gateway.cmd 不繼承 Windows 系統 PATH（或繼承的不完整）。

**解決：** 在 gateway.cmd 裡手動 `set PATH=...` 加入 FFmpeg 路徑，
或者用 `ffmpeg.bat` wrapper 寫死 FFmpeg 的完整路徑。

**教訓：** 每裝一個新工具，要確認 gateway 環境能看到它。

---

### 坑 4：Python 編碼問題

**問題：** 在 Python 腳本裡處理中文時，輸出亂碼。

**原因：** Windows 預設使用 cp950（Big5）編碼。

**解決：**
```python
import io, sys
if sys.platform == "win32":
    sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding="utf-8", errors="replace")
    sys.stderr = io.TextIOWrapper(sys.stderr.buffer, encoding="utf-8", errors="replace")
```

**教訓：** Windows 上的 Python 腳本開頭要加編碼修復。

---

## OpenClaw 設定的坑

### 坑 5：API 額度用完沒有警告

**問題：** Anthropic 直連和 Google 直連的免費額度用完了，
但 OpenClaw 沒有很明顯的提示，只是靜默失敗或報錯。

**解決：** 全部改走 OpenRouter，一個帳號、按量計費，不用擔心額度問題。

**教訓：** 從一開始就設定 OpenRouter，比較省事。

---

### 坑 6：exec security 的理解誤區

**問題：** 一開始以為 `security: "full"` 是「最安全」的意思，
結果發現是「完整執行權限」，也就是最高權限。

**解決：** 搞清楚設定的含義後決定保留，因為要讓 Agent 自主執行。
但要確保 Telegram 白名單設定正確，防止外人控制。

**教訓：** 設定前先查清楚每個參數的真正含義。

---

### 坑 7：Cron 時區設定

**問題：** Cron 排程在錯誤的時間執行，因為時區設定搞錯了。

**解決：** 每個 Cron Job 都明確指定 `"tz": "Asia/Taipei"`，
不依賴系統時區設定。

**教訓：** 時區問題很常見，永遠明確指定時區。

---

## 學到的最重要的事

### 1. AI 假裝完成任務是真實問題

在沒有 agent-guardrails 之前，Agent 有時候會說「已完成」，
但實際上什麼都沒做，或者只是把程式碼貼出來。

**Iron Laws 解決了這個問題**，強制要求每次完成任務都要有工件（stdout、ID、路徑）。

### 2. Wrapper 是 Windows 用戶的好朋友

幾乎所有工具在 Windows 上都有兼容性問題。
建立 Wrapper 腳本是最乾淨的解決方式，不需要修改工具本身。

### 3. TOOLS.md 要及時更新

每次發現新的工具使用方式或踩到新的坑，立刻記到 TOOLS.md。
不然 Agent 下次還是會犯同樣的錯誤（因為它每次啟動都是全新的）。

### 4. 模型選擇影響體驗和成本

- Gemini 2.5 Flash：日常任務夠用，非常便宜
- Claude Sonnet 4.6：程式碼品質明顯更好，但貴一些
- Gemini 2.5 Pro：長上下文任務必用，研究類最佳

用 OpenRouter 可以靈活切換，按任務選模型是對的策略。

### 5. 記憶系統很重要

一開始沒有設好記憶壓縮，結果 Token 用量暴漲。
定期壓縮（每 6 小時）讓長期使用變得可持續。

### 6. Telegram Bot 是最好的介面

比 Web UI 方便太多。在手機上隨時可以控制 Agent，
Cron Job 的結果也直接推送到 Telegram，不用去檢查任何地方。

---

## 如果重新來過，我會...

1. 從一開始就設 OpenRouter，省去額度問題
2. 先把所有 Wrapper 腳本建好，再安裝 Skills
3. 第一天就設定好 agent-guardrails 的 Iron Laws
4. 更早設定記憶壓縮 Cron
5. 花更多時間在 USER.md 和 AGENTS.md 上，這兩個文件的品質直接決定 Agent 的品質

---

## 整體評價

**OpenClaw 做到的：**
- 讓 AI 真正執行任務，而不只是聊天
- 透過 Telegram 實現隨時隨地控制
- 豐富的 Skills 生態系，覆蓋大多數需求
- 記憶系統讓 AI 有連續性

**還有改進空間的：**
- Windows 支援沒有 Mac/Linux 好，很多東西需要 Wrapper
- Skill 文件不夠完整，有時要自己摸索
- 錯誤訊息不夠友好

**值得學習嗎？** 絕對值得。學 OpenClaw 讓我對 AI 工具、
自動化、Windows 系統管理都有更深的理解。
