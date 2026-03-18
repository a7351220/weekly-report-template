# Weekly Report Template

Web3 項目週報自動生成模板。追蹤官方推特動態，產出繁中條列式週報，發送到 Telegram。

## 適用場景

你是某個 Web3 項目的台灣/中文社群帳號，需要每週整理官方動態給社群。

## 快速開始

在 Claude Code 中說「建立週報」或「新項目週報」，會自動：

1. 問你項目基本資訊（官方帳號、代幣、TG 頻道等）
2. 抓取官方推文，分析慣用語和語感
3. 生成完整的 skill 檔案
4. 跑一次測試週報

## 模板結構

```
templates/
├── SKILL-template.md      # 週報 skill 模板（含 TG 發送）
├── config-template.md     # 項目配置模板
└── glossary-template.md   # 慣用語表模板
```

## 產出格式

跟 BOBA Daily 一致的條列式：

```
🟡 Movement 週報｜3/11 – 3/18 🟡

摘要 👇

———

1️⃣ 事件標題
短評 2-3 句。互動數據。 來源連結

———

2️⃣ ...
```

## 已套用的項目

- [Movement](../movement/) — @movement_xyz → @MovementHubTPE

## 需要的工具

- Claude Code CLI
- Twitter MCP（追蹤推文）
- OpenNews MCP（新聞搜尋）
- Telegram Bot Token（環境變數 `TELEGRAM_BOT_TOKEN`）
