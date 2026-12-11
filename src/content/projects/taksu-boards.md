---
title: "Taksu Boards"
description: "Product concept, visual design, and engineering of Taksu Boards: a Next.js 16 headless-commerce platform (~115k lines of TypeScript/React, ~310 Vitest suites) that turns custom longboard selection into a guided, educational design experience with direct-to-consumer sales."
tags: ["Next.js", "JavaScript", "React", "Strapi"]
date: 2026-01-01
featured: true
demo: "https://taksuboards.com/"
demoLabel: "See the Website"
carouselHeading: "Visual Design"
image: "/img/logo-taksu-boards.svg"
carousel:
  - image: "/img/taksu/1-home-top.png"
    caption: "Visual design direction shaped in Figma. Home page hero introducing the brand."
  - image: "/img/taksu/2-home-scroll.png"
    caption: "Mission statement revealed through scroll-based highlight."
  - image: "/img/taksu/3-1-home-sections.png"
    caption: "Reusable content sections available across pages."
  - image: "/img/taksu/3-2-home-sections.png"
    caption: "Content sections with configurable layout and visual styling."
  - image: "/img/taksu/4-home-sections.png"
    caption: "Media-driven sections with image and video carousels."
  - image: "/img/taksu/5-home-sections.png"
    caption: "Flexible image and text sections."
  - image: "/img/taksu/6-suggestions.png"
    caption: "Short questionnaire used to generate shape recommendations."
  - image: "/img/taksu/7-suggested.png"
    caption: "Base model recommendations driven by user input."
  - image: "/img/taksu/8-color.png"
    caption: "Board color picker with searchable tags and previews."
  - image: "/img/taksu/9-error-handling.png"
    caption: "Form validation with clear error states and reCAPTCHA protection."
  - image: "/img/taksu/10-cart.png"
    caption: "Cart view aggregating boards, products, and pricing logic."
  - image: "/img/taksu/11-cart-referral.png"
    caption: "Cart with referral code applied and discounts calculated."
  - image: "/img/taksu/12-cart-checkout.png"
    caption: "Checkout flow supporting guest and registered users."
  - image: "/img/taksu/13-guest-order.png"
    caption: "Guest order confirmation and order history access."
  - image: "/img/taksu/14-1-user-account.png"
    caption: "User account dashboard with order history."
  - image: "/img/taksu/14-2-user-rewards.png"
    caption: "Rewards and referral balance management."
  - image: "/img/taksu/15-compare-boards.png"
    caption: "Side-by-side board comparison for informed decision-making."
  - image: "/img/taksu/16-specs.png"
    caption: "Specification calculator based on board number or base and features combinations."
  - image: "/img/taksu/17-contact.png"
    caption: "Context-aware contact forms tailored to user intent."
icon: |
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
    <path stroke-linecap="round" stroke-linejoin="round" d="M15.59 14.37a6 6 0 0 1-5.84 7.38v-4.8m5.84-2.58a14.98 14.98 0 0 0 6.16-12.12A14.98 14.98 0 0 0 9.631 8.41m5.96 5.96a14.926 14.926 0 0 1-5.841 2.58m-.119-8.54a6 6 0 0 0-7.381 5.84h4.8m2.581-5.84a14.927 14.927 0 0 0-2.58 5.84m2.699 2.7c-.103.021-.207.041-.311.06a15.09 15.09 0 0 1-2.448-2.448 14.9 14.9 0 0 1 .06-.312m-2.24 2.39a4.493 4.493 0 0 0-1.757 4.306 4.493 4.493 0 0 0 4.306-1.758M16.5 9a1.5 1.5 0 1 1-3 0 1.5 1.5 0 0 1 3 0Z" />
  </svg>
---

## Technical Summary

**A production Next.js 16 headless-commerce site** (~115k LOC, 300+ tests) with Strapi 5, encrypted BFF auth, Redis rate limiting, Cloudinary/PostHog integrations, and an agent-assisted dev workflow governed by domain rules, CI security gates, and Render + Cloudflare deployment.

## Project Overview

Taksu Boards is a longboard-focused surfboard brand and a **custom web platform** designed to help surfers make **informed, intentional board choices**.

The core challenge is translating highly nuanced **physical shape design** into a **guided, educational digital experience**. Rather than a generic configurator, the platform leads users through a structured decision process that aligns surfboard shape with personal goals and skill level.

## Product Vision

The system is built around a **modular surfboard design model**:

- Users define goals and experience level
- The system suggests **base models** optimized for specific, often incompatible, performance characteristics (e.g. fast turning vs. nose stability)
- Then users apply **targeted modifications** (speed, lift, stability, control) while learning their real-world effects

The goal is not only to sell boards, but to educate users so they can make confident, informed decisions.

## Research & Concept Phase

Before technical development, the project went through an extended **research and experimentation phase**:

- Iterative longboard shape testing
- Mapping how geometry changes affect performance
- Defining a feature taxonomy that can be explained to non-experts

This foundational work was necessary to ensure that the phisical product reflected real, validated shape design logic, rather than abstract configuration options.

## TaksuBoards.com: Technical Overview

Custom surfboard e-commerce and configurator for [taksuboards.com](https://taksuboards.com). 

Full-stack product work at roughly 115k lines of TypeScript/React, ~310 Vitest suites, and a headless CMS–driven marketing + checkout experience.

### Stack

| Layer | Choices |
|--------|---------|
| Frontend | **Next.js 16** (App Router, Turbopack dev), React 19, TypeScript, **Tailwind 4**, ShadCN / Radix UI |
| Validation & forms | **Zod** (server authority + inferred types), React Hook Form |
| State | **Zustand** (auth, checkout, board builder) plus a unified **cookie + localStorage** layer with cross-tab sync |
| CMS & API | **Strapi 5** (content, users, orders, promos, rewards); Strapi never called directly from the browser |
| Infra-adjacent | **ioredis** (rate limits, alert dedup), **jsonwebtoken**, **DOMPurify** |

### Architecture

#### Headless CMS + BFF.

Marketing and product pages come from Strapi dynamic zones, rendered through catch-all routing (`[...slug]`) with ISR (`revalidate: 60`), `generateStaticParams`, and React `cache()` so metadata and page data dedupe per request.

#### API routes as the security boundary.

Route handlers validate with Zod, apply rate limits, and call Strapi with server-only API tokens. The client talks only to `/api/*` for auth, orders, promos, referrals, and webhooks.

#### Progressive checkout state.

Keys like `taksu_suggestions`, `taksu_board`, `taksu_order`, and `taksu_customer` persist across the multi-step configurator. **Zustand** coordinates cart, promos, and session-sensitive UI.

#### Content blocks.

Reusable block components (hero, base models, features, products, artists, stock boards) map Strapi components to typed React, keeping CMS editors and frontend contracts aligned.

### User flows

#### Order building (custom board)

1. **Guide / suggestions** — Strapi-driven questionnaire with conditional branching (e.g. skills flow). Answers become scored `points` and drive “For you” overlays on base models and features.
2. **Base model → features → final touches** — Selections live in `taksu_board`. Nav “Your selection” reflects progress.
3. **Cart** — Board snapshots move to `taksu_order`. Users can edit (rewind builder) or remove lines.
4. **Checkout** — `CustomerForm` handles shipping, optional account creation, promo/referral/rewards (order-type aware: board / product / mixed), and reCAPTCHA on submit.
5. **Persist** — `POST /api/orders` or product/stock-board routes create Strapi records, `userSuggestionsData` serializes the suggestion snapshot for fulfillment context.
6. **Account** — Confirmation snapshots, pending-email flows, and live order history (board + product orders).

#### Account functionality

- Register / login / forgot / reset / email confirm via httpOnly session cookies (encrypted), avoiding client-stored JWTs.
- Profile edit, reward balance and application at checkout, referral validation, order lookup for guests.
- Auth store clears checkout state on logout or session expiry to avoid stale carts.

### Security

- **Defense in depth:** Zod on the server, mirrored client sanitization, field profiles in `input-security`, rich HTML only through sanitized components.
- **Session model:** AES-256-GCM–encrypted cookies, Strapi JWT verification, separate registration tokens for guest-to-user linking.
- **Abuse controls:** reCAPTCHA on high-risk forms, Redis-backed rate limiting (in-memory fallback), login attempt tracking where configured.
- **Headers & supply chain:** Global security headers in `next.config`, deliberate CSP tradeoffs for YouTube/reCAPTCHA, `package.json` overrides for known transitive CVEs, scripts for secret scanning and `npm audit`.
- **Ops hygiene:** Health endpoint for Render, strict mode checks Strapi + Redis without leaking secrets in responses.

### Deployment

- **Production:** [Render](https://render.com), `render.yaml` — build runs board manifest generation + production-forced Next build, health check.
- **Edge:** Cloudflare in front of the site, optional cache purge after revalidation.
- **Environments:** Indexing flags separate production from preview/dev behavior.
- **CI:** GitHub Actions — daily security test matrix (Node 22 & 24), scheduled production Strapi connectivity check against strict health.

### Integrations

| Service | Role |
|---------|------|
| **Strapi 5** | CMS, users, orders, inlay art, colors, forms, SEO metadata |
| **Cloudinary** | Media via Strapi uploads + eager transforms, custom `next/image` loader and width ladder for responsive `srcset` and LQIP blur placeholders |
| **PostHog** | Product analytics (checkout, referral/promo events), reverse-proxy rewrites in Next config, build-time source map upload |
| **Brevo** | Transactional email (Strapi), ops failure alerts from Next in production with Redis deduplication |
| **Google reCAPTCHA** | Bot protection on API-submitting flows |
| **Redis (e.g. Aiven)** | Rate limits, alert dedup, strict health |
| **YouTube** | Embedded video blocks with optimized thumbnails |

### Tests

- **Vitest** + Testing Library + jsdom, `test:ci` with coverage.
- Broad coverage: API routes (orders, auth, promo, revalidate, health), security suites, pricing/rewards/referral logic, Cloudinary/SEO helpers, and critical UI (forms, cart, navigation).
- Dedicated `test:security` / `security:full` pipelines aligned with CI workflows.

### AI agentic engineering workflow

This project is built and maintained with a **human-in-the-loop agent workflow** (Cursor / Claude), not a runtime LLM in the product.

- **`.cursor/rules`** — Executable specs for domain flows (board selection, referral/promo, Strapi `documentId` relations, WCAG styling, security, testing). Agents inherit stack and product constraints without re-deriving them each session.
- **Task finishing process** — Require tests, `npm run build`, doc updates, and no security regressions before handoff.
- **Skills** (e.g. PostHog Next.js App Router) — Multi-step integration playbooks for complex third-party setup.
- **Ownership split** (documented in `docs/performance-caching.md`): agents implement in the working tree, the human owns git, deploy, secrets, and CDN/Strapi dashboards.

**Product “suggestions”** are **deterministic**: scored forms and branching logic (`skillsFlow`, `suggestion-points`), without a use of generative AI which keeps recommendations auditable and testable.

### Additional technical highlights

- **Performance:** Canonical image width ladder, Cloudinary crop-then-scale for heroes/CTAs, cache headers on static JSON manifests, warm-cache and webhook-driven invalidation.
- **SEO:** Dynamic metadata, JSON-LD, sitemap/robots, launch indexing checklist.
- **Accessibility:** OKLCH design tokens, 44×44 touch targets, focus rings, reduced-motion-aware motion.
- **Commerce logic:** IDR pricing helpers, mixed-cart promo validation, reward leftover handling, team/rider referral rules covered by focused unit tests.
- **UX engineering:** Route-aware navigation veil, dual-strategy scroll locking (iOS vs desktop), URL-synced tabs, guest checkout snapshots with TTL.
