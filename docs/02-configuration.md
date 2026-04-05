# 02 — 核心設定

## openclaw.json 架構說明

OpenClaw 的主設定檔位於 `C:\Users\Xiaom\.openclaw\openclaw.json`，
以下是我的設定重點與原版預設值的差異。

---

## AI 模型設定（與原版最大的差異）

### 我的設定

```json
"agents": {
  "defaults": {
    "model": {
      "primary": "openrouter/google/gemini-2.5-flash",
      "fallbacks": ["openrouter/google/gemini-2.5-pro"]
    }
  }
}
```

**為什麼選 Gemini 2.5 Flash？**
- 比 Claude 便宜很多
- 速度快，適合日常助理使用
- 品質對一般任務夠用

**模型路由策略：**
| Agent | 模型 | 原因 |
|-------|------|------|
| main（主助理）| Gemini 2.5 Flash | 省錢、快速 |
| coder（程式）| Claude Sonnet 4.6 | 程式碼品質更好 |
| researcher（研究）| Gemini 2.5 Pro | 長上下文、深度分析 |

**注意：** Anthropic 直連和 Google 直連額度用完後，全部改走 **OpenRouter**。
OpenRouter 可以用一個帳號訪問所有模型，按使用量計費。

---

## 執行權限設定（關鍵差異）

```json
"tools": {
  "exec": {
    "security": "full",
    "ask": "off"
  }
}
```

**原版預設：** 每次執行系統指令都會問你確認

**我的設定：** 完全自主執行，不問任何確認

**為什麼這樣設？**
- 我想讓 AI 真正幫我做事，每次確認太麻煩
- 透過 agent-guardrails 的 Iron Laws 確保安全
- Telegram 授權只允許我自己的 ID，外人無法操控

---

## Telegram Bot 設定

```json
"channels": {
  "telegram": {
    "enabled": true,
    "dmPolicy": "allowlist",
    "allowFrom": ["8765364723"],
    "groupPolicy": "allowlist",
    "streaming": "partial",
    "execApprovals": {
      "enabled": false
    }
  }
}
```

重點設定：
- `dmPolicy: "allowlist"` — 只允許白名單用戶私訊
- `execApprovals.enabled: false` — 不需要額外批准就能執行指令
- `streaming: "partial"` — 打字時會分批顯示，不用等全部完成

---

## Google 授權（gog）

透過 `google:manual` profile 完成 OAuth 授權：
- Gmail（讀取 / 發信）
- Google Calendar（查詢 / 新增行程）
- Google Drive（讀寫檔案）
- Google Sheets（讀寫試算表）
- Google Docs（讀寫文件）

設定 `GOG_ACCOUNT=xiexiaom29@gmail.com` 作為預設帳號。

---

## 搜尋功能設定

```json
"tools": {
  "web": {
    "search": {
      "enabled": true,
      "provider": "tavily"
    }
  }
}
```

使用 **Tavily** 作為搜尋引擎（而非預設的 DuckDuckGo）：
- DuckDuckGo 在 Windows 環境常被偵測為 bot 而封鎖
- Tavily 有 API Key，可靠穩定
- 支援深度搜尋模式

---

## 瀏覽器設定

```json
"browser": {
  "enabled": true,
  "executablePath": "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe"
}
```

指定 Chrome 路徑，讓 browser plugin 可以控制瀏覽器：
- 自動填表
- 網頁截圖
- 操控網頁

---

## Hooks（內建 Hook 設定）

```json
"hooks": {
  "internal": {
    "enabled": true,
    "entries": {
      "boot-md": {"enabled": true},
      "bootstrap-extra-files": {"enabled": true},
      "command-logger": {"enabled": true},
      "session-memory": {"enabled": true}
    }
  }
}
```

這些 Hook 讓 Agent 在每次啟動時：
- 讀取 SOUL.md、USER.md、AGENTS.md
- 讀取今日的記憶文件
- 記錄所有指令歷史

---

## Plugins 設定

```json
"plugins": {
  "entries": {
    "browser": {"enabled": true},
    "tavily": {"enabled": true},
    "duckduckgo": {"enabled": false}
  }
}
```

啟用：瀏覽器控制、Tavily 搜尋
停用：DuckDuckGo（Windows 上不穩定）

---

## Session 設定

```json
"session": {
  "dmScope": "per-channel-peer"
}
```

每個 Telegram 對話有自己獨立的記憶，不會混在一起。
