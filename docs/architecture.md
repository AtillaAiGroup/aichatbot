# Architecture — AI Chatbot

AtillAI's maintained deployment of the Vercel AI Chatbot template (Apache-2.0, © Vercel, Inc.).

## Layers
- **UI** (`app/`, `components/`, `hooks/`): Next.js 16 App Router, React 19, shadcn/ui + Radix,
  Tailwind CSS 4. Chat surface with artifacts panel (documents, code, sheets, images),
  ProseMirror editor, KaTeX math, Shiki/CodeMirror code rendering.
- **AI** (`lib/ai/`): AI SDK 6 `streamText` with tool calling (weather, document create/update,
  suggestions); model routing through Vercel AI Gateway (xAI default), swappable to any AI SDK provider.
- **Data** (`lib/db/`): Drizzle ORM over Neon Serverless Postgres; migrations via `pnpm db:migrate`.
  File uploads go to Vercel Blob.
- **Auth**: Auth.js (NextAuth v5 beta) sessions; guest and credential flows.
- **Reliability**: Redis-backed resumable streams, OpenTelemetry instrumentation
  (`instrumentation.ts`), Playwright end-to-end tests (`tests/`, `pnpm test`).

## Request flow
Browser `useChat` → route handler → auth + history load → `streamText` via AI Gateway →
tool calls execute server-side → tokens stream back → messages/artifacts persisted to Postgres;
stream state mirrored to Redis so a reload can resume.

## Configuration
See `.env.example`: `AUTH_SECRET`, `AI_GATEWAY_API_KEY` (OIDC on Vercel), `POSTGRES_URL`,
`BLOB_READ_WRITE_TOKEN`, `REDIS_URL`. Never commit real values.

## AtillAI direction
Persian-first locale, RAG over private documents with citations, self-hosted providers —
see [roadmap.md](roadmap.md).
