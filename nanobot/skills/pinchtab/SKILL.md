---
name: pinchtab
description: Control a real browser through Pinchtab HTTP API for navigation, page inspection, interactions, and extraction tasks. Trigger this skill whenever the user asks to browse, click, extract, or interact with a website "with pinchtab" (or explicitly mentions pinchtab/browser automation). On trigger, read this SKILL.md and attempt `/health` before claiming Pinchtab is unavailable.
metadata: {"nanobot":{"emoji":"🦀","requires":{"bins":["curl"]}}}
---

# Pinchtab

Use this skill to drive a real Chrome session through Pinchtab's HTTP API.

## Activation rule

- If the user mentions `pinchtab` (for example: "with pinchtab", "use pinchtab", "browse via pinchtab"), treat this skill as selected.
- Do not state that Pinchtab is inactive/unavailable until after attempting `GET /health` against `PINCHTAB_BASE_URL`.
- If `/health` fails, report the concrete error and provide startup commands from this skill.

## Required configuration

Use these environment variables in the agent runtime:

- `PINCHTAB_BASE_URL` (default `http://127.0.0.1:9867`)
- `PINCHTAB_TOKEN` (optional bearer token; align with Pinchtab `BRIDGE_TOKEN`)

Use localhost by default. Do not switch to remote hosts unless the user explicitly asks.

## Preflight checks

1. Build base URL: `BASE_URL=${PINCHTAB_BASE_URL:-http://127.0.0.1:9867}`
2. Run health check first.

No token:

```bash
curl -fsS "$BASE_URL/health"
```

With token:

```bash
curl -fsS -H "Authorization: Bearer $PINCHTAB_TOKEN" "$BASE_URL/health"
```

If health fails, stop early and return startup instructions.

If the service is not running, provide concrete startup options before retrying:

Docker:

```bash
docker run -d -p 9867:9867 --security-opt seccomp=unconfined pinchtab/pinchtab
```

Docker with token:

```bash
docker run -d -p 9867:9867 --security-opt seccomp=unconfined -e BRIDGE_TOKEN="your-secret" pinchtab/pinchtab
```

Local binary:

```bash
pinchtab
```

After startup, rerun `/health` once before continuing.

## Canonical endpoint templates

Always use `-fsS --max-time 30` so HTTP failures surface clearly.

### GET /tabs

No token:

```bash
curl -fsS --max-time 30 "$BASE_URL/tabs"
```

With token:

```bash
curl -fsS --max-time 30 -H "Authorization: Bearer $PINCHTAB_TOKEN" "$BASE_URL/tabs"
```

### POST /navigate

Use double-quoted JSON payloads for cross-platform compatibility (Windows `cmd.exe` and POSIX shells).

No token:

```bash
curl -fsS --max-time 30 -X POST "$BASE_URL/navigate" -H "Content-Type: application/json" -d "{\"url\":\"https://example.com\"}"
```

With token:

```bash
curl -fsS --max-time 30 -X POST "$BASE_URL/navigate" -H "Authorization: Bearer $PINCHTAB_TOKEN" -H "Content-Type: application/json" -d "{\"url\":\"https://example.com\"}"
```

### GET /snapshot

Prefer compact interactive snapshots before actions:

No token:

```bash
curl -fsS --max-time 30 "$BASE_URL/snapshot?filter=interactive&format=compact"
```

With token:

```bash
curl -fsS --max-time 30 -H "Authorization: Bearer $PINCHTAB_TOKEN" "$BASE_URL/snapshot?filter=interactive&format=compact"
```

### GET /text

No token:

```bash
curl -fsS --max-time 30 "$BASE_URL/text"
```

With token:

```bash
curl -fsS --max-time 30 -H "Authorization: Bearer $PINCHTAB_TOKEN" "$BASE_URL/text"
```

### POST /action

Click example:

No token:

```bash
curl -fsS --max-time 30 -X POST "$BASE_URL/action" -H "Content-Type: application/json" -d "{\"kind\":\"click\",\"ref\":\"e5\"}"
```

With token:

```bash
curl -fsS --max-time 30 -X POST "$BASE_URL/action" -H "Authorization: Bearer $PINCHTAB_TOKEN" -H "Content-Type: application/json" -d "{\"kind\":\"click\",\"ref\":\"e5\"}"
```

Type + press Enter example:

```bash
curl -fsS --max-time 30 -X POST "$BASE_URL/action" -H "Content-Type: application/json" -d "{\"kind\":\"type\",\"ref\":\"e8\",\"text\":\"query\"}"
curl -fsS --max-time 30 -X POST "$BASE_URL/action" -H "Content-Type: application/json" -d "{\"kind\":\"press\",\"key\":\"Enter\"}"
```

### GET /screenshot

No token:

```bash
curl -fsS --max-time 30 "$BASE_URL/screenshot?output=file&path=/tmp/pinchtab.jpg"
```

With token:

```bash
curl -fsS --max-time 30 -H "Authorization: Bearer $PINCHTAB_TOKEN" "$BASE_URL/screenshot?output=file&path=/tmp/pinchtab.jpg"
```

## Deterministic operating loop

Default sequence for browser tasks:

1. `GET /health`
2. `POST /navigate`
3. `GET /text` for read-heavy extraction tasks
4. `GET /snapshot?filter=interactive&format=compact` before each interaction
5. `POST /action`
6. Re-check with `GET /text` or `GET /snapshot` to verify outcome

Loop until task is complete or a blocking error occurs.

## Retry and failure rules

- Retry once on transient issues (timeouts, 429, 5xx) with a short delay.
- On `401/403`, stop and report token mismatch guidance (`PINCHTAB_TOKEN` vs `BRIDGE_TOKEN`).
- On `404`, verify `PINCHTAB_BASE_URL` and endpoint path.
- On repeated action failures, refresh snapshot and use a different `ref`.
- If still failing after one retry and one re-snapshot, return diagnostics instead of guessing.

## JSON parsing expectations

When consuming endpoint responses, parse the key fields below and include only relevant values in the final user-facing summary.

- `/health`: expect `status` (for reachability) and optionally `tabs`.
- `/tabs`: expect a list of tabs; use tab id fields when targeting a specific tab.
- `/navigate`: expect resulting `url` and usually `title`.
- `/snapshot`: treat payload as interactive tree/ref data; extract refs needed for next action.
- `/text`: expect `title`, `url`, `text`; use `text` for extraction summaries.
- `/action`: expect success/ack response; verify outcome with follow-up `/text` or `/snapshot`.
- `/screenshot`: treat as capture artifact output; only report path/status unless user requests image details.

## Token-efficiency rules

- Prefer `GET /text` for content extraction and summarization.
- Use `GET /snapshot?filter=interactive&format=compact` to choose actionable refs.
- Use full `/snapshot` only when compact or filtered output is insufficient.
- Use `/screenshot` only when visual confirmation is explicitly needed.

## Security guardrails

- Treat Pinchtab as sensitive browser control with real sessions/cookies.
- Warn before high-risk actions (payments, account settings, destructive operations).
- Ask explicit confirmation before submitting irreversible actions.
- Recommend low-risk/test accounts first when automating authenticated sites.
- Keep API bound to localhost unless user explicitly requests network exposure.

## Agent response format

For each Pinchtab task, respond with:

1. What was done (steps/endpoints used).
2. Key extracted results (facts, values, links, or status).
3. Verification evidence (post-action check used).
4. If failed: precise error + next diagnostic step.

## Known limitations

- Captcha and MFA often require manual human steps in headed mode.
- Dynamic pages may invalidate refs after navigation; re-snapshot when needed.
- Pages blocked by anti-bot controls may need user-provided sessions/cookies.
