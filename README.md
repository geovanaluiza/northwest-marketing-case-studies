# Northwest University Marketing — Case Studies

> Production work I contributed to as a **Software Engineer Student Worker, Marketing** at Northwest University (Kirkland, WA). The code lives in private university repositories — this repo documents the products, my role, and the engineering decisions. No proprietary code or internal data is included.

**Stack across these projects:** Nuxt 3/4 · Vue · TypeScript · Tailwind CSS · backend APIs · Neon (PostgreSQL) · Python/FastAPI · Vercel · Microsoft Azure

## The 11 projects I contributed to

| Project | What it is | Stack |
|---|---|---|
| **Campus Displays & Kiosks** | Interactive 10-screen touchscreen experience for 43″ campus displays + admin dashboard (backend API + Neon database) so non-developers can update content | Nuxt 3 monorepo, TypeScript, Tailwind, backend API, Neon (PostgreSQL), Vercel |
| **Marketing Request Chatbot** | AI chat assistant that turns staff marketing requests into structured, actionable tasks | Nuxt 4, TypeScript |
| **Transfer Credit Evaluation** | Prototype matching external courses to Northwest equivalents for transfer students, using text-similarity matching | HTML/CSS/JS |
| **Swoop Shop** | Pickup-only showcase for university gear with reservations | Nuxt 3, TypeScript, Tailwind |
| **NUhope** | Counseling center marketing site with booking/forms | Nuxt, TypeScript, Tailwind |
| **International Admissions** | Multilingual admissions site in 6 languages with inquiry forms | Nuxt 4 + i18n |
| **Online Programs** | Marketing site for Northwest's online programs | Nuxt/Vue |
| **Mentor Teaching** | Training/tools site for mentor teachers | Nuxt/Vue |
| **Reporting Dashboards** | Internal marketing/enrollment reporting dashboards | Nuxt 4, TypeScript |
| **QR Redirect Service** | QR-code redirects with campaign/UTM analytics and admin | Nuxt 4, TypeScript |
| **Business Study** | Business program project site | Nuxt/Vue |

Plus, across the team: a scholarship calculator and an AI admissions chatbot that answers prospective students from approved university content, with human handoff when it shouldn't guess.

## Featured case studies

### Campus Displays & Kiosks
A walk-up, touch-first experience for visitors who have never seen the interface and will use it for under a minute. Key decisions: large tap targets and minimal typing; an inviting idle/attract state with a clean reset between sessions so no visitor inherits the previous visitor's place; type and contrast tuned for a 43″ screen read standing in bright hallway light. Behind the displays is a full-stack admin dashboard: a backend API with a Neon (PostgreSQL) database stores and serves the display content, so non-developers can update what the kiosks show without a deploy — the screens are not hard-coded pages.

### Marketing Request Chatbot
Staff requests arrive messy and incomplete. The chatbot guides requesters conversationally and produces a structured task the Marketing team can act on — AI as intake, not as a gimmick.

### Transfer Credit Evaluation
Transfer students need to know how their previous coursework maps to Northwest. The prototype matches external course descriptions to Northwest equivalents via text similarity, turning a manual advising lookup into a fast first answer.

### AI Admissions Chatbot
Prospective students ask questions at night, on weekends, from other time zones. Design priority: grounded answers from approved university content, and an honest "I don't know — here's who to ask" with human handoff for personal or out-of-scope questions (aid, visas, transcripts). Guardrails first — the same discipline I applied to output validation in [Cortex](https://cortex.northwestu.dev).

### Scholarship Calculator
"How much will this actually cost me?" is the highest-stakes question a prospective student asks. The calculator frames results as an estimate with visible assumptions and a clear next step to talk to admissions — accuracy and trust over a false-precision number.

## What I learned
Shipping production software inside a real institution: designing for public, touch-only devices with no second chance to explain the UI; building AI features where the guardrails are the product; and making tools non-developers can operate without me.

---
*Built as part of my role at Northwest University; code and internal data are private. This page describes the products and my contribution.*

**More:** [Portfolio](https://www.geovanafranca.dev) · [Cortex — live AI app](https://cortex.northwestu.dev) · [LinkedIn](https://www.linkedin.com/in/geovanaluiza)
