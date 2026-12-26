# Telegram → AI autoposting to 5 social networks

Send one photo, video or text to a Telegram bot. AI writes a separate version for each network, a person approves it, and n8n publishes to **LinkedIn, Facebook, Instagram, Threads and YouTube**.

Case study with screenshots: https://tetianakotolup.com/22.html

![Full n8n workflow](screenshots/n8n-workflow.webp)

## How it works

1. **Message.** The bot accepts messages only from its owner and checks the file type and size.
2. **AI drafts.** One model call returns a structured JSON with a text per network. The prompt forbids inventing numbers, clients or results.
3. **Approval.** The drafts arrive in Telegram with a form: publish, rewrite with a note, or cancel, plus a checkbox per network. The workflow waits up to 3 days.
4. **Publishing.** Each network has its own branch. If one fails, the others continue.
5. **Report.** Telegram gets ✅ or ❌ with the reason for every network.

| Network | Formats | API |
|---|---|---|
| LinkedIn | text, photo, video | Posts and Videos API, video uploaded in 4 MB parts |
| Facebook Page | text, photo, video | Meta Graph API |
| Instagram | photo, Reels | Instagram Content Publishing API |
| Threads | text, photo, video | Threads API |
| YouTube | video, Shorts | YouTube Data API |

![Intake, AI drafts and approval](screenshots/n8n-intake-ai-approval.webp)

## What has been verified

- **Live:** one video published to all five networks on 26–27 December 2026. LinkedIn took 37 s; Instagram and Threads together took 1 min 50 s (n8n run time).
- **Test bench only (mocked APIs):** photo posts, text-only posts, the rewrite step, one network failing, and YouTube retries.

## Setup

1. Import `workflow.json` into n8n.
2. Replace the placeholders:

   | Placeholder | Where |
   |---|---|
   | `your_telegram_username` | node «Разобрать» |
   | `YOUR_FACEBOOK_PAGE_ID`, `YOUR_INSTAGRAM_ACCOUNT_ID` | Facebook and Instagram nodes |
   | `YOUR-N8N-HOST`, `YOUR-LONG-RANDOM-PATH` | the media link; use the same path in the webhook node «Запрос файла» |

3. Add your own credentials in n8n: Telegram bot, OpenAI, LinkedIn OAuth2, Facebook Graph API (Page), Threads (query auth, `access_token`), YouTube OAuth2.
4. Pick the LinkedIn profile in «LinkedIn: фото» and «LinkedIn: текст».
5. Publish the workflow and send the bot a message.

Node names and bot messages are in Russian.

## Limits

- Files up to 20 MB, because Telegram bots cannot download larger ones.
- From an album, only the captioned file is used.
- LinkedIn and Threads access has to be renewed every 60 days.
- If YouTube refuses because of a limit, the bot retries up to three times.

## Security

- This repository contains no keys, tokens, account IDs or real webhook address.
- Instagram and Threads download media by link, so the workflow serves the file through an unlisted webhook. Use a long random path and do not publish it.

## Author

Tetiana Kotolup, AI Automation Developer — https://tetianakotolup.com. Built with AI assistance (Claude).
