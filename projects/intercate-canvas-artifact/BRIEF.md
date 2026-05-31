# Brief — Canvas study cockpit

## One-liner
A live Claude Desktop artifact that turns a student's Canvas account into a single, glanceable dashboard of subjects, grades, and what's due — powered entirely through the Canvas MCP server.

## Audience
University students (initial test case: University of Sydney / Instructure Canvas) who juggle several subjects and want one screen instead of clicking through Canvas.

## What it shows
1. **Subjects panel** — every enrolled subject with course code, term, and current grade/score (from `list_my_subjects`).
2. **Upcoming work** — a chronological list of assignments due across all subjects, colour-coded by urgency (from `get_all_upcoming_work`).
3. **At-risk flags** — overdue items and subjects with low current scores highlighted.

## Why MCP (not screen-scraping or a one-off export)
- The data is **live**: re-running the prompt re-queries Canvas through the MCP tools.
- It's **read-through-Claude**: the same connection can answer follow-ups ("what's the rubric for X?") without leaving the dashboard conversation.
- The token stays local and the server is hardened (HTTPS-only, origin-pinned pagination).

## Success criteria
- Renders from real Canvas data with zero manual data entry.
- Loads from the two MCP tool calls only (no extra per-course round-trips needed for the headline view).
- Visually parseable in <5 seconds: "what do I need to do next, and how am I doing?"

## Out of scope (for v1)
- Writing back to Canvas (submitting/posting) from the artifact.
- Persisting state between sessions.
- Multi-user / shared dashboards.
