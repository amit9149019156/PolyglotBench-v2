# Task Acceptance Rules (current)

Version: v3.2
Effective date: 2026-09-01
Owner: Benchmark Platform team

This document is the only authority for deciding whether a task counts as
`implemented` in the delivery tracker. A task is **implemented** only when all of
the following hold:

1. `docs/task.md` exists and the file contains at least 120 whitespace-separated words.
2. `docs/task.md` contains the heading `## Acceptance Criteria`.
3. `evaluation/main.py` exists and defines a function named `main`.
4. `solution/main.py` exists.

If any condition fails, the task is **implementing**, and its tracker status must
be recorded as `implementing`. Do not average, round, or reuse older thresholds.
