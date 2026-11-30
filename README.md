# Hi, I'm Umut 👋

## Software Engineer | TypeScript · React · Next.js · NestJS · Python | Real-time Data, IoT & Regulated Life-Sciences Systems

I build web applications and the services behind them: real-time dashboards, multi-tenant SaaS, IoT
telemetry, and traceability systems for GxP-regulated pharmaceutical environments. Open to
software-engineering roles across the React, Node, and Python ecosystems.

📍 Tampa, FL · 🌐 [utoker.com](https://www.utoker.com)

---

## 🚀 Featured Projects

### [airmon](https://airmon.utoker.com): Air-Quality Monitor on a Raspberry Pi

A Raspberry Pi 4 samples three sensors every 5 seconds and streams the readings to a FastAPI service
that stores them in SQLite, serves a React + Recharts dashboard, and drives a DIY air purifier. It
runs unattended at [airmon.utoker.com](https://airmon.utoker.com).

* **Sensor drivers on `pyserial` and `smbus2` alone:** Sensirion SPS30 particulates (UART, SHDLC
  framing), Winsen MH-Z19B CO₂ (UART), and GY-21 temperature/humidity (I²C), without
  Blinka/CircuitPython.
* **Replay-safe ingestion:** every reading gets a UUID and lands in a local SQLite queue first. It is
  marked sent only after a 2xx and retried with exponential backoff (2 s to 120 s), and the server's
  primary key turns a replayed reading into a counted duplicate instead of a double insert, so
  readings survive server restarts.
* **Closed-loop purifier control:** the server maps the 5-minute PM2.5 average through a
  piecewise-linear curve to a fan duty. An ESP32 running ESPHome polls it every 30 s, ramps its PWM
  fans at most 10 points per step, falls back to a fixed 40% after 4 failed polls, and reports fan
  RPM. Home Assistant triggers a boost during Litter-Robot visits.
* **Tiered time-series storage:** raw readings for 14 days, 1-minute aggregates for 90 days, and
  1-hour aggregates indefinitely; range queries pick the finest tier that fits a 2,000-point budget.
  A daily systemd job rolls raw rows up. Before each prune, a check confirms that every bucket about
  to lose rows is fully counted in the tier above, and refuses to prune otherwise.

_Tech_: Python, FastAPI, Pydantic, Uvicorn, SQLite, pyserial/smbus2, React 19 + Recharts (Vite, TypeScript), ESP32 + ESPHome, pytest, GitHub Actions (self-hosted runner)
&nbsp;·&nbsp; [Repo](https://github.com/utoker/airmon)

Deployment for airmon runs on my own hardware via [**homelab**](https://github.com/utoker/homelab):
systemd services and timers, Caddy with automatic TLS behind Cloudflare, Cloudflare dynamic DNS,
nightly backups mirrored to Cloudflare R2 (secrets and Home Assistant data GPG-encrypted), and a
healthchecks.io dead-man's switch that checks the whole chain from sensor to public URL.

---

### [Reqq.cc](https://reqq.cc): Privacy-minded URL Shortener

A link shortener with custom slugs. Each redirect resolves through a Postgres function and counts
the click atomically in a stored procedure, off the response path, so the visitor never waits on the
write. Row-Level Security limits link reads to their owners, and Upstash Redis
rate-limits per IP in tiers (redirects 100/min, link creation 10/min, auth 5/min). Rebuilt from a
Pages Router / Prisma / PlanetScale v1 into App Router + Supabase, with forms on Server Actions and
React 19 `useActionState`.

![Reqq.cc Screenshot](./public/reqqcc.gif)

_Tech_: Next.js 16, React 19, TypeScript, Supabase (Postgres), Upstash Redis, Vitest
&nbsp;·&nbsp; [Repo](https://github.com/utoker/link-shortener)

---

### [LaunchKit](https://saas-boilerplate-utokers-projects.vercel.app): SaaS Boilerplate

A SaaS starter built 0-to-1 as a single Next.js app on Vercel: per-user data isolation through
PostgreSQL Row-Level Security, Stripe Checkout and Customer Portal with 3 webhook event types, and
streaming AI chat over SSE. The free plan's 100 AI messages a month are
counted in Postgres and checked before each model call. Vitest + RTL tests cover the DAL, server
actions, Stripe webhooks, and chat UI.

_Tech_: Next.js 16, React 19, TypeScript (strict), Supabase, Stripe, Anthropic Claude via Vercel AI SDK, Vitest
&nbsp;·&nbsp; [Repo](https://github.com/utoker/launchkit)

---

### [ColdTrace](https://www.utoker.com/projects/coldtrace): Real-time IoT Cold-Chain Monitoring

A vaccine cold-chain monitoring platform that streams simulated sensor telemetry to a dashboard with
interactive maps, excursion alerts, and compliance analytics, using GraphQL subscriptions over
WebSockets with Redis Pub/Sub fan-out. In the repo's stress test, 150 writes/sec fanned out to 30
subscribers with p95 write latency under 350ms. The Recharts dashboards sit over 100K+ stored
readings, and each chart computes its stats in the browser from at most 1,000 readings per device.
A Node.js simulation engine generates the synthetic sensor data.

[![ColdTrace demo: a temperature excursion appears live on the map and as an alert](./public/coldtrace_demo.gif)](https://www.utoker.com/projects/coldtrace)

▶️ [Watch the full 1-minute demo](https://www.utoker.com/projects/coldtrace) &nbsp;·&nbsp; _Archived: the live site is retired._

_Tech_: Next.js 15, React 19, TypeScript, Apollo GraphQL (WebSocket subscriptions), Redis Pub/Sub, Prisma, PostgreSQL, Recharts, Leaflet, Turborepo, Docker
&nbsp;·&nbsp; [Repo](https://github.com/utoker/coldtrace)

---

## 👨‍💻 About Me & My Stack

* **Current work:** Technical Specialist (Contract) at **Advanco SA**, supporting and implementing
  GxP-regulated MES/LES deployments for enterprise pharmaceutical clients: Level 2 production
  support, version upgrades, connector integrations, and IQ/OQ qualification protocols with site
  acceptance testing (SAT).
* **Previously:** Full-Stack Engineer (Contract) at **Tracius**, the sole engineer building a
  multi-tenant pharmaceutical serialization platform 0-to-1 as a demo-ready MVP: a Turborepo monorepo
  (NestJS, Next.js, Prisma, PostgreSQL) with EPCIS event capture and a GS1-conformant Digital Link
  resolver.
* **Core stack:** TypeScript, React, Next.js, Node.js, NestJS, GraphQL, Prisma, PostgreSQL, Redis,
  Python (FastAPI/Django), Docker, AWS, Azure, Zustand, Recharts, Leaflet.
* **Domain:** GxP · GAMP 5 · 21 CFR Part 11 · DSCSA · EU FMD · GS1 Digital Link · EPCIS · MES/LES ·
  serialization & track-and-trace.
* **Education & certs:**
  * M.S. Software Engineering (Domain-Driven Design), Western Governors University, 2026
  * AWS Certified Cloud Practitioner
  * Microsoft Azure Fundamentals (AZ-900)
  * Apollo GraphQL Associate

---

## 🔥 GitHub Stats

![GitHub Streak](https://github-readme-streak-stats.herokuapp.com?user=utoker&theme=dracula)

---

## 🐍 Contribution Graph

![Snake animation](./public/github-user-contribution.svg)

---

## 🙋 Let's Connect

[Email](mailto:utoker@gmail.com) · [Website](https://www.utoker.com) · [GitHub](https://github.com/utoker) · [LinkedIn](https://www.linkedin.com/in/utoker/)
