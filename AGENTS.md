# Working in this repo

Groundwork is a Cloudflare Worker (Hono + Agents SDK + Think) with a static Astro front end. Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) before changing behaviour and [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) before changing anything.

## Stack

- Node 26.15.0 (`.node-version`), npm 11.21.3 (`packageManager` in `package.json`).
- Worker (`src/`): Hono 5, agents 0.36 with `@cloudflare/think` 0.25 and `hono-agents`, Workers AI through AI Gateway, OpenHaven through its API and MCP (`@modelcontextprotocol/client` 2.4.0, the version `agents` pins).
- Front end (`web/`): static Astro 7.5 with React 19, built into `dist/` and served as Worker assets.
- TypeScript 7 (`tsc`), vitest 5, wrangler 4.173. `.npmrc` sets `legacy-peer-deps=true` (see docs/DEVELOPMENT.md).

## Commands

- `npm ci`
- `npm run check`: `wrangler types`, `tsc --noEmit`, `vitest run`.
- `npm run build`: Astro build into `dist/`.
- CI (`.github/workflows/check.yml`) runs `npm run check`, `npm run build` and `npm audit --omit=dev` on every pull request.

## Deploy

Workers Builds deploys production when `main` changes and uploads a Preview for every other branch. Don't run `wrangler deploy` yourself. Non-secret settings go in `vars` in `wrangler.jsonc`; `TURNSTILE_SECRET` and `COOKIE_SECRET` are Worker secrets, never in `vars` (see docs/OPERATIONS.md).

## Before you push

- Run `npm run check` (types and tests).
- If you touched the UI, push the branch and look at the Preview in a browser at 390 px and 1280 px. Report what you saw, not what you expect.
- If you touched the pipeline, run a briefing on the Preview (`POST /api/dev/brief`) and read the output.

## Rules that must hold

- No "we", "our" or "us" in any copy or model output. Address the reader as "you" and "your group".
- Never "best", never "recommend", never single out one option to try first. Present options, trade-offs and unknowns.
- Briefing titles name the topic. They never answer or refer back to the question.
- No OpenHaven vocabulary on screen (affordance, entity type, capture risk, record, protocol). OpenHaven appears only as the "Powered by OpenHaven" badge.
- Comparison cells, set-aside reasons and questions are built in code (`src/pipeline/assess.ts`). A missing field is "?", never ✕. Models write prose only.
- Chat messages enter only through `BriefingAgent.ask()`; keep the client chat frames blocked in `onStart`.
- Briefings start only through `WorkspaceAgent.startSession()`, which applies the weekly cap.
- Anything in `vars` or a binding in `wrangler.jsonc` must also be in the `previews` block.
- Every choice question has "Other". New `Profile` fields need a `.default()` so saved groups still load.

## Where things are

| Change | Files |
|---|---|
| Onboarding copy and options | `web/lib/answers.ts`, `web/components/Onboarding.tsx` |
| What the models see | `src/pipeline/vocab.ts` (`profileText`), `src/pipeline/compose.ts` (`factSheet`), `src/agents/chat.ts` |
| Limit checks | `src/pipeline/assess.ts` (`CHECKS`) |
| Banned wording | `src/pipeline/style.ts` |
| Models | `wrangler.jsonc` vars; `src/pipeline/ai.ts` |
| Caps, session, gate | `src/agents/workspace.ts`, `src/session.ts`, `src/limits.ts` |
| Preview-only test hooks | `src/dev.ts` |
