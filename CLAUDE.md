# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Menu-Matcher-Chatbot is a Python chatbot that helps users find menu items matching their preferences. The codebase uses the Claude API with an agentic loop pattern.

## Development Commands

```bash
# Lint
ruff check .
ruff format .

# Install dependencies
uv sync

# Run the app (FastAPI)
uv run python main.py
# or: uv run uvicorn app.routes:app --reload
```

## Architecture

The codebase follows a modular agentic chatbot pattern split across six files:

- **`app/model.py`** — Claude API client setup and model configuration (system prompt, model ID, parameters)
- **`app/context.py`** — Conversation context/history management (building and maintaining the messages array passed to the API)
- **`app/tools.py`** — Tool definitions (JSON schemas) and tool execution logic for Claude's tool use
- **`app/guardrails.py`** — Input/output safety checks and content filtering applied before/after model calls
- **`app/loop.py`** — The core agentic loop: iterates model calls and tool executions until a final answer is reached
- **`app/routes.py`** — Web layer (Flask or Streamlit) that wires HTTP/UI endpoints to the agentic loop

The data flow is: `app/routes.py` → `app/guardrails.py` (input check) → `app/loop.py` → `app/model.py` + `app/tools.py` (repeated) → `app/guardrails.py` (output check) → response.
