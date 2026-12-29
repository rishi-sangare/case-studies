# RefineCV · B2B CV-formatting SaaS

**Role:** sole engineer, working with the founder: product and marketing site (May – Sep 2026) · **My footprint:** 435 commits, 203 PRs authored, 188 of 213 PR merges

RefineCV turns any candidate CV (PDF, DOCX, scans) into an agency-branded document using LLM parsing, OCR and configurable templates, with teams, credits and billing. It's sold to recruitment agencies.

## Architecture
```mermaid
flowchart LR
  U[React 19 editor] --> API[FastAPI]
  API --> P[LLM + OCR parsing]
  API --> R[WeasyPrint / LibreOffice render]
  API --> DB[(Supabase Postgres + RLS)]
  CI[GitHub Actions] -->|tests → image → deploy → health check → auto-rollback| API
  API --> S[Slack alerts + LLM watchdog]
```

## Highlights
- **Security:** fixed an authorization flaw that a teammate found, where the API trusted a caller-supplied tenant ID at **63 call sites**. The tenant is now derived server-side from membership. Also revoked direct browser writes to billing tables, fixed owner-only RLS policies, hardened JWT/CORS/headers, and ran a pen-test style review with a numbered findings report.
- **Performance:** intermittent production 500s turned out to be **async event-loop starvation** from synchronous PDF rendering. Moved rendering to a serialized executor across all 5 call sites.
- **Observability:** an LLM-provider watchdog (`/health/llm` + Slack) that discovered the production fallback model had been silently dead.
- **Quality gates:** a parsing-faithfulness scorecard on every deploy, Playwright E2E (12 staging / 10 production smoke flows), and a manual QA run system (checklist → run sheet → Supabase + screenshots → Slack).
- **AI assistant:** tested **24 models on 61 scenarios (3,162 live turns)** for the CV-editing assistant and recommended one. It scored 0.982 on the scenarios both ran, and the model in use scored 0.907.
- **Product:** on-canvas WYSIWYG editing with rich text, CV import, cover pages, onboarding tour, OTP password reset, credit and billing fixes.

**Stack:** FastAPI · WeasyPrint · Jinja2 · React 19 · TypeScript · Vite · Zustand · TanStack Query · Tailwind · Astro · Supabase · Docker · Caddy · Cloudflare · GitHub Actions · Playwright · pytest
