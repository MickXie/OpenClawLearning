# 01 — 安裝流程

## 前置需求

在安裝 OpenClaw 之前，我先準備了以下環境：

| 工具 | 版本 / 備註 |
|------|------------|
| Node.js | 建議 LTS 版本 |
| npm | 隨 Node.js 附帶 |
| Git | 用於 GitHub skill |
| Python 3.13 | 用於自訂腳本 |
| Google Chrome | 用於 browser plugin |
| FFmpeg | 影片處理 |
| ImageMagick | 圖片處理 |

## 安裝 OpenClaw

```bash
npm install -g openclaw
```

安裝完成後，執行 onboarding 精靈：

```bash
openclaw onboard
```

精靈會引導你：
1. 設定 AI 模型（API Key）
2. 設定 Telegram Bot（創建 Bot → 取得 Token）
3. 設定 Google 帳號授權（gog）
4. 選擇安裝哪些 Skills

## 安裝 ClawHub（Skills 市集）

ClawHub 是 OpenClaw 的 Skills 套件管理工具：

```bash
npm install -g clawhub
```

之後可以用 ClawHub 搜尋與安裝 Skills：

```bash
clawhub install <skill-name>
clawhub search <keyword>
clawhub list  # 查看已安裝
```

## 安裝 mcporter（可選）

mcporter 是另一個補充工具：

```bash
npm install -g mcporter
```

## 設定 Telegram Bot

1. 在 Telegram 找到 **@BotFather**
2. 發送 `/newbot` 指令，取得 Bot Token
3. 把 Token 填入 OpenClaw 設定

設定 Telegram 白名單（只允許你自己使用）：
- 用 Telegram 找到自己的 User ID（可用 @userinfobot）
- 在設定中加入 `allowFrom: [你的ID]`

## 安裝外部工具

### FFmpeg（影片處理）

下載 FFmpeg Windows 版，解壓後：
1. 把 `ffmpeg.exe` / `ffprobe.exe` 路徑加入 PATH
2. 或在 gateway.cmd 中手動設 PATH（我用這個方式）

### ImageMagick（圖片處理）

從官網下載安裝包，安裝後同樣設好 PATH。

### gogcli（Google 服務工具）

OpenClaw `gog` skill 依賴 gogcli，安裝方式：
- 在 onboarding 過程中跟著授權 Google 帳號

## 設定 Windows 開機自動啟動

透過 Windows 工作排程器（Task Scheduler）讓 Gateway 自動啟動：

1. 開啟「工作排程器」
2. 建立基本工作：
   - 名稱：`OpenClaw Gateway`
   - 觸發：開機時 / 登入時
   - 動作：執行 `C:\Users\Xiaom\.openclaw\gateway.cmd`
3. 進階設定：
   - 若工作失敗，重新嘗試：最多 10 次
   - 允許在使用者未登入時執行

這樣電腦一開機，OpenClaw 就自動跑起來了。

## 修改 gateway.cmd（重要！）

預設的 gateway.cmd 不含 FFmpeg / ImageMagick 路徑，
需要手動加入：

```bat
@echo off
rem OpenClaw Gateway (v2026.4.2)
set "HOME=C:\Users\Xiaom"
set "TMPDIR=C:\Users\Xiaom\AppData\Local\Temp"
set "PATH=C:\Users\Xiaom\AppData\Roaming\npm;C:\Program Files\nodejs;C:\Program Files\Git\usr\bin;%PATH%"
set "GOG_ACCOUNT=xiexiaom29@gmail.com"
set "OPENCLAW_GATEWAY_PORT=18789"
...
```

關鍵是把 FFmpeg/ImageMagick 的路徑加入 `PATH`，讓 skill 可以找到這些工具。

## 安裝流程總結

```
npm install -g openclaw
    ↓
openclaw onboard（精靈設定）
    ↓
npm install -g clawhub
    ↓
安裝各類 skills（見 04-skills.md）
    ↓
設定 Windows 開機自動啟動
    ↓
修改 gateway.cmd 加入 FFmpeg PATH
    ↓
完成！
```
