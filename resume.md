# Shourov Chakraborty

Full Stack, Cloud & Systems Engineer  
Dhaka, Bangladesh · cbshourov@gmail.com · +8801638688563 · [sudored.xyz](https://sudored.xyz) · [github.com/sudoR3D](https://github.com/sudoR3D) · [x.com/cb_shourov](https://x.com/cb_shourov)

## Summary

Full Stack, Cloud, and Systems Engineer specializing in end-to-end web products, automated Linux/Docker provisioning, and event-driven backend architectures. At SNBD Host, engineered webhook-driven container provisioning and a zero-data-loss container migration engine—cutting manual setup from ~20 minutes to under 1 minute while isolating host credentials from the billing layer. Ships production systems across TypeScript, React, Next.js, Remix, Node.js, PHP/Laravel, Go, PostgreSQL, MySQL, Redis, and Docker. Solo creator of EzyForm (AI form SaaS with MCP) and author of Kyoka (open-source SaaS entitlements engine) and Hive (Go + Docker PaaS container runtime).

## Skills

**Infra, Cloud & DevOps:** Docker, Docker Compose, Linux (Ubuntu/Debian), Bash, Reverse Proxies (nginx, Caddy, Traefik), Git, GitHub Actions, CI/CD, AWS, Oracle Cloud  
**Backend & Systems:** Node.js, TypeScript, PHP, Laravel, Go, Python, Hono, Prisma ORM, REST APIs, WebSockets, Event-Driven Webhooks  
**Databases & Messaging:** PostgreSQL, MySQL, Redis (queues & pub/sub), SQLite  
**Frontend:** React, Next.js (SSR/SSG), Remix, JavaScript, Tailwind CSS, HTML5, CSS3, Bootstrap  
**Platforms & Integrations:** WHMCS, n8n, OpenClaw, Stripe, Model Context Protocol (MCP), Better Auth, Clerk, Zod, Cloudinary, WordPress (Site Editor, Block Editor, Elementor, custom themes)

## Experience

**Software Engineer, Automation & Provisioning — SNBD Host**  
May 2026 – Present · Part-time remote  

- Eliminated ~20 minutes of repetitive manual setup per customer order down to under 1 minute (n8n) and ~15 seconds (OpenClaw) by engineering webhook-driven Docker Compose provisioning on Linux hosts
- Architected a zero-data-loss **Legacy Container Adoption & Migration Engine**: audited unmanaged customer stacks (ex-PUQ), migrated encryption keys and database mounts (`/mnt/{domain}-db`), and hot-swapped runtime stacks into declarative compose manifests
- Built production WHMCS billing modules executing create, suspend, resume, resize, and terminate through signed webhooks—keeping root SSH credentials completely off the billing layer, preserving volumes on suspend, and updating resource limits without touching disk
- Shipped a customer control panel (environment configuration, password reset, live metrics, and browser terminal) with 90-second single-container JWTs via a Node.js WebSocket proxy
- Engineered multi-tier runtime plans (SQLite, PostgreSQL, Redis+workers) with per-container CPU/RAM caps, optional AI Assistant sidecars, and automated reverse proxy routing (nginx, Caddy, Traefik)
- Shipped managed OpenClaw hosting with digest-pinned container versions, snapshot/keep/restore upgrades, live model selector, BYOK keys, and a WHMCS addon for GHCR import and fleet versioning
- Case study: [sudored.xyz/casestudy/managed-apps-hosting](https://sudored.xyz/casestudy/managed-apps-hosting)

## Projects

**EzyForm** — AI-assisted form builder and autonomous agent platform with MCP · [ezyform.app](https://ezyform.app)
- Built and deployed the live freemium SaaS solo on React, TypeScript, Remix, Prisma, PostgreSQL, and Docker—owning database schema, Clerk auth, Cloudinary media, Zod validation, and email verification
- Shipped AI-powered form generation, a drag-and-drop builder with real-time preview, webhook event delivery, and a custom Model Context Protocol (MCP) server so AI agents (Claude, OpenClaw, Hermes) can create schemas, publish forms, and query responses

**Kyoka** — Reusable entitlements library and hosted multi-tenant control plane (early development) · [github.com/sudoR3D/kyoka](https://github.com/sudoR3D/kyoka)
- Published `@kyoka-js/kyoka` and `@kyoka-js/stripe` (`0.1.2`, MIT) on npm to eliminate repetitive SaaS billing and feature-gating boilerplate: Stripe or generic payment events flip entitlement status, and `check` returns JSON plus an ES256 JWT verified via JWKS
- Building the hosted control plane (private, early development): multi-tenant Hono `/v1` API and Next.js operator console in one Bun process on PostgreSQL—hashed API keys, per-tenant Stripe webhook ingress, plan management, subject inspection, overrides, Better Auth, and envelope-encrypted secrets

**Hive** — Self-hostable PaaS & container runtime for Telegram bots · [github.com/sudoR3D/Hive](https://github.com/sudoR3D/Hive) · [hive-snowy-nine.vercel.app](https://hive-snowy-nine.vercel.app)
- Built a Go + React platform deploying isolated Docker/Podman containers from code or GitHub repositories on PostgreSQL
- Implemented real-time build log streaming via WebSockets, automated health probes, and process isolation

**Luca D'Alberto** — Official website for the Italian composer · [lucadalberto.com](https://lucadalberto.com)
- Built a custom WordPress theme in the Site Editor (block builder) for the composer's official web presence
- Shipped discography, film and advertising credits, streaming platform links, and newsletter synchronization

**ELI5** — AI plain-language explainer (Hackathon build) · [github.com/sudoR3D/eli5](https://github.com/sudoR3D/eli5) · [eli5-tawny.vercel.app](https://eli5-tawny.vercel.app)
- Built a TypeScript web application turning complex text into clear explanations (Cursor Users Community Bangladesh & Stripe Community Bangladesh hackathon, Aug 2026)

**Open Source & WordPress Work** · [github.com/sudoR3D](https://github.com/sudoR3D)
- **RedNotes** ([github.com/sudoR3D/RedNotes](https://github.com/sudoR3D/RedNotes)): Full-stack notes app built with React, TypeScript, Remix, Prisma, PostgreSQL, and Tailwind CSS
- **Smooth Scroll to Anchor for WP** ([github.com/sudoR3D/Smooth-Scroll-to-Anchor-for-WP](https://github.com/sudoR3D/Smooth-Scroll-to-Anchor-for-WP)): Public WordPress plugin alongside custom WordPress client sites (block editor, Elementor, custom themes)
- **Case Studies & Templates:** Public engineering write-ups ([github.com/sudoR3D/Case-Studies](https://github.com/sudoR3D/Case-Studies)) and WHMCS template ([github.com/sudoR3D/snbdhost-whmcs-template](https://github.com/sudoR3D/snbdhost-whmcs-template))

## Education

**Diploma in Engineering, Electro-Medical Technology** — Sylhet Polytechnic Institute  
July 2017 – July 2022
