# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Repository Overview

This is a newly initialized repository. The CLAUDE.md will be updated as the codebase grows to reflect the current structure, conventions, and workflows.

- **Remote**: `Kazukun11/claude`
- **Primary development branch pattern**: `claude/<description>-<id>`

---

## Git Workflow

### Branch Naming

- Feature/task branches must follow the pattern: `claude/<short-description>-<session-id>`
- Never push directly to `main` or `master` without explicit permission.

### Committing

```bash
# Stage specific files — avoid `git add -A` to prevent accidental inclusion of secrets
git add <file1> <file2>

# Write clear, imperative commit messages
git commit -m "Add authentication module with JWT support"
```

### Pushing

Always push with the `-u` flag to set upstream tracking:

```bash
git push -u origin <branch-name>
```

Retry up to 4 times on network failure using exponential backoff (2 s → 4 s → 8 s → 16 s).

### Pull Requests

- Keep PR titles under 70 characters.
- PR body should include a **Summary** section and a **Test plan** checklist.
- Never force-push to shared branches without explicit approval.

---

## Development Conventions (defaults — update as the stack is established)

### General

- Prefer editing existing files over creating new ones.
- Do not add features, refactors, or "improvements" beyond what is explicitly requested.
- Do not add comments or docstrings to code you did not change.
- Only validate at system boundaries (user input, external APIs); trust internal framework guarantees.
- Avoid premature abstractions — three similar lines of code beats a helper used once.

### Security

- Never commit secrets, credentials, or `.env` files.
- Validate and sanitize all user-supplied input at system entry points.
- Avoid command injection, SQL injection, XSS, and other OWASP Top 10 vulnerabilities.

### Error Handling

- Do not add error handling for scenarios that cannot realistically occur.
- Handle errors at the appropriate boundary; let unexpected errors propagate so they surface clearly.

---

## AI Assistant Instructions

1. **Read before modifying.** Always read a file before editing it.
2. **Minimal changes.** Only modify what is necessary to satisfy the task.
3. **No backwards-compatibility shims.** If code is unused, delete it outright.
4. **Confirm before destructive actions.** Actions such as `git reset --hard`, `git push --force`, dropping tables, or deleting files require explicit user confirmation.
5. **Do not retry failing commands blindly.** Diagnose the root cause; consider an alternative approach.
6. **Update this file** whenever the project's stack, scripts, or conventions change significantly.

---

## Updating This File

As the project evolves, keep CLAUDE.md current by updating:

- **Project overview** — what the project does, its tech stack, key directories.
- **Setup instructions** — how to install dependencies and run the project locally.
- **Build / test / lint commands** — exact commands an assistant can run.
- **Architecture notes** — important design decisions and patterns in use.
- **Known pitfalls** — gotchas that trip up contributors or AI assistants.
