# File Manifest — Unitas-GridFlow AI Review Pack

This file lists the contents of the current review pack and why each file is included.

---

## Read first

### `00_READ_FIRST_PROJECT_OVERVIEW.md`

High-level explanation of what the project is, why it exists, and what this pack is for.

### `01_MASTER_REVIEW_PROMPT.md`

The exact review prompt to give an AI system.

### `02_FILE_MANIFEST.md`

This file.

---

## Project context and rationale

### `README.md`

Live project overview and operational description.

### `CHANGELOG.md`

Rolling record of what has been implemented.

### `CLAUDE.md`

Current Claude Code runtime instructions, showing how development is being controlled.

### `PROJECT_DEEP_CONTEXT.md`

Deeper explanation of why the project exists and the real-world workflow problems behind it.

---

## Control layer

### `00_PROJECT_CANONICAL.md`

Canonical explanation of what the project is.

### `01_CURRENT_STATE.md`

What is currently true about the project.

### `02_CURRENT_TASK.md`

What the current active development phase/task is.

### `03_WORKING_RULES.md`

Rules for how the project is worked on.

### `04_SESSION_HANDOFF.md`

Recent session continuity and current momentum.

### `05_PROJECT_REFERENCE.md`

Reference/history/context file for understanding naming evolution and supporting structure.

---

## Key live code

### `app_dno_rules.py`

Current DNO rulepack definitions.

### `app_qa_engine.py`

Current QA logic/check execution.

### `app_routes_api_intake.py`

Current intake/schema normalisation logic.

---

## Key tests

### `test_qa_engine.py`

Tests covering QA logic and rule behaviour.

### `test_api_intake.py`

Tests covering intake/schema normalisation behaviour.

---

## Optional setup / workflow files

### `.editorconfig`

Repo-level formatting defaults.

### `.claude_settings.json`

Project Claude Code settings.

### `ship-step.md`

Reusable Claude Code workflow command.

---

## Important note

This pack is intended to reflect the **live, current project state**.

It intentionally excludes:

- archive material
- quarantined files
- old synthesis packs
- large irrelevant repo contents
- caches / uploads / virtual environments

The goal is to give the reviewing AI the minimum complete current truth without unnecessary noise.
