# Samix Bot

Telegram bot for the SAMIX MOD catalog. Runs as a webhook-based web service and uses only the Python standard library.

## Deploy on EthioDeploy

Create a **Web Service** from this GitHub repository (not a Background Worker).

Set these environment variables:

- `BOT_TOKEN` — Telegram bot token from BotFather. Keep it secret.
- `WEBHOOK_URL` — public HTTPS base URL of this service, without a trailing slash and without `/telegram/webhook`.
- `PORT` — normally provided automatically by the host; if not, use `8080`.

Start command: `python3 main.py`

Health check path: `/health`

Webhook path: `/telegram/webhook`

## Schedule

Updates are processed from **09:00 to 19:00 Moscow time (UTC+3)**. Outside this window incoming updates are acknowledged and ignored. This is an application-level schedule: the hosting service itself is not guaranteed to shut down exactly at 19:00.

## Notes

- The bot copies these file posts from `@ilyaarchive`: KR — post `3`, TW — post `4`, VNG — post `5`.
- The bot must be an administrator of `@ilyaarchive` with permission to access and copy channel posts.
- OXIDE is shown as coming soon and has no file source configured yet.
- SQLite state is stored in `/tmp/samix_mod.db`; ephemeral host storage may be cleared after restarts or redeploys.
- No chat history is retained by this deployment setup.
- Never commit the bot token or put it in source code.
