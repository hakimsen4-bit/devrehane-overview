# Devrehane — Electronics E-Commerce & Learning Platform

Devrehane is a bilingual (Turkish / English) platform for electronics makers, students and hobbyists. It combines a component shop, a free video academy, project pages that turn a build into a complete cart, an AI project assistant and a companion mobile app — built on React / TypeScript and Supabase / PostgreSQL with a strong focus on **server-side data integrity and security**.

🌐 **Live:** https://www.devrehane.net — publicly deployed, pre-launch (the catalog currently holds test data).

> This is a public **portfolio / case-study overview**. The application source code is kept in a private repository for security and business reasons; no keys, internal URLs or production configuration are published here.

## At a glance

| | |
|---|---|
| **Clients** | Web app (React SPA, installable as a PWA) · mobile app for Android and iOS (Expo) |
| **Database** | PostgreSQL with 89 versioned migrations: Row Level Security, SQL RPCs, triggers, constraints |
| **Server logic** | 5 Supabase Edge Functions (Deno) · 1 Vercel serverless function |
| **AI** | Project assistant with tool calling, checked against an eval set of 165 cases |
| **Scale tested** | 4,500+ test products; lists, imports and admin views page past PostgREST's 1,000-row limit |
| **Languages** | Turkish and English (own translation layer, including product texts) |

## What it does

### Shop
- Catalog with database-side search, paging and technical filters (logic level 3.3 V / 5 V, I²C / SPI / UART)
- Product pages: compatible parts, "bought together", alternatives with a compare table, datasheets and sample code, moderated reviews from verified buyers, back-in-stock and price-drop e-mail alerts, a share button with rich link previews
- Cart with a **circuit check** (voltage and logic-level conflicts, missing drivers) that offers the missing part
- Checkout for members and guests (bank transfer) with legal consent, order tracking, one-click reorder, and "paste a parts list or upload Excel → cart"
- Transactional e-mails for each order and return step (with a PDF order summary on payment) and send tracking
- SEO: schema.org product data, sitemap, Open Graph tags served to link-preview bots by a Vercel function

### Learn & build
- **Akademi** — free video lessons by topic, linked to the parts they use
- **Proje Atölyesi** (project workshop) — pick a build, e.g. an obstacle-avoiding robot, and get a complete, compatible cart with a price / performance ladder
- **Owned parts** — parts a user already has are subtracted from project carts

### AI project assistant
- Turns a project description into a kit of real catalog parts; prices and stock are always read from the database, never written by the model
- Tool calling over SQL RPCs (Google Gemini, with an Anthropic Claude adapter); handles follow-ups such as "cheaper" or "I already have X", adds parts the circuit check asks for, suggests how-to videos
- Quality: eval set with 165 cases, simulated customers and an AI judge; per-visitor and daily quotas enforced on the server
- Requests it cannot match are logged for staff, who can link them to a product as approved search words (a search aid only, never a product fact)

### Mobile app
- React Native / Expo for Android and iOS: browse, search, cart, checkout, orders, projects and Akademi with the same account; dark mode

### Admin panel
- Orders and returns with strict, one-way status transitions; server-side paging and search
- Order protection: limits for guests and members, disposable-mail blocklist
- Products: Excel import with supplier column mapping and profit rules, AI-assisted properties from datasheets, AI translation, circuit-role assignment
- Review moderation, support inbox, recommendation statistics, client error log

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    W["Web app<br/>React + TypeScript"]
    M["Mobile app<br/>React Native / Expo"]
    B["Link-preview bots<br/>WhatsApp, Telegram …"]
  end
  subgraph Vercel
    H["Static hosting"]
    P["Preview function"]
  end
  subgraph Supabase
    AU["Auth"]
    API["REST API"]
    DB[("PostgreSQL<br/>RLS · RPCs · triggers")]
    EF["Edge Functions<br/>Deno"]
  end
  LLM["Gemini / Claude"]
  MAIL["Resend"]
  W --> H
  W --> AU
  W --> API
  W --> EF
  M --> AU
  M --> API
  M --> EF
  B --> P
  P --> API
  API --> DB
  DB -- "webhooks" --> EF
  EF --> DB
  EF --> LLM
  EF --> MAIL
```

- Web and mobile clients talk to Supabase directly; **every write that matters goes through a database function** or is checked by Row Level Security, triggers and constraints.
- Edge Functions own the outward-facing work — LLM calls, e-mail, webhooks. Service credentials exist only there, never in a client.
- A small Vercel function answers link-preview bots with Open Graph tags; people and search engines get the single-page app.

## Security & data integrity

Security is treated as a first-class, database-level concern rather than something enforced only in the frontend:

- **Server-authoritative pricing & totals** — subtotals, shipping and totals are computed inside the database. The client sends only product references and quantities.
- **Atomic, idempotent order & payment transitions** — stock deduction at payment runs as one transaction with deterministic, deadlock-safe locking, so retries or double submissions cannot double-deduct inventory or duplicate customer e-mails.
- **Defense in depth** — Row Level Security, privileged (`SECURITY DEFINER`) functions as the controlled write path, triggers that enforce invariants, and CHECK constraints as a last line even if the API layer is bypassed.
- **Privilege hardening** — role-sensitive fields cannot be changed from the client.
- **Separated trust boundaries** — LLM calls, e-mail and webhooks run in Edge Functions; database functions never make external calls while holding locks; webhooks are authenticated.
- **Abuse protection** — order limits per IP and per account, disposable-mail blocking, CAPTCHA on sign-in and guest checkout, rate-limited public functions, quotas for the AI assistant and for e-mail.
- **Privacy by design** — IP records for rate limits are deleted after two days and logs mask IP addresses; the error log keeps only a hashed IP and the path without query string; demand logs hold aggregates, no user data.
- **Verified, not assumed** — new migrations are tested locally on PGlite (Postgres compiled to WebAssembly) with negative tests and mutation checks before they are applied by hand; smoke tests confirm unauthorized calls are rejected in production.
- **Operational hygiene** — separate admin and customer sessions, production security headers, password strength feedback, sign-in messages that avoid user enumeration.

## Engineering workflow

- Every change follows **inspect → plan → approval → implement → build / test → report**, in small commits; build and lint must pass.
- Developed with AI assistance (coding agents such as Claude Code) inside this workflow. Requirements, architecture and security decisions, reviews, testing, applying SQL and releases stay with the developer; the agent does not apply migrations or push on its own.
- Living documentation: a current-state checkpoint, a change history, a database security register (one row per migration), a feature map and page conventions.
- Database changes ship only as reviewed, numbered migrations — no ad-hoc production edits.

## Tech stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, TanStack Query
- **Mobile:** React Native, Expo
- **Backend / data:** PostgreSQL (Supabase), SQL RPCs, triggers, Row Level Security, Supabase Auth, Storage, Edge Functions (Deno)
- **AI in the product:** Google Gemini (Anthropic Claude adapter), tool calling, eval and simulation harness
- **Infrastructure:** Vercel (hosting + serverless function), Resend (transactional e-mail), Cloudflare Turnstile
- **Testing:** PGlite (database tests), Playwright (UI checks), assistant evals

## Preview

<img width="2048" height="908" alt="Education kits category page" src="https://github.com/user-attachments/assets/45deb684-fee0-4ee7-8dc3-ee9d9ee2dd09" />
<img width="2048" height="780" alt="Admin panel" src="https://github.com/user-attachments/assets/ac37937a-31ed-4ee3-8cb2-56a41f8ddf88" />
<img width="2048" height="969" alt="Akademi" src="https://github.com/user-attachments/assets/49c94a78-5827-4c85-8cd6-4fad7655df11" />

## Roadmap

- Card payments and e-invoicing, together with the business launch
- Google sign-in (implemented, released after provider setup)
- Moving the database to an EU region for lower latency
- IoT interfaces — live sensor data for robotics prototypes
- Vision: the same "requirements − what you already own = optimized list" logic for other domains (recipes, DIY projects, learning kits)

## Source code

The main application lives in a private repository. This public repository is a portfolio overview and case study for the Devrehane project.
