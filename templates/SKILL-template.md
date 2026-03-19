---
name: {PROJECT_ID}-weekly
version: "1.0.0"
description: 「{PROJECT_NAME} 週報」時觸發。追蹤 {OFFICIAL_ACCOUNT} 官方動態，產出繁中週報給 {OUR_ACCOUNT}。
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - WebSearch
  - WebFetch
  - mcp__twitter__get_twitter_user
  - mcp__twitter__get_twitter_user_by_id
  - mcp__twitter__get_twitter_user_tweets
  - mcp__twitter__search_twitter
  - mcp__twitter__search_twitter_advanced
  - mcp__twitter__get_twitter_follower_events
  - mcp__twitter__get_twitter_deleted_tweets
  - mcp__twitter__get_twitter_kol_followers
  - mcp__opennews__search_news
  - mcp__opennews__search_news_by_coin
  - mcp__opennews__search_news_advanced
  - mcp__opennews__get_latest_news
---

# {PROJECT_NAME} 官方動態週報

> 追蹤 {OFFICIAL_ACCOUNT} 一週動態，整理成繁體中文週報，供 {OUR_ACCOUNT} 發布。
> 項目配置請參考 `config.md`。
> 官方慣用語和社群詞彙請參考 `glossary.md`。

---

## 帳號資訊

詳見 `config.md`。每次執行前先讀取 config.md 確認追蹤帳號清單。

---

## 使用流程（SOP）

### Step 1 — 抓取一週動態

讀取 `config.md` 取得帳號清單，平行查詢以下來源（過去 7 天）：

```
# 第一批（平行）— 官方 + 生態互動
1. search_twitter_advanced(from_user="{OFFICIAL}", since_date, until_date, product="Latest", limit=50)
2. search_twitter_advanced(mention_user="{OFFICIAL}", since_date, until_date, product="Top", min_likes=10, limit=20)
3. search_twitter_advanced(keywords="{SEARCH_KEYWORDS}", since_date, until_date, product="Top", min_likes=50, limit=10)

# 第二批（平行）— config.md 中的所有追蹤帳號
對 core_team / community / kol / ecosystem 中每個帳號執行：
search_twitter_advanced(from_user="{帳號}", since_date, until_date, product="Latest", limit=10-15)

# 第三批 — 新聞 + 生態頁
search_news_by_coin(coin="{NEWS_COIN}", limit=10)
WebFetch("{ECOSYSTEM_URL}") → 生態項目更新
```

### Step 2 — 篩選排序

- 按 likes/RT 數排重要性
- likes > 50 的必須收錄
- 去除瑣碎互動（回覆 emoji、簡單 reply）
- 挑出 8-10 則最重要的事件

### Step 3 — 撰寫週報

**不分主題區塊**，以事件為單位逐條列出，按重要性排序：

```
{BRAND_EMOJI} {PROJECT_NAME} 週報｜{M/DD} – {M/DD} {BRAND_EMOJI}

{3-4 個最大事件的摘要}👇

———

1️⃣ {事件標題}

{短評 2-3 句，繁中}。{互動數據}。 [來源名稱](URL)

———

2️⃣ {事件標題}

...（8-10 則）

———

{CLOSING_EMOJI} 整理 by {OUR_ACCOUNT}
```

**每則規則：**
- 數字 emoji 開頭 + 標題
- 短評 2-3 句，附互動數據（likes/RT）
- 結尾附 `[來源名稱](URL)` 超連結（1-2 個）
- 不加分類 emoji 標頭
- 慣用語自然融入（參考 `glossary.md`）

### Step 4 — 存檔

存到 `output/{YYYY-MM-DD}_weekly.md`

### Step 5 — 發送到 Telegram

1. 將週報正文存到 `/tmp/{PROJECT_ID}_weekly_tg.txt`
2. 執行發送腳本：

```bash
source ~/.zshrc 2>/dev/null
python3 << 'EOF'
import re, json, urllib.request, os

with open('/tmp/{PROJECT_ID}_weekly_tg.txt', 'r', encoding='utf-8') as f:
    text = f.read().strip()

def md_to_html(t):
    t = t.replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')
    t = re.sub(r'\[([^\]]+)\]\((https?://[^\)]+)\)', r'<a href="\2">\1</a>', t)
    return t

payload = json.dumps({
    "chat_id": "{TG_CHANNEL}",
    "text": md_to_html(text),
    "parse_mode": "HTML",
    "disable_web_page_preview": True
}).encode('utf-8')

BOT_TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN")
if not BOT_TOKEN:
    print("❌ TELEGRAM_BOT_TOKEN 未設定"); exit(1)

req = urllib.request.Request(
    f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage",
    data=payload,
    headers={"Content-Type": "application/json"}
)
try:
    with urllib.request.urlopen(req) as r:
        res = json.loads(r.read())
        if res.get("ok"):
            print("✅ 週報已發送到 {TG_CHANNEL}！")
        else:
            print(f"❌ 發送失敗：{res.get('description')}")
except Exception as e:
    print(f"❌ 連線錯誤：{e}")
EOF
```

3. 存檔：`cp /tmp/{PROJECT_ID}_weekly_tg.txt output/{YYYY-MM-DD}_weekly_tg.txt`

---

## 寫作風格

### 調性
- **資訊密度高**，不廢話
- **繁體中文**，專有名詞保留英文
- **社群感**，不是新聞稿語氣
- 保留官方 meme 的精神，翻譯時保持原本的 vibe
- 自然融入官方慣用語（參考 `glossary.md`）

### 翻譯原則
- 不逐字翻譯，用意譯
- 官方 slogan 保留英文
- Meme 類推文只帶原文，不硬翻

---

## 核心約束

### ALWAYS
- 每則事件都附上原文推文超連結（具體 URL，不是帳號首頁）
- 用推文的 likes/RT 數判斷重要性排序
- 數據用動態查詢，不要編造
- 按重要性排列，不是按時間或分類
- 確認引用的推文在報告涵蓋期間內
- **寫完後通讀一遍**：各則之間邏輯是否一致，有沒有矛盾

### NEVER
- 不要翻譯每一則推文，只挑重要的
- 不要加入自己的市場分析或價格預測
- 不要遺漏重大合作或公告（likes > 門檻的必須收錄）
- 不要分主題區塊，逐條列就好
- 不要記錄「回覆 emoji」這類瑣碎互動
- 不要用超出報告期間的舊推文當來源
- 不要把連結指向帳號首頁、分類頁或搜尋結果頁

---

## 驗證標準（Definition of Done）

- [ ] 涵蓋報告期間的官方 + 生態動態
- [ ] 8-10 則事件，按重要性排序
- [ ] 每則有原文超連結（日期已驗證）
- [ ] 標頭摘要在 3-4 條以內
- [ ] 繁體中文，官方慣用語正確
- [ ] 各則之間邏輯一致
- [ ] 存檔到 output/
- [ ] 已發送到 TG
