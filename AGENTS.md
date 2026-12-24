# AGENTS.md — RinKaname/hamurabi-gemma-agentic-mode

> Migrated from Google Jules memories for Google Antigravity.

## Workflow & Preferences

- Before making code changes, enter deep planning mode: ask clarifying questions to confirm assumptions and requirements (avoiding questions whose answers can be derived directly from the codebase). Create an execution plan only after requirements are clear; once approved, execute autonomously without asking for further confirmation unless blocked.

## Architecture & Project Notes

- All code and user interfaces must be compatible with the Kaggle notebook environment.
- When using Gemma 4 for multi-turn dialogues, skip_special_tokens=False must be used during decoding to properly parse reasoning, and generated thoughts must be stripped before appending the response to the conversation history.
