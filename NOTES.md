# NOTES — Project 3: Wire Claude into your stack

This file records what was set up for Project 3 and how each piece was checked.
The configuration details below were read directly from the files in this repository.

## 1. MCP server (Fetch)

- A project-scope Fetch MCP server is defined in `.mcp.json`.
- It runs through `uvx` with the package `mcp-server-fetch` (`"command": "uvx"`, `"args": ["mcp-server-fetch"]`).
- `.claude/settings.json` has a project permission that allows `mcp__fetch__fetch`, so Claude can use the tool without asking each time.
- The connection was confirmed, and the server was tested successfully by fetching the official Express routing documentation.

## 2. Skill: `create-api-route`

- Location: `.claude/skills/create-api-route/SKILL.md`.
- When to use it: creating a new Express API resource, adding a new route file, or adding or extending endpoint handlers in an existing resource. It is not meant for unrelated JavaScript work, general code reviews, or changes outside API routing.
- Conventions it enforces:
  - Inspect first: read the existing route, `server.js`, `db/store.js`, the matching test, `docs/api.md` and `CLAUDE.md`.
  - CommonJS (`require` / `module.exports`), `express.Router()`, one lowercase plural file per resource in `routes/`.
  - Register the router in `server.js` with `app.use('/<resource>', ...)`, keeping `express.json()` before the routers.
  - All data access goes through `db/store.js`; no state in route files.
  - Validate inline: `400` for bad input, `404` for a missing record, `201` for created, and errors as `{ "error": "message" }`.
  - Tests in `tests/<resource>.test.js` using `node:test` and Supertest, covering success, `400` and `404`.
  - Update `docs/api.md`, run `npm test` and `npm run lint`, and keep the change small (no dependency changes).
- Testing: the skill was **explicitly invoked** and tested. It was not shown to activate spontaneously on its own, and this file does not claim that it does.

## 3. Custom command: `/review-api`

- Location: `.claude/commands/review-api.md`.
- Process (read-only): read `CLAUDE.md` and the route files, then `db/store.js`, the tests and `docs/api.md`. Compare against the existing users API conventions (router usage, mounting, data access, validation and status codes, error format, test coverage, docs accuracy, no unrelated changes).
- Output is organised as: Findings by severity (Critical/High/Medium/Low), Missing tests, Documentation gaps, Recommended fixes.
- Safety rules in the file: no editing, creating, deleting, staging or committing; no automatic fixes; do not claim tests pass unless they were run.
- The command was tested.

## 4. Hook

- Defined in `.claude/settings.json`.
- Event: `PostToolUse`. Matcher: `Write|Edit`. Command: `npm run lint`.
- Verification: a controlled test file containing an undefined variable was written. The hook ran lint, and lint exited with code 1. That non-zero exit shows the hook executed.
- Cleanup: the test file was restored and then removed. The `routes/` folder currently holds only `health.js` and `users.js`.

## 5. Headless execution

The headless task was executed successfully using Claude Code's non-interactive print mode.

Command used:

```bash
claude -p "Review this Express API repository. Explain the purpose of server.js, routes/users.js, routes/health.js, db/store.js, tests/users.test.js, and docs/api.md. Identify the main architectural conventions and suggest three useful improvements. Do not modify, create, delete, stage, or commit any files. Do not run shell commands." --allowedTools "Read,Glob,Grep"
```

Restricted tools:
- Read
- Glob
- Grep

No Write, Edit, or Bash tools were allowed.

Results:
- Explained the responsibilities of all six requested files.
- Identified five architectural conventions: one router per resource, centralized data access, inline validation, JSON error responses, and exporting the app without automatically listening when imported.
- Suggested stronger input validation, centralized JSON error handling, and better test and documentation coverage.
- Identified that the in-memory store exposes its internal objects directly.

The task completed without modifying the repository.

## 6. Verification

- `npm ci` installed the dependencies.
- `npm run lint` completed successfully after the dependencies were installed. I re-ran it while writing this file and it exited 0.
- `git diff --check` completed without errors. I re-ran it while writing this file and it exited 0.
- The hook was verified using a deliberate lint error (see section 4).
- No secrets were added. The Fetch server config in `.mcp.json` has an empty `env`.
- `npm test` is not claimed here. It was not verified for this file.
