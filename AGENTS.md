# ClaudeClaw OS v2

A personal AI assistant that runs locally and can be controlled from your phone via Telegram. Features multi-agent architecture, voice support, persistent memory, and more.

## Features

### Core
- **Telegram Bot** - Control Codex from your phone
- **Multi-Agent System** - Specialized agents for different tasks
- **Persistent Memory** - Long-term memory with semantic search
- **Voice Support** - Speech-to-text and text-to-speech

### Optional Integrations
- **WhatsApp** - Connect via whatsapp-web.js
- **Slack** - Slash commands and app mentions
- **War Room** - Real-time voice conversation
- **Meeting Bot** - Record and summarize meetings
- **Calendar Scheduling** - Create Google Calendar events or local invite drafts
- **Dashboard** - Web UI for monitoring

### Advanced
- **Security** - Rate limiting, authorization, exfiltration guard
- **Scheduler** - Automated recurring tasks
- **Mission Control** - Queue-based task execution

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

Required variables:
- `TELEGRAM_API_ID` - Get from my.telegram.org
- `TELEGRAM_API_HASH` - Get from my.telegram.org
- `TELEGRAM_BOT_TOKEN` - Get from @BotFather
- `ANTHROPIC_API_KEY` - Get from anthropic.com
- `GOOGLE_API_KEY` - Get from Google AI Studio (for memory embeddings)

Optional variables:
- `WHATSAPP_ENABLED=true` - Enable WhatsApp
- `SLACK_ENABLED=true` - Enable Slack
- `WARROOM_ENABLED=true` - Enable War Room voice
- `DASHBOARD_ENABLED=true` - Enable dashboard
- `GOOGLE_CALENDAR_ID=primary` - Google Calendar target calendar
- `GOOGLE_CALENDAR_TIMEZONE=Asia/Riyadh` - Default event timezone
- `GOOGLE_CALENDAR_ACCESS_TOKEN` / `GOOGLE_CALENDAR_REFRESH_TOKEN` - Google Calendar auth
- `GOOGLE_CALENDAR_CLIENT_ID` / `GOOGLE_CALENDAR_CLIENT_SECRET` - Needed for refresh flow

### 3. Run

```bash
npm run build
npm start
```

### 4. Authorize Users

Start a chat with your bot and it will automatically authorize you. To add more users, use the security module or edit the database directly.

## Project Structure

```
src/
├── index.ts           # Main entry point
├── bot.ts             # Telegram bot implementation
├── orchestrator.ts    # Agent orchestration
├── agent.ts           # Codex Agent SDK wrapper
├── agent-config.ts    # Agent configuration loader
├── memory.ts          # Memory retrieval
├── memory-ingest.ts   # Memory ingestion
├── memory-consolidate.ts # Memory consolidation
├── embeddings.ts      # Semantic embeddings
├── gemini.ts          # Gemini API client
├── voice.ts           # Voice (STT/TTS)
├── media.ts           # Media processing
├── security.ts        # Security & authorization
├── exfiltration-guard.ts # Prompt injection protection
├── scheduler.ts       # Task scheduler
├── dashboard.ts       # Dashboard API
├── whatsapp.ts        # WhatsApp integration
├── slack.ts           # Slack integration
├── agent-voice-bridge.ts # War Room bridge
├── db.ts              # Database (SQLite)
├── logger.ts          # Logging
├── config.ts          # Configuration
└── state.ts           # State management

warroom/
└── warroom_voice.py   # War Room voice server

agents/
└── *.yaml             # Agent configurations
```

## Commands

### Telegram Bot
- `/start` - Start the bot
- `/help` - Show help
- `/status` - System status
- `/memory` - Memory stats
- `/history` - Conversation history
- `/voice` - Voice status
- `/tasks` - Scheduled tasks
- `/dashboard` - Dashboard URL
- `/warroom` - Start War Room

### CLI Tools

```bash
# Schedule tasks
npm run schedule -- list
npm run schedule -- add daily-briefing 123456789 "0 9 * * *" "Give me a summary"

# Mission control
npm run mission -- list
npm run mission -- add research1 123456789 main 2 "Research AI trends"

# Meeting bot
npm run meet -- start abc123 zoom
npm run meet -- list
npm run meet -- summary meet_1234567890
```

## Memory System

ClaudeClaw uses a sophisticated memory system:

1. **Short-term** - Recent conversation turns (last 50)
2. **Working** - Important context from current session
3. **Semantic** - Embeddings-based retrieval
4. **Long-term** - Consolidated important memories
5. **Archive** - Low-importance historical data

Memory is automatically consolidated every hour, and decay removes irrelevant memories.

## Skill System

ClaudeClaw supports a Skill System that enables specialized, reusable workflows. Skills are defined in markdown files stored in the `skills/` folder.

### Adding Skills

Add skills by creating a folder in `skills/` with a `SKILL.md` file:

```
skills/
├── changelog-generator/
│   └── SKILL.md
├── mcp-builder/
│   └── SKILL.md
└── webapp-testing/
    └── SKILL.md
```

### SKILL.md Format

```markdown
---
name: skill-name
description: Brief description of what this skill does
---

# Skill Name

## When to Use

- Use case 1
- Use case 2

## What This Skill Does

1. Step 1
2. Step 2
```

### Using Skills

Agents automatically discover skills from the `skills/` folder. When a user request matches a skill's description, the agent loads and uses it.

To manually query skills:
- Use `Skill(name="skill-name")` to load a specific skill
- Use `Skill(query="keyword")` to search for matching skills

### Security

Skills containing dangerous keywords (bash, edit, delete, etc.) are automatically sanitized. User approval is required for dangerous skills on first use.

### Available Skills

Run `discoverSkills()` to see all available skills. The system includes 55+ pre-built skills including:
- changelog-generator - Create changelogs from git commits
- mcp-builder - Create MCP servers
- webapp-testing - Test web apps with Playwright
- skill-creator - Create new skills
- file-organizer - Organize files
- And more...

## Multi-Agent System

Define agents in `agents/agent.yaml`:

```yaml
agents:
  - id: main
    name: Main Agent
    model: Codex-sonnet-4-20250514
    system_prompt: "You are a helpful assistant..."
    
  - id: comms
    name: Communications
    model: Codex-sonnet-4-20250514
    system_prompt: "You handle communications..."
    
  - id: research
    name: Research
    model: Codex-sonnet-4-20250514
    system_prompt: "You research topics..."

  - id: fullstack
    name: Full Stack Engineer
    model: Codex-sonnet-4-20250514
    system_prompt: "You design, debug, and update software projects across the stack."
```

## Voice

### STT (Speech-to-Text)
Uses Groq Whisper for fast transcription.

### TTS (Text-to-Speech)
Uses Kokoro for natural-sounding voice output.

Configure in `.env`:
```
GROQ_API_KEY=your_key
KOKORO_VOICE=af_sarah
```

## War Room

Real-time voice conversation with Codex:

1. Start the voice server:
```bash
cd warroom
pip install -r requirements.txt
python warroom_voice.py --tts kokoro
```

2. Connect from browser or client
3. Speak naturally with Codex

## Dashboard

Web UI for monitoring:

- System status
- Memory stats
- Security metrics
- Scheduler tasks
- Token usage
- Memory search

Access at `http://localhost:3001` (or configured port).

## Security

- **Authorization** - Whitelist of allowed users
- **Rate Limiting** - Prevent spam/abuse
- **Exfiltration Guard** - Block prompt injection
- **Input Sanitization** - Clean user input
- **Audit Logging** - Track all activity

## Troubleshooting

### Bot not responding
1. Check API credentials in `.env`
2. Verify bot token with @BotFather
3. Check logs for errors

### Memory issues
1. Ensure `GOOGLE_API_KEY` is set
2. Check database permissions
3. Review memory stats with `/memory` command

### Voice not working
1. Verify Groq API key
2. Check audio permissions
3. Test with `/voice` command

### WhatsApp QR not scanning
1. Clear `.wwebjs_auth` folder
2. Restart the bot
3. Scan QR again

## Development

### Build
```bash
npm run build
```

### TypeScript Watch
```bash
npm run dev
```

### Run Tests
```bash
npm test
```

### Lint
```bash
npm run lint
```

## License

MIT

## Application performance engineering (apply when relevant)

During approved development, consider the following techniques where relevant to the changed component and actual user needs. This is guidance, not a mandatory implementation checklist or a new release gate.

- UX: skeleton/progressive loading, streamed AI responses, safe optimistic updates, long-list virtualization, and avoiding unnecessary re-renders.
- APIs and execution: deduplicate requests, debounce search/autocomplete, paginate results, move slow work to existing background processing, bound external-call timeouts, and parallelize independent calls safely.
- Data: eliminate N+1 queries, cache frequently accessed data with authorization/freshness safeguards, index common queries, select required columns only, and use appropriate connection pooling.
- Frontend/assets: WebP/AVIF, Brotli/Gzip, remove unused dependencies, lazy-load offscreen images, server/build-time rendering where suitable, defer third-party scripts, split JavaScript by page, browser-cache static assets, and self-host fonts with limited weights where appropriate.
- Infrastructure: consider CDN, application/database proximity and load balancing only when measured demand warrants them.
- Evidence: use existing tracing (including OpenTelemetry where available), real-user performance monitoring and slow-device/network tests where applicable; compare relevant before/after latency, throughput or resource consumption when optimizing.

Prefer the smallest sufficient change and existing capabilities. Do not add Redis, a queue, CDN, replicas, telemetry stack or other infrastructure merely to satisfy this list. Never compromise correctness, financial semantics, security, isolation, authorization, approval controls or data consistency for speed. Do not expand approved scope: report unrelated bottlenecks separately. Existing repository governance and release rules remain authoritative. No blanket retrofit or extra approval process is required.
