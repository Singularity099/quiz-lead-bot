# Quiz Lead Bot

A Telegram quiz template for collecting and qualifying leads — for salons, clinics, courses, agencies and independent experts. Answer a few questions, get a personalized result, leave a phone number: the lead lands in your SQLite with tags attached.

**[Get the full source code →](https://www.getly.store/product/quiz-lead-bot-telegram-python-ru-en)** ($29, self-hosted)

## How it works

```text
/start → quiz (3–7 questions) → phone via contact button → result + CTA → admin notification
```

- **Quiz defined in JSON** — `data/quiz.json` holds questions, options, tags and result rules. Edit the funnel without touching code.
- **Qualified leads** — every answer carries a tag; the first result whose `when_any_tags` matches the collected tags is shown, so result order defines priority.
- **Storage** — answers, tags, result, phone and username saved in SQLite.
- **Admin panel** — `/admin` with recent leads, stats (starts / completions / conversion) and CSV export.
- **RU/EN interface** — selected automatically from the client's Telegram `language_code`.
- **Optional Getly license gate** — buyers enter a `GETLY-...` key, validated against the public Getly license API.

## Tech stack

Python 3.10+, python-telegram-bot v22, SQLite, httpx, python-dotenv, Dockerfile, tests.

## Quick start (after purchase)

```bash
pip install -r requirements.txt
cp .env.example .env   # set BOT_TOKEN and ADMIN_IDS
python main.py
```

Or with Docker:

```bash
docker build -t quiz-bot .
docker run --env-file .env -v $(pwd)/data:/app/data quiz-bot
```

## What is not included

Hosting, a bot token, custom branding, CRM integrations — you run everything yourself on your own server.

## License

Commercial use is allowed according to the [Getly listing license](https://www.getly.store/product/quiz-lead-bot-telegram-python-ru-en) you purchase.

---

*This repository documents the product; the full source code is delivered as a ZIP with your purchase.*
