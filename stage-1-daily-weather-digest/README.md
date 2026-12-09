# Stage 1: Daily Weather Digest

## Problem
Checking the weather each morning is easy to forget. This workflow
sends it to me automatically.

## How it works
Schedule Trigger -> HTTP Request -> Edit Fields -> Telegram

1. **Schedule Trigger** starts the workflow daily at 9:00.
2. **HTTP Request** (GET) fetches current temperature and wind speed
   from the free Open-Meteo API.
3. **Edit Fields** extracts the values and builds a message.
4. **Telegram** sends the message through a bot.

## Setup
1. Import `daily-weather-digest.json` in n8n (menu -> Import from file).
2. Create a Telegram bot with @BotFather and add the token as a
   Telegram credential in n8n.
3. Replace `YOUR_TELEGRAM_CHAT_ID` in the Telegram node with your chat ID.
4. Activate the workflow.

## What I learned
- Reading JSON and using expressions
- GET vs POST
- Debugging with the execution log
- Keeping credentials out of exported files
