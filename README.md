# AgentBuff POS

> A free, web-based Point-of-Sale ecosystem for Indonesian UMKM (F&B, retail, and services) — **online-first**, no native app, no forced install.

AgentBuff POS aims to give small Indonesian businesses a complete operating system for their day-to-day: selling, kitchen, inventory, purchasing, staff, reporting, customers, and self-order — in one responsive web app that scales down to a single solo seller and up to a small multi-staff shop.

**This repository is a public showcase.** The full source code lives in a private repository (available on request).

---

## What makes it different

- 🤖 **Agent-ready (bring-your-own-AI).** The business exposes its data & operations through a secure **MCP server**, so an owner can connect *their own* AI agent (Claude, ChatGPT, etc.) to ask questions and prepare actions. The app itself runs **no LLM** — zero inference cost — while every guardrail (scopes, read/write boundary, human approval) is enforced server-side.
- 📊 **Built-in analytics engine (deterministic, no LLM).** Proactive, free-for-everyone alerts and summaries: low stock, margin erosion, unusual voids/refunds, overdue receivables, daily recap — computed from real data, not a language model.
- 🧩 **Fits any business type.** Recipes/COGS and ingredient tracking are optional; retail/services aren't forced through F&B workflows. Menus adapt to the business type.
- 🇮🇩 **Made for Indonesian UMKM.** Dual-class payments (integrated QRIS + recorded external tenders), MDR never charged to the customer (per Bank Indonesia rules), warm jargon-free Bahasa Indonesia UI.

## Features

**Sales & payments**
- Fast cashier with product cards, photos, quick (catalog-less) items, discounts, tax/service config
- Cash, dynamic QRIS (with webhook auto-confirm), and recorded/external tenders
- Split payment by amount **and per item**; void & refund with PIN authorization
- Cash shift management (open/close, expected vs actual)

**Catalog & inventory**
- Products, variants & modifiers, bundles/composites (stock derived from components)
- CSV import/export; optional simple stock or full ingredients + **recipes/BoM**
- Weighted-average **COGS**, margin & food-cost per product, stock cards

**Operations**
- Kitchen Display (KDS) with real-time updates
- **Self-order**: customers scan a table QR → order from a no-install web page → kitchen/cashier → pay online or at the cashier; printable QR cards; merge table bills

**Suppliers & procurement**
- Supplier master, Purchase Orders (draft → approve → send), Goods Receipt (GRN) updating stock & cost

**People & access**
- Single-user by default; invite staff with per-action **PIN**, configurable **RBAC** matrix, remote authorization, idle-lock for shared devices

**Customers & growth**
- CRM with receivables (kasbon), loyalty points & redemption, opt-out-aware campaigns
- Deterministic analytics alerts; reports with daily/weekly summaries, charts, and export

**Integrations**
- Google login (OIDC), WhatsApp/Email messaging for reminders & campaigns, MCP server for external AI agents

## Tech stack

| Layer | Stack |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Zustand, Vitest |
| Backend | Node.js 22, TypeScript, Fastify, Drizzle ORM, PostgreSQL (PGlite for dev) |
| Architecture | Server-authoritative checkout, append-only event store + inventory movements, real-time via SSE |
| Auth | Google OIDC (pluggable federation) + session tokens |
| Agent layer | MCP server with OAuth 2.1 + PKCE + Dynamic Client Registration + Resource Indicators |

## Status

Actively developed. All functional modules are implemented and covered by automated tests (money/payment logic, checkout, COGS, RBAC, MCP guardrails, and more). External integrations (live Google OIDC, messaging, QRIS aggregator) are wired and configurable.

## Screenshots

_Coming soon._

---

© 2026 adzkiyaqarina. Full source is private — feel free to reach out for a walkthrough or demo.
