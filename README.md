# Canvas LMS MCP Server

> Connect Claude to your Canvas LMS account so you can manage coursework through natural conversation — list the subjects you're enrolled in, check grades and feedback, track due dates, submit work, and feed live Canvas data into **interactive artifacts in Claude Desktop**.

This is an [MCP (Model Context Protocol)](https://modelcontextprotocol.io) server. It exposes a set of read/write tools that Claude can call to talk to the [Canvas LMS REST API](https://canvas.instructure.com/doc/api/) on your behalf.

It is maintained as part of the **intercate.net** project on leveraging MCP to access Canvas and build live artifacts in Claude Desktop (see [`projects/intercate-canvas-artifact/`](projects/intercate-canvas-artifact/)).

---

## Table of contents

- [What you can do](#what-you-can-do)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
  - [1. Get a Canvas API token](#1-get-a-canvas-api-token)
  - [2. Install and build](#2-install-and-build)
  - [3. Configure Claude Desktop](#3-configure-claude-desktop)
  - [4. Restart and verify](#4-restart-and-verify)
- [Available tools](#available-tools)
- [Building a live artifact in Claude Desktop](#building-a-live-artifact-in-claude-desktop)
- [Security](#security)
- [Configuration reference](#configuration-reference)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## What you can do

Once connected, you can ask Claude things like:

- *"What subjects am I enrolled in this semester?"*
- *"What assignments do I have due this week across all my courses?"*
- *"Show me the rubric for my essay assignment and what the marker said."*
- *"Build me a dashboard of my current grades."*
- *"Are there any overdue assignments?"*

| Area | Capabilities |
|------|-------------|
| 📚 **Subjects / Courses** | List the subjects you're enrolled in (with term + current grade), list all courses, get course details and syllabus |
| 📝 **Assignments** | List/filter assignments, view full details, see rubrics, check grades and submission status |
| 📤 **Submissions** | Submit text or URL entries, upload files, read instructor feedback |
| 💬 **Discussions** | Browse topics, read entries, post and reply |
| 📦 **Modules & Announcements** | Browse modules and items, read announcements |
| 🔍 **Search & planning** | Find work by due date, upcoming/overdue work, all upcoming work across every course |

---

## How it works

```
┌──────────────────┐     MCP (stdio)      ┌────────────────────┐    HTTPS    ┌──────────────┐
│  Claude Desktop  │ ───────────────────▶ │  canvas-mcp server │ ──────────▶ │  Canvas LMS  │
│  (the client)    │ ◀─────────────────── │  (this project)    │ ◀────────── │   REST API   │
└──────────────────┘   tool calls/results └────────────────────┘   JSON      └──────────────┘
```

1. Claude Desktop launches this server as a subprocess and talks to it over stdio.
2. When you ask a question, Claude decides which tool(s) to call (e.g. `list_my_subjects`).
3. The server calls the Canvas REST API using your personal access token and returns structured JSON.
4. Claude turns that JSON into an answer — or into a **live artifact** (a chart, dashboard, planner).

The server never sees or stores anything beyond the environment variables you give it, and your token stays on your machine.

---

## Quick start

### 1. Get a Canvas API token

1. Log in to Canvas.
2. Click your **profile picture → Settings**.
3. Scroll to **Approved Integrations**.
4. Click **+ New Access Token**.
5. Give it a purpose (e.g. "Claude MCP") and **set an expiry date**.
6. **Copy the token now** — Canvas won't show it again.

### 2. Install and build

```bash
git clone https://github.com/harl00/canvas-mcp-server.git
cd canvas-mcp-server
npm install
npm run build
```

This compiles the TypeScript in `src/` to `dist/`.

### 3. Configure Claude Desktop

Open the config file:

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

Add (or merge) the `canvas` server. Use the **absolute path** to `dist/index.js`:

```json
{
  "mcpServers": {
    "canvas": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/TO/canvas-mcp-server/dist/index.js"],
      "env": {
        "CANVAS_API_TOKEN": "your_token_here",
        "CANVAS_BASE_URL": "https://your-school.instructure.com"
      }
    }
  }
}
```

**Common Canvas URLs:**

| Institution | Canvas URL |
|-------------|-----------|
| University of Sydney | `https://canvas.sydney.edu.au` |
| Generic Instructure | `https://canvas.instructure.com` |
| Your school | Check the address bar when logged into Canvas |

> ⚠️ `CANVAS_BASE_URL` **must be `https://`** (the server refuses `http://` for any host other than `localhost`, so your token is never sent in cleartext). No trailing slash.

### 4. Restart and verify

Fully quit Claude Desktop (**Cmd+Q** / **Alt+F4**) and reopen it. You should see the Canvas tools available. Try:

> "What subjects am I enrolled in?"

---

## Available tools

| Tool | What it does |
|------|--------------|
| `list_my_subjects` | List the subjects you're enrolled in as a student (term + current grade/score) |
| `list_courses` | List your enrolled courses with filters |
| `get_course` | Get details about a specific course |
| `list_assignments` | List assignments (with status/time-bucket filters) |
| `get_assignment` | Get full assignment details + rubric |
| `get_rubric` | Get the grading rubric for an assignment |
| `get_submission` | View your submission and instructor feedback |
| `submit_assignment` | Submit text or a URL to an assignment |
| `upload_file` | Upload a file (base64) for submission |
| `list_modules` | Browse course modules and items |
| `list_announcements` | Read course announcements |
| `list_discussions` | View discussion topics |
| `get_discussion_entries` | Read discussion posts |
| `post_discussion_entry` | Post to a discussion |
| `reply_to_discussion` | Reply to a discussion post |
| `find_assignments_by_due_date` | Find assignments in a date range |
| `get_upcoming_assignments` | Work due in the next N days for a course |
| `get_overdue_assignments` | Past-due work for a course |
| `search_course_content` | Search modules and assignments |
| `get_all_upcoming_work` | Upcoming work across **all** your courses |

### `list_my_subjects` (highlighted)

The friendly "what am I studying?" view. Returns only courses where you're a **student**, including the term name and your current grade/score, and skips Canvas-restricted/concluded courses (which the API returns nameless).

```jsonc
// list_my_subjects  →
{
  "count": 4,
  "subjects": [
    {
      "id": 12345,
      "name": "Introduction to Data Science",
      "course_code": "DATA1001",
      "term": "2026 Semester 1",
      "enrollment_state": "active",
      "current_grade": "HD",
      "current_score": 87.5,
      "start_date": "2026-02-23T00:00:00Z",
      "end_date": "2026-06-26T00:00:00Z"
    }
  ]
}
```

Pass `include_completed: true` to also show past enrolments.

---

## Building a live artifact in Claude Desktop

A key goal of this project (intercate.net) is to go beyond Q&A and have Claude generate **live, interactive artifacts** driven by your real Canvas data — a grades dashboard, a semester planner, an assignment burndown.

The flow:

1. Ask Claude to fetch the data (e.g. *"Use the canvas tools to get my subjects and all upcoming work."*).
2. Ask it to **render an artifact** (e.g. *"Now build me an interactive dashboard artifact showing each subject, its current grade, and a timeline of upcoming due dates."*).
3. Claude calls the MCP tools, then emits an HTML/React artifact you can interact with right inside Claude Desktop.

A worked brief and a starter artifact mockup live in [`projects/intercate-canvas-artifact/`](projects/intercate-canvas-artifact/).

---

## Security

Your API token has the **same access as your Canvas account** — anyone holding it can view your grades and submit work as you. Treat it like a password.

**Operational hygiene**
- Never commit your token. `.env`, `.env.local`, etc. are git-ignored.
- Set an expiry when you create the token, and revoke tokens you no longer use (Canvas → Settings → Approved Integrations).
- Don't paste your token into chats or share your config file.

**Protections built into this server**
- **HTTPS enforced.** `CANVAS_BASE_URL` is validated at startup; non-`https://` URLs are rejected (except `localhost`/`127.0.0.1`), so the bearer token is never sent in cleartext.
- **Credential-scoped pagination.** When walking paginated results, the server only follows `next` links that resolve to your configured Canvas host. A crafted or compromised API response therefore cannot redirect your `Authorization` header to an attacker-controlled server.
- **Bounded error output.** Untrusted error-response bodies are truncated before being surfaced.
- **No token logging.** Only the base URL is printed at startup (to stderr); the token is never logged.

---

## Configuration reference

| Variable | Required | Description |
|----------|----------|-------------|
| `CANVAS_API_TOKEN` | ✅ | Your Canvas personal access token |
| `CANVAS_BASE_URL` | ✅ | Your Canvas instance URL, `https://…`, no trailing slash |

These can be provided via Claude Desktop's `env` block (recommended) or a local `.env` file (see `.env.example`) when running standalone.

---

## Development

```bash
npm install        # install dependencies
npm run build      # compile TypeScript once
npm run dev        # watch mode (rebuild on change)
npm start          # run the built server (expects env vars)
```

### Project structure

```
canvas-mcp-server/
├── src/
│   ├── index.ts            # MCP server entry point
│   ├── canvas-client.ts    # Canvas API wrapper (auth, pagination, hardening)
│   ├── tools/              # Tool implementations
│   │   ├── courses.ts      # list_my_subjects, list_courses, get_course
│   │   ├── assignments.ts
│   │   ├── submissions.ts
│   │   ├── discussions.ts
│   │   ├── modules.ts
│   │   └── search.ts
│   └── types/
│       └── canvas.ts       # TypeScript types for Canvas API objects
├── projects/
│   └── intercate-canvas-artifact/   # intercate.net live-artifact sub-project
├── dist/                   # Compiled output (generated)
├── package.json
└── tsconfig.json
```

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Canvas tools don't appear | Fully restart Claude Desktop; check the absolute path in your config; validate the JSON |
| `401 Unauthorized` | Token is invalid or expired — generate a new one |
| `403 Forbidden` | You don't have access to that resource (course ended, or not enrolled) |
| Server won't start, "must use https" | `CANVAS_BASE_URL` is `http://` — change it to `https://` |
| Connection refused / network error | Check `CANVAS_BASE_URL` is correct, with no trailing slash |
| "Refusing to send credentials to unexpected host" | A pagination link pointed off-origin; usually a proxy/misconfigured base URL — verify `CANVAS_BASE_URL` |

---

## Contributing

Contributions are welcome — issues and pull requests for bug fixes, new tools, or artifact examples. Please run `npm run build` (strict TypeScript) before submitting.

---

## License

MIT — use it however you want.

## Acknowledgments

Built with:
- [Model Context Protocol SDK](https://github.com/modelcontextprotocol/typescript-sdk)
- [Canvas LMS REST API](https://canvas.instructure.com/doc/api/)
