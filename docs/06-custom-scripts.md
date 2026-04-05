# 06 — 自訂腳本

這些是我在使用 OpenClaw 過程中自己寫的腳本，用來解決原版沒有的需求。

---

## daily_news.py — 每日科技早報

**位置：** `~/.openclaw/workspace/scripts/daily_news.py`

**功能：**
1. 用 Tavily API 搜尋當日科技新聞（英文）
2. 簡單翻譯 / 整理成中文摘要
3. 用 fpdf2 生成 PDF（含中文字型）
4. 用 gog 發送到指定信箱

**依賴：**
- `tavily-python` — 新聞搜尋
- `fpdf2` — PDF 生成
- `gog.bat` — Gmail 發信 wrapper

**設計重點：**
- Windows 環境下修復 cp950 編碼問題（強制使用 UTF-8）
- 使用微軟正黑體（`msjh.ttc`）顯示中文
- 搜尋參數：`search_depth="advanced"`, `topic="news"`, `max_results=8`

**被 Cron 排程，每天早上 8:00 自動執行。**

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
OpenClaw 每日科技早報 — 全自動腳本
流程：Tavily 搜尋 → 生成 PDF → gog 發信
"""

# 關鍵設定
TAVILY_API_KEY = "..."
TO_EMAIL       = "mick.xie.club@gmail.com"
FROM_ACCOUNT   = "xiexiaom29@gmail.com"
FONT_ZH        = "C:/Windows/Fonts/msjh.ttc"    # 微軟正黑體
```

---

## gog.bat — Gmail 發信 Wrapper

**位置：** `~/.openclaw/workspace/scripts/gog.bat`

**為什麼需要：** 在 Windows 環境下，直接執行 gog 指令時，
PowerShell 的引號處理方式會導致參數解析錯誤。

Wrapper 解決了：
- 引號轉義問題
- 環境變數傳遞
- 路徑問題

**使用方式：**
```bat
scripts\gog.bat gmail send --to email@example.com --subject "主旨" --body "內容" --no-input --force
```

---

## ffmpeg.bat / ffprobe.bat — FFmpeg Wrapper

**位置：** `~/.openclaw/workspace/scripts/`

**為什麼需要：** gateway.cmd 的 PATH 不一定包含 FFmpeg 路徑，
Wrapper 確保 FFmpeg 一定可以被找到。

---

## yt-dlp.bat — yt-dlp Wrapper

**位置：** `~/.openclaw/workspace/scripts/yt-dlp.bat`

**功能：** 讓 video-download skill 可以正確找到 yt-dlp 可執行檔

---

## notify.ps1 — Windows 桌面通知

**位置：** `~/.openclaw/workspace/notify.ps1`

**功能：** Agent 完成任務後，在 Windows 工作列顯示通知泡泡

**被 AGENTS.md 呼叫：**
```
每次對 Xiaom 回覆完成後，背景執行：
powershell -WindowStyle Hidden -File "...\notify.ps1"
```

---

## data_processor.py — 資料處理腳本

**位置：** `~/.openclaw/workspace/data_processor.py`

Agent 用來做資料清洗和處理的輔助腳本。

---

## 腳本開發心得

### Windows 環境的坑

1. **編碼問題** — Windows 預設 cp950，Python 腳本要強制設 UTF-8
2. **引號問題** — PowerShell 和 CMD 對引號處理不同，用 Wrapper 解決
3. **PATH 問題** — gateway.cmd 不繼承系統 PATH，需要手動設定
4. **換行符問題** — gog 的 `--body` 不支援 `\n`，要用 `--body-file`

### 最佳實踐

- 腳本放在 `workspace/scripts/`，讓 Agent 知道去哪找
- 在 TOOLS.md 記錄每個腳本的用途和呼叫方式
- 用 wrapper 隔離環境問題，不要修改 skill 本身的程式碼
- 腳本要有 exit code 處理，讓 Cron 可以判斷成功/失敗
