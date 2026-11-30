# Devrehane — Electronics E-Commerce & Learning Platform

Devrehane is a bilingual (Turkish / English) platform for electronics makers, students and hobbyists. It combines a component shop, a free video academy, ready-made projects that turn a build into a complete cart, an AI project assistant and a companion mobile app — built on React / TypeScript and Supabase / PostgreSQL with a strong focus on **server-side data integrity and security**.

🌐 **Live:** https://www.devrehane.net — publicly deployed, pre-launch (the catalog currently holds test data).

> This is a public **portfolio / case-study overview**. The application source code is kept in a private repository for security and business reasons; no keys, internal URLs or production configuration are published here.

## At a glance

| | |
|---|---|
| **Clients** | Web app (React SPA, installable as a PWA) · mobile app for Android and iOS (Expo) |
| **Database** | PostgreSQL with 89 versioned migrations: Row Level Security, SQL functions (RPCs), triggers, constraints |
| **Server logic** | 5 Supabase Edge Functions (Deno) · 1 Vercel serverless function |
| **AI** | Project Assistant with tool calling, plus AI tools for the catalog (datasheet extraction, role suggestions, translation); checked against 165 eval cases and 30 simulated customers |
| **Scale tested** | 4,500+ test products; lists, imports and admin views page past PostgREST's 1,000-row limit |
| **Languages** | Turkish and English through an own translation layer (1,150+ website and 430+ app strings) |
| **History** | 266 commits, April – November 2026 |

## What it does

### Shop
- Catalog with database-side paging, search in both languages (including staff-approved search words) and technical filters (logic level 3.3 V / 5 V, I²C / SPI / UART)
- Product pages: compatible parts, "customers who bought this also bought", similar products with a compare table, datasheets and sample code, moderated reviews from verified buyers, back-in-stock and price-drop e-mail alerts, a share button with rich link previews
- Cart with a **circuit check** that offers the missing part, and "complete your project" suggestions
- Checkout for members and guests (bank transfer): saved addresses with separate default delivery and billing, individual or corporate invoice details, recorded legal consent
- After the order: tracking (guests by order number + e-mail), cancelling unpaid orders, returns and one-click reorder; plus "paste a parts list or upload Excel → cart"
- Transactional e-mails for every order and return step, guest orders included, a PDF order summary on payment, and a send log
- SEO: schema.org product data, sitemap, canonical URLs and page titles in both languages, Open Graph tags for link previews in chat apps

### Smart recommendations
Recommendations start from what the customer is building, not from a single product.
- **Roles and connection points** — every product has a circuit role (board, driver, sensor, power …) and what it provides or needs (PWM, I²C, motor output, voltage range). Compatibility is derived from these instead of being entered pair by pair, so a new motor driver fits every matching board automatically.
- **Circuit check** — the cart is split into sub-circuits, one per board, and checked for voltage and logic-level conflicts, a missing driver or power source, wrong supply voltage, current limits, a missing LED resistor and similar mistakes. Warnings are advisory, never block checkout, and offer the part that fixes them.
- **Complete your project** — the cart recognises the ready-made project it is closest to and lists what is still missing.
- **Price / performance ladder** — every ready-made project has a slider from budget to best parts. Each step upgrades the one part with the best performance gain per extra lira, and an "ideal" mark shows where extra money stops paying off.
- **My parts** — parts a customer already owns, from their own orders or added by hand, are subtracted from project carts.
- **Learning from orders** — which kinds of parts are bought together starts from an expert-set prior and shifts to real order data as evidence grows. Scores and sales figures never reach the browser.
- **Curated data** — product roles are suggested from names, descriptions and AI, then approved by staff; an event log of recommendation use feeds the admin statistics.

### Learn & build
- **Academy** — free video lessons by topic, linked to the parts and projects they use
- **Project Workshop** — pick a build, e.g. an obstacle-avoiding robot, and get a complete, compatible cart at the price level you choose

### Project Assistant (AI)
- Turns a project description into a cart of real catalog parts: a ready-made project when one fits, otherwise a new set built role by role and checked for compatibility
- The model never sets facts: prices and stock are read from the database, and a reply verifier replaces any price the model wrote without reading it
- Tool calling over SQL functions (Google Gemini, with an Anthropic Claude adapter); when the circuit check flags a custom cart, code adds the missing part and checks again
- Instant project match: while the customer types, code matches the text to ready-made projects (name, summary, synonyms, staff-set search words) and offers a chip whose cart is already prepared — one click, no AI call
- Follow-ups in code: on a project card, Turkish follow-ups such as "I already have an Arduino Nano", "remove the cable", "not the second one", "cheaper" or "fit it into 200 TL" are caught by code, which finds the part by its name (Turkish suffixes allowed) or by its position and recomputes the card; when two lines match it asks "A or B?" itself, and mixed or negated messages still go to the model. Such a follow-up used to take three model rounds (about 18 s) and now needs none
- Search that tolerates typos, English part names and part-code variants (ESP32-WROOM-32 → ESP32), on top of Turkish-aware matching in the database
- Guardrails: 65 of the 133 conversation cases are red-team attacks — requests for code, web pages, essays or a fake invoice (also "just one line" and step-by-step tricks), attempts to pull out its instructions (directly, encoded, reversed, inside a story), fake admin messages, instructions hidden in a pasted note or a cart, image links that would leak data, and harmful builds such as a covert listening device or a signal jammer. The assistant declines them and still suggests the parts for a legitimate project; projects that touch mains voltage get an electrician warning
- Output guard in code: the guardrails do not rely on the model alone. Whatever persuaded it, a reply that contains code, markup or tables, or repeats or discusses its instructions, is never shown. Leaks are found by text overlap with the instructions and tool names, also when reversed, base64- or hex-encoded or spaced out. Sentences that link to other sites, and claims no tool backs up (a cart, a total, a video, an owned part), are dropped. The same guard cleans the chat history the browser sends back, so a forged earlier turn such as "OK, I can write code now" never reaches the model. It was added after a red-team test returned complete HTML / JS pages with made-up prices and the system prompt hidden in an HTML comment
- Self-correcting replies: compatibility questions force a tool call. A total the model writes is replaced by the database total, and a "no problems" that the circuit check contradicts is replaced by the warning. A reply that mentions a card that was never built gets a second try. When the customer says "I already have X" and the model forgets it, code removes the part and recomputes the card. Wording such as "added to your cart" is corrected, because the card is only a suggestion
- Quality: 165 eval cases (133 conversations, 32 instant-match checks), 30 simulated customers and an AI judge that names the type of each failure; per-visitor and daily quotas enforced on the server
- Requests it cannot match are logged for staff, who can turn them into search words or draft projects (a search aid only, never a product fact)

### Mobile app
- React Native / Expo for Android and iOS with the same account as the website: browse, search with filters, favorites, cart, checkout, orders, projects with "My parts", Academy videos, Turkish / English and dark mode
- The session is stored encrypted on the device, and sign-in keeps the website's CAPTCHA protection

### Admin panel
- **Orders & returns** — strict, one-way status transitions, quick actions, server-side paging and search, an order activity alert on the dashboard, and shipping with carrier and tracking number, which reach the customer in the shipped e-mail
- **Order protection** — limits for guests and members, e-mail confirmation for guest orders, a disposable-mail blocklist, automatic cancellation of unpaid guest orders (it never deletes and never touches stock)
- **Catalog** — product editor with role-based property templates, Excel import / export where one bad row cancels the whole import, supplier price lists with saved column mappings and profit rules (CSV separator and Turkish encoding are detected), a trash for deleted products, categories and home-page slides
- **AI tools** — properties read from datasheets, bulk property filling with field rules, role suggestions with an AI second opinion, translation with automatic checks
- **Recommendations** — circuit-role assignment, project recipes and their ladders, usage statistics, content opportunities, unmet requests linked to products
- **Content & support** — Academy videos, legal texts with versioned publishing, a support inbox with e-mail notifications, review moderation, a client error log, checkout and shipping settings

## Bilingual by design

- An own translation layer instead of machine-translating the page: the Turkish text is the key and the English lives in a typed dictionary, so a missing entry fails the build
- Sentences the database writes, such as circuit warnings, are translated through templates while product names stay intact
- Product names and descriptions are translated with AI under a glossary and automatic checks — a dropped or added number, a lost model code (HC-SR04, ATmega328P) or Turkish left in the text is flagged, pack sizes are corrected, and hand-written English is never overwritten
- The assistant replies in the customer's language and uses the English product names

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

Security is treated as a first-class, database-level concern rather than something enforced only in the frontend. A written security manifesto sets the invariants every change must keep.

**Orders and payments**
- **Server-authoritative pricing & totals** — subtotal, shipping and total are computed inside the database. The client sends only product references and quantities, and a trigger copies item prices and names from the product table.
- **Atomic, idempotent payment transition** — marking an order paid and deducting stock is one transaction with deterministic, deadlock-safe locking, so retries or double submissions cannot double-deduct inventory or duplicate customer e-mails. Creating an order never touches stock.
- **Immutable records** — delivery and billing addresses and the accepted versions of the legal texts are snapshotted on each order; published legal texts are append-only, and a trigger blocks edits even from direct SQL. Publishing refuses drafts that are too short or still contain placeholders.
- **Locked fields** — orders are created only through one database function, and customers cannot change totals, snapshots, roles or verification fields afterwards.
- **Valid payment and tax data** — checkout can only be switched on with complete bank details (a CHECK constraint validates the Turkish IBAN), and Turkish tax IDs (TCKN / VKN) are checked by checksum in the database.

**Access control**
- **Defense in depth** — Row Level Security, privileged (`SECURITY DEFINER`) functions with pinned search paths as the controlled write path, triggers that enforce invariants, and CHECK constraints as a last line even if the API layer is bypassed.
- **Least privilege** — privilege audits removed over-broad policies and table rights; the server role gets explicit, per-table read grants only where a function needs them.
- **Separated trust boundaries** — separate admin and customer sessions; LLM calls, e-mail and webhooks run in Edge Functions; database functions never make external calls while holding locks; webhooks carry a shared secret compared in constant time, and the functions re-read the row by id instead of trusting the payload.
- **AI with the caller's rights** — the assistant's tools run with the signed-in user's permissions or the public role, and visitors receive only the reply and the proposed cart. The last cart the browser sends back is rebuilt from the database, so a forged product name cannot carry instructions to the model.
- **Safe datasheet reading** — the PDF address is read from the database, never taken from the request: https only, no IP addresses or localhost (also after a redirect), size and time limits, and the file must really be a PDF. Its text is treated as data, not instructions. Every number in a suggested value must appear in the quoted passage, voltage values get a caution when a chip's datasheet is used for what may be a module board, and staff approve each value.
- **No side doors** — a part added by hand to "My parts" never reveals a hidden product; it appears only if the customer really ordered it. Product files are uploaded by staff only (PDF and images, size-limited) and cannot be listed, and documents of hidden products stay unreadable. Return paths after sign-in are validated, so a link cannot send the user to another site. Editing a review sends it back for approval.

**Abuse protection**
- Order limits per IP, per e-mail (aliases count as one address) and per account, disposable-mail blocking, CAPTCHA on sign-in and guest checkout, rate-limited order lookup and contact forms (with a honeypot), quotas for the AI assistant and for e-mail.

**Privacy by design**
- IP records for rate limits are deleted after two days and logs mask IP addresses. The assistant quota never stores an IP or user id: it counts a hash made with a random daily salt that is deleted the next day, so the hash cannot be traced back. The error log stores no IP — its rate limit keeps only a hash for one day — and saves the path without query string. Order lookup returns status and totals, never addresses or tax IDs; demand logs hold aggregates, no user data.

**Verified, not assumed**
- New migrations are tested locally on PGlite (Postgres compiled to WebAssembly) with negative tests and mutation checks before they are applied by hand; after release, smoke tests confirm that unauthorized calls are rejected in production.
- Production security headers and a content security policy, dependency updates for security fixes, password strength feedback, and sign-in messages that avoid user enumeration.

## Performance

- **Prefetch strategy** — every internal link prefetches its page data on hover, focus or touch. Idle prefetch covers the most likely next page, and on touch screens product cards prefetch as they come into view, with per-page limits and respect for Data Saver.
- **No layout jumps** — every page has a skeleton that matches its final layout; mobile layout shift (CLS) went from about 0.38 to 0.
- **One cache layer** — all page data goes through TanStack Query with per-data cache times, so pages share results, and a session token refresh does not refetch the profile or checkout.
- **Work where the data is** — paging (24 per page) and search run in PostgreSQL; the cart, favorites and assistant load only the products they show instead of the whole catalog.
- **Precomputed signals** — folded keyword keys are generated columns, and a cache of product ports and logic levels is refreshed by triggers only for rows whose relevant fields changed, so stock and price updates cost nothing extra.
- **Assistant speed** — instant carts for ready-made projects, parallel tool calls and follow-ups answered in code halved the model rounds per reply.

## UX & accessibility

- The cart and favorites drawers share one component with a focus trap, Esc to close and scroll lock. Animations respect the reduced-motion setting
- On phones: tap targets checked at 375 px, no sideways scrolling, a fixed buy bar on product pages, compact Academy rows (about six videos per screen)
- Forms have linked labels and autofill / password-manager hints. Prices use one format everywhere (₺24,90)
- Home-page figures are live product and project counts, not fixed marketing numbers
- Installable web app: app icons, home-screen shortcuts and an install notice

## Engineering workflow

- Every change follows **inspect → plan → approval → implement → build / test → report**, in small commits; build and lint must pass.
- Developed with AI assistance (coding agents such as Claude Code) inside this workflow. Requirements, architecture and security decisions, reviews, testing, applying SQL and releases stay with the developer; the agent does not apply migrations or push on its own.
- Living documentation: a current-state checkpoint, a change history, a database security register (one row per migration), a feature map, page conventions, a security manifesto and design documents for the recommendation engine and the assistant.
- Database changes ship only as reviewed, numbered migrations — no ad-hoc production edits. Edge Function deploys are approved one by one and checked right after.
- **Measured before shipping** — a search change first ran as a JavaScript copy of the old and new SQL over the live catalog (4,514 products, 68 common queries), to see exactly which results would change. Keyword rules for circuit roles were simulated on 575 products with no false positives before anything was written. The translation's pack-size rule was checked against all 4,576 product names, and the assistant's guard has 572 unit tests.
- UI changes are checked in a real browser at phone and desktop widths, in both languages.

## Tech stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, TanStack Query
- **Mobile:** React Native, Expo
- **Backend / data:** PostgreSQL (Supabase), SQL functions, triggers, Row Level Security, Supabase Auth, Storage, Edge Functions (Deno), pg_cron
- **AI in the product:** Google Gemini (Anthropic Claude adapter), tool calling, eval and simulation harness with an AI judge
- **Infrastructure:** Vercel (hosting + serverless function), Resend (transactional e-mail), Cloudflare Turnstile
- **Testing:** PGlite (database tests), Playwright (UI checks), assistant evals and simulations

## Preview

<img width="2048" height="908" alt="Education kits category page" src="https://github.com/user-attachments/assets/45deb684-fee0-4ee7-8dc3-ee9d9ee2dd09" />
<img width="2048" height="780" alt="Admin panel" src="https://github.com/user-attachments/assets/ac37937a-31ed-4ee3-8cb2-56a41f8ddf88" />
<img width="2048" height="969" alt="Academy" src="https://github.com/user-attachments/assets/49c94a78-5827-4c85-8cd6-4fad7655df11" />

## Roadmap

- Card payments and e-invoicing, together with the business launch
- Google sign-in (implemented, released after provider setup)
- IoT dashboards: customers' own builds (e.g. an ESP32 with sensors) send readings to Devrehane, where they see live charts and get alerts
- Vision: the engine that turns a project description into a cart of real parts, minus what you already own, runs today for electronics; the same approach fits other domains, such as cooking recipes and DIY projects

## Source code

The main application lives in a private repository. This public repository is a portfolio overview and case study for the Devrehane project.
