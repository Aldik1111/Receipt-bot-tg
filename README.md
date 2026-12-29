# Receipt Bot

**English** | [Русский](README.ru.md)

A Telegram bot that turns a photo of a receipt into categorized expenses. It reads the store, date, items and prices, shows a preview, and saves the receipt after the user confirms it.

## What it does

- **Receipt recognition:** Google Gemini extracts items and prices from a photo or image file.
- **Quick entry:** a message such as `500 taxi` or `+50000 salary` becomes an expense or income.
- **Shared family budget:** several people keep one budget with owner, editor and viewer roles.
- **Statistics:** totals and category charts for a day, week, month, quarter or year.
- **Free and Pro plans:** a higher receipt limit is paid for with Telegram Stars.
- **Three languages:** English, Russian and Kazakh.
- **Mini App:** a dashboard that opens inside Telegram.

## How a receipt is processed

```mermaid
flowchart LR
    A[Receipt photo] --> B[Gemini returns JSON]
    B --> C[Items are categorized]
    C --> D[User checks the preview]
    D -->|Save| E[(SQLite)]
    D -->|Cancel| F[Nothing is saved]
```

Categories come from the user's own corrections and a local dictionary first. Gemini is asked only about items that are still unknown.

## Engineering highlights

- A failed Gemini request returns the reserved usage quota to the user.
- The Mini App API verifies the signature of Telegram `initData`.
- Automated tests run on every push without a real token or database.
- CI also blocks secrets and database files from being committed.
- Backup, restore and rollback steps are documented in [OPS.md](OPS.md) (in Russian).

## Stack

Python 3.12, SQLite, Google Gemini API, Telegram Bot API · Docker Compose, Caddy · GitHub Actions

## Run it

You need a bot token from [@BotFather](https://t.me/BotFather) and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
cp .env.example .env   # add BOT_TOKEN and GEMINI_API_KEY
pip install -r requirements.txt
python bot.py
```

With Docker, also set `WEBAPP_URL` and `DOMAIN` for the Mini App:

```bash
docker compose up -d --build
```

Run the tests:

```bash
python -m unittest discover -s tests -v
```

## Limitations

Recognition is not always exact, so the user confirms every receipt before it is saved. The daily Gemini quota is set in `.env`.
