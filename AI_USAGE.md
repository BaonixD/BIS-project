# AI usage

We used AI a lot in this project. This file says which tools we used, for what, and what we checked or changed ourselves. It matches section 7 of our group report.

## Tools

| AI tool | Used for | What we checked or changed |
| --- | --- | --- |
| ChatGPT (GPT-6, used as the planner "Astra") | Writing the specification, splitting the work into tasks and preparing implementation plans: `CLAUDE.md`, `ORCHESTRATION.md`, `docs/plans/` | We changed the plan where it did not fit us and recorded our own decisions in `docs/decisions/`. Examples: SQLite instead of PostgreSQL ([ADR 0001](docs/decisions/0001-sqlite-without-docker.md)), a local OSRM route server ([ADR 0014](docs/decisions/0014-osrm-in-docker.md)). |
| Claude Code (Claude Opus 5.5) with sub-agents | Writing a large part of the backend and frontend code and the tests. Work went test-first (a failing RED test, then GREEN code). A second AI agent reviewed each task. Reports are in `docs/reports/`. Agent rules are in `.claude/agents/`. | We read the changes before merging, ran the tests, and tested the full ride by hand in two browser windows. We fixed problems we found on real phones, for example long achievement names (`8204cea`) and the Kaspi amount after bonuses (`56543e4`). We decided the tariff, payment and rating rules ourselves ([ADR 0012](docs/decisions/0012-tariffs-and-car-classes.md), [ADR 0013](docs/decisions/0013-ride-ratings.md)). |
| Gemini 2.5 Flash (inside the product) | The support chat assistant that answers common questions in RU / KZ / EN | We tested real questions in 3 languages and attempts to make the model reveal its prompt. We fixed two problems: English questions got Russian answers, and the model repeated its instructions. The assistant is off by default (`SUPPORT_AI_ENABLED=false`) and hands the chat to a human operator. See `docs/reports/support-ai.md`. |

## Commits made by AI

In the first backend phase (early November 2026), the AI session made some commits under the Git identity of the repository owner. This is written in `docs/reports/FINAL.md`. Later work was committed by each team member from their own GitHub account.

## What we checked ourselves

- We ran `uv run pytest` and `npm test` before merging. The last recorded runs are in `docs/reports/`.
- We did a clean install from a fresh clone (clone, install, migrate, seed twice, start, sign in). See `docs/reports/T10.md`.
- We did a manual demo: a full ride in two windows, the language switch, address search and admin search, document review and driver approval.
- No API keys or passwords are in the repository. `.env` is in `.gitignore`, and `.env.example` has empty values.
