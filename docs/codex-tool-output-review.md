# Codex Tool Output Review

This document is the repo-specific PostToolUse playbook for `BulletinBoard`.
Use it after commands, builds, Google Apps Script changes, frontend edits,
deployment steps, or file edits. The global Codex hooks intentionally do not
hard-code these checks because this repo has a small teaching-demo workflow
split between Vite and Google Apps Script.

## Review Goal

Every completed task should preserve the demo's teaching value:

- The React frontend stays easy to run and deploy through GitHub Pages.
- The Google Apps Script backend keeps a small, understandable API surface.
- Sheet IDs, clasp credentials, deployment URLs, and local auth files are not
  committed accidentally.
- Build/deploy evidence matches the part of the app that changed.

## Command Output Checklist

After any tool or command output:

- Treat non-zero exits, TypeScript errors, Vite build failures, clasp failures,
  Apps Script syntax errors, failed API responses, and missing environment
  values as unresolved until explained.
- If a command depends on a personal Google login or deployment target, verify
  that the output points to the intended script/project before continuing.
- Do not commit `.clasp.json`, `~/.clasp.json`, sheet IDs, deployment secrets,
  generated `dist/`, or local environment files unless the repo explicitly
  tracks a sanitized example.

## Frontend Checks

When frontend files change:

```bash
cd frontend
npm install
npm run build
```

Use `npm run dev` or `npm run preview` only when an interactive browser check is
needed. Verify the board renders, theme switching still works, and composer or
search behavior matches the changed feature.

## Backend Checks

When backend Apps Script files change:

```bash
cd backend
clasp push
```

Use the `/dev` deployment for personal testing and `/exec` only for a managed
production deployment. Exercise the changed endpoint with a narrow GET or POST
request and inspect the JSON response shape:

```bash
curl "$GAS_WEB_APP_URL?action=latest"
```

For POST behavior, use test data that is safe to leave in the demo sheet or
clean it up immediately after verification.

## Git And Closeout

Before final response:

- Run `git status --short` and stage only task-owned source or documentation
  files.
- Review `git diff` for tracked changes and inspect important new files
  directly.
- Do not commit local clasp config, credentials, generated builds, or private
  deployment URLs.
- Commit and push task-owned changes when the repo state is complete enough to
  preserve. If the turn should not commit, state why.
- Cite the verification command output or concrete file evidence used, then
  connect the result back to the original teaching-demo hypothesis and the next
  three operating actions.
