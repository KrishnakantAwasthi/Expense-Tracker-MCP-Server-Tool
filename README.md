# Expense Tracker MCP Server

An [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server built with
[FastMCP](https://gofastmcp.com) and SQLite that lets AI assistants such as Claude
**add, list and summarize your personal expenses** in plain conversation.

> "I spent ₹450 on groceries today."
> "Show me everything I spent last week."
> "How much did I spend on transport in September?"

---

## How it works

```
┌──────────────┐   MCP (stdio)   ┌─────────────────────┐   SQL   ┌──────────────┐
│  AI client   │ ──────────────▶ │  main.py (FastMCP)  │ ──────▶ │ expenses.db  │
│ Claude, etc. │ ◀────────────── │  tools + resource   │ ◀────── │   (SQLite)   │
└──────────────┘                 └─────────────────────┘         └──────────────┘
```

1. The AI client starts `main.py` as a subprocess and talks to it over MCP.
2. When you mention an expense, the AI decides which **tool** to call and with what arguments.
3. The server runs the matching SQL query on a local SQLite file, `expenses.db`.
   The file is created automatically on first run.
4. The result goes back to the AI, which answers you in natural language.

All data stays **on your machine**: nothing is sent anywhere except to your AI client.

### Tools

| Tool | Arguments | What it does |
|------|-----------|--------------|
| `add_expense` | `date`, `amount`, `category`, `subcategory` *(optional)*, `note` *(optional)* | Saves a new expense and returns its `id` |
| `list_expenses` | `start_date`, `end_date` | Lists all expenses in the date range (inclusive) |
| `summarize` | `start_date`, `end_date`, `category` *(optional)* | Totals spending per category in the date range |

Dates use the `YYYY-MM-DD` format, for example `2025-09-21`.

### Resource

| URI | What it returns |
|-----|-----------------|
| `expense://categories` | The category and subcategory list from `categories.json`: food, transport, housing, utilities, health and more |

You can edit `categories.json` at any time. It is re-read on every request, so you don't need to restart.

### Database schema

```sql
CREATE TABLE expenses (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    date        TEXT NOT NULL,
    amount      REAL NOT NULL,
    category    TEXT NOT NULL,
    subcategory TEXT DEFAULT '',
    note        TEXT DEFAULT ''
);
```

---

## Project structure

```
.
├── main.py           # MCP server: tools, resource, database setup
├── categories.json   # Expense categories and subcategories
├── pyproject.toml    # Project metadata and dependencies
├── uv.lock           # Locked dependency versions
└── expenses.db       # Created automatically (git-ignored)
```

---

## Requirements

- Python **3.11+**
- [uv](https://docs.astral.sh/uv/), recommended, or `pip`

Install uv if you don't have it:


```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

---

## Installation

```bash
git clone https://github.com/KrishnakantAwasthi/expense-tracker-MCP-server-Tool.git
cd expense-tracker-MCP-server-Tool

# Create the virtual environment and install dependencies
uv sync


## Setup

uv sync                      # install or update dependencies
uv run fastmcp version       # check the fastmcp version

## Run and test

uv run fastmcp dev inspector main.py    # browser test UI (the MCP Inspector)
uv run main.py                          # run the server over stdio (looks idle; that's normal)
uv run fastmcp run main.py              # same thing, using the fastmcp CLI
uv run fastmcp run main.py --transport http --host 127.0.0.1 --port 8000   # HTTP server at http://127.0.0.1:8000/mcp

Test from the terminal (no browser needed)

uv run fastmcp list main.py             # show all tools
uv run fastmcp inspect main.py          # server details


uv run fastmcp call main.py add_expense date=2026-12-20 amount=450 category=Food subcategory=Groceries note="Weekly shopping"
uv run fastmcp call main.py list_expenses start_date=2026-12-01 end_date=2026-12-31
uv run fastmcp call main.py summarize start_date=2026-12-01 end_date=2026-12-31
uv run fastmcp call main.py summarize start_date=2026-12-01 end_date=2026-12-31 category=Food
uv run fastmcp call main.py expense://categories
add_expense saves a real row to expenses.db. Your database already has one December expense: ₹250 for Lunch.
```

<details>
<summary>Without uv (plain pip)</summary>

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install fastmcp
```
</details>

---

## How to run

### 1. Test it in the MCP Inspector (browser UI)

This is the easiest way to try every tool by hand:

```bash
uv run fastmcp dev main.py
```

A browser tab opens where you can call `add_expense`, `list_expenses` and `summarize`
and read the `expense://categories` resource.

### 2. Run the server directly (stdio)

```bash
uv run main.py
# or
uv run fastmcp run main.py
```

The server waits for an MCP client on stdin/stdout. That's normal: it won't print a prompt.

### 3. Run over HTTP (for remote clients)

```bash
uv run fastmcp run main.py --transport http --host 127.0.0.1 --port 8000
```

The server is then available at `http://127.0.0.1:8000/mcp`.

---

## Add it to an AI client

Run these commands from inside the project folder.

### Claude Desktop

```bash
uv run fastmcp install claude-desktop main.py --name ExpenseTracker
```

Then **fully quit and reopen Claude Desktop**. "ExpenseTracker" appears under the tools (🔌) menu.

<details>
<summary>Manual setup (claude_desktop_config.json)</summary>

Open the config file:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Add the server (replace the path with your own absolute path):

```json
{
  "mcpServers": {
    "ExpenseTracker": {
      "command": "uv",
      "args": [
        "run",
        "--directory", "/ABSOLUTE/PATH/TO/expense-tracker-MCP-server-Tool",
        "main.py"
      ]
    }
  }
}
```

If Claude can't find `uv`, use its full path instead. Run `which uv` to get it.
</details>

### Claude Code

```bash
uv run fastmcp install claude-code main.py --name ExpenseTracker
```

or, using the Claude Code CLI directly:

```bash
claude mcp add ExpenseTracker -- uv run --directory "$(pwd)" main.py
```

Check it with `claude mcp list`.

### Cursor, Gemini CLI, Codex CLI, Goose

```bash
uv run fastmcp install cursor main.py
uv run fastmcp install gemini-cli main.py
uv run fastmcp install codex-cli main.py
uv run fastmcp install goose main.py
```

### Any other MCP client

Print a ready-made JSON config and paste it into your client's settings:

```bash
uv run fastmcp install mcp-json main.py
```

---

## Example prompts

Once connected, try asking your AI assistant:

- "Add an expense: ₹1200 for dining out with colleagues today."
- "I paid my electricity bill of 2500 on 3rd September."
- "List all my expenses from 2025-09-01 to 2025-09-30."
- "Summarize my spending for September by category."
- "How much did I spend on food this month?"
- "What expense categories are available?"

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Server doesn't show up in Claude Desktop | Fully quit Claude (⌘Q on macOS) and reopen it. Check that the path in the config is absolute. |
| `spawn uv ENOENT` | Claude can't find `uv`. Put its full path (from `which uv`) in `"command"`. |
| `ModuleNotFoundError: fastmcp` | Run `uv sync` in the project folder first. |
| Running `main.py` seems to hang | That's expected: a stdio server waits for a client. Use `fastmcp dev main.py` to test it. |

---

## Tech stack

- [FastMCP](https://gofastmcp.com) for the MCP server framework
- SQLite (Python standard library) for storage
- [uv](https://docs.astral.sh/uv/) for dependency management
