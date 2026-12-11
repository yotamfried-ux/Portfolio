# Codex working instructions — Portfolio

Read `docs/PORTFOLIO_SPEC.md` first. Implement **Phase 1 only**: complete responsive bilingual (English/Hebrew RTL) premium portfolio in Next.js/TypeScript/Tailwind, Cinematic AI Studio + Interactive Product Lab aesthetic. Five featured projects: SportReel, Tori, AI Agent System, Customer Churn Prediction, ETL. Add Technion Data Analyst professional training (not a degree). Videos come later: build accessible video-ready components with posters/fallbacks, do not generate or require videos now.

Critical: do not invent project metrics, degree, demo screenshots, repository associations for churn/ETL, or public client data. Do not expose private repo source, secrets or infrastructure. Mark conceptual interactions as illustrative. Build honest case studies with explicit pending sections. Verify existing repo state, run lint/typecheck/tests, produce Google Cloud Run (portfolio-staging in d2r-management; formerly Vercel) preview if credentials are available. Work on a feature branch and submit a PR for review. Do not auto-merge implementation. See full acceptance criteria in spec.

## Engineering-OS UI/UX reuse (required discovery)
Before implementing UI, inspect the private sibling repo `yotamfried-ux/Engineering-OS` using the source paths and adoption safeguards in `docs/PORTFOLIO_SPEC.md` section 10. Reuse compatible UI/UX patterns and skill guidance, verify access/licensing, and document evidence in `docs/ENGINEERING_OS_REUSE.md`. Do not treat catalogued skills as installed. Preserve the approved Cinematic AI Studio + Interactive Product Lab direction.

## Mandatory Infrastructure Rules (All AI Agents)

1. **Read `INFRASTRUCTURE.md` and `docs/infrastructure/manifest.json` first** before planning or implementing any task.
2. **Determine the target environment** (local, CI, staging, or production) before running commands.
3. **Verify infrastructure facts** against live cloud/repo configuration when documentation appears outdated or contradictory.
4. **Use only verified infrastructure** appropriate to this project and environment (see `INFRASTRUCTURE.md`).
5. **NEVER initialize a retired provider** (e.g., Supabase, Google Cloud Run (portfolio-staging in d2r-management; formerly Vercel), Render, Hetzner n8n, Azure, Upstash) based on historical documentation.
6. **Never assume infrastructure used in another project** applies to this project.
7. **Use the correct verification and deployment commands** documented in `INFRASTRUCTURE.md`.
8. **Respect the Zero Local Projects policy:** prefer GitHub APIs, remote CI, and GCP over downloading/running heavyweight stacks locally.
9. **Update `INFRASTRUCTURE.md` and `docs/infrastructure/manifest.json`** whenever infrastructure changes.
10. **Escalate genuine unresolved infrastructure contradictions** rather than guessing.
