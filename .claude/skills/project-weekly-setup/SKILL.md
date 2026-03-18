---
name: project-weekly-setup
version: "1.0.0"
description: 「建立週報」「新項目週報」時觸發。從模板自動建置新項目的週報系統。
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - WebFetch
  - mcp__twitter__get_twitter_user
  - mcp__twitter__get_twitter_user_tweets
  - mcp__twitter__search_twitter_advanced
---

# 新項目週報建置

> 模板位於本 repo 的 `templates/` 資料夾（相對路徑）。

---

## 前置需求檢查

在開始前，確認用戶環境：

1. **Twitter MCP** — 執行 `search_twitter_advanced` 測試是否可用。不可用則提示用戶安裝。
2. **TELEGRAM_BOT_TOKEN** — 執行 `echo $TELEGRAM_BOT_TOKEN | head -c 5` 確認有設。沒有則引導：
   ```
   1. 在 Telegram 找 @BotFather
   2. /newbot 建立 bot
   3. 複製 token
   4. export TELEGRAM_BOT_TOKEN="你的token"（加到 ~/.zshrc）
   ```
3. **OpenNews MCP**（可選）— 有的話新聞搜尋更全面，沒有也能跑。

---

## 使用流程

### Step 1 — 收集配置資訊

向用戶確認以下必填欄位：

| 欄位 | 範例 | 必填 |
|------|------|------|
| 項目名稱 | Movement | ✅ |
| 項目 ID（資料夾名） | movement | ✅ |
| 代幣符號 | $MOVE | ✅ |
| 官方帳號 | @movement_xyz | ✅ |
| 我方帳號 | @MovementHubTPE | ✅ |
| 核心團隊帳號（2-5 個） | @torabyou, @hautism | ✅ |
| 社群/公會帳號（3-8 個） | @movementhubs, @Guildcreation | 選填 |
| 生態 KOL（2-5 個） | @mer_q_tio, @craesol | 選填 |
| 生態頁面 URL | https://movementnetwork.xyz/ecosystem | 選填 |
| TG 審核頻道 | @test3635 | ✅ |
| 品牌 emoji | 🟡 | ✅ |
| 結尾 emoji | 💛 | ✅ |
| 輸出資料夾位置 | 預設：與本 repo 同層 | 選填 |

### Step 2 — 自動分析官方語感

抓取官方帳號近 50 則推文（含回覆），分析：

```
1. get_twitter_user_tweets(username="{官方帳號}", limit=50, include_replies=True)
2. search_twitter_advanced(from_user="{官方帳號}", min_likes=30, limit=30)

從推文中提取：
- 高頻短語（出現 3+ 次的片段）→ slogan
- 開頭/結尾慣用格式 → 句型模板
- 社群自創詞彙 → 專有名詞
- 平均句長、emoji 使用率、hashtag 頻率 → 語氣特徵
- 互動最高的推文 → 金句範例
```

**展示分析結果給用戶確認，再進入 Step 3。**

### Step 3 — 生成檔案

取得本 repo 的根目錄路徑（用 `git rev-parse --show-toplevel` 或當前工作目錄），讀取 `templates/` 下的三個模板檔案。

輸出位置：預設在本 repo 同層建立 `../{project_id}/`，用戶可指定其他路徑。

```
{output_path}/{project_id}/
├── .claude/skills/{project_id}-weekly/
│   ├── SKILL.md       ← 從 SKILL-template.md 替換變數
│   ├── config.md      ← 從 config-template.md 填入配置
│   └── glossary.md    ← 從 glossary-template.md + Step 2 分析結果
├── .gitignore
└── output/
```

替換規則：
- `{PROJECT_NAME}` → 項目名稱
- `{PROJECT_ID}` → 資料夾名（小寫）
- `{TOKEN}` → 代幣符號
- `{OFFICIAL_ACCOUNT}` → 官方帳號（帶 @）
- `{OFFICIAL}` → 官方帳號（不帶 @）
- `{OUR_ACCOUNT}` → 我方帳號
- `{TG_CHANNEL}` → TG 頻道
- `{BRAND_EMOJI}` → 品牌 emoji
- `{CLOSING_EMOJI}` → 結尾 emoji
- `{SEARCH_KEYWORDS}` → 搜尋關鍵字（預設：項目名稱 + 代幣符號）
- `{NEWS_COIN}` → 新聞幣種（代幣符號去掉 $）
- `{ECOSYSTEM_URL}` → 生態頁面

### Step 4 — 跑測試

自動執行一次週報生成流程：
1. 進入產出的 `{project_id}/` 資料夾
2. 按 SKILL.md 的 SOP 抓取資料 + 撰寫週報
3. 發送到 TG 審核頻道

展示結果給用戶確認。

---

## 核心約束

### ALWAYS
- 開始前檢查 Twitter MCP 和 TG Token
- 分析至少 30 則推文才生成 glossary
- 生成後展示 glossary 讓用戶確認/修改
- 用相對路徑讀取模板，不要寫死絕對路徑
- 測試週報必須實際發到 TG 確認格式

### NEVER
- 不要跳過語感分析直接套模板
- 不要自己編造慣用語
- 不要在用戶確認前就跑測試
- 不要寫死任何使用者家目錄路徑

---

## 驗證標準

- [ ] 前置需求（Twitter MCP + TG Token）已確認
- [ ] config.md 所有必填欄位已填入
- [ ] glossary.md 包含至少 3 個 slogan + 5 個專有名詞
- [ ] SKILL.md 所有 {變數} 已替換
- [ ] 測試週報已產出並發送到 TG
- [ ] 用戶確認格式和內容 OK
