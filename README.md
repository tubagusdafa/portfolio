# tebe.dev — Personal Engineering Portfolio & CMS

Personal developer portfolio and PostgreSQL-backed Markdown CMS for **Tubagus Dafa Izza Fariz** (Computer Engineering, DTE FTUI), live at **[https://tebe.dev](https://tebe.dev)**.

## Overview

- **Public Showcase (`/` & `/projects/[slug]`):** Dynamic 2-column project gallery with live iframe embeds, video/image case studies, and Markdown writeups.
- **Admin CMS (`/admin`):** Authenticated project management interface (NextAuth) supporting full CRUD, Markdown editing (`@uiw/react-md-editor`), and media uploads via Vercel Blob (`@vercel/blob`).
- **Contact & Scheduling (`/contact`):** Formspree proposal intake form alongside an embedded Cal.com scheduling widget.

## Tech Stack

- **Framework:** Next.js 16 (App Router, Server Actions), React 19 + React Compiler, TypeScript 5
- **Styling & Motion:** Tailwind CSS v4, GSAP (`@gsap/react`), Framer Motion, OGL WebGL shader backdrop
- **Database & Storage:** Neon PostgreSQL via Prisma 7 (`@prisma/adapter-pg`, `pg`), Vercel Blob
- **Authentication & Hosting:** NextAuth v4, deployed on Vercel

## Local Development

```bash
npm install
npx prisma generate
npm run dev
```

Configure `DATABASE_URL`, NextAuth secrets, and `BLOB_READ_WRITE_TOKEN` in `.env` before running locally.

## Related Flagship Repositories

- **[SIGAP](https://sigap.help)** — Production AI-in-the-loop civic complaint platform (Fastify, Next.js, PostgreSQL/PostGIS, Kimi/Jev AI worker; private team repo).
- **[TARS](https://github.com/tubagusdafa/tars)** — Python streaming LLM CLI chatbot with offline `mlx-whisper` STT and 26 unit tests.
- **[Rimula Agents](https://github.com/davidalexander24/rimula-agents)** — Top 10/78 UI Hackathon 2026 skincare formulation RAG & local Qwen3 copilot.
- **[Prime Capital Ledger](https://github.com/davidalexander24/Prime-Capital-Ledger)** — Full-stack investment ledger with automated PDF statement ingestion and Upstash Redis caching.
