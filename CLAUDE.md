# Agent Second Brain — CLAUDE.md

Voice-first personal assistant for capturing thoughts and managing tasks via Telegram with Obsidian vault and Todoist integration.

## Project Overview

`agent-second-brain` (package name: `d_brain`) is a Telegram bot that:
1. Receives voice, text, photo, and forwarded messages
2. Transcribes voice via Deepgram Nova-3 (Russian language)
3. Stores entries in an Obsidian vault as dated Markdown files
4. On `/process`, invokes Claude Code CLI as a subprocess to classify entries, create Todoist tasks, and generate an HTML report back to Telegram
5. Auto-processes daily at 21:00 via systemd timer

## Repository Structure

```
agent-second-brain/
├── src/d_brain/             # Main Python package
│   ├── __main__.py          # Entry point: asyncio.run(main())
│   ├── config.py            # Pydantic Settings (loaded from .env)
│   ├── bot/
│   │   ├── main.py          # Bot + Dispatcher creation, auth middleware, polling
│   │   ├── states.py        # FSM states (DoCommandState)
│   │   ├── keyboards.py     # Reply keyboard (main menu)
│   │   ├── formatters.py    # HTML sanitizer/truncator for Telegram
│   │   └── handlers/
│   │       ├── commands.py  # /start, /help, /status
│   │       ├── process.py   # /process → ClaudeProcessor.process_daily()
│   │       ├── weekly.py    # /weekly → ClaudeProcessor.generate_weekly()
│   │       ├── do.py        # /do → ClaudeProcessor.execute_prompt() (FSM)
│   │       ├── buttons.py   # Reply keyboard button handlers
│   │       ├── voice.py     # Voice → Deepgram → VaultStorage
│   │       ├── text.py      # Text → VaultStorage
│   │       ├── photo.py     # Photo → attachments/ + VaultStorage embed
│   │       └── forward.py   # Forwarded messages → VaultStorage
│   └── services/
│       ├── storage.py       # VaultStorage: daily files + attachments
│       ├── transcription.py # DeepgramTranscriber (Nova-3, Russian)
│       ├── processor.py     # ClaudeProcessor: subprocess `claude --print`
│       ├── session.py       # SessionStore: JSONL per-user activity log
│       └── git.py           # VaultGit: commit + push vault changes
├── vault/                   # Obsidian vault (user data)
│   ├── daily/               # YYYY-MM-DD.md daily entries
│   ├── thoughts/            # Processed notes: ideas/, reflections/, learnings/, projects/
│   ├── goals/               # Goal hierarchy (vision → yearly → monthly → weekly)
│   ├── attachments/         # Photos organized by date (YYYY-MM-DD/)
│   ├── summaries/           # Weekly digest summaries (YYYY-WXX-summary.md)
│   ├── MOC/                 # Maps of Content (MOC-weekly.md, etc.)
│   ├── MEMORY.md            # Long-term curated memory for AI context
│   └── .claude/             # Claude Code configuration for vault sessions
│       ├── CLAUDE.md        # Vault-level instructions for AI (session protocol, skills)
│       ├── rules/           # Format rules: daily, thoughts, goals, telegram-report
│       ├── agents/          # Agent definitions: weekly-digest, goal-aligner, etc.
│       └── skills/
│           ├── dbrain-processor/  # Main daily processing skill + references
│           ├── todoist-ai/        # Todoist MCP skill
│           └── graph-builder/     # Vault link graph analysis + Python scripts
├── deploy/                  # Systemd service/timer files
│   ├── d-brain-bot.service  # Main bot service
│   ├── d-brain-process.service/.timer  # Daily processing at 21:00
│   └── d-brain-weekly.service/.timer   # Weekly digest on Friday 06:00
├── scripts/
│   └── process.sh           # Shell-based daily processing (legacy/direct)
├── docs/                    # Setup guides (mcp-cli-setup.md, vps-setup.md)
├── .claude/
│   └── settings.local.example.json  # Example Claude Code local settings
├── .env.example             # Required environment variables
├── mcp-config.json          # MCP server config (todoist via npx)
├── pyproject.toml           # Project metadata, dependencies, tool config
└── uv.lock                  # Locked dependencies
```

## Environment Setup

Copy `.env.example` to `.env` and fill in:

```env
TELEGRAM_BOT_TOKEN=    # From @BotFather
DEEPGRAM_API_KEY=      # For voice transcription
TODOIST_API_KEY=       # For task management (optional)
VAULT_PATH=./vault     # Path to Obsidian vault
ALLOWED_USER_IDS=[123456789]  # Telegram user IDs (security: restrict access)
```

**Security:** `ALLOWED_USER_IDS` must be set. If empty and `ALLOW_ALL_USERS=false`, all users are denied. Never set `ALLOW_ALL_USERS=true` in production.

## Development Workflow

### Prerequisites
- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager
- Claude Code CLI (`claude`) installed and authenticated
- Node.js + npx (for Todoist MCP server)

### Install & Run

```bash
# Install dependencies
uv sync

# Install with dev dependencies
uv sync --group dev

# Run the bot
uv run python -m d_brain

# Or via the installed script
uv run d-brain
```

### Linting & Type Checking

```bash
# Lint with ruff
uv run ruff check src/

# Format with ruff
uv run ruff format src/

# Type check with mypy (strict mode)
uv run mypy src/

# Run tests
uv run pytest
```

Ruff config: line-length=88, target Python 3.12, rules: E, F, I (isort), B (bugbear), UP (pyupgrade).
Mypy: strict mode enabled.

## Architecture

### Bot Handler Order (ORDER MATTERS in `bot/main.py`)

```
commands → process → weekly → do → buttons → voice → photo → forward → text
```

`text` must be last — it is a catch-all for non-command text messages.
`do` must precede voice/text to intercept FSM state (waiting for /do input).

### Auth Middleware

Every update passes through `create_auth_middleware`. It checks `allowed_user_ids` from settings. If `allow_all_users=True`, the check is bypassed. If `allowed_user_ids` is empty (and not allow_all_users), all access is denied.

### ClaudeProcessor (`services/processor.py`)

Invokes the Claude Code CLI as a subprocess:

```bash
claude --print --dangerously-skip-permissions --mcp-config mcp-config.json -p "<prompt>"
```

- Working directory: `vault/` parent (project root)
- Timeout: 20 minutes (1200s)
- Output: raw HTML formatted for Telegram
- Three methods:
  - `process_daily(day)` — daily entry classification + Todoist task creation
  - `execute_prompt(user_prompt, user_id)` — arbitrary user request
  - `generate_weekly()` — weekly digest + saves to `vault/summaries/`

### VaultStorage (`services/storage.py`)

Daily entries format:
```markdown
## HH:MM [type]
Content
```

Entry types: `[voice]`, `[text]`, `[photo]`, `[forward from: Name]`

Files: `vault/daily/YYYY-MM-DD.md`
Attachments: `vault/attachments/YYYY-MM-DD/img-HHMMSS.ext`

### SessionStore (`services/session.py`)

Append-only JSONL log at `vault/.sessions/{user_id}.jsonl`. Records all bot interactions for context injection into Claude prompts. Provides:
- `append(user_id, entry_type, **data)` — log event
- `get_today(user_id)` — today's entries
- `get_stats(user_id, days=7)` — usage breakdown

### HTML Output Pipeline

Claude returns raw HTML → `sanitize_telegram_html()` strips disallowed tags → `validate_telegram_html()` checks tag balance → `truncate_html()` enforces 4096 char limit.

Allowed Telegram HTML tags: `<b>`, `<i>`, `<code>`, `<pre>`, `<a>`, `<s>`, `<u>`

## Key Conventions

### Python Style
- Python 3.12+, use modern type hints (`list[int]`, `dict[str, Any]`, `X | Y`)
- Pydantic v2 for settings/validation
- aiogram v3 for Telegram bot framework
- All handlers are async; blocking operations go through `asyncio.to_thread()`
- `get_settings()` is called per-handler (no global state)
- Logger per module: `logger = logging.getLogger(__name__)`

### Adding New Handlers
1. Create `src/d_brain/bot/handlers/myhandler.py` with a `Router(name="myhandler")`
2. Register it in `bot/main.py` `create_dispatcher()` — ORDER MATTERS
3. Add `SessionStore.append()` call to log the interaction
4. Use `VaultStorage` for persistence

### Adding New Services
- Place in `src/d_brain/services/`
- Inject dependencies via `__init__` parameters
- Use `asyncio.to_thread()` for blocking I/O in async context

### Vault Claude Skills
Vault-level AI instructions live in `vault/.claude/`. When Claude Code runs from the vault context:
- Reads `vault/.claude/CLAUDE.md` for session protocol
- Available skills: `dbrain-processor`, `todoist-ai`, `graph-builder`
- Available agents: `weekly-digest`, `goal-aligner`, `note-organizer`, `inbox-processor`

## Bot Commands

| Command | Handler | Description |
|---------|---------|-------------|
| `/start` | `commands.py` | Welcome message + main keyboard |
| `/help` | `commands.py` | Usage instructions |
| `/status` | `commands.py` | Today's entry count + 7-day stats |
| `/process` | `process.py` | Run daily Claude processing |
| `/weekly` | `weekly.py` | Generate weekly digest |
| `/do [text]` | `do.py` | Execute arbitrary Claude request (inline or FSM) |

Reply keyboard mirrors the same actions: Статус, Обработать, Неделя, Запрос, Помощь.

## MCP Configuration

`mcp-config.json` wires the Todoist MCP server:
```json
{
  "mcpServers": {
    "todoist": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@doist/todoist-ai"]
    }
  }
}
```

`TODOIST_API_KEY` is passed via environment to the Claude subprocess.

## Deployment (systemd)

```bash
# Copy service files
sudo cp deploy/*.service deploy/*.timer /etc/systemd/system/

# Edit paths in service files (default: /home/shima/projects/dbrain)
sudo systemctl daemon-reload

# Enable and start
sudo systemctl enable --now d-brain-bot
sudo systemctl enable --now d-brain-process.timer
sudo systemctl enable --now d-brain-weekly.timer
```

Timers:
- `d-brain-process.timer` — daily at 21:00 (calls `scripts/process.sh`)
- `d-brain-weekly.timer` — Friday at 06:00

## Claude Code Local Settings

Copy `.claude/settings.local.example.json` to `.claude/settings.local.json` to pre-authorize common commands:
```json
{
  "permissions": {
    "allow": ["Bash(git push origin main)", "Bash(mcp-cli :*)"]
  }
}
```

## Vault CLAUDE.md (AI Session Protocol)

`vault/.claude/CLAUDE.md` contains instructions for AI assistants working directly in the vault:

**Every session start:** Read `vault/MEMORY.md`, today's and yesterday's daily files, `vault/goals/3-weekly.md`.

**Session end:** Append summary to today's daily file; update `MEMORY.md` if key decisions were made.

**Critical MCP rule:** Always call `mcp__todoist__*` tools directly. Never say "MCP unavailable" — retry up to 3 times.

## Learnings / Anti-patterns

1. **Don't rewrite working code** without a clear reason (KISS, DRY, YAGNI)
2. **Don't add validation** for scenarios that cannot happen in the current flow
3. **Don't study git log** before proposing changes — but do read the relevant source
4. **Don't break the architecture**: Telegram → bot handler → ClaudeProcessor subprocess → Claude CLI → MCP tools
5. **Blocking calls** in async handlers must use `asyncio.to_thread()`
6. **Claude subprocess output** is raw HTML; always sanitize before sending to Telegram
7. **`claude --dangerously-skip-permissions`** is required for automated/non-interactive use; it runs with the authenticated user's permissions
