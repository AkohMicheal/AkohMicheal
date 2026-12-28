# Hi, I'm Micheal Akoh-Idoko 👋
**Full-Stack Software Engineer | Next.js, React, TypeScript, AI Systems & Production Web Platforms**  
Lagos, Nigeria (GMT+1) · Founder at **AkohTech Labs** · Open to Global Remote Roles & Contracts

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-michealakohportfolio.vercel.app-16a34a?style=flat-square&logo=vercel&logoColor=white)](https://michealakohportfolio.vercel.app/)
[![PageAssay](https://img.shields.io/badge/Live_SaaS-pageassay.com-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://pageassay.com/)
[![MariRealty](https://img.shields.io/badge/Live_Platform-marirealty.ng-0B192C?style=flat-square&logo=googlechrome&logoColor=white)](https://www.marirealty.ng/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-micheal--akoh-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/micheal-akoh)
[![Kaggle](https://img.shields.io/badge/Kaggle_Models-akohmicheal-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/akohmicheal/models)
[![Email](https://img.shields.io/badge/Email-akohmicheal%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:akohmicheal@gmail.com)

---

I architect, build, and operate production web applications, SaaS products, and full-stack AI systems. I care deeply about real-world security (SSRF defense, strict PostgreSQL RLS, HMAC webhook verification), Core Web Vitals, technical SEO, and shipping software that people actually use in production.

Currently building and operating **[PageAssay](https://pageassay.com/)** (a pre-launch website conversion, technical SEO, and security audit SaaS) and **[MariRealty](https://www.marirealty.ng/)** (an institutional real estate advisory & cooperative land-banking platform in Lagos, Nigeria). With full overlap across European (GMT/CET) and US East Coast working hours, I'm open to full-time remote software engineering roles and select contract engagements.

---

## 🌐 Live Production Platforms (Active & Managed)

### 1. [PageAssay — 30-Second Pre-Launch Website Audit, Technical SEO & Conversion Readiness SaaS](https://pageassay.com/)
> **Automated pre-launch landing page teardown for indie founders, SaaS teams, and marketers — built and operated by AkohTech Labs.**

* **Live Product:** [pageassay.com](https://pageassay.com/) · [Free OG Social Preview Simulator](https://pageassay.com/tools/og-preview) · [Free Meta Tag & Rich Snippet Generator](https://pageassay.com/tools/meta-tag-generator) · [Documentation](https://pageassay.com/docs)
* **Stack:** Next.js 16 (App Router, Turbopack), React 19, TypeScript (`strict`), Tailwind CSS v4, `shadcn/ui`, Supabase PostgreSQL (Strict RLS & Auth), Upstash Redis, Google PageSpeed Insights API v5, Vercel AI SDK, Polar.sh, Resend.
* **What It Does & The Engineering Behind It:**
  * **40+ Plain-English Pre-Launch Checks:** Audits any public landing page across **Messaging & Conversion**, **Search Visibility & Technical SEO**, **Trust & Legitimacy** (SPF/DMARC, legal pages), **Mobile & Core Web Vitals**, and **Technical & Security Headers** (HSTS, CSP, leaked API secret detection) — producing a `0–100` Launch Score and `A+`–`F` grade in under 30 seconds.
  * **SSRF-Hardened Audit Engine:** Built a custom `undici` scanner with DNS pre-resolution, IPv4/IPv6 private & CGNAT CIDR blocklists, connect-time IP pinning (`createPinnedLookup`), manual 3-hop redirect validation, 8s timeouts, and 2 MB streaming caps.
  * **Strict Data Isolation & Caching:** Enforced PostgreSQL Row-Level Security (RLS) separating public scorecards (`/report/[slug]` with dynamic `next/og` badges) from paid AI Fix Packs & hero copy rewrites, backed by Upstash Redis 6-hour scan caching and per-IP rate limiting.
  * **Idempotent Billing & Refund Automation:** Integrated Polar.sh Merchant of Record with Standard Webhooks HMAC SHA-256 signature verification, guest checkout reconciliation via magic links, and automated `order.refunded` access revocation.
* **Status:** **Live & Active** *(Commercial SaaS; repository is private)*

---

### 2. [MariRealty — Institutional Real Estate Advisory & Cooperative Land-Banking Platform](https://www.marirealty.ng/)
> **High-performance real estate advisory, verified Lagos property discovery, and Real Estate Cashback Cooperative (RECB) investment platform for local and diaspora buyers.**

* **Live Platform:** [www.marirealty.ng](https://www.marirealty.ng/) · [Source Code](https://github.com/AkohMicheal/realtor-platform)
* **Stack:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Sanity v6 (Embedded Backoffice Studio), Supabase PostgreSQL, Resend, Three.js, GSAP, Vercel Analytics & Speed Insights.
* **What It Does & The Engineering Behind It:**
  * **RECB Yield Cashback Simulator:** Interactive mathematical calculator estimating exact net cashback payouts across standardized 12-month and 24-month cooperative tenures with instant pre-filled WhatsApp prospectus deep-links.
  * **Verified Property Inventory & Title Transparency:** Showcases vetted properties across Lagos, Epe, and Lekki with legal title metadata (*Governor's Consent*, *C of O*, *Gazette*, *Government Allocation*), structured outright vs. installment payment plans, and an embedded Sanity CMS studio at `/backoffice`.
  * **Omnichannel Lead Pipeline & Conversion Attribution:** Zod-validated Next.js API route archiving investor inquiries in Supabase and dispatching instant HTML email alerts via Resend, paired with GA4, Meta Pixel, and JSON-LD (`RealEstateAgent`, `LocalBusiness`, `RealEstateListing`) structured data for organic search visibility.
* **Status:** **Live & Active** · [Visit MariRealty](https://www.marirealty.ng/) · [Source Code](https://github.com/AkohMicheal/realtor-platform)

---

## 🧪 Research, Archived Client Work & Architecture Demos

### 3. [Dual-Stream Deepfake Detection System](https://github.com/AkohMicheal/Deepfake-Complete-WebApp-Project)
> **End-to-end media forensics platform combining spatial CNNs with frequency-domain DCT analysis and Grad-CAM explainability.**

* **Stack:** Python, TensorFlow/Keras, OpenCV, Discrete Cosine Transform (DCT), FastAPI, Next.js, Docker.
* **The Build:**
  * **Dual-Stream Forensic Pipeline:** Combines spatial visual artifact detection with frequency-domain spectrum analysis to expose subtle blending boundaries and compression artifacts that fool single-stream classifiers.
  * **Explainable AI (XAI):** Integrated Grad-CAM to render real-time visual heatmaps directly on suspected facial crops, giving transparent visual justification behind confidence scores.
  * **Decoupled Inference Backend:** FastAPI microservice supporting chunked video frame extraction and batched model inference feeding an asynchronous Next.js interface.
* **Links:** [Source Code](https://github.com/AkohMicheal/Deepfake-Complete-WebApp-Project) · [Vercel Demo](https://deepfake-scanner-web.vercel.app/) · [Kaggle Models](https://www.kaggle.com/akohmicheal/models)

---

### 4. [FMCG Festival — High-Concurrency Event Ticketing Platform](https://fmcg-festival.vercel.app/) *(Past Event · Archived)*
> **Production multi-tier event registration and vendor ticketing platform built for the FMCG Festival.**

* **Stack:** Next.js (App Router), TypeScript, Tailwind CSS, Supabase, Drizzle ORM, Paystack, Sanity CMS.
* **The Build:**
  * **Edge Infrastructure:** Configured DNS apex/CNAME routing onto Vercel edge networks with automated SSL termination and Sanity headless CMS + ISR for LCP < 1.1s and zero CLS.
  * **Idempotent Payments:** Secured Paystack webhook ingestion with cryptographic signature verification and database locks to prevent duplicate ticket issuance during registration spikes.
* **Links:** [Archived Vercel Preview](https://fmcg-festival.vercel.app/) *(Event concluded; live checkout/webhooks disabled; client code is proprietary)*

---

### 5. [AkohGrid — Distributed Event-Driven Commerce Monorepo](https://github.com/AkohMicheal/AkohGrid)
> **Microservices commerce architecture coordinated via an Apache Kafka event bus.**

* **Stack:** Turborepo, Next.js 15 (App Router), React 19, TypeScript, Node.js (Express 5 / Hono), Apache Kafka, Supabase (PostgreSQL), Drizzle ORM, Docker.
* **The Build:**
  * **Event-Driven Choreography:** Decoupled order fulfillment and notifications from checkout using Kafka topics (`payment.successful`, `order.created`).
  * **Dual-Gateway Webhooks:** Engineered Stripe and Paystack (HMAC SHA512) webhook verification backed by transaction idempotency locks and a shared `@repo/db` Drizzle schema.
* **Links:** [Source Code](https://github.com/AkohMicheal/AkohGrid) · [Vercel Preview](https://akoh-grid.vercel.app/)

---

### 6. [AkohFlow (FocusPaws) — Cross-Platform Productivity & Companion Engine](https://github.com/AkohMicheal/AkohFlow)
> **Gamified cross-platform task manager for Android and Web built with React 19, Capacitor 8, Flask, and Supabase.**

* **Stack:** React 19, Tailwind CSS v4, Capacitor 8 (Android), Python Flask, Supabase (PostgreSQL), SQLAlchemy, Google AdMob.
* **The Build:**
  * Compiled a single React 19 codebase into native Android APKs via Capacitor 8 with hardware back-button interception, critter energy mechanics, and AdMob rewarded monetization.
* **Links:** [Source Code](https://github.com/AkohMicheal/AkohFlow) · [Vercel Preview](https://focuspawakoh.vercel.app/)

---

### 7. [Akoh Inference API — Production ML Inference Microservice](https://github.com/AkohMicheal/akoh-inference-api)
> **Containerized FastAPI inference service serving clinical diagnostic and industrial telemetry models.**

* **Stack:** Python 3.11, FastAPI, Pydantic v2, scikit-learn, Docker, Uvicorn, Pandas.
* **The Build:** Strict Pydantic v2 runtime boundary validation, dynamic `.pkl` pipeline loader via `joblib`, and minimal `python:3.11-slim` Docker packaging with interactive OpenAPI docs.
* **Links:** [Source Code](https://github.com/AkohMicheal/akoh-inference-api)

---

### 8. [Akoh Chat SDK — Embeddable Support Intelligence Runtime](https://github.com/AkohMicheal/akoh-chat-sdk)
> **Lightweight multi-domain customer intelligence runtime and zero-dependency embeddable chat widget.**

* **Stack:** Python 3.11, FastAPI, Scikit-Learn, Pydantic v2, Vanilla JS Widget, Docker.
* **The Build:** Domain-partitioned intent classification (E-Commerce, SaaS, General), `/v1/feedback` continuous learning hook, and single `<script>` tag vanilla JS widget.
* **Links:** [Source Code](https://github.com/AkohMicheal/akoh-chat-sdk)

---

## 🛠️ Technical Toolkit

- **Frontend:** Next.js 16 (App Router, SSR, ISR, RSC), React 19, TypeScript, Tailwind CSS v4, `shadcn/ui`, Framer Motion, GSAP.
- **Backend & Data:** Node.js, Python (FastAPI, Flask), PostgreSQL, Supabase (Auth & Strict RLS), Upstash Redis, Drizzle ORM, Apache Kafka.
- **AI, Payments & CMS:** Vercel AI SDK, TensorFlow/Keras, OpenCV, Polar.sh, Paystack, Stripe, Resend, Sanity CMS.
- **Infrastructure & Quality:** Docker, Vercel Edge CDN, Vitest, GitHub Actions, Technical SEO & Core Web Vitals Optimization.
