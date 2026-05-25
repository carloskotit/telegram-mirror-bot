# Telegram Mirror Bot

Copies every message from source group/channel to destination channel in real time.

## Run locally

```
pip install -r requirements.txt
python bot.py
```

Leave terminal open. Ctrl+C to stop.

## Deploy to Koyeb (free 24/7)

1. Push this repo to GitHub (`.env` is gitignored — never uploaded).
2. Sign up at koyeb.com.
3. New Service → GitHub → pick this repo.
4. Runtime: Python. Start command: `python bot.py`.
5. Add these env vars in the Koyeb dashboard:
   - `BOT_TOKEN`
   - `SOURCE_CHAT_ID`
   - `DEST_CHAT_ID`
6. Deploy. Check logs tab.

## Requirements

- Bot must be admin in both chats.
- Privacy mode must be disabled (BotFather → /setprivacy → Disable) for groups.
- Only mirrors messages received **after** bot joins. No history backfill.
