# Konstantin Kalitvyansky

**Team Lead Backend / Tech Lead / Engineering Manager**

📍 Moscow · 🌍 Remote / Hybrid · 💼 15+ years in engineering, 6+ years as Team Lead / de facto CTO

[Telegram: @kalitvyan](https://t.me/kalitvyan) · kalitvyan@yandex.ru · +7 (991) 118-18-88

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat&logo=clickhouse&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)

---

## About

Team Lead with 15+ years in software development and engineering management, leading teams of up to 14 people (backend, frontend, QA, analytics). Twice grew into a de facto CTO role without an initial formal title — stepped into non-working or non-existent products and shipped them to production on my own.

Launched fintech and crypto products with high-load architecture and integrations with international exchanges. I combine technical depth (PHP, Java, Node.js, Kubernetes) with a systematic approach to people management.

A combination rare for engineers — hands-on business ownership experience (CEO of a logistics company, 25 employees, 2013–2016) before moving into full-time development. I understand P&L and unit economics from lived experience, not textbooks.

---

## Experience — 15 years 5 months

### MobileUp — Lead Backend Developer
**July 2025 — present · St. Petersburg**

IT consulting/outsourcing. Presales, backend architecture design, technical design docs, coordination with external teams, task decomposition and technical leadership. 5 projects across different stacks — from mobile apps to BI analytics on ClickHouse.

<details>
<summary><strong>Key case — BI analytics pipeline ("Idu" project)</strong></summary>

Built an analytics pipeline combining data from the main database and Yandex AppMetrika into ClickHouse, feeding into Superset and Redash for reporting:

- Real-time Postgres → ClickHouse sync
- Direct ingestion of AppMetrika data (~5M rows/day) into ClickHouse
- No issues with performance, deduplication, or late-arriving data

**Honest failure case:** missed the deadline by 2x on this feature — the root cause was underestimating scope during presales (no prior BI experience on the team) and insufficient decomposition. Took ownership, explained the reasons to the client directly. Changed the estimation process afterward: more upfront research for unfamiliar domains, and risk buffers built in at the PM level, not just the engineering estimate.
</details>

**Stack:** PHP, Laravel, Yii2, TypeScript, NestJS, Java, Spring Boot, PostgreSQL, ClickHouse, Docker, RabbitMQ

---

### J'JO Finance — Team Lead (de facto CTO)
**October 2023 — June 2025 · Singapore · Fintech/Crypto, international startup**

Joined as Lead Backend, quickly grew into a de facto CTO role — reporting directly to the founder, full technical ownership of the product. Inherited a non-working MVP with zero users from an external team. **Shipped it to production and grew it to 30,000 MAU from scratch.**

<details>
<summary><strong>Key results</strong></summary>

- **Integration with 12 crypto exchanges** — rewrote the microservice in TypeScript using ccxt, built a custom adapter layer over business logic. Fast Connect integrations (OAuth-like) required obtaining broker status with exchanges and passing security audits
- **Time-to-market: 4 weeks → 10 days** — built a release process with feature flags, independent frontend/backend deploys, on-call bug rotation, and fully automated CI/CD
- **Telegram Mini App in 1 month** — the founder let go of the entire frontend team right before the task kicked off; assembled a temporary team through personal contacts and outsourcing, hit the deadline
- **Infrastructure migration** Digital Ocean → AWS to reduce latency to exchanges
- **5-tier referral system** with automated USDT payouts and fraud protection
- Led a team of **14 people** — hiring, onboarding, performance reviews, terminations
</details>

**Stack:** PHP, Laravel, Java, Spring Boot, Kubernetes, Helm, RabbitMQ, Redis, MySQL, Node.js, React, Next.js, Microservices, AWS, High Load

---

### ilink — Lead Backend Developer
**February 2023 — October 2023 · Tomsk**

GraphQL API Gateway on top of 10-20 NestJS microservices. Led the transition to TypeScript/NestJS. Payment integrations: Stripe, crypto payments (TRC20).

**Stack:** PHP, Yii2, Laravel, Docker, PostgreSQL, NestJS, GraphQL, RabbitMQ, Microservices, Redis, MongoDB

---

### MIR Logistics Center — Team Lead
**December 2019 — January 2023 · Tomsk**

Built a product from scratch, replacing an off-the-shelf 1C-based solution. Started as the sole developer — the team (2 backend, 1 frontend, QA, PM, UX/UI) was hired and grew around already-working code.

<details>
<summary><strong>Project details</strong></summary>

Domain: freight (FTL/LTL/rail/air), warehousing, GPS telematics integration (Movistar). Unique edge — had run a logistics business myself before this project, so I understood the domain as a former owner, not an outside analyst.

Built every development process from scratch: task intake, requirements gathering, code review, release cycle, CI/CD. No major production incidents over the entire period. Left once the product reached a stability plateau.
</details>

**Stack:** PHP, Laravel, MySQL, Docker, Redis

---

### Independent practice / entrepreneurship
**March 2012 — November 2019 · Tomsk**

Full-cycle web development: e-commerce stores, an online auction platform, corporate websites. Managed projects and client relationships independently.

**Stack:** PHP, Laravel, MySQL

---

### Glavdostavka (branch) — General Director
**2013 — 2016 · Tomsk**

Founded and ran a branch of a logistics company: LTL/FTL freight, warehousing (1,200 m² warehouse), **25 employees**, **5-10M RUB/month revenue**, leading position in the regional market.

Closed in 2014 due to the economic crisis. All obligations paid in full, in priority order: employees → drivers → small contractors → large contractors.

---

### Kontek-Soft — Software Engineer
**September 2006 — September 2007 · Tomsk**

First commercial development experience: PHP, ASP.NET, Delphi.

---

## Education

| Year | Institution | Field |
|---|---|---|
| 2023 | OTUS | Team Lead (professional development course) |
| 2020 | Tomsk State University | Organization Management (Faculty of Economics) |
| 2008 | Siberian State Medical University | Medical Cybernetics |

---

## Skills

**Technical:** PHP, Laravel, Yii2, TypeScript, NestJS, Java, Spring Boot, Node.js, Kubernetes, Docker, PostgreSQL, MySQL, ClickHouse, RabbitMQ, Redis, GraphQL, CI/CD, Git, Linux, Microservices, High Load

**Management:** engineering management, building teams from scratch (up to 14 people), hiring and onboarding, performance reviews and KPIs, presales and technical scoping, agile (Scrum/Kanban), roadmap planning, working with distributed and external teams

**Languages:** Russian — native, English — B2

---

<p align="center"><i>Russian version: <a href="./resume.ru.md">resume.ru.md</a></i></p>
