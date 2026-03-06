# AGENTS.md

## Cursor Cloud specific instructions

### Services overview

This is a Next.js 16 + Convex + WorkOS AuthKit full-stack application (FairLend mortgage marketplace). See `CLAUDE.md` for full architecture and commands.

| Service | Command | Notes |
|---|---|---|
| Next.js frontend | `pnpm run dev:frontend` | Runs on port 3000. Unauthenticated pages: `/`, `/sign-in`, `/sign-up`, `/underconstruction` |
| Convex backend | `pnpm run dev:backend` | Requires Convex credentials (`CONVEX_DEPLOYMENT`, `NEXT_PUBLIC_CONVEX_URL`). Cloud-managed; cannot run locally without a Convex account. |
| Both together | `pnpm run dev` | Uses `npm-run-all --parallel` |

### Key development caveats

- **WorkOS + Convex are external SaaS**: Authentication and database require real credentials. Without them, the frontend serves unauthenticated pages only (landing, sign-in/sign-up redirects). The secrets `WORKOS_CLIENT_ID`, `WORKOS_API_KEY`, `WORKOS_COOKIE_PASSWORD`, and `NEXT_PUBLIC_CONVEX_URL` must be provided via `.env.local`.
- **pnpm build scripts**: The `pnpm.onlyBuiltDependencies` field in `package.json` approves build scripts for `esbuild`, `sharp`, `@heroui/shared-utils`, and `@tsparticles/engine`. If new native deps are added, they may need to be added here to avoid the `pnpm approve-builds` interactive prompt.
- **Unit tests**: Run with `pnpm run test:once`. Some Convex tests (`convex/tests/`) have pre-existing failures due to `convex-test` "Write outside of transaction" errors — these are not caused by code changes.
- **Lint**: `pnpm run lint` (Biome). Only scans `app/`, `components/`, `convex/`, `hooks/`, `lib/`, `types/` per `biome.json` includes.
- **Type check**: `pnpm run check-types` (uses `tsgo`).
- **proxy.ts replaces middleware.ts**: This project uses `proxy.ts` instead of `middleware.ts` per the Next.js 16 migration. See `CLAUDE.md` for details.
- **No Docker needed**: All infrastructure is cloud-managed (Convex, WorkOS, Formance, Rotessa, Documenso).
