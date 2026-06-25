# AI Business Reporting & Sentiment Analysis

[![Python](https://img.shields.io/badge/Python-3.10-blue.svg)](https://python.org)
[![Groq](https://img.shields.io/badge/LLM-Groq%20%7C%20OpenAI-orange.svg)](https://console.groq.com)
[![n8n](https://img.shields.io/badge/Automation-n8n-red.svg)](https://n8n.io)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**AI workflow that auto-generates business reports and customer-review sentiment insights from data using LLMs (Groq / OpenAI) and n8n.**

Built to demonstrate AI-enabled business reporting as practised by modern analytics teams — replacing hours of manual data summarisation with an automated pipeline that reads raw data, reasons over it, and writes the report for you.

---

## What It Does

| Branch | Input | LLM Task | Output |
|---|---|---|---|
| **A — Business Reporting** | `sales_data.csv` (200 rows) | Write executive summary + 3 actionable insights | `business_report.md` |
| **B — Sentiment Analysis** | `reviews.csv` (40 reviews) | Classify sentiment, extract themes, write VoC summary | `sentiment_report.md` |

Both scripts work **without an API key** — they fall back to realistic mock responses so the repo is immediately runnable and demoable.

---

## Sample Outputs

### Branch A — Business Report (excerpt)

> **Total Revenue: ₹8,544,058 across 12,278 units.** Fitness led all categories at ₹3,490,522. Top product: Adjustable Dumbbells (₹1,570,007). Revenue peaked in May; March underperformed.
>
> **Insight 1:** Double down on Fitness — it is your revenue engine. Prioritise inventory depth and bundle offers.
> **Insight 2:** Reassess high-discount SKUs — 13.3% avg discount may be training customers to wait for promotions.
> **Insight 3:** Build a counter-campaign for the March dip — a flash sale or reactivation email could smooth monthly predictability.

→ See full output: [business_report.md](business_report.md)

### Branch B — Sentiment Report (excerpt)

> **Sentiment: 40% positive · 30% negative · 30% neutral** across 40 reviews.
> Top complaint themes: Product Quality (7), Effectiveness (2), Packaging (1).
> Highest-risk SKU: Adjustable Dumbbells (50% negative rate).
>
> **Action for Product team:** Audit QC on top-risk SKUs; add "real results timeline" to product pages.
> **Action for Ops:** Mandatory secondary packaging for liquids; 48-hr SLA for damage tickets.
> **Action for Marketing:** 14-day post-purchase check-in email to intercept unhappy customers before public reviews.

→ See full output: [sentiment_report.md](sentiment_report.md)

---

## How This Mirrors Real AI Analyst Work

| Manual process | This pipeline |
|---|---|
| Analyst downloads CSV, opens Excel, builds pivot tables | `pandas` auto-computes top sellers, category splits, trends |
| Writes summary paragraph by hand (30–60 min) | LLM writes executive summary in ~5 seconds |
| Reads all reviews one by one to categorise | LLM batch-classifies all reviews in one API call |
| Compiles findings into a Word doc | Output is clean Markdown, ready for Notion/Confluence/email |
| Runs again next month from scratch | n8n schedule trigger automates the full loop weekly |

**Time saved per cycle: 2–4 hours of analyst time → under 30 seconds.**

---

## Project Structure

```
ai-business-reporting-sentiment/
├── src/
│   ├── generate_data.py          # Generates synthetic sales + review CSVs
│   ├── llm_client.py             # LLM wrapper: Groq | OpenAI | mock
│   ├── 01_business_reporting.py  # Branch A: metrics → LLM → business_report.md
│   └── 02_sentiment_analysis.py  # Branch B: reviews → LLM → sentiment_report.md
├── data/
│   ├── sales_data.csv            # 200 rows: product, category, price, discount, units, revenue, date
│   └── reviews.csv               # 40 customer reviews with sentiment labels
├── n8n/
│   └── workflow.json             # Importable n8n automation workflow
├── screenshots/                  # n8n workflow screenshots (add yours here)
├── business_report.md            # Sample generated business report
├── sentiment_report.md           # Sample generated sentiment report
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## How to Run

### 1. Install dependencies
```bash
git clone https://github.com/udayvimal/ai-business-reporting-sentiment.git
cd ai-business-reporting-sentiment
pip install -r requirements.txt
```

### 2. Set up API key (optional — runs in mock mode without one)
```bash
cp .env.example .env
# Edit .env and add your Groq key (free at console.groq.com)
```

### 3. Generate data
```bash
python src/generate_data.py
```

### 4. Run Branch A — Business Report
```bash
python src/01_business_reporting.py
# Output: business_report.md
```

### 5. Run Branch B — Sentiment Analysis
```bash
python src/02_sentiment_analysis.py
# Output: sentiment_report.md
```

---

## n8n Automation Workflow

The `n8n/workflow.json` implements the full pipeline as a scheduled n8n workflow:

```
Schedule (every Monday 9am)
  ├── Read sales_data.csv → Compute Metrics → LLM: Write Report → Save business_report.md
  └── Read reviews.csv   → Parse Reviews   → LLM: Classify Sentiment → Save sentiment_report.md
```

**To import:** Open n8n → Workflows → Import from file → select `n8n/workflow.json`.

Configure the Groq credential in n8n as an OpenAI-compatible API:
- Base URL: `https://api.groq.com/openai/v1`
- API Key: your Groq key
- Model: `llama-3.3-70b-versatile`

### n8n Workflow Screenshots

> Add your n8n screenshots to the `screenshots/` folder and they will appear here.

| View | Screenshot |
|---|---|
| Full workflow canvas | `screenshots/workflow_canvas.png` |
| LLM node config | `screenshots/llm_node_config.png` |
| Sample execution log | `screenshots/execution_log.png` |

---

## LLM Provider Support

| Provider | Model used | Set in .env |
|---|---|---|
| **Groq** (recommended, free tier) | `llama-3.3-70b-versatile` | `LLM_PROVIDER=groq` + `GROQ_API_KEY=...` |
| OpenAI | `gpt-4o-mini` | `LLM_PROVIDER=openai` + `OPENAI_API_KEY=...` |
| Mock (no key needed) | pre-written response | leave `LLM_PROVIDER` blank |

---

## Tools & Stack

| Tool | Role |
|---|---|
| Python 3.10 | Data processing and LLM orchestration |
| Groq API | Fast LLM inference (Llama 3.3 70B) |
| OpenAI API | Alternative LLM provider |
| pandas / numpy | Metrics computation |
| python-dotenv | Environment variable management |
| n8n | No-code workflow automation and scheduling |
| Markdown | Report output format |

---

## Author

**Uday Vimal** | [github.com/udayvimal](https://github.com/udayvimal)
