# Project log & decision record

## 2026-07-20 — Phase 1

- **Repo creation blocked:** the GitHub App token in this session cannot create repositories (`403 Resource not accessible by integration`). Work proceeds on branch `claude/ai-naming-studio-glabow` of `Ryo-333/Home_Sales`, fully contained in `ai-naming-studio/` for later extraction into a dedicated repo.
- **Semrush:** connected but out of API units; SEO volumes in the research report are directional (StatShow/Similarweb). Re-run keyword pass after topping up at https://www.semrush.com/mcp-access.
- Market research report completed (`01-market-research.md`).

## Decisions (adopted provisionally 2026-07-20)

Interactive approval could not be delivered (session ran non-interactively; the option
prompt stream closed), and the stakeholder instructed "continue" — so the recommended
option in each decision was adopted **provisionally**. All four are reversible; flag any
you want changed and the docs/code will be updated.

1. **Platform priority → Web-first PWA** (Next.js), Capacitor native wrappers in Phase 5.
2. **Tech stack → Next.js 15 + TypeScript**, custom CSS design-token system, Supabase (Phase 4), Stripe, Vercel, provider-agnostic AI layer (Anthropic/OpenAI/Gemini/local + BYO key, offline demo mode).
3. **Monetization → Hybrid freemium**: free tier · $7.99/mo · $49/yr · $129 lifetime · $4.99/200-gen credit packs · free BYO-key mode.
4. **Brand → "Arcane Atelier"**: indigo/ink + aurora gradient, Fraunces + Inter (see 04-brand-identity.md). Consumer name "Namora" parked for later.

## 2026-07-20 — Phase 2/3

- PRD, personas, IA, DB schema, AI prompt architecture, testing/deployment/growth plans written (docs 02–04).
- MVP web app scaffolded in `app/` (Next.js): generator with categories/filters, name explanations + match scores, favorites/collections (local-first), settings with BYO keys, dark/light themes, demo mode with curated dataset.
