# 🛍️ Shopify Order Alerts Automation (Slack + Google Sheets)

This is a proven Python automation template I’ve used for real client projects on Upwork.

It automatically:
- ✅ Pulls new orders from **Shopify**
- ✅ Processes & cleans the data
- ✅ Writes results to **Google Sheets**
- ✅ Sends alerts to **Slack**

> Built for small-medium e-commerce businesses needing daily order visibility without manual work.

---

## 📦 What You Get

- 📬 **Shopify Integration**  
  Connect via API or fallback to mock order data if credentials are missing.

- 🧹 **Smart Data Processing**  
  Uses `pandas` to clean and structure order data for easy analysis.

- 📊 **Google Sheets Output**  
  Push orders to your team sheet, or fallback to local CSV backup.

- 🔔 **Slack Notifications**  
  Real-time order summary alerts to your Slack channel.

- 🔁 **Scheduled Execution**  
  Easily adjust how often it runs (default: every 30 seconds).

- 🧪 **Unit-Tested Modules**  
  Each component has its own test for reliability, even with missing credentials.

---

## 🧰 Tech Stack

- Python 3.x
- `requests`, `pandas`
- Google Sheets API
- Slack Webhooks
- pytest
- Shopify API

---

## 🧪 Test-Ready Demo Included

No API keys? No problem.

This repo includes:
- Mock Shopify data
- Offline mode for Google Sheets / Slack
- Tests that still pass without credentials

Run all tests with:

```bash
run_tests.bat
````

---

## 📂 File Structure

```
ecommerce_order_alerts_slack_sheets/
│
├── main.py                   # Pipeline entry point
├── modules/                 # Functional logic
│   ├── order_fetcher.py
│   ├── data_processor.py
│   ├── google_sheet_writer.py
│   ├── slack_notifier.py
│   └── scheduler.py
├── tests/                   # Unit tests for each module
├── data/                    # Mock and backup data
├── credentials/             # Google credentials placeholder
├── .env.example             # Config sample
├── run_all.bat              # Run full pipeline
└── run_tests.bat            # Run all tests
```

---

## 🧑‍💻 Want a Custom Version?

This project can be customized to:

* Support other e-commerce platforms (WooCommerce, Wix, etc.)
* Add email or Telegram alerts
* Save to Airtable / Notion instead of Sheets
* Integrate with your internal tools

📬 Message me on Upwork if you want this integrated for your business.

```
