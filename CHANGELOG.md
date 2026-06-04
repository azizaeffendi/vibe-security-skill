# Changelog

All notable changes to Vibe Security are documented here.

---

## [1.0.0] — 2025

### Initial Release

**9 security domains covered:**

- **Secrets & Environment Variables** — hardcoded API keys, client-side env var leaks, `.gitignore` gaps
- **Database Security** — Supabase RLS, Firebase Security Rules, Convex auth guards
- **Authentication & Authorization** — JWT verification, middleware gaps, Server Action protection, session management
- **Rate Limiting & Abuse Prevention** — auth endpoints, AI cost protection, client-tamperable counters
- **Payment Security** — Stripe webhook verification, client-price manipulation, subscription validation
- **Mobile Security** — React Native / Expo: token storage, API proxy patterns, deep links, biometrics
- **AI / LLM Integration** — API key protection, usage caps, prompt injection, output sanitization
- **Deployment Configuration** — production settings, security headers, source map exposure, env separation
- **Data Access & Input Validation** — SQL injection, Prisma operator injection, mass assignment

**Agent compatibility:**
- Claude Code (`/vibe-security`)
- OpenAI Codex (`$vibe-security`)
- Any agent supporting the [Agent Skills](https://agentskills.io/home) format
