# Weekly Report Template

Web3 項目週報自動生成模板。追蹤官方推特動態，自動分析項目語感，產出繁中條列式週報，發送到 Telegram。

## 適用場景

你是某個 Web3 項目的台灣/中文社群帳號，需要每週整理官方動態給社群。

## 安裝

```bash
# 1. Clone
git clone https://github.com/a7351220/weekly-report-template.git
cd weekly-report-template

# 2. 設定 Telegram Bot Token（一次性）
#    去 Telegram 找 @BotFather → /newbot → 複製 token
echo 'export TELEGRAM_BOT_TOKEN="你的token"' >> ~/.zshrc
source ~/.zshrc

# 3. 確認 Claude Code 已安裝 Twitter MCP
#    如果沒有，參考：https://github.com/your-twitter-mcp-repo
```

## 使用

```bash
# 在 repo 目錄開 Claude Code
cd weekly-report-template
claude

# 然後說：
# 「建立週報」或「幫我建立 @xxx 的週報」
```

Claude 會自動：

1. 問你項目基本資訊（官方帳號、代幣、TG 頻道等）
2. 抓取 50+ 則官方推文，分析慣用語和語感
3. 在同層目錄生成完整的 skill 檔案
4. 跑一次測試週報 + 發到 TG 審核頻道

## 需要的工具

| 工具 | 必要性 | 用途 |
|------|--------|------|
| [Claude Code](https://claude.ai/code) | 必要 | 執行 skill |
| Twitter MCP | 必要 | 追蹤推文 |
| OpenNews MCP | 選填 | 新聞搜尋（沒有也能跑） |
| Telegram Bot | 必要 | 發送週報 |

## 模板結構

```
templates/
├── SKILL-template.md      # 週報 skill 模板（含 TG 發送腳本）
├── config-template.md     # 項目配置模板（帳號、代幣、頻道）
└── glossary-template.md   # 慣用語表模板（自動分析填入）
```

## 產出範例

```
🟡 Movement 週報｜3/11 – 3/18 🟡

Movement Day 全球 30+ 城市同步慶祝、GUI INU 遊戲上線、CEO 上 Cryptic Talks 👇

———

1️⃣ Movement Day 2026 全球 30+ 城市同步慶祝

3/15 全球 Moverz 自發辦活動... [官方回顧](https://x.com/...)

———

2️⃣ GUI INU 遊戲登陸 Movement

核心團隊 hautism 宣布合作... [原文](https://x.com/...)

———
...
💛 整理 by @MovementHubTPE
```

## 自訂

每個生成的項目有三個檔案可以調整：

| 檔案 | 改什麼 |
|------|--------|
| `config.md` | 追蹤帳號、TG 頻道、搜尋關鍵字 |
| `glossary.md` | 補充/修改慣用語和翻譯建議 |
| `SKILL.md` | 調整則數、格式、約束規則 |
