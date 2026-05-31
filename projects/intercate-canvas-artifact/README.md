# intercate.net — Canvas + MCP live artifact

A sub-project of [canvas-mcp-server](../../README.md). The goal: use the Canvas MCP server to pull a student's real Canvas data into Claude Desktop and have Claude render a **live, interactive artifact** — a single-pane "study cockpit" showing enrolled subjects, current grades, and upcoming/overdue work.

This folder holds the brief, the prompt recipe, and a self-contained starter artifact you can iterate on.

## Contents

| File | Purpose |
|------|---------|
| `BRIEF.md` | The product brief — what the artifact is, who it's for, success criteria |
| `PROMPT.md` | The exact Claude Desktop prompt recipe that drives the MCP tools and emits the artifact |
| `artifact/dashboard.html` | A standalone, data-shape-accurate mockup of the dashboard artifact |
| `sample-data/subjects.json` | Sample `list_my_subjects` output used by the mockup |
| `sample-data/upcoming.json` | Sample `get_all_upcoming_work` output used by the mockup |

## How to use it

1. Make sure the `canvas` MCP server is configured in Claude Desktop (see the [main README](../../README.md)).
2. Open `PROMPT.md` and paste the recipe into Claude Desktop.
3. Claude calls `list_my_subjects` + `get_all_upcoming_work`, then produces a live artifact.
4. To develop the look offline, open `artifact/dashboard.html` in a browser — it renders from the JSON in `sample-data/`.

The sample data mirrors the exact JSON shapes the MCP tools return, so an artifact built against the mockup will work against live data with no shape changes.
