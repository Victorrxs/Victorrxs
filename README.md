<p align="right">
  <strong>Português</strong> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="assets/header-pt.svg" alt="Victor Gabriel — Desenvolvedor de Software Full-Stack" width="100%" />
</p>

Desenvolvo software de produção voltado para operação real: **plataformas financeiras multi-tenant, sistemas ERP/contábeis, integrações com APIs externas e automações com agentes de IA**.

Atuo de ponta a ponta — da arquitetura de dados, segurança e infraestrutura até interfaces rápidas para uso diário em desktop e mobile. A maior parte da minha atividade (+2.000 contribuições no último ano) roda em repositórios privados em produção; abaixo estão os sistemas que construo, os conceitos de engenharia aplicados e projetos abertos selecionados.

---

### Em produção (repositórios privados)

- **Plataforma Financeira & ERP Multi-empresa** — plataforma completa com DRE, DFC, fluxo de caixa, orçamento/forecast, módulo contábil e módulo ERP, rodando em Docker + Nginx + Cloudflare Tunnel com múltiplos bancos PostgreSQL isolados por domínio, integração via API com ERP (Omie), OAuth corporativo (Microsoft/Google) e relatórios automatizados em Excel e PDF.
- **Agentes de IA & Automação Operacional** — servidores MCP (Model Context Protocol), chaves de IA BYOK por empresa, esteiras de aprovação com prévia de payload antes de escrita em APIs externas, conciliação automatizada e agentes com memória persistente e recuperação ativa.

---

### Arquitetura & conceitos aplicados em produção

- **Multi-tenancy & Dados:** isolamento rigoroso por `company_id` via dependências centralizadas, múltiplos bancos PostgreSQL separados por domínio (Principal, ERP e Contábil), middleware ASGI com `ContextVar` por requisição, idempotência por hash de conteúdo na ingestão de extratos/faturas e agendamentos com trava `UNIQUE` por empresa/dia.
- **Performance & Cache:** invalidação de cache de leitura pela versão real dos dados no PostgreSQL (`pg_stat_user_tables`), cache-aside plugável (memória ↔ Redis), padrão SWR no frontend (`React Query` + `Zustand`) e controle de pool de conexões.
- **Segurança & Confiabilidade:** autenticação com JWT em cookie `HttpOnly` + `SameSite=Strict`, revogação por `jti`, timing constante anti-enumeração, vínculo de sessão ao navegador via **WebCrypto** (DBSC em software), RBAC granular por módulo com proteção anti-IDOR/BOLA, CSP rígida, rate-limit com `TRUSTED_PROXIES`, containers non-root e backups verificados com Restic.
- **IA & Engenharia de Interface:** separação estrita entre interpretação por IA e cálculo determinístico no servidor, servidores MCP somente leitura conectados à camada de negócio, geração de PDFs com WeasyPrint e animações de UI em GPU via WAAPI (`transform`/`opacity`).

---

### Projetos públicos selecionados

- [**menu-digital**](https://github.com/Victorrxs/menu-digital) — SaaS multi-tenant white-label para restaurantes com KDS em tempo real, preview de marca ao vivo, geração de cardápio com IA e checkout inteligente. `Next.js · Node.js · Prisma · TypeScript`
- [**praia-store-beachwear-site**](https://github.com/Victorrxs/praia-store-beachwear-site) — Interface de e-commerce responsiva com foco em performance, clareza visual e conversão no mobile. `HTML5 · Tailwind CSS · JavaScript`
- [**Horas-Extras**](https://github.com/Victorrxs/Horas-Extras) — Aplicação web para cálculo e apuração automatizada de horas extras. `TypeScript · Vite · Firebase`

---

### Stack principal

- **Frontend:** TypeScript, React, Next.js, Vite, Tailwind CSS, React Query, Zustand, Recharts
- **Backend & Dados:** Python, FastAPI, Node.js, PostgreSQL, Prisma, SQLite, Redis
- **Infra & Segurança:** Docker Compose, Nginx, Cloudflare Tunnel, OAuth, WebCrypto, Restic, Git/CI
- **IA & Automação:** Agentes autônomos, MCP (Model Context Protocol), Playwright, WeasyPrint

---

### Disponível para projetos

Aberto a projetos sob medida de desenvolvimento full-stack, plataformas SaaS, integrações críticas e automações com IA.
Contato direto: `victorgabriellinsdearaujo@gmail.com`
