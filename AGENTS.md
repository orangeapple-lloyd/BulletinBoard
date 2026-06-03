# Project Notes for Agents

## Product Direction

This project is a simple bulletin-board teaching demo. Keep the implementation
easy to explain: React + Vite in `frontend/`, Google Apps Script + Google
Sheets in `backend/`, and small API behavior that maps cleanly to the classroom
workflow.

## Verification

For repo-specific tool-output review after commands, builds, Apps Script
changes, deployment steps, browser checks, or file edits, consult
`docs/codex-tool-output-review.md`. This document is the local replacement for
hard-coded global PostToolUse rules and should stay in sync with this repo's
actual verification workflow.

## Git Hygiene

- Run `git status --short` before staging.
- Stage only intentional files.
- Do not commit `.clasp.json`, credentials, deployment secrets, local auth
  files, generated builds, or private sheet IDs.
- Commit and push task-owned changes when the working state is complete enough
  to preserve.
