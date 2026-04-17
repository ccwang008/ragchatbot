# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Setup

Requires Python 3.13+ and `uv`. Copy `.env.example` to `.env` and set `ANTHROPIC_API_KEY`.

```bash
uv sync
```

## Running the App

```bash
./run.sh
# or manually:
cd backend && uv run uvicorn app:app --reload --port 8000
```

- Web UI: `http://localhost:8000`
- API docs: `http://localhost:8000/docs`

All `uv run` commands must be executed from the `backend/` directory, since that's where the modules live and where `uvicorn` resolves imports.

## Architecture

**Two-collection ChromaDB setup** (`vector_store.py`):
- `course_catalog` — one document per course (title, instructor, link, lessons JSON). Used only for fuzzy course name resolution via semantic search.
- `course_content` — one document per text chunk (800 chars, 100 overlap). Queried at answer time.

**Tool-use loop** (`ai_generator.py`): A single round-trip to Claude. If Claude returns `stop_reason == "tool_use"`, the tool result is fed back as a `user` message and Claude is called again (without tools). There is no multi-turn tool loop — only one tool call is ever executed.

**Source tracking**: `CourseSearchTool` stores source labels in `self.last_sources` after each search. `ToolManager.get_last_sources()` reads them; `reset_sources()` clears them. This state is per-request but lives on the singleton object, so sources from the previous query will leak if `reset_sources()` is not called.

**Session history** is stored in-memory in `SessionManager` (a plain dict). Sessions are never persisted to disk and are lost on server restart. History is formatted as a plain string appended to the system prompt — not passed as structured `messages`.

**Document format** (`docs/*.txt`) must follow:
```
Course Title: <title>
Course Link: <url>
Course Instructor: <name>

Lesson 0: <title>
Lesson Link: <url>
<content lines...>

Lesson 1: <title>
...
```
`DocumentProcessor.process_course_document()` parses this format strictly. The course title doubles as the unique ID in ChromaDB — adding a document with a duplicate title is silently skipped.

**Known inconsistency**: In `document_processor.py`, only the first chunk of each lesson gets the `"Lesson N content:"` prefix — except for the last lesson in a file, where all chunks get a `"Course X Lesson N content:"` prefix. The two code paths (lines 183–188 vs 232–234) diverged and were never reconciled.
