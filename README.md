# BidCraft (working name BidPilot) — Showcase

**AI-powered bid management for small trade businesses.**

## The problem
Small trade shops like cabinet makers, painters and nurseries lose hours writing bids by hand, re-measuring, and tracking which quotes were sent or accepted.

## Intent and vision
Steven runs a cabinet shop and wants a tool that drafts a professional, branded bid from a conversation. You talk or type the job and measurements, and the AI agent builds line items, a clean 2D diagram and a PDF. Each business gets its own branded portal. AI usage comes with the plan and slows down instead of billing surprise overages. The first tenants are a cabinet shop, a painter and a plant business.

## Key features (v1)
- Multi-modal AI agent (chat and voice) that drafts bids
- CRM-lite: customers, job sites, bid status tracking
- Editable bids with version history
- Branded PDF output with black-and-white 2D diagrams from measurements
- Optional realistic renders of the proposed work
- Strict multi-tenancy and subscription plans with usage allotments

## Status
As of 4 December 2026, work has moved past the M0 foundation. The private source now includes tenancy, CRM-lite, bids with versioned saves, usage and billing foundations, and an early bid agent. Branded PDFs, diagrams, plan-allotment enforcement, and later roadmap items (renders, mobile apps, e-signature) were still ahead or in progress. This showcase does not include source code.

## Architecture
```mermaid
flowchart LR
  Web[Web app] --> API[API]
  API --> Ctx[Bids / Customers / Documents / Media / Billing]
  API --> LLM[LLM provider interface]
  API --> IMG[Image provider interface]
  API --> DB[(Postgres with row-level security)]
```

## Tech stack
TypeScript, Postgres with RLS, pluggable LLM, transcription and image providers, Stripe for billing.

## Roadmap
Tenancy and sign-in, then CRM and bids, PDFs and diagrams, the AI agent, billing, and renders. Phase 2: room-photo modeling, mobile apps and e-signature.

---
**Source code is private.** This showcase describes the project and is updated as it progresses.
