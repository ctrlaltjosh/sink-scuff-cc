# scuff.cc deployment

This fork tracks upstream Sink and deploys as the existing Cloudflare Worker `sink` on `scuff.cc`.
Since v0.4.0 the project deploys with `cloudflare.config.ts` + `cf deploy`; `wrangler.jsonc` is gone,
so every resource below is resolved by `cloudflare.config.ts` from the deployment variables.

## Production resources

Keep the existing resources and runtime secrets. Never recreate the KV namespace or the database.

| Binding | Value |
| --- | --- |
| `DB` | D1 database `sink-scuff-cc`, id `826b373c-ad18-4a53-81da-3642a24a8e26` |
| `KV` | namespace `82489f4c8d4148a68569d7d41fc25450` (`Sink-scuffed`) |
| `R2` | bucket `sink` |
| `ANALYTICS` / `sink_engine` | Workers Analytics Engine dataset `sink_events` |
| `ANALYTICS_SQL` | SQL binding on `sink_events` — the only analytics path since 0.4.0 |
| `ASSETS`, `AI` | generated assets, existing Workers AI binding |

Runtime secret (`Settings` → `Variables and Secrets`, encrypted): `SINK_SITE_TOKEN`. It must be set
before the first 0.4.0 deploy, because 0.4.0 no longer reads the legacy `NUXT_*` plain-text vars and
a missing token silently falls back to a random per-isolate value.

## Build and release

Use Node.js 24 and the pinned pnpm (`packageManager` in `package.json`, currently `pnpm@12.30.1`;
Workers Builds picks it up through Corepack). `cloudflare.config.ts` falls back to hardcoded local
IDs when these are absent, so they are mandatory as Workers build variables:

```dotenv
DEPLOY_D1_DATABASE_ID=826b373c-ad18-4a53-81da-3642a24a8e26
DEPLOY_D1_DATABASE_NAME=sink-scuff-cc
DEPLOY_KV_NAMESPACE_ID=82489f4c8d4148a68569d7d41fc25450
DEPLOY_R2_BUCKET_NAME=sink
DEPLOY_ANALYTICS_DATASET=sink_events
SINK_DATASET=sink_events
```

`SINK_DATASET` is on the forwarded allowlist in `cloudflare.config.ts`, so it is re-declared as a
plain-text Worker var on every deploy; the `DEPLOY_*` five only need to exist at build time.

Since v0.4.1 `cloudflare.config.ts` also reads an optional `DEPLOY_WORKER_NAME` (default `sink`), and
it matches this Worker, so no extra build variable is required. v0.4.1 adds
`drizzle/0010_link_search.sql` — an FTS5 search index plus triggers — which the deploy command applies
through `pnpm db:migrate:remote` before publishing, and sets the
`global_fetch_strictly_public` compatibility flag so Worker-to-own-zone requests (link checks,
proxy mode) go through the zone's public entry point, where Cloudflare Access/WAF rules still apply.

Workers Builds production runs `pnpm run build` (Nitro output in `.output/`) and then
`pnpm run deploy`, which is `pnpm db:migrate:remote && cf deploy --prebuilt`. A failed build therefore
never reaches the deploy step.

```bash
pnpm install --frozen-lockfile
pnpm build
pnpm test
```

`pnpm lint` and `pnpm types:check` run through `vp`, whose oxlint/oxfmt binaries need AVX. The
homelab build host (Celeron N5105, no AVX) crashes them with SIGILL, so lint/type-check are done in
CI or on a modern machine; `node node_modules/typescript/bin/tsc -p tsconfig.json --noEmit` is the
usable local type check.

## Tests

Local tests need an ignored `.env` with a non-production `SINK_SITE_TOKEN`
(`import.meta.env.SINK_SITE_TOKEN`), and they require a prior `pnpm build` because the test pool
loads `.output/server/worker.mjs`. The test pool disables remote bindings. Remove the local `.env`
before any production build; production uses the Worker secret, never a baked-in test default.

## Verification after every deploy

`https://scuff.cc/`, `/dashboard`, authenticated `/api/link/count?status=all`, `/api/stats/counters`,
the existing short-link redirects, and a disposable link exercise (create → redirect → edit →
redirect → delete → 404) with the original link count restored afterwards. Keep a secure backup
outside Git before storage changes.
