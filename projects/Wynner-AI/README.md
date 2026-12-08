# Wynner AI

A personal conversational AI software project by Wynn Pockley, currently under private development.

## Project overview

Wynner AI v3.8 is a Python-based desktop and command-line application with a rule-based conversation engine, local conversation memory and optional local language model integration through Ollama.

## Verified capabilities

- Desktop and command-line interfaces.
- Rule-based responses, structured command routing and input validation.
- Local JSON-based conversation history, memory and session management.
- Conversation search, export, backup and integrity verification.
- Optional Ollama integration with an independently pretrained model.

## Technology stack

Python, Tkinter, JSON and optional Ollama integration.

## Verification

| Check | Result |
|---|---:|
| Unit tests | 577/577 passed |
| Offline acceptance checks | 15/15 passed |
| Differential comparisons | 46/46 passed |
| Isolated storage checks | 6/6 passed |

These offline checks were rerun with synthetic data on 8 December 2026. Real-device desktop interactions and live Ollama responses require separate manual verification.

## Development status

The next development phase aims to integrate the Python engine with the original C++/Qt Quick/QML interface. The integration is in development and is not presented as a verified release.

## Showcase

This page presents the project overview and verified results. Full source code and private runtime data are not published. Interface demonstrations will be added after review.

**Developer:** Wynn Pockley
