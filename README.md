# E-commerce AI Analyst & Alert System

An n8n workflow that monitors your store every morning and delivers smart, AI-written business insights to Telegram — not just raw numbers, but actual analysis with recommendations.

## What it does

Runs every day at 9:00 AM with three parallel outputs:

**🔴 Critical Alert** — fires only when a product hits 0 units  
**🟡 Low Stock Warning** — fires when stock drops below the threshold  
**📊 AI Sales Digest** — GPT analyzes yesterday's orders and writes a business summary

## Workflow

```
                     ┌─► Get Products ─┬─► Filter Critical → Format → Telegram 🔴
Schedule Trigger ───┤                  └─► Filter Warning  → Format → Telegram 🟡
                     │
                     └─► Get Orders → Calculate Stats → AI Analyst (GPT) → Telegram 📊
```

## Example Telegram output

**Critical Alert:**
```
🔴 CRITICAL — OUT OF STOCK

• Road Racer 700c (RR-004)

1 product(s) are completely out of stock. Immediate restocking required.
```

**Low Stock Warning:**
```
🟡 LOW STOCK WARNING

• Mountain Bike Pro 26" (MB-001) — 3 units left
• Kids Bike 20" (KB-003) — 2 units left
• Folding Bike 20" (FB-006) — 1 units left

3 product(s) are running low. Consider restocking soon.
```

**AI Sales Digest:**
```
📊 Sales Digest — 2026-04-12

Yesterday delivered solid results with $2,449 in revenue across 4 orders.
The Electric Bike 27.5" was your top performer at $1,299, signaling strong
demand for premium products. One order remains pending — a quick follow-up
could secure that conversion. City Cruiser sales have been quiet this week
despite healthy stock; consider a promotional post to drive traffic.

Orders: 4 | Revenue: $2449.97 | Avg: $816.66
```

## Setup

### 1. Google Sheets
- Create a new spreadsheet
- Import `products.csv` → name the sheet **products**
- Import `orders.csv` → name the sheet **orders**
- Connect Google Sheets OAuth2 credentials in n8n

**Products sheet columns:** `product_name`, `sku`, `stock`, `threshold`

**Orders sheet columns:** `order_id`, `date`, `product_name`, `sku`, `quantity`, `price`, `status`

> The `date` column must be in `YYYY-MM-DD` format for the stats calculation to work correctly.

### 2. OpenAI
- Add your OpenAI API key as a credential in n8n
- Uses `gpt-4o-mini` — fast and cost-effective for daily reports

### 3. Telegram
- Create a bot via [@BotFather](https://t.me/BotFather)
- Add the bot to your channel as **administrator** with posting rights
- Add Telegram credential in n8n

### 4. Import the workflow
- Open n8n → Import workflow → select `workflow.json`
- Replace all `YOUR_*` placeholders:
  - `YOUR_GOOGLE_SHEET_ID` — spreadsheet ID from the URL
  - `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` — your n8n credential ID
  - `YOUR_OPENAI_CREDENTIAL_ID` — your n8n credential ID
  - `YOUR_TELEGRAM_CREDENTIAL_ID` — your n8n credential ID
  - `@YOUR_TELEGRAM_CHANNEL` — your channel handle (e.g. `@myshop`)

## Customization

- **Change schedule:** edit the Schedule Trigger node
- **Change stock threshold:** update the `threshold` column per product in the sheet
- **Change AI tone:** edit the prompt in the **AI Sales Analyst** node
- **Add more metrics:** extend the **Calculate Daily Stats** Code node

## Tech stack

- [n8n](https://n8n.io) — workflow automation
- OpenAI GPT-4o-mini — business analysis & insights
- Google Sheets — data storage
- Telegram Bot API — real-time notifications
- JavaScript — data aggregation logic
