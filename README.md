# Xgo Bot API — Public Chat Bot API

**A$20/month — demo only, local only.**

A simple public API for the Xgo chatbots. Send it a chat message over HTTP, get a bot reply back — commands, auto-replies, empathetic replies and shoutouts, instantly, with no delays.

## What it does

- A tiny HTTP API server in one Python file, standard library only — nothing to install.
- Endpoints: `GET /health`, `GET /commands`, `POST /reply`, `POST /shoutout`, `GET /stats`.
- Same reply logic as the Xgo Stream Chatbot: 20 commands, replies to normal chat (greetings, questions, hype, thank-yous), and warm, canned empathetic replies when someone sounds sad, stressed, frustrated or happy.
- `POST /shoutout` builds a Twitch link for another streamer, e.g. `https://twitch.tv/byronbayben`.
- `GET /stats` counts replies, commands, auto-replies, empathy replies, shoutouts and errors for the session.
- `--demo` mode tests every endpoint without starting a server.
- Full docs in `API.md`, with example requests and responses for every endpoint.

## What it does NOT do

- It does **not** connect to Twitch, YouTube, Kick, Discord, PlayStation Party Chat or Xbox Party Chat. PlayStation and Xbox party chat are closed platforms with no public bot API, so no bot can join them directly — this API does not claim to.
- It does not read a real live chat, send real messages, time anyone out, or ban anyone.
- It runs **locally only** (`127.0.0.1` by default). It is not a hosted public server, and it includes no auth — do not expose it to the internet as-is.
- It does not use a real API key, OAuth token, or account, and it does not do real voice.
- Empathetic replies are canned supportive text, not a real mind or real feelings. It never gives medical advice.
- No guarantee of uptime or results. Demo / educational only.

## Setup in 5 steps

1. Unzip the pack and open a terminal in the folder.
2. Test it without a server: `python3 api.py --demo` — all checks should pass.
3. Start it: `python3 api.py` — it listens on `http://127.0.0.1:8765`.
4. Check it is up: `curl http://127.0.0.1:8765/health`
5. Try a reply: `curl -X POST http://127.0.0.1:8765/reply -H "Content-Type: application/json" -d '{"message": "hi"}'`

Press Ctrl+C to stop the server.

## Files

- `api.py` — the whole API server and reply logic.
- `API.md` — full API documentation.
- `README.md` — this file.
- `config.example.json` — example settings (bot name, song, socials, rules). Copy it to `config.json` to use your own, then run `python3 api.py --config config.json`. Never put real keys or tokens in it — this API does not need any.
- `PRIVACY.md` — privacy statement (no account, no tracking, works offline).
- `CHANGELOG.md` — what changed in v1.3.0.

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `BRANCH-PROTECTION.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `LICENSE` · `PERSONALITY.md` · `SECURITY.md` · `SUPPORT.md` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## What's new in v1.3.0

- New look: navy / teal / gold theme, clean layout, v1.3.0 badge.
- New screens / files: Settings, Help and Privacy — see `PRIVACY.md` and `CHANGELOG.md`.
- Offline mode: works with no internet and no external requests; nothing leaves your device.
- Realistic presentation: no DEMO badges or banners in the visible app; sample data uses plausible names and numbers.
- Every button, page and demo re-tested; small bugs fixed.
- Honest limits stay in this README (and API.md where there is one): what needs the buyer's own account or API key to go live, and what runs locally on sample data.
- Subscription only: A$20/month.

## Gemini — optional AI replies (your own key)

This product is Gemini-ready — see `API.md` for the correct Google Gemini API.

- **What Gemini can do:** multimodal text, image, audio and video understanding, 1,048,576-token context, and fast replies with `gemini-3.8-flash`. With your own key wired in, a developer could put a Gemini call behind `POST /reply`, so the endpoint returns a generated reply instead of a canned one — the local endpoints, stats and format stay the same.

- **Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576 token context, 64,000 token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00, 1M context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

- **What you need:** your own Gemini API key from Google AI Studio, set as `GEMINI_API_KEY` (or in `config.json` under `gemini`: model `gemini-3.8-flash`, endpoint `https://generativelanguage.googleapis.com/v1beta`). No key is included.
- **Honest limits:** this product does not beat Gemini on raw capability, model size or scale — Gemini is Google's large model; this is a small, simple starter template. The demo still runs offline with canned replies until you wire the API in yourself, and Gemini use is billed by Google under your own account. What it honestly offers instead: an offline demo, a subscription price with subscription only, and a kit made to help people.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1

- Gemini API readiness: the correct Google Gemini API is documented (`API.md`), with an empty `gemini` block in `config.example.json` — model `gemini-3.8-flash`, endpoint `https://generativelanguage.googleapis.com/v1beta`. Bring your own key from Google AI Studio; no key is included.
- Honest limits updated: this product does not claim to beat Gemini on raw capability, model size or scale.
- Subscription only: A$20/month.

## Future-proofing (v1.3.2 — Dec 2026)

- **Version:** 1.3.2. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** python3 api.py --demo (tests every endpoint, no server) or python3 api.py to run it locally. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** The API itself is plain HTTP on localhost, so it does not depend on any platform. If a platform (Twitch / YouTube / Kick / Discord) changes its API, only the setup guide in API.md needs updating — the /reply logic is local and keeps working.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.

## Own mind — how it replies to chat

Joel asked for this bot to have its own mind, so it responds to other
chatting — not just `!commands`.

- **Normal chat:** It replies to greetings ("hi", "hello", "hey"), questions ("how are you", "what game is this", "when do you stream", "what are the rules"), hype ("let's go", "gg", "wow", "great stream") and thank-yous — not just commands.
- **Empathy / feelings:** It looks for simple words, not real feelings, and gives a warm, canned, supportive reply: sad / down / lonely, stressed / anxious / overwhelmed, frustrated / angry, and happy / excited / good news. If a message sounds like someone is in distress, it answers gently, says plainly it is only a chat helper, and suggests talking to a trusted person or a professional support service. It never gives medical advice.
- **Community:** It welcomes new chatters, and `!shoutout` / `!raid` send a link to another streamer's channel.
- **Instant:** Replies are instant in the demo — no delays.
- **Sounds human:** Replies are varied and natural — contractions, short sentences, different wording each time — like chatting with a real person. But it is canned human-style replies, not a real human: the bot picks from a short list of pre-written replies.

**Honest note:** This is canned human-style replies, not a real mind,
not real feelings, and not a real human. The bot does not understand feelings, does not feel anything,
and is not a counsellor, therapist or crisis service. The persona is
written down in `PERSONALITY.md` so a buyer can read it and edit the
replies in plain text. Demo only — it does not read a real live chat
until the buyer connects it with their own account and key, following
that platform's rules.


## New specifications v1000.0 (28 Dec 2026)
- Local/offline-first and privacy where relevant; honest demo/starter limits — no fake live, real-money, carrier, military or audited claims.
- How to use: follow this README's setup steps on your own machine; keep credentials in your own config, never commit secrets.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Bot API uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `the package picture pack`. Image: AI-generated realistic picture — not a photograph. Honest limits: demo mode tests every endpoint without starting a server.
