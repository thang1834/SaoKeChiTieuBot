**English** | [Tiếng Việt](README-vi.md)

# SaoKeChiTieuBot — Personal Finance on Telegram

A serverless, multi-user Telegram bot for personal finance tracking — income, expenses, budgets, savings goals, debt, and reports — powered by **Google Apps Script** and **Google Sheets**. Free to run, each user keeps their data in their own Sheet.

<!-- TODO: add demo screenshot/GIF here (chat flow: quick entry, /report chart, budget alert) -->

## Features

- **Fast entry** — type `50k cafe` or `/in 10m salary`; custom categories; recurring expenses (rent, subscriptions) added automatically
- **AI natural-language input** — "phở 50k and coffee 30k" is split into two transactions (Gemini, needs `GEMINI_API_KEY`)
- **Voice input** — send a voice note, the bot transcribes and records it (Gemini Flash)
- **Reports** — monthly report with doughnut chart, paginated history, category filter, CSV/PDF export, Sheet backup to Drive
- **Budgets** — total or per-category limits with real-time alerts at 90%/100% and a visual progress bar; automatic monthly summary on the 1st
- **Split bills, savings goals, debt ledger** — group expense splitting, goal deposits, borrow/lend tracking with one-tap settle
- **Shared finance** — share your Sheet as Editor and family members connect to the same ledger; the bot attributes each entry to its spender
- **Vietcombank (VCB) integration** — balance-change monitoring and donation notifications with automatic thank-you messages (AES-256 + RSA, auto-retry)
- **Bilingual UI** (Vietnamese/English), daily reminders, admin error alerts

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Google Apps Script (serverless, free) |
| Interface | Telegram Bot API |
| Database | Google Sheets (one per user + master registry) |
| AI | Google Gemini (natural language + voice) |
| Bank integration | VCB API with AES-256/RSA crypto (`Lib.gs`) |

## Architecture

```
Telegram ──webhook──▶ Handlers.gs ──▶ Features.gs (report/budget/categories/recurring)
                         │            AI.gs (Gemini parsing & voice)
                         ├──────────▶ user's Google Sheet
Time triggers ────────▶ App.gs / VCB.gs (balance polling, reminders, monthly report)
```

## Getting Started

**Use the hosted bot:** chat with `@SaoKeChiTieu_Bot`, create a Google Sheet, share it as **Editor** with the bot's email, then `/connect [Sheet_ID]`. See [`GUIDE.md`](GUIDE.md).

**Self-host (free, ~15 minutes):**

1. Create a bot with **@BotFather**, save the token.
2. New Apps Script project at script.google.com; copy in all `.gs` files.
3. Set Script Properties (`BOT_TOKEN`, `MY_CHAT_ID`, `SHEET_ID`, `BOT_EMAIL`; optional VCB + `GEMINI_API_KEY`) — or fill in and run `setupEnvironment()` from `Setup.gs`.
4. Deploy as **Web app** (execute as *me*, access *anyone*), connect the webhook, run the setup functions (`setupWebhook`, `setupCommands`, reminder/recurring/monthly triggers).

Full walkthrough: [`SELF_HOSTING.md`](SELF_HOSTING.md).

## Roadmap

- Mobile app

## License

MITNC-1.0 (source-available, not OSI-approved; earlier releases keep old license) - see LICENSE.
