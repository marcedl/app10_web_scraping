# 🎸 Tour Tracker — Web Scraping & Email Alerts

A Python bot that monitors a tour-dates website, detects newly announced events, stores them in SQLite and sends an email alert the first time each event appears.

---

## Features

- **Web scraping** with `requests` + `selectorlib` (CSS selectors defined in YAML, not hardcoded)
- **De-duplication** — every event is checked against a SQLite database, so you only get alerted once
- **Email notifications** via Gmail SMTP (SSL)
- **Continuous monitoring** — runs in a loop and polls the site at a fixed interval
- **Credentials from environment variables** — nothing sensitive in the code

---

## How it works

```
        ┌──────────────┐
        │  Tours site  │
        └──────┬───────┘
               │ requests.get()
               ▼
        ┌──────────────┐
        │   scrape()   │  raw HTML
        └──────┬───────┘
               ▼
        ┌──────────────┐
        │  extract()   │  selectorlib + extract.yaml  →  "Band, City, Date"
        └──────┬───────┘
               ▼
     "No upcoming tours"? ── yes ──▶ wait & retry
               │ no
               ▼
        ┌──────────────┐
        │   read()     │  already in SQLite?  ── yes ──▶ wait & retry
        └──────┬───────┘
               │ no
               ▼
     store() in SQLite  ──▶  send_email()  ──▶  wait & retry
```

---

## Tech stack

| Library | Purpose |
|---|---|
| `requests` | Fetch the page HTML |
| `selectorlib` | Extract data using CSS selectors from a YAML file |
| `sqlite3` | Store events and avoid duplicate alerts |
| `smtplib` | Send email notifications |

---

## Project structure

```
app10_web_scraping/
├── main.py          # Scrape → extract → check → store → notify loop
├── extract.yaml     # CSS selector for the tours element
├── data.db          # SQLite database (table: events)
├── data.txt         # Sample of extracted events
└── .env.example     # Environment variables template
```

Database schema:

```sql
CREATE TABLE events (band TEXT, city TEXT, date TEXT);
```

---

## Setup

**1. Clone the repo**
```bash
git clone https://github.com/marcedl/app10_web_scraping.git
cd app10_web_scraping
```

**2. Install dependencies**
```bash
pip install requests selectorlib
```

**3. Configure email credentials**

Copy `.env.example` and fill in your values (for Gmail, use an [App Password](https://support.google.com/accounts/answer/185833)):
```
EMAIL_USER=your_email@example.com
EMAIL_PASSWORD=your_app_password
EMAIL_RECEIVER=your_email@example.com
```
Then export them in your shell (or load them with `python-dotenv`).

**4. Run**
```bash
python main.py
```

---

## Example output

```
Lions of the IDE, Clone City, 6.5.2088
[]
Email was sent
```

---

## What I learned

- Separating **what to extract** (YAML selectors) from **how to extract** (Python) makes scrapers easier to maintain when a site changes.
- Using a database as **state** turns a simple scraper into an alerting system.
- Keeping credentials in environment variables from day one.

## Next steps

- Schedule with cron / GitHub Actions instead of an infinite loop
- Support multiple sources and a configurable polling interval
- Add a small dashboard of collected events

---

Built as part of a Python automation learning path · [Marcela De Leon](https://github.com/marcedl)
