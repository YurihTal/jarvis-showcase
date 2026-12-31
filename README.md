# JARVIS 2.0

**AI command center for the desktop: every task, contact, plan and AI provider on one screen, with an emergency stop.**

[Portfolio](https://yurihtal.github.io/tech/) · [LinkedIn](https://www.linkedin.com/in/yurihlebanja/) · [Book a live demo](https://calendly.com/yurihlebanja/quickchat)

![JARVIS command center: system health, schedule and alerts on the left, a glowing AI core in the middle, tasks, AI provider status and an emergency stop on the right.](screenshots/cover.jpg)

> The source code is private. This repository shows what JARVIS 2.0 looks like and how it is built.
> All screenshots use made-up data for a fictional IT services team.

**Status:** Version 2.0.0 is built. Final live checks come before the release.

## Highlights

- **Command center:** live CPU, memory, disk and network health, schedule, alerts and AI provider status on one screen
- **Emergency controls:** Emergency Stop halts turns, speech, automations and connections; Take Control limits the assistant to reading
- **Multi-provider AI:** Claude, Groq, Gemini, Mistral, NVIDIA or local Ollama, with fallback and a monthly budget
- **Safe tool use:** approval cards show the exact change, every action is logged and changes can be undone
- **Life Planner built in:** goals, habits, routines and a weekly timeline next to tasks, contacts and deals
- **Goals that follow up:** progress and pace for each goal, with a reminder to record results
- **Search everything:** Ctrl+Space finds tasks, notes, contacts, deals, table rows, pages and settings
- **Engineering:** 94 design decisions on record, a threat model and 5,000+ automated tests, built on the ECHO core

## Screens

| | |
|---|---|
| **Command Center** | **Dashboard** |
| ![System health, schedule, alerts, active tasks, AI provider status and emergency controls on one screen](screenshots/command-center.jpg) | ![Task counts, weekly progress, projects, habits and the deal pipeline](screenshots/dashboard.jpg) |
| **Week planner** | **Board** |
| ![Tasks, events and routines placed on a weekly timeline](screenshots/planner-week.jpg) | ![Tasks in To do, Doing and Done columns](screenshots/board.jpg) |
| **Pipeline** | **Goals** |
| ![Deals by stage with value and expected close date](screenshots/pipeline.jpg) | ![Goals for the cycle with progress and health](screenshots/goals.jpg) |
| **Habits and routines** | **Contacts** |
| ![If-then habit plans, streaks and time routines](screenshots/habits.jpg) | ![People with last contact and follow-up dates](screenshots/contacts.jpg) |
| **Tables** | **Notes** |
| ![Server inventory grid with Excel and CSV export](screenshots/tables.jpg) | ![A Markdown restore test runbook linked to its project](screenshots/notes.jpg) |
| **AI Core** | **Activity** |
| ![Conversation, provider routing, budget and memory](screenshots/ai-core.jpg) | ![Audit trail of every change with Undo](screenshots/activity.jpg) |
| **Day planner** | **Search everything** |
| ![Today's top three tasks, habits and a timeline](screenshots/day.jpg) | ![One search box across tasks, notes, projects, deals and table rows](screenshots/search.jpg) |
| **Modules** |  |
| ![Every page of the app in one place](screenshots/modules.jpg) |  |

## How it is built

```
Desktop window   Tauri 2 (Rust) · React · TypeScript · TanStack Query · Zustand
      │  REST + WebSocket · 127.0.0.1 only
Python core      Python 3.12 · FastAPI · SQLAlchemy · Alembic · SQLite
      ├─ AI providers    Claude · Groq · Gemini · Mistral · NVIDIA · local Ollama
      ├─ Speech          wake word · speech-to-text · text-to-speech (on device)
      ├─ Telemetry       CPU · memory · disk · network · power
      └─ Safety          approvals · undo · Emergency Stop · Take Control
```

## About

Built by **Yuri Hlebanja**, Toronto.

© Yuri Hlebanja. All rights reserved.
