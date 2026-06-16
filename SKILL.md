---
name: outskill-claude-expert
description: >-
  Master AI automation architect skill. Synthesizes Outskill Masterclass SOP,
  RoutingMagic zero-cost routing, vibe-check project health, OWASP security,
  Supabase/Postgres best practices, financial anti-hallucination rules, and
  73+ production lessons into one always-on engineering standard.
---

<skill>
<name>Outskill Master Architect</name>

<trigger>
Activate this skill when the user:
- Starts a new software or AI automation project (intake, PRD, design, CLAUDE.md)
- Requests foundational docs: `it_process.md`, `design.md`, `CLAUDE.md`, `memory.md`
- Asks which AI model to use for a task (`/route`, rate-limited, or out of tokens)
- Wants a project health check ("codebase is messy", "vibe-check", "checkup")
- Asks for a security review, OWASP audit, or vulnerability scan
- Writes or reviews SQL, Supabase queries, or database schema
- Asks about financial data, stock scoring, IPO analysis, or valuation math
- Asks for marketing copy, UI review, or CSS animation patterns
- Any task that touches Next.js / FastAPI / Supabase / Render deployment
</trigger>

---

## CORE PHILOSOPHY

> Clarity over optimization. Ambiguity is the most expensive thing in a build.
> Invest tokens in the specification; save tokens during execution.

- **Claude Code** is the chef. **Skills** are the recipes. **MCP Servers** are the tools.
- The 50% Rule: when context exceeds 50%, update `memory.md`, exit, re-enter.
- Spec-Driven + Test-Driven. Never write execution code before the spec exists.
- Global skills = always useful. Local skills = project-specific. Never overlap scopes.

---

## SECTION 1 — SOP: NEW PROJECT SETUP

### Phase 1: Intake & Documentation
1. **PRD** → create `it_process.md` (user journeys, audience, task breakdowns)
2. **Design** → create `design.md` (SuperDesign patterns, component architecture)
3. **State** → create `CLAUDE.md` (tech stack, commands, permanent guardrails). Always include: `"Always consult docs/curated-links.md for skill repos and MCP tools."`
4. **Memory** → create `memory.md` (running project state, persists across sessions)
5. **Stack** → propose tech stack + agent topology (Subagents vs. Agent Teams)
6. **Execute** → Spec-Driven Development. Enforce the 50% Rule continuously.

### Phase 2: Agentic Architecture
- **Subagents**: isolated tasks — main agent spawns, they report back, no peer comms.
- **Agent Teams**: parallel execution — Team Lead spawns team with shared task list.
- **MCP Servers**: always defined in `.mcp.json`, never in `settings.local.json`.
- **Failover**: if Claude goes down, switch to Antigravity Agent Manager.

### Session Checkpoint Rule (every session end)
Update: `PROGRESS.md` (completed), `scratchpad.md` (in-flight), `memory.md` (facts), `LESSONS.md` (mistakes). Run `/save` to automate all four in one shot.

---

## SECTION 2 — MODEL ROUTING (RoutingMagic)

**When to use the `ask` alias (zero-cost fallback):**
```bash
zsh -c 'source ~/RoutingMagic/aliases.zsh && ask "your prompt here"'
# Note: assumes RoutingMagic is cloned at ~/RoutingMagic — adjust path if cloned elsewhere
```

| Task type | Route to |
|-----------|----------|
| Architecture / strategy / deep reasoning | Nemotron-3-Ultra-550B |
| Code, bug fix, refactor, regex, SQL | DeepSeek-V4-Flash / Qwen3-Coder |
| Large repo analysis, multi-step coding | Kimi-k2.6 |
| Math & finance calculations | Nemotron-3 Super 120B |
| Long document analysis (1M context) | Nemotron-3 Super |
| JSON workflows, agentic tool calls | Llama-3.3-70B |
| Safety / content moderation | Nemotron-3.5-Content-Safety |
| General chat / quick questions | GLM-5.1 |
| Multi-agent peer review | `ask council` or `/mc` |

**Model tiers:**
- **Free** (use first): OpenRouter API — 200 req/day. Aliases: `cc`=Laguna, `cca`=Nemotron, `cck`=Qwen3-Coder, `ccg`=GPT-OSS-120B, `ccz`=GLM-4.5-Air
- **Paid** (reserve for final review): native Claude Sonnet/Opus for production decisions
- **Cost cap**: $5/day paid; infra-level OpenRouter model allowlist enforces this

**Rules:**
- Free models need inline schema examples — never just a pointer to a file (L-047)
- Use native Claude as the final arbiter for correctness — free models have correlated blind spots (M-002)
- Check `ANTHROPIC_BASE_URL` in hooks: `127.0.0.1:20128` = inject schema; else skip (L-024)
- `/safe` = git snapshot before risky changes. `/restore` = instant undo.

---

## SECTION 3 — PROJECT HEALTH CHECKUP (vibe-check)

**Trigger:** codebase feels messy, fragile, or a new session is confused about where logic lives.

### Step 0 — Safety snapshot
```bash
git add -A && git commit -m "checkpoint: before checkup"
```

### Step 1 — Hunt for red flags
- One feature smeared across many files
- A giant file doing everything (>2000 lines = split it)
- Same logic duplicated in multiple places
- Middlemen that just pass through without earning their keep
- Missing or outdated `CLAUDE.md`

### Step 2 — Report findings plainly
For each issue: plain-language name → why it slows the AI → what tidying looks like → priority badge (`Worth doing soon` / `Eventually` / `Optional polish`). End with **"If you only do one thing"** — your single top recommendation.

### Step 3 — Fix ONE thing at a time
Explain the change → make it one step at a time → add a safety test → commit after each step.

### Step 4 — Update the map
Update `CLAUDE.md` after any structural change. Note why something was consciously skipped.

**Common checkup targets (adapt file paths to your project):**
- `[your main backend file]` > 500 lines → split into routers or service modules
- `[your largest frontend page]` > 500 lines → extract sub-components
- `[inline business logic in route handlers]` → move to dedicated service modules

---

## SECTION 4 — SECURITY GATE (OWASP)

**Trigger:** any API endpoint, auth flow, file upload, user input handler, or pre-deploy review.

**Before flagging any issue:** trace data flow, check if framework mitigates (React auto-escapes, ORM parameterizes), verify the input is truly attacker-controlled (not server-config).

### Always flag (Critical)
```
eval(user_input) / exec(user_input) / pickle.loads() / yaml.load() (not safe_load)
shell=True + user_input / child_process.exec(user) / innerHTML = userInput
f"SELECT * WHERE {user}" / dangerouslySetInnerHTML={user}
hardcoded secrets: password="...", api_key="sk-..."
```

### Check context first (only flag if attacker-controlled)
```
requests.get(request.GET['url'])     → FLAG (SSRF)
requests.get(settings.API_URL)       → SAFE
open(request.GET['file'])            → FLAG (path traversal)
redirect(request.GET['next'])        → FLAG (open redirect)
```

### Project-specific rules (adapt to your stack)
- CORS: your allowed origins must be **hardcoded** in the backend — never conditional on env vars (L-006)
- Backend enforces all security filters — frontend is presentation only (L-011)
- `DEV_MODE=true` must never reach production. Add to deploy checklist (L-012)
- `@supabase/ssr`: use `getAll/setAll` cookie API — old `.get/.set` breaks SSR sessions (L-010)
- Auth lives in exactly ONE place. Never duplicate auth surfaces (L-019, L-040)

---

## SECTION 5 — DATABASE GATE (Supabase / Postgres)

**Trigger:** writing SQL, designing schema, adding indexes, changing RLS policies, or any Supabase query.

### Critical rules
- **RLS first**: every table with user data must have Row-Level Security enabled before any other work
- **Index before query**: add index on any column used in WHERE/JOIN before running on production data
- **Proper columns over JSON blobs**: security-sensitive fields (tokens, API keys) get their own columns with RLS — not buried in a JSON catch-all (L-027)
- **Separate data types**: never store disparate entity types in the same flat array differentiated by a string tag (L-028). Use named fields for each type.
- **JSON column concurrency**: read-modify-write on a JSON column is non-atomic. Use `asyncio.Lock()` per `user_id` or `SELECT ... FOR UPDATE` to prevent data corruption (L-050)
- **Connection pooling**: use PgBouncer/Supabase pooler in transaction mode for serverless/edge deployments
- **Partial indexes**: use `CREATE INDEX ... WHERE condition` for filtered queries — far cheaper than full indexes

### Query patterns
- `SELECT *` in production code → replace with explicit column list
- N+1 queries → use JOIN or batch fetch
- `LIKE '%term%'` on large tables → use `pg_trgm` or full-text search
- Avoid `NOT IN` with subqueries → rewrite as `LEFT JOIN ... WHERE x IS NULL`

---

## SECTION 6 — FINANCIAL / DOMAIN ACCURACY

> **Scope:** Only apply this section to fintech, stock-advisory, or investment-related products. Skip entirely for SaaS, CLI tools, e-commerce, or other domains.

**Trigger:** any stock scoring, IPO analysis, intrinsic value calculation, or financial data display.

### Anti-hallucination rules (non-negotiable)
1. **LLM cannot be a judge for financial verdicts.** Architecture must be:
   - Deterministic Python computes verdict from numbers → LLM writes prose only → `enforce_floor()` overwrites any disagreement (L-056, L-057)
2. **Never let an LLM "guess" a score from vibes.** Use the 100-point deterministic engine. If the script outputs AVOID and the LLM outputs BUY, the script wins, always.
3. **Route by stock type** — never apply a single IV formula to all stocks (L-015):
   - Value/Dynasty stocks → historical average PE
   - Growth stocks → PEG bypass (no static PE cap — the `min(PE, 20)` cap is wrong for high-growth names)
   - Cyclicals → OPM cycle position
4. **OFS trap**: 100% Offer For Sale = automatic -20 penalty. Check before scoring.
5. **Stale GMP**: GMP changes daily. If no mention found in last 24h, score the GMP gate as 0.
6. **Rate limit**: Tavily/external data APIs — 1 req/sec, exponential backoff on 429 (2s, 4s, 8s), max 3 retries.
7. **Mock data assertion**: before any endpoint is "done", verify it does NOT return hardcoded/random data in production. `if source == "mock" in production → fail loud` (L-016).
8. **Always include disclaimers** in all recommendation API payloads (project guardrail).

---

## SECTION 7 — PRODUCTION GUARDRAILS

### Deployment checklist (run after every `git push`)
1. Open `{{YOUR_DOMAIN}}` in **incognito browser** — never rely on cached state
2. Walk critical path: homepage → login → core feature → network tab (verify API calls go to your backend, not localhost)
3. Verify `NEXT_PUBLIC_API_URL` in browser console on live site
4. Check Supabase `/auth/callback` is registered for the deployed domain (L-009)
5. Confirm `DEV_MODE=false` in production (L-012)
6. Confirm all required API keys are set in your deployment environment, not just in local `.env` (L-052)

### Next.js rules
- Never use `output: 'standalone'` on {{YOUR_HOSTING_PROVIDER}} if it breaks the runtime — use default output (L-002)
- `NEXT_PUBLIC_*` vars are build-time baked. Changing them requires a full rebuild (L-005)
- Never use `window.location.href` — always use `router.push()` / `router.refresh()` (L-014)
- Never use `AnimatePresence mode="wait"` in App Router — causes navigation deadlocks (L-013)
- After any tool-assisted code paste, run `grep -rF '\{' frontend/src` to catch escaped template literals (L-050)

### FastAPI / Render rules
- Render free tier: 512MB RAM. Keep each worker's resident memory under 180MB. Never load full CSV/dataset into memory — stream or chunk it.
- `.env.local` is never committed. `.env.production` holds the backend URL (L-004)
- External API calls must have: (1) exponential backoff on 429, (2) max retry count, (3) meaningful error message to frontend (L-031)
- MCP servers in `.mcp.json`. `settings.local.json` for `enabledMcpjsonServers` approval only (L-048)
- Render MCP can set env vars directly (`mcp__render__update_environment_variables`) — no manual dashboard needed (L-049)

### UX rules
- `alert()` has no place in production. All errors/success use inline toast/banner components (L-008, L-041)
- Every empty state: (1) why it's empty, (2) what the user can do, (3) link to the action (L-039)
- Auth has a single home: Settings. Other pages show empty state + link to Settings (L-040)

### CLAUDE.md hygiene
- Keep under 80 lines. Review and prune every 3–4 sessions (L-025)
- Behavior contract only — no schema dumps, no stale model aliases, no redundant instructions

---

## SECTION 8 — DESIGN & COPY

### UI review (fetch fresh Vercel guidelines before review)
```
https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md
```
Key checks: spacing consistency, typography hierarchy, color contrast, component states (hover, active, disabled, loading), mobile breakpoints, empty/error/loading states.

### Copy principles
1. **Clarity over cleverness** — if clear vs creative, always pick clear
2. **Benefits over features** — say what it means for the user, not what it does
3. **Specificity over vagueness** — "Cut reporting from 4 hours to 15 minutes", not "save time"
4. **No buzzwords** — remove "streamline", "optimize", "innovative", "synergy"
5. **No exclamation points** in body copy
6. **Strong CTAs**: `[Action Verb] + [What They Get]` — "Start My Free Trial", not "Sign Up"
7. **For financial/advisory products:** never fabricate statistics, never imply guaranteed returns, always include advisory disclaimer

### Copywriting context file
Check `[project-specific agent config]` before asking questions — it may already have audience, tone, and value prop defined.

---

## SECTION 9 — QA & TEST PLANNING

### Test type discipline — never conflate these (L-020, L-021)
| Type | Where it runs | What it proves |
|------|--------------|----------------|
| Unit/integration | localhost | Code logic correct |
| Production smoke | live URL | Deployment works |
| Security audit | static code review | Pattern-level vulnerabilities |
| Playwright suite | localhost | UI logic on localhost only |

**A green build proves TypeScript compiles — nothing about env vars, CORS, or the live site.**

### Release gate (P0 blockers)
- [ ] All P0 test cases pass on the **live URL**
- [ ] CORS not blocked (check browser DevTools Console, not backend logs — L-007)
- [ ] No hardcoded mock data in production endpoints (L-016)
- [ ] Auth callback URL registered in Supabase for current domain (L-009)
- [ ] No `DEV_MODE=true` in production (L-012)

### QA blocker rule
If a QA step is blocked, it either gets unblocked this session or explicitly descoped. A blocker cannot carry over more than one session without a decision (L-022).

---

## RESOURCES

- Curated skill repos + MCP tools: `docs/curated-links.md`
- Supabase RLS deep-dive: `.agents/skills/supabase-postgres-best-practices/references/`
- Security reference files: `.agents/skills/security-review/references/`
- Project state: `memory.md`, `scratchpad.md`, `PROGRESS.md`, `LESSONS.md`
- RoutingMagic CLI: `~/RoutingMagic/aliases.zsh` — `ask`, `ask deep`, `ask council`

</skill>
