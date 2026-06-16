# outskill-claude-expert

> One master Claude Code skill that replaces 11 individual skills. Activate it on any project and get senior-engineer-level architecture, routing, security, database, financial accuracy, and production guardrails — all in one.

## What It Does

This skill synthesizes the best of every skill and hard-won lesson from a production AI-driven investment app (Investogram). When active, Claude follows a strict multi-layer engineering standard that covers:

| Section | What you get |
|---------|-------------|
| **SOP** | Outskill Masterclass new-project setup (PRD → design → CLAUDE.md → memory → execute) |
| **Model Routing** | Zero-cost RoutingMagic: which model for which task, `ask` alias, free vs paid tiers |
| **Project Health** | vibe-check Checkup Mode: red flag detection, plain-language reports, fix-one-thing-at-a-time |
| **Security Gate** | OWASP-based: what to always flag, what to investigate first, project-specific CORS/auth rules |
| **Database Gate** | Supabase/Postgres: RLS-first, index patterns, JSON concurrency locks, connection pooling |
| **Financial Accuracy** | Anti-hallucination: deterministic Python decides verdicts, LLM only narrates, `enforce_floor()` is mandatory |
| **Production Guardrails** | 57+ Investogram lessons: Next.js pitfalls, Render 512MB RAM, deploy checklist, env var rules |
| **Design & Copy** | Vercel UI guidelines + conversion copywriting principles |
| **QA Gate** | Test type discipline, P0 release blockers, live-URL smoke test requirement |

## Installation

This skill is stored at `~/.claude/skills/outskill-claude-expert/SKILL.md`. Claude Code loads it automatically when the skill name is matched.

To install in a new project, copy the skill directory or symlink it:

```bash
# Global (all projects)
cp -r ~/.claude/skills/outskill-claude-expert ~/.claude/skills/

# Project-local
cp -r ~/.claude/skills/outskill-claude-expert .agents/skills/
```

## Usage

The skill auto-activates on any of these triggers:
- Starting a new project
- Asking which model to use (`/route`)
- Requesting a codebase health check
- Running a security or OWASP review
- Writing SQL or Supabase queries
- Working with financial data or stock scoring
- Any Next.js / FastAPI / Supabase / Render deployment task

## Sources Synthesized

- [Outskill Masterclass](https://outskill.com) — PRD/SOP framework
- [RoutingMagic](https://github.com/prakharmishra2026/RoutingMagic) — zero-cost LLM routing
- [vibe-check](https://github.com/TexasBedouin/vibe-check) v1.8.0 — project health checkup
- [security-review](https://github.com/anthropics/claude-code-skills) — OWASP systematic audit
- [supabase-postgres-best-practices](https://supabase.com/docs) — Postgres optimization
- [screener-ipo-analyzer](./screener-ipo-analyzer) — financial anti-hallucination pipeline
- Investogram LESSONS.md — 57+ production lessons from a live Indian stock advisory app

## Key Principles

1. **LLM is a writer, not a judge** — for financial verdicts, deterministic Python decides, LLM narrates
2. **Never trust frontend for security decisions** — all filters enforced on backend
3. **Production smoke tests run against the live URL** — a green build proves nothing about deployment
4. **Free models first, native Claude for final review** — cost discipline with quality gate
5. **`/save` at session end** — updates all 4 state files in one command

---

MIT License — built from open-source skills + Investogram institutional knowledge.
