# Northwest University Marketing — Case Studies

> Production work I contributed to as a **Software Engineer Student Worker, Marketing** at Northwest University (Kirkland, WA). The code lives in private university repositories — this repo documents the products, my role, and the engineering decisions. No proprietary code or internal data is included.

**Stack across these projects:** Nuxt 3/4 · Vue · React · TypeScript · JavaScript · Python · Tailwind CSS · Nitro/backend APIs · Neon (PostgreSQL) · Upstash Redis · Vercel

## The 9 projects I contributed to

Seven repositories carry my commits; I also contributed to Reporting Dashboards and Business Study without commits in those repositories.

| Project | What it is | Stack |
|---|---|---|
| **Campus Displays & Kiosks** | Interactive touchscreen experience for 43″ campus displays + admin dashboard (backend API + Neon database) so non-developers can update content | Nuxt 3/Vue + TypeScript displays, React 18/Vite/TypeScript admin, backend API, Neon (PostgreSQL) |
| **Marketing Request Chatbot** | AI chat assistant that turns staff marketing requests into structured, actionable tasks | Nuxt 4/Vue, TypeScript, Nitro server API backend, Neon (PostgreSQL), Tailwind/Nuxt UI |
| **Transfer Credit Evaluation** | Tool matching external courses to Northwest equivalents for transfer students, using text-similarity matching | Vanilla JavaScript/HTML/CSS + Python tooling (TF-IDF), localStorage |
| **Swoop Shop** | Pickup-only showcase for university gear with reservations | Nuxt 3, Vue 3, TypeScript (static, no backend/database) |
| **NUhope** | Counseling center marketing site | Nuxt 4, Vue 3, TypeScript, Nuxt UI, Tailwind |
| **International Admissions** | Multilingual admissions site with inquiry forms | Nuxt 4/Vue, TypeScript, @nuxtjs/i18n, Nitro server API, Zod |
| **Mentor Teaching** | Training/tools site for mentor teachers | JavaScript, Python, HTML/CSS, Vercel |
| **Reporting Dashboards** *(contributed, no commits)* | Internal marketing/enrollment reporting dashboards | Nuxt 4, JavaScript, Neon (PostgreSQL), Upstash Redis, Salesforce |
| **Business Study** *(contributed, no commits)* | Business program project | — |

## Featured case studies

### Campus Displays & Kiosks
A walk-up, touch-first experience for visitors who have never seen the interface and will use it for under a minute. Key decisions: large tap targets and minimal typing; an inviting idle/attract state with a clean reset between sessions so no visitor inherits the previous visitor's place; type and contrast tuned for a 43″ screen read standing in bright hallway light. Behind the displays is a full-stack admin dashboard: a backend API with a Neon (PostgreSQL) database stores and serves the display content, so non-developers can update what the kiosks show without a deploy — the screens are not hard-coded pages.

### Marketing Request Chatbot
Staff requests arrive messy and incomplete. The chatbot guides requesters conversationally and produces a structured task the Marketing team can act on — AI as intake, not as a gimmick. Built full-stack: Nuxt 4/Vue frontend, Nitro server API backend, and Neon PostgreSQL.

### Transfer Credit Evaluation
Transfer students need to know how their previous coursework maps to Northwest. The tool matches external course descriptions to Northwest equivalents via text similarity (TF-IDF, with Python tooling), turning a manual advising lookup into a fast first answer.

## What I learned
Shipping production software inside a real institution: designing for public, touch-only devices with no second chance to explain the UI; building AI features where the guardrails are the product; and making tools non-developers can operate without me.

---
*Built as part of my role at Northwest University; code and internal data are private. This page describes the products and my contribution.*

**More:** [Portfolio](https://www.geovanafranca.dev) · [Cortex — live AI app](https://cortex.northwestu.dev) · [LinkedIn](https://www.linkedin.com/in/geovanaluiza)
