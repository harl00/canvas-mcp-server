# Prompt recipe — driving the artifact in Claude Desktop

Paste this into a Claude Desktop conversation where the `canvas` MCP server is enabled.

---

> Use the **canvas** tools to gather my data, then build me a live artifact.
>
> 1. Call `list_my_subjects` to get my enrolled subjects (include the term and current grade).
> 2. Call `get_all_upcoming_work` with `days_ahead: 21` to get everything due in the next three weeks across all subjects.
>
> Then create a single self-contained HTML artifact — a "study cockpit" — that shows:
> - A **subjects** section: one card per subject with its course code, term, and current grade/score. Tint each card green/amber/red based on the current score (≥75 green, 50–74 amber, <50 or no grade grey/red).
> - An **upcoming work** timeline: assignments sorted by due date, each showing the subject, name, due date, points, days remaining, and whether I've already submitted. Highlight anything due in ≤3 days.
> - A small **summary bar** at the top: number of subjects, total upcoming items, and count due this week.
>
> Make it clean and readable at a glance. Use only inline CSS/JS so it runs as one artifact. If any tool call fails, show what failed instead of inventing data.

---

## Notes
- Increase `days_ahead` for a longer horizon, or ask for a "semester planner" layout instead of a timeline.
- Follow-ups work in the same conversation: *"open the rubric for the closest assignment"* will trigger `get_assignment` / `get_rubric`.
- The artifact in `artifact/dashboard.html` is what a first pass of this prompt should roughly produce; use it as a visual target.
