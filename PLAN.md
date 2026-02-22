# Pinchtab Built-in Skill Integration Plan

## Goal

Integrate [pinchtab/pinchtab](https://github.com/pinchtab/pinchtab) as a **built-in nanobot skill** so nanobot can operate a real browser through Pinchtab's HTTP API without introducing a new core tool module.

## Success Criteria

1. Pinchtab is available as a bundled skill (`nanobot/skills/pinchtab/SKILL.md`).
2. Nanobot can perform end-to-end browser tasks via the skill (navigate, inspect, act, extract).
3. Setup is simple and documented for local binary and Docker.
4. Defaults are secure enough for local use and clearly warn about session/cookie risks.

## Integration Strategy (Skill-First)

Use nanobot's existing built-in capabilities (`exec`, `web_fetch`, `read_file`, `write_file`) and add a dedicated Pinchtab skill that:
- starts/checks Pinchtab when needed,
- calls Pinchtab endpoints via `curl` (through `exec`),
- teaches a deterministic operation loop (snapshot/text -> action -> verify),
- enforces safe practices (localhost, token, explicit confirmation for risky actions).

Why this path:
- Matches your requirement to ship it as a built-in skill.
- Avoids expanding core tool surface right now.
- Fastest path to usable browser automation with low code churn.

## Scope (v1)

- Add a bundled skill: `nanobot/skills/pinchtab/SKILL.md`.
- Skill supports these Pinchtab endpoints: `/health`, `/tabs`, `/navigate`, `/snapshot`, `/text`, `/action`, `/screenshot`.
- Skill uses environment-based config:
  - `PINCHTAB_BASE_URL` (default `http://127.0.0.1:9867`)
  - `PINCHTAB_TOKEN` (optional bearer token)
- Add docs showing how users set env vars and run Pinchtab.

Out of scope for v1:
- New `nanobot/agent/tools/browser.py` built-in tools.
- Dashboard orchestrator lifecycle APIs (`/start/{id}`, `/stop/{id}`).
- New CLI subcommands specifically for Pinchtab.

## Implementation Plan

### Phase 1: Built-in Skill Authoring

1. Create `nanobot/skills/pinchtab/SKILL.md`.
2. Include:
   - purpose and capabilities,
   - required env vars,
   - startup checks (`/health`),
   - canonical command templates for each endpoint,
   - robust action loop and retry rules,
   - security guardrails.
3. Define standard output behavior for agent responses:
   - summarize what was done,
   - include key extracted results,
   - report failures with next-step diagnostics.

### Phase 2: Execution Pattern in Skill

1. Standardize endpoint wrappers in skill instructions (via `exec` + `curl`):
   - authenticated and unauthenticated variants,
   - timeout and error handling strategy,
   - JSON parsing expectations.
2. Add recommended operating sequence:
   - `health` -> `navigate` -> `snapshot/text` -> `action` -> re-check.
3. Add token-efficiency guidance:
   - prefer `/text` for read-heavy tasks,
   - use `/snapshot?filter=interactive&format=compact` before actions.

### Phase 3: Documentation Updates

1. Update `README.md`:
   - add "Pinchtab Built-in Skill" section,
   - show Docker/local startup examples,
   - show env var setup examples,
   - include a quick smoke-test prompt users can send to nanobot.
2. Update `nanobot/skills/README.md` to list the new skill and intended usage.

### Phase 4: Validation

1. Manual smoke tests:
   - Pinchtab reachable + unreachable cases,
   - token protected + open endpoint cases,
   - basic browse-and-extract flow.
2. Add lightweight tests (where feasible) for skill loading/discovery and docs links.
3. Record known limitations in skill doc (e.g., captcha/manual login constraints).

## Example v1 User Flow

1. User starts Pinchtab:
   - `docker run -d -p 9867:9867 --security-opt seccomp=unconfined pinchtab/pinchtab`
2. User sets env vars before running nanobot:
   - `PINCHTAB_BASE_URL=http://127.0.0.1:9867`
   - `PINCHTAB_TOKEN=...` (if Pinchtab uses `BRIDGE_TOKEN`)
3. User asks: "Use Pinchtab skill to open site X and collect Y."
4. Skill-driven flow runs:
   - health check -> navigate -> snapshot/text -> action loop -> final structured result.

## Risks and Mitigations

- Pinchtab not running -> skill performs early `/health` and returns startup instructions.
- Auth mismatch -> skill reports 401 and prompts token alignment.
- Token bloat from snapshots -> skill defaults to `/text` or filtered compact snapshots.
- Sensitive account misuse -> skill mandates caution language and recommends low-risk accounts first.

## Rough Delivery Breakdown

1. Day 1: Create built-in Pinchtab skill with full operational playbook.
2. Day 2: Update README + skills docs + smoke test flows.
3. Day 3: Validation polish and follow-up fixes from manual test results.
