# afridev AI Customer Support

AI-powered customer support bot for the **afridev** Telegram channel, built with [OpenClaw](https://github.com/openclaw/openclaw).

## What It Does

- Answers user questions automatically in the afridev discussion group
- Provides private 1-on-1 support via DM
- Custom slash commands (`/help`, `/faq`, `/pricing`, `/contact`, `/status`)
- Streams responses in real-time
- Uses your knowledge base to give accurate answers

## Architecture

```
afridev Channel (broadcast)
    │
    │  user clicks "comment"
    ▼
afridev Discussion Group  ◄──  OpenClaw bot answers here
    │
    ▼
User can also DM the bot  ◄──  Private AI support
```

## Prerequisites

- **Node.js >= 22** (you have v24.11.1)
- **Telegram Bot Token** from [@BotFather](https://t.me/BotFather)
- **AI Provider API Key** (Google Gemini free tier, Anthropic, OpenAI, or local Ollama)

## Setup (5 minutes)

### Step 1: Install OpenClaw

```bash
npm install -g openclaw@latest
```

### Step 2: Create your .env file

```bash
cp .env.example .env
```

Edit `.env` and fill in your tokens:

```
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
GOOGLE_API_KEY=your-key-here
```

### Step 3: Get your afridev discussion group ID

1. Add your bot to the afridev discussion group
2. Send a message in the group
3. Run this to find the group ID:

```bash
# Option A: Use the OpenClaw wizard
openclaw channels status

# Option B: Use the Telegram Bot API directly
curl "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates" | python -m json.tool
```

Look for `"chat": { "id": -100XXXXXXXXXX }` — that negative number is your group ID.

### Step 4: Update the config

Open `openclaw.config.json5` and replace `"YOUR_AFRIDEV_GROUP_ID"` with your actual group ID:

```json5
groups: {
  "YOUR_AFRIDEV_GROUP_ID": {   // ← replace this
    groupPolicy: "open",
    ...
  }
}
```

### Step 5: Fill in your knowledge base

Edit the files in `knowledge-base/` with your real information:

- `faq.md` — Frequently asked questions
- `about.md` — About afridev
- `pricing.md` — Plans and pricing

### Step 6: Run the onboarding wizard

```bash
openclaw onboard --install-daemon
```

### Step 7: Start the gateway

```bash
openclaw gateway start
```

Your bot is now live! Try mentioning it in the afridev discussion group.

## File Structure

```
ai-customer-support/
├── openclaw.config.json5   # Main OpenClaw configuration
├── system-prompt.md        # AI personality and behavior rules
├── knowledge-base/         # What the AI knows about afridev
│   ├── faq.md              # Frequently asked questions
│   ├── about.md            # About afridev
│   └── pricing.md          # Plans and pricing
├── workspace/              # OpenClaw runtime (auto-generated)
├── .env.example            # Template for environment variables
├── .env                    # Your secrets (git-ignored)
└── .gitignore
```

## Custom Commands

Users can type these in Telegram:

| Command | Description |
|---|---|
| `/help` | Get help and available commands |
| `/faq` | Frequently asked questions |
| `/pricing` | View plans and pricing |
| `/contact` | Contact the afridev team |
| `/status` | Check service status |

## Switching AI Providers

Edit `model` in `openclaw.config.json5`:

```json5
// Google Gemini (free tier available)
model: "google/gemini-2.5-pro",

// Anthropic Claude (high quality)
model: "anthropic/claude-sonnet-4-5",

// OpenAI GPT
model: "openai/gpt-4o",

// Local Ollama (free, private)
model: "ollama/llama3",
```

Make sure the matching API key is set in `.env`.

## Useful Commands

```bash
# Start the gateway
openclaw gateway start

# Check status
openclaw gateway status

# View channel connections
openclaw channels status

# Stop the gateway
openclaw gateway stop

# View logs
openclaw gateway logs
```

## Customization

- **Change AI personality**: Edit `system-prompt.md`
- **Update knowledge**: Edit files in `knowledge-base/`
- **Add commands**: Add to `customCommands` in `openclaw.config.json5`
- **Change model**: Update `model` in `openclaw.config.json5`
