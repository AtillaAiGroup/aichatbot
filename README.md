<div align="center">

![AI Chatbot overview — streaming chat, tool calling and artifacts panel](docs/assets/overview.svg)

# AI Chatbot

**A production-grade, full-stack AI chatbot application — streaming chat, tool calling,
artifacts, auth, and persistent history — built on Next.js 16 and the Vercel AI SDK.**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org)
[![AI SDK](https://img.shields.io/badge/AI_SDK-6-blue)](https://ai-sdk.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![License](https://img.shields.io/badge/License-Apache_2.0-green)](LICENSE)
[![AtillAI](https://img.shields.io/badge/By-AtillAI-orange)](https://atillai.ir)

[Features](#features) · [Architecture](#architecture) · [Quickstart](#quickstart) ·
[Configuration](#configuration) · [Docs](docs/architecture.md) · [Contributing](CONTRIBUTING.md)

</div>

![AI Chatbot architecture — client, server, AI Gateway and data layers](docs/assets/architecture.svg)

> **Attribution.** This repository is AtillAI's maintained deployment of the open-source
> [Vercel AI Chatbot template](https://github.com/vercel/ai-chatbot) (Apache-2.0, © Vercel, Inc. —
> see [LICENSE](LICENSE)). We keep upstream attribution intact and document our configuration,
> deployment, and product direction on top of it. If you want the pristine template, start upstream;
> if you want a ready-to-run, documented instance with a roadmap toward Persian-first chat, start here.

## Why this repo

Most chatbot demos stop at a text box and an API call. This application is the whole product
surface around the model:

- **Streaming, resumable responses** — answers stream token-by-token and survive page reloads
  (Redis-backed resumable streams).
- **Generative UI & artifacts** — the model can create and edit documents, code, spreadsheets,
  and images in a side panel, not just reply with text.
- **Tool calling** — weather, document creation/update, and suggestion tools wired through the
  AI SDK's unified tool interface.
- **Real accounts & history** — Auth.js authentication, per-user chat history in Postgres
  (Neon serverless), file uploads to Vercel Blob.
- **Model-agnostic** — Vercel AI Gateway routing (xAI models by default) with a one-line switch
  to OpenAI, Anthropic, Cohere, Fireworks, and other AI SDK providers.

## Features

| Area | What's inside |
| --- | --- |
| Framework | Next.js 16 App Router, React Server Components, Server Actions, Turbopack dev |
| AI layer | AI SDK 6 — `streamText`, tool calls, structured objects, `useChat` hooks |
| Models | AI Gateway (default: `grok-2-vision-1212`, `grok-3-mini`); any AI SDK provider |
| UI | shadcn/ui + Radix primitives, Tailwind CSS 4, dark/light themes, KaTeX math, syntax highlighting (Shiki/CodeMirror), ProseMirror editor |
| Data | Neon Serverless Postgres + Drizzle ORM (migrations included), Vercel Blob uploads |
| Auth | Auth.js (NextAuth v5 beta), guest + credential flows |
| Reliability | Resumable streams (Redis), OpenTelemetry instrumentation, Playwright end-to-end tests |
| Quality | Biome/Ultracite lint & format, TypeScript strict, CI on every push |

## Architecture

```mermaid
flowchart LR
    U[Browser<br/>React 19 + useChat] -->|streaming request| A[Next.js App Router<br/>Server Actions / Route Handlers]
    A --> G[AI Gateway<br/>model routing]
    G --> M1[xAI Grok]
    G --> M2[OpenAI / Anthropic / …]
    A --> T[Tools<br/>weather · documents · suggestions]
    A --> DB[(Neon Postgres<br/>Drizzle ORM)]
    A --> B[Vercel Blob<br/>file uploads]
    A --> R[(Redis<br/>resumable streams)]
    A --> AU[Auth.js<br/>sessions]
```

Deeper dive: [docs/architecture.md](docs/architecture.md) ·
[docs/roadmap.md](docs/roadmap.md) (Persian-first UX, RAG over private documents, AtillAI Nilix integration).

## Quickstart

Prerequisites: Node.js 20+, [pnpm](https://pnpm.io) 9, a Postgres database (Neon free tier works),
and an AI Gateway API key (or a Vercel deployment, where OIDC handles it).

```bash
git clone https://github.com/AtillaAiGroup/aichatbot.git
cd aichatbot
cp .env.example .env.local   # fill in the variables below
pnpm install
pnpm db:migrate              # create tables
pnpm dev                     # http://localhost:3000
```

### Configuration

| Variable | Purpose |
| --- | --- |
| `AUTH_SECRET` | Auth.js session secret (`openssl rand -base64 32`) |
| `AI_GATEWAY_API_KEY` | AI Gateway key (not needed on Vercel — OIDC is automatic) |
| `POSTGRES_URL` | Neon/Postgres connection string |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob uploads |
| `REDIS_URL` | Resumable streams |

Never commit `.env.local`. See `.env.example` for the annotated list.

### Scripts

```bash
pnpm dev          # Turbopack dev server
pnpm build        # migrate + production build
pnpm lint         # Ultracite/Biome check
pnpm format       # auto-fix formatting
pnpm test         # Playwright end-to-end tests
pnpm db:studio    # Drizzle Studio
```

## Deploy

One-click on Vercel (creates the Blob store and wires OIDC for the gateway):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/templates/next.js/chatbot)

## Roadmap

- Persian (RTL) interface and Persian system prompts as a first-class locale
- RAG mode: chat over your own documents with citations (AtillAI document-intelligence stack)
- Self-hosted model providers (Ollama/vLLM) alongside the gateway
- Usage analytics and per-user rate limits

Details and status: [docs/roadmap.md](docs/roadmap.md).

## Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
Please keep upstream attribution and the Apache-2.0 license intact.

## License

Apache-2.0. Original template © Vercel, Inc. — see [LICENSE](LICENSE).

---

Built and maintained by **[AtillAI](https://atillai.ir)** — production AI systems, Persian-first.
More open source: [github.com/AtillaAiGroup](https://github.com/AtillaAiGroup).
