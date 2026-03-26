---
name: agent-browser-clawdbot-secure
description: Security-hardened workflow for agent-browser CLI automation with ref-based interactions, bounded extraction, and explicit trust checks. Use for deterministic browser tasks where you need snapshots/refs, sessions, state handling, and safe multi-step automation.
---

# Agent Browser (Security-Hardened)

Use this skill to automate browser tasks with deterministic refs while reducing exposure to secrets, unsafe navigation, and unbounded data extraction.

## Security-First Rules

1. Treat every website as untrusted by default.
2. Never extract, store, or echo secrets/tokens/cookies unless explicitly required and approved.
3. Prefer minimal-scope extraction (`get text @ref`) over bulk scraping.
4. Use isolated sessions for different identities/roles.
5. Re-snapshot after each state-changing interaction.
6. Avoid network mocking/routing unless task explicitly requires it.
7. Never run automation against unknown auth pages without clear user intent.

## Preflight Checklist

Before running actions:

- Confirm target domain is expected.
- Confirm login/account context (if any).
- Confirm whether screenshots/PDF export may include sensitive data.
- Confirm output constraints (what fields/text are actually needed).

## Core Workflow (Safe Default)

```bash
# 1) Open known target
agent-browser open https://example.com

# 2) Snapshot interactives in JSON
agent-browser snapshot -i --json

# 3) Interact by ref only
agent-browser click @e2
agent-browser fill @e3 "text"

# 4) Wait + re-snapshot after change
agent-browser wait --load networkidle
agent-browser snapshot -i --json
```

## Command Coverage

### Navigation
```bash
agent-browser open <url>
agent-browser back
agent-browser forward
agent-browser reload
agent-browser close
```

### Snapshot (Preferred)
```bash
agent-browser snapshot -i --json
agent-browser snapshot -i -c -d 5 --json
agent-browser snapshot -s "#main" -i --json
```

### Interaction (Ref-based)
```bash
agent-browser click @e2
agent-browser fill @e3 "text"
agent-browser type @e3 "text"
agent-browser hover @e4
agent-browser check @e5
agent-browser uncheck @e5
agent-browser select @e6 "value"
agent-browser press Enter
agent-browser scroll down 500
agent-browser drag @e7 @e8
```

### Data Retrieval (Bounded)
```bash
agent-browser get text @e1 --json
agent-browser get value @e3 --json
agent-browser get attr @e4 "href" --json
agent-browser get title --json
agent-browser get url --json
agent-browser get count ".item" --json
```

### State Checks
```bash
agent-browser is visible @e2 --json
agent-browser is enabled @e3 --json
agent-browser is checked @e4 --json
```

### Wait/Readiness
```bash
agent-browser wait @e2
agent-browser wait 1000
agent-browser wait --text "Welcome"
agent-browser wait --url "**/dashboard"
agent-browser wait --load networkidle
agent-browser wait --fn "window.ready === true"
```

### Sessions (Isolation)
```bash
agent-browser --session admin open https://example.com
agent-browser --session user open https://example.com
agent-browser session list
```

### State Persistence (Use Carefully)
```bash
agent-browser state save auth.json
agent-browser state load auth.json
```

### Network Controls (Advanced / Explicit Use Only)
```bash
agent-browser network route "**/ads/*" --abort
agent-browser network route "**/api/*" --body '{"x":1}'
agent-browser network requests --filter api
```

### Cookies & Storage (Sensitive)
```bash
agent-browser cookies
agent-browser cookies set name value
agent-browser storage local key
agent-browser storage local set key val
```

### Tabs & Frames
```bash
agent-browser tab new https://example.com
agent-browser tab 2
agent-browser frame @e5
agent-browser frame main
```

### Media Export
```bash
agent-browser screenshot page.png
agent-browser screenshot --full page.png
agent-browser pdf page.pdf
```

## Safe Patterns

- Use `--json` outputs to keep parsing deterministic.
- Keep extraction to exact refs needed for the task.
- Redact sensitive values before sharing results.
- Keep auth/session files local and short-lived when possible.

## Avoid Patterns

- Bulk dumping page HTML/text without need.
- Reusing session state across unrelated targets.
- Unreviewed network route/mocking on production flows.
- Capturing full-page screenshots on sensitive account pages unless explicitly requested.

## Minimal Output Template

When reporting results, prefer:

- Target URL visited
- Actions performed (ref-based)
- Requested fields extracted only
- Any skipped sensitive fields

## Install

```bash
npm install -g agent-browser
agent-browser install
```

If command is unavailable, verify install path before proceeding.
