<p align="center">
  <img src="https://openclaw.ai/favicon.svg" width="80" alt="OpenClaw" />
</p>

<h1 align="center">afridev AI Customer Support</h1>

<p align="center">
  An intelligent, always-on customer support bot for the <strong>afridev</strong> Telegram community.<br/>
  Powered by <a href="https://github.com/openclaw/openclaw">OpenClaw</a> &middot; Runs on Google Gemini &middot; Self-hosted &amp; private.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Telegram-blue?logo=telegram" alt="Telegram" />
  <img src="https://img.shields.io/badge/powered%20by-OpenClaw-orange" alt="OpenClaw" />
  <img src="https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google" alt="Gemini" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT" />
</p>

---

## Overview

This project deploys an AI-powered support agent to the **afridev** Telegram community (500+ members). It uses [OpenClaw](https://github.com/openclaw/openclaw) as the gateway to connect Telegram with a large language model, enabling instant, automated responses to community questions — 24 hours a day, 7 days a week.

The bot operates in two modes:

- **Discussion Group** — Answers questions in the comment section linked to the afridev channel
- **Direct Messages** — Provides private 1-on-1 support when users DM `@afridevbot`

## How It Works

```
┌──────────────────────────────────────────┐
│         afridev Telegram Channel          │
│            (500+ subscribers)             │
└─────────────────┬────────────────────────┘
                  │ user taps "comment"
                  ▼
┌──────────────────────────────────────────┐
│       afridev Discussion Group            │
│                                           │
│  User: "How do I get started?"            │
│  @afridevbot: "Welcome! Here's how..."    │
│                                           │        ┌──────────────────┐
│  ◄── OpenClaw Gateway ──►  Google Gemini  │◄──────►│  Knowledge Base  │
└──────────────────────────────────────────┘        └──────────────────┘
                  ▲
                  │ user can also DM
                  ▼
┌──────────────────────────────────────────┐
│        @afridevbot (Private DM)           │
│                                           │
│  User: "I need help with my account"      │
│  Bot:  "Sure, let me help you with..."    │
└──────────────────────────────────────────┘
```

**Data flow:** User message → Telegram Bot API → OpenClaw Gateway (your server) → Google Gemini → OpenClaw → Telegram → User sees the reply.

All processing runs on **your own infrastructure**. No data is stored on third-party servers beyond the AI provider API call.

## Features

| Feature | Description |
|---|---|
| **Instant Replies** | AI responds in seconds, with real-time streaming |
| **Discussion Group Support** | Answers questions in channel comments via `@afridevbot` mention |
| **Private DM Support** | Users can DM the bot for sensitive or personal queries |
| **Knowledge Base** | Answers grounded in your own docs, FAQs, and pricing info |
| **Custom Commands** | `/help`, `/faq`, `/pricing`, `/contact`, `/status` |
| **Conversation Memory** | Remembers context within a conversation (up to 30 messages) |
| **Multi-language** | Responds in the same language the user writes in |
| **Smart Escalation** | Directs users to a human when the AI can't help |
| **Auto-retry** | Handles network failures gracefully with retry logic |
| **Self-hosted** | Runs on your own server — full control over your data |

## Tech Stack

| Component | Technology |
|---|---|
| **Gateway** | [OpenClaw](https://github.com/openclaw/openclaw) |
| **AI Model** | Google Gemini 2.5 Pro (swappable) |
| **Channel** | Telegram Bot API |
| **Runtime** | Node.js >= 22 |
| **Config** | JSON5 |

## Prerequisites

Before you begin, make sure you have:

- [ ] **Node.js 22 or higher** — [Download here](https://nodejs.org)
- [ ] **Telegram Bot Token** — Create one via [@BotFather](https://t.me/BotFather) on Telegram
- [ ] **Google Gemini API Key** — Get a free key at [Google AI Studio](https://aistudio.google.com/apikey)
- [ ] **afridev discussion group** linked to your channel with the bot added as a member

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-customer-support.git
cd ai-customer-support
```

### 2. Install OpenClaw

```bash
npm install -g openclaw@latest
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and add your credentials:

```env
TELEGRAM_BOT_TOKEN=your-bot-token-from-botfather
GOOGLE_API_KEY=your-gemini-api-key
```

### 4. Find your discussion group ID

Add `@afridevbot` to the afridev discussion group, send a message, then run:

```bash
curl "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates" | python -m json.tool
```

Look for `"chat": { "id": -100XXXXXXXXXX }` in the response. Copy that negative number.

### 5. Update the configuration

Open `openclaw.config.json5` and replace `YOUR_AFRIDEV_GROUP_ID` with the group ID from step 4:

```json5
"YOUR_AFRIDEV_GROUP_ID": {    // ← replace with: "-100XXXXXXXXXX"
  groupPolicy: "open",
  requireMention: true,
  ...
}
```

### 6. Customize the knowledge base

Edit the files in `knowledge-base/` with your real information:

| File | Purpose |
|---|---|
| `faq.md` | Frequently asked questions and answers |
| `about.md` | Company/community description and links |
| `pricing.md` | Plans, pricing tiers, and payment info |

### 7. Run the onboarding wizard

```bash
openclaw onboard --install-daemon
```

### 8. Start the gateway

```bash
openclaw gateway start
```

Your bot is now live. Mention `@afridevbot` in the discussion group or send it a DM to test.

## Project Structure

```
ai-customer-support/
│
├── openclaw.config.json5       # OpenClaw gateway configuration
├── system-prompt.md            # AI agent personality and behavior rules
│
├── knowledge-base/             # Source of truth for AI responses
│   ├── faq.md                  #   Frequently asked questions
│   ├── about.md                #   About afridev
│   └── pricing.md              #   Plans and pricing
│
├── workspace/                  # OpenClaw runtime data (auto-generated)
│
├── .env.example                # Environment variable template
├── .env                        # Your secrets (git-ignored)
├── .gitignore                  # Git ignore rules
└── README.md                   # This file
```

## Custom Telegram Commands

These commands appear in the Telegram bot menu and can be typed by any user:

| Command | Description |
|---|---|
| `/help` | Get help and see available commands |
| `/faq` | View frequently asked questions |
| `/pricing` | View plans and pricing |
| `/contact` | Reach the afridev team |
| `/status` | Check service status |

## Configuration Reference

### Switching AI Models

The default model is Google Gemini. To switch, edit the `model` field in `openclaw.config.json5`:

```json5
model: "google/gemini-2.5-pro",       // Google Gemini (default, free tier)
model: "anthropic/claude-sonnet-4-5",  // Anthropic Claude (paid, high quality)
model: "openai/gpt-4o",               // OpenAI GPT-4o (paid)
model: "ollama/llama3",               // Ollama (free, local, fully private)
```

Set the corresponding API key in `.env`:

| Model | Environment Variable |
|---|---|
| Google Gemini | `GOOGLE_API_KEY` |
| Anthropic Claude | `ANTHROPIC_API_KEY` |
| OpenAI GPT | `OPENAI_API_KEY` |
| Ollama | None required (runs locally) |

### Customizing the AI Personality

Edit `system-prompt.md` to change how the bot behaves — its tone, what it knows, escalation rules, and response format.

### Updating the Knowledge Base

Add or edit markdown files in `knowledge-base/`. The AI agent references these files to provide accurate, grounded answers. No redeployment is needed — just edit the files and the agent picks up changes.

## Gateway Commands

```bash
openclaw gateway start          # Start the gateway
openclaw gateway stop           # Stop the gateway
openclaw gateway status         # Check if the gateway is running
openclaw gateway logs           # View live logs
openclaw channels status        # Check Telegram connection status
openclaw onboard                # Re-run the setup wizard
```

## Deployment

For production use, deploy on a server that runs 24/7:

| Option | Estimated Cost | Notes |
|---|---|---|
| VPS (DigitalOcean, Hetzner) | ~$5–10/mo | Recommended for production |
| Raspberry Pi | ~$50 one-time | Good for home hosting |
| Your own PC | Free | Fine for testing, not ideal for 24/7 |

OpenClaw runs as a background daemon, so it will stay up and restart automatically after the onboarding step.

## Security Notes

- **Never commit `.env`** — it is git-ignored by default
- **Rotate API keys** if they are ever exposed
- Bot tokens and API keys should be treated as passwords
- All data flows through your own server; nothing is stored by OpenClaw

## Built With

- [OpenClaw](https://github.com/openclaw/openclaw) — Open-source personal AI assistant gateway (300k+ stars)
- [Google Gemini](https://ai.google.dev/) — Large language model for generating responses
- [Telegram Bot API](https://core.telegram.org/bots/api) — Messaging platform integration

## License

This project is licensed under the MIT License.
