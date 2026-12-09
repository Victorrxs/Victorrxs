<p align="right">
  <a href="README.md">Português</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="assets/header-en.svg" alt="Victor Gabriel — Full-Stack Software Engineer" width="100%" />
</p>

I build production software for real-world operations: **multi-tenant financial platforms, ERP/accounting systems, external API integrations, and AI agent automations**.

I work end-to-end — from data architecture, security, and infrastructure to responsive interfaces designed for daily desktop and mobile workflows. Most of my output (2,000+ contributions in the past year) runs in private production repositories; below are the systems I build, the engineering patterns applied in production, and selected public projects.

---

### In production (private repositories)

- **Multi-Company Financial Platform & ERP** — full platform covering P&L (DRE), cash flow (DFC), budgeting/forecasting, accounting, and ERP modules, running on Docker + Nginx + Cloudflare Tunnel across domain-isolated PostgreSQL databases, ERP API integrations (Omie), corporate OAuth (Microsoft/Google), and automated Excel/PDF reporting.
- **AI Agents & Operational Automation** — MCP (Model Context Protocol) servers, per-tenant BYOK AI keys, human-in-the-loop approval pipelines with payload previews prior to external API writes, automated reconciliation, and agents with persistent memory and active retrieval.

---

### Architecture & production engineering

- **Multi-Tenancy & Data Integrity:** strict `company_id` isolation via centralized dependencies, domain-separated PostgreSQL databases (Core, ERP, Accounting), ASGI middleware with per-request `ContextVar`, content-hash idempotency for bank/card statement ingestion, and per-tenant daily `UNIQUE`-locked schedulers.
- **Performance & Caching:** read cache invalidation driven by live PostgreSQL table stats (`pg_stat_user_tables`), pluggable cache-aside backends (in-memory ↔ Redis), frontend SWR (`React Query` + `Zustand`), and connection pool tuning.
- **Security & Reliability:** hardened `HttpOnly` + `SameSite=Strict` JWT cookie auth, `jti` token revocation, constant-time anti-enumeration login, browser-bound sessions via **WebCrypto** (software DBSC), granular module RBAC with anti-IDOR/BOLA guards, strict CSP, `TRUSTED_PROXIES` rate limiting, non-root containers, and verified Restic backups.
- **AI & UI Engineering:** strict separation between LLM reasoning and deterministic server-side financial calculations, read-only MCP servers wired into business logic, WeasyPrint PDF generation, and GPU-composited WAAPI animations (`transform`/`opacity`).

---

### Selected public projects

- [**menu-digital**](https://github.com/Victorrxs/menu-digital) — Multi-tenant white-label SaaS for restaurants with real-time KDS, live branding preview, AI menu generation, and smart checkout. `Next.js · Node.js · Prisma · TypeScript`
- [**praia-store-beachwear-site**](https://github.com/Victorrxs/praia-store-beachwear-site) — Minimalist, mobile-first e-commerce interface focused on speed and visual clarity. `HTML5 · Tailwind CSS · JavaScript`
- [**Horas-Extras**](https://github.com/Victorrxs/Horas-Extras) — Web application for automated overtime calculation. `TypeScript · Vite · Firebase`

---

### Core stack

- **Frontend:** TypeScript, React, Next.js, Vite, Tailwind CSS, React Query, Zustand, Recharts
- **Backend & Data:** Python, FastAPI, Node.js, PostgreSQL, Prisma, SQLite, Redis
- **Infra & Security:** Docker Compose, Nginx, Cloudflare Tunnel, OAuth, WebCrypto, Restic, Git/CI
- **AI & Automation:** Autonomous agents, MCP (Model Context Protocol), Playwright, WeasyPrint

---

### Open to projects

Available for custom full-stack engineering, SaaS platforms, critical integrations, and AI automations.
Direct contact: `victorgabriellinsdearaujo@gmail.com`
