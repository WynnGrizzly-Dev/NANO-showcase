# NANO - Neural Assistant & Network Operator

**Independent software project | Windows desktop application | Local-first AI assistant**

*Your Personal Intelligence.*

NANO is a privacy-focused personal AI assistant for Windows. It combines a local language model, speech recognition, natural speech output, a personal planner, long-term memory and optional hand-gesture control in a single desktop application with a live holographic-style interface. Every action that affects the computer or leaves the machine requires the user's explicit approval.

> This repository is a public showcase of NANO. It contains documentation, screenshots and a short demo only. The source code, executables and private data are not published.

![NANO demo](assets/nano-demo.gif)

[Watch the demo (MP4)](assets/nano-demo.mp4) - a slideshow of the screenshots below, about 30 seconds, no audio.

---

## Project overview

| | |
|---|---|
| **Type** | Desktop AI assistant (Windows 11) |
| **Role** | Sole developer - architecture, backend, interface, security, testing and packaging |
| **Foundation** | Built on the open-source OpenJarvis framework (Apache License 2.0) and extended substantially |
| **Design principle** | Local first - cloud features are opt-in, budget-limited and visible |
| **Status** | Working desktop build in personal daily use; active development |

NANO started from the open-source OpenJarvis assistant framework. I extended it into a complete desktop product with its own identity, interface, voice, planner, memory, security model, automation features and installer. The original framework's licence and attribution are preserved.

---

## Key features

### Conversation and voice
- Local language model through Ollama for private, offline answers.
- Push-to-talk and an optional "Hey Nano" wake phrase, with speech recognised on the device.
- Natural neural text-to-speech with sentence streaming, so replies start speaking quickly.
- Optional cloud reasoning for harder questions - off by default, with a monthly spending limit and a confirmation before data is sent.

### Personal planner and memory
- Calendar, tasks and reminders answered exactly from local data, not guessed by the model.
- Read-only import from Google Calendar, Outlook Calendar and `.ics` files.
- Long-term memory of preferences, projects and decisions, which the user can review, edit, export or delete. Passwords and card numbers are refused.
- Spoken morning briefing that summarises the day, with follow-up offers such as drafting a schedule change.

### Awareness and automation
- Optional proactive notices for upcoming events, deadlines and system health, with quiet hours and a rate limit.
- "Hands" - opens apps, websites and documents on request, only after approval each time, and confirms the result instead of assuming it.
- Agent mode in which the cloud model can use NANO tools step by step, inside the same approval system and a per-task budget.

### Gesture control (in development)
- Optional camera-based hand gestures recognised on the device: stop, push-to-talk, yes, no, emergency stop and swipe navigation.
- A visible camera light and preview while active; no images are stored or sent.
- Gestures can deny actions but can never approve them.

### Security and transparency
- Approval prompt for every action that changes the computer or contacts an outside service.
- Emergency stop and lockdown mode available at all times.
- Security Center showing network access, connected accounts, microphone state and per-tool rules.
- Audit log with an integrity check, which records what happened without storing message content.
- API keys stored in Windows Credential Manager, never in files or in the interface.

---

## Interface

### Command HUD
The main screen combines live system analysis, voice controls, the animated core and the conversation panel.

![Command HUD](assets/01-command-hud.png)

### Conversation with exact planner answers

![Conversation](assets/02-conversation.png)

### Calendar and tasks

![Calendar](assets/03-calendar.png)

### Long-term memory

![Memory](assets/04-memory.png)

### Approval before every action
Opening an application waits for the user's decision and shows exactly what will run.

![Approval prompt](assets/05-approval.png)

### Task history and audit trail

![Task history](assets/06-task-history.png)

### Security Center

![Security Center](assets/07-security-center.png)

### Spoken briefing

![Briefing](assets/08-briefing.png)

### Analysis mode

![Analysis mode](assets/09-analysis-mode.png)

### Settings

![Settings](assets/10-settings.png)

All screenshots were taken from the packaged application running with a separate synthetic data folder. Calendar entries and memories are fictional.

---

## Technology stack

| Layer | Technologies |
|---|---|
| Desktop shell | Electron, Windows integration (tray, start-up, notifications, multiple displays) |
| Interface | React, TypeScript, Vite, Zustand, custom canvas animation |
| Backend | Python, FastAPI, SQLite |
| Local AI | Ollama with a compact open-weight language model |
| Speech | faster-whisper (speech recognition), Kokoro-82M via ONNX Runtime (speech output) |
| Vision | MediaPipe hand-gesture recognition, running on the device |
| Optional cloud | Anthropic Claude API, opt-in with spending limits |
| Integrations | Google Calendar and Microsoft Outlook (read-only OAuth), iCalendar import |
| Security | Windows Credential Manager, loopback-only server with per-session authentication, outbound network guard |
| Packaging | PyInstaller backend bundled into a Windows desktop application |
| Testing | pytest, Vitest, Playwright end-to-end tests against the packaged application |

---

## High-level architecture

```mermaid
flowchart LR
    U[User: voice, keyboard, gestures] --> UI[Desktop interface]
    UI --> API[Local backend service]
    API --> P[Planner and memory]
    API --> L[Local language model]
    API --> S[Speech in and out]
    API --> G[Approval and security layer]
    G --> T[Tools: open apps, files, notes]
    G -. opt-in .-> C[Cloud model]
    G -. read-only .-> K[Calendar accounts]
    G --> A[Audit log]
```

- The interface and the backend run on the same computer and talk only over a local connection protected by a per-session key.
- Requests are answered by the most reliable source first: exact planner and memory data, then the local model, and the cloud model only when enabled.
- Every tool call and outside connection passes through the approval and security layer, which the AI model cannot override.
- Personal data stays in a local data folder that is separate from the application.

---

## Technical skills demonstrated

| Area | Skills and practices |
|---|---|
| Software engineering | Full-stack desktop application design, modular services, state management |
| AI integration | Local LLM serving, cloud model tool use, prompt and context design, cost controls |
| Speech and vision | Speech recognition, neural text-to-speech, real-time hand tracking and gesture design |
| Security engineering | Human-in-the-loop approvals, least privilege, credential storage, network egress control, audit logging |
| Frontend development | React and TypeScript interface, animation, accessibility and keyboard support |
| Backend development | REST API design, SQLite persistence, OAuth integration, background scheduling |
| Quality assurance | Unit, integration and end-to-end testing; testing with recorded real-world data |
| Problem solving | Diagnosed a graphics fault that corrupted camera frames by measuring pixel differences, then designed a reliable workaround |
| Open-source practice | Extending an existing open-source codebase while preserving licences and attribution |

---

## Verified test results

Automated checks were rerun on 8 December 2026 against the version installed on the development computer.

| Check | Result |
|---|---:|
| Backend tests (NANO features, security gate, voice) | 313/313 passed |
| Interface tests | 171/171 passed |
| Packaged desktop application tests | 26/26 passed |

The packaged-application tests launch the real Windows build with a separate data folder and check start-up, authentication, network blocking, voice, overlay, emergency stop and shutdown behaviour.

Hands-on checks on the development computer: speech input, spoken replies, the "Hey Nano" wake phrase and the spoken briefing were confirmed working by hand. Hand-gesture rules were tuned and tested against a recording of real camera data.

---

## Current development status

**Working:** desktop application, local conversation, voice input and output, planner, memory, briefings, awareness notices, opening apps with approval, Security Center, audit log, emergency stop and gesture recognition.

**In progress:**
- Gesture mode tuning for different lighting and cameras.
- A full-screen "mirror" interface with movable panels controlled by hand.
- Support for a handheld Windows PC as the main device.

**Not yet verified with live accounts:** the cloud model with a real API key, and Google or Outlook calendar sign-in. These features are covered by automated tests with simulated services only.

---

## Third-party acknowledgements

NANO is built on OpenJarvis (Apache License 2.0). It also uses Kokoro-82M (Apache License 2.0), eSpeak NG (GPL-3.0, as a separate library), MediaPipe (Apache License 2.0) and other open-source libraries under their own licences. NANO is not affiliated with or endorsed by these projects.

---

**Developer:** Wynn Pockley | [GitHub profile](https://github.com/WynnGrizzly-Dev)
