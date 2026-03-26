# kite-auth

One-page GitHub Pages site that bridges the Zerodha KiteConnect OAuth redirect
to a Telegram deep-link, so the request_token lands directly in your bot.

## One-time setup

### 1. Deploy this page to GitHub Pages

```bash
cd kite-auth/
git init
git add index.html
git commit -m "kite-auth redirect page"
gh repo create kite-auth --public --push --source=.
# Enable GitHub Pages: repo Settings → Pages → Branch: main / root
```

Your page will be live at: `https://YOUR_USERNAME.github.io/kite-auth/`

### 2. Set the KiteConnect redirect URL

In your KiteConnect developer app settings, set the redirect URL to:

```
https://YOUR_USERNAME.github.io/kite-auth/?bot=YOUR_OPENCLAW_BOT_USERNAME
```

Replace `YOUR_OPENCLAW_BOT_USERNAME` with the Telegram username of your
OpenClaw bot (without the `@`).

### 3. Add to .env

```
KITE_REDIRECT_URL=https://YOUR_USERNAME.github.io/kite-auth/?bot=YOUR_OPENCLAW_BOT_USERNAME
TELEGRAM_BOT_USERNAME=YOUR_OPENCLAW_BOT_USERNAME
```

## How it works

1. Trading engine sends you a Zerodha login URL via Telegram on startup
2. You tap it → Zerodha login page → password + TOTP
3. Zerodha redirects to this GitHub Pages page with `?request_token=...`
4. JavaScript extracts the token and redirects to:
   `https://t.me/YOUR_BOT?start=rt_<token>`
5. Telegram opens your OpenClaw bot
6. Claude recognises the `rt_` prefix, calls `submit_request_token`
7. Engine is authorized for the day ✓

## Fallback (no bot username set)

If the `bot` query param is missing, the page displays the token in a large
copyable text box so you can paste it manually into Telegram.
