# Deployment: self-hosted Sink on the Cloudflare Free plan

Personal URL shortener built from [Sink](https://github.com/miantiao-me/Sink). Target recurring cost: **$0**.

This file contains no account IDs, resource IDs or secrets. Keep it that way: the repository is public.

## Architecture

```
Browser ──HTTPS──> Worker "sink" (<your-subdomain>.workers.dev)
                     ├── ASSETS     dashboard static files
                     ├── KV         redirect cache (key: link:<slug>)
                     ├── DB (D1)    authoritative link store
                     └── ANALYTICS  Analytics Engine, one data point per visit
Dashboard/API ──> Worker ──> Analytics Engine SQL API (read-only token)
```

A redirect reads KV first and falls back to D1. Short links are public. Everything under `/api/` needs the site token.

HTTPS is automatic, but `workers.dev` also answers plain HTTP without redirecting. Browsers are safe, because `.dev` is HSTS-preloaded. **Scripts and API clients are not: always use `https://`**, or the site token travels unencrypted.

Wrangler enables **preview URLs** by default, which expose older Worker versions (with the secrets they had) at hard-to-guess addresses. To turn them off permanently, add `"preview_urls": false` to `wrangler.jsonc`.

## Cloudflare resources

| Resource                 | Name   | Binding     |
| ------------------------ | ------ | ----------- |
| Worker                   | `sink` |             |
| D1 database              | `sink` | `DB`        |
| KV namespace             | `sink` | `KV`        |
| Analytics Engine dataset | `sink` | `ANALYTICS` |

R2 and Workers AI are intentionally **not** attached. As a result, image upload, R2 backups and AI suggestions are unavailable.

### Difference from upstream

`scripts/cloudflare-deploy-config.mjs` accepts `DEPLOY_DISABLE_AI=true`, which removes the `AI` binding from the generated deploy config. Without it, upstream always attaches Workers AI.

The IDs in the tracked `wrangler.jsonc` are upstream placeholders. Remote `wrangler` commands must use the generated config (`--config wrangler.deploy.jsonc`), otherwise they fail with "database could not be found".

## Environment variables

### Build and deploy variables

Set in **Workers Builds → Build variables and secrets**. For deploys from your machine, keep them in `~/.config/sink/deploy.env`.

| Variable                   | Value           |
| -------------------------- | --------------- |
| `DEPLOY_D1_DATABASE_ID`    | D1 database ID  |
| `DEPLOY_KV_NAMESPACE_ID`   | KV namespace ID |
| `DEPLOY_D1_DATABASE_NAME`  | `sink`          |
| `DEPLOY_ANALYTICS_DATASET` | `sink`          |
| `DEPLOY_DISABLE_AI`        | `true`          |

Leave `DEPLOY_R2_BUCKET_NAME` unset. To find the IDs: `pnpm wrangler d1 list` and `pnpm wrangler kv namespace list`.

### Runtime variables and secrets

Stored on the Worker (**Settings → Variables and Secrets**). `keep_vars` is on, so redeploys keep them.

| Variable                    | Type   | Purpose                                         |
| --------------------------- | ------ | ----------------------------------------------- |
| `NUXT_SITE_TOKEN`           | Secret | Dashboard password and API bearer token         |
| `NUXT_CF_API_TOKEN`         | Secret | API token with **Account Analytics: Read** only |
| `NUXT_CF_ACCOUNT_ID`        | Plain  | Account that owns the dataset                   |
| `NUXT_REDIRECT_STATUS_CODE` | Plain  | `302`, so browsers don't cache redirects        |

Never put `NUXT_SITE_TOKEN` in a `.env` file or in build variables. Nuxt bakes a build-time value into the bundle.

## Initial deployment

Requires Node 24+, pnpm, a Cloudflare account with a **verified email**, Analytics Engine enabled (Workers & Pages → Analytics Engine) and a registered `workers.dev` subdomain. On a new account, register it by running the first `wrangler deploy` in an interactive terminal and answering the prompts. The HTTPS certificate for a new subdomain takes a few minutes, and TLS handshake errors are normal until then.

```sh
pnpm install
pnpm wrangler login

# create only if `d1 list` / `kv namespace list` don't already show "sink"
pnpm wrangler d1 create sink
pnpm wrangler kv namespace create sink

# write the build variables above to ~/.config/sink/deploy.env, then:
set -a; . ~/.config/sink/deploy.env; set +a
pnpm build
pnpm deploy:worker --var NUXT_CF_ACCOUNT_ID:<account-id> --var NUXT_REDIRECT_STATUS_CODE:302

pnpm wrangler secret put NUXT_SITE_TOKEN --name sink     # generate: openssl rand -base64 36
pnpm wrangler secret put NUXT_CF_API_TOKEN --name sink
```

Then open `/dashboard`, sign in, and open **Links** once. This initializes storage; until then link APIs return HTTP 423.

The analytics token is created at **My Profile → API Tokens → Create Token → Custom Token**, with **Account → Account Analytics → Read** and this account only.

## Automatic deployments (Workers Builds)

**Workers & Pages → sink → Settings → Builds → Connect**, then:

| Setting                      | Value                     |
| ---------------------------- | ------------------------- |
| Repository                   | your fork                 |
| Production branch            | `master`                  |
| Build command                | `pnpm build`              |
| Deploy command               | `pnpm deploy:worker`      |
| Root directory               | `/`                       |
| Non-production branch builds | **Off**                   |
| Build variables              | the five `DEPLOY_*` above |

Keep non-production builds off: they would run against the production database and KV.

Node comes from the repo's version file and pnpm from `packageManager`.

## Redeployment

Push to `master`. `pnpm deploy:worker` applies pending D1 migrations and then publishes. Applied migrations are recorded in `d1_migrations` and don't run again, and deploying doesn't recreate D1 or KV.

Manual deploy:

```sh
set -a; . ~/.config/sink/deploy.env; set +a
pnpm build && pnpm deploy:worker
```

Roll back code with `pnpm wrangler rollback --name sink`. This does not roll back database migrations.

## Secret rotation

```sh
openssl rand -base64 36 | tr -d '\n' | pnpm wrangler secret put NUXT_SITE_TOKEN --name sink
```

That form never displays the token. If you need to know it (you do, to sign in), generate it into a password manager and run `pnpm wrangler secret put NUXT_SITE_TOKEN --name sink`, pasting at the prompt. Rotation takes effect immediately: update API clients and sign in again.

For `NUXT_CF_API_TOKEN`: create a new token, `secret put` it, check the dashboard charts, then delete the old token.

## Updating from upstream

```sh
git remote add upstream https://github.com/miantiao-me/Sink.git   # once
git fetch upstream
git switch master && git merge upstream/master
# review new files in drizzle/ and changes to wrangler.jsonc, then:
git push origin master
```

Take a database export first. Check `wrangler.jsonc` for **new bindings**: a new upstream binding could attach a product you didn't intend to use. GitHub's **Sync fork** button also works while there are no conflicts.

## Backup and restore

Generate the deploy config once per session:

```sh
set -a; . ~/.config/sink/deploy.env; set +a
pnpm deploy:config
```

**Export** (store outside the repo; it contains your links and password hashes):

```sh
pnpm wrangler d1 export DB --remote --config wrangler.deploy.jsonc --output ~/sink-backup-$(date +%F).sql
```

A link-only JSON export is also available at `GET /api/link/export` (paginated) or in the dashboard.

**Restore to a point in time** (7 days of history on Free; overwrites the database):

```sh
pnpm wrangler d1 time-travel info DB --config wrangler.deploy.jsonc
pnpm wrangler d1 time-travel restore DB --timestamp=<RFC3339> --config wrangler.deploy.jsonc
```

**Restore a SQL export**: create a new empty database, load the file with `pnpm wrangler d1 execute <new-name> --remote --file backup.sql` (add the new database to a temporary Wrangler config first), then point `DEPLOY_D1_DATABASE_ID` and `DEPLOY_D1_DATABASE_NAME` at it and redeploy.

**After any restore, clear the KV cache.** Redirects read KV first, so stale entries would override the restored data.

```sh
pnpm wrangler kv key list --binding KV --remote --config wrangler.deploy.jsonc --prefix link: \
  | jq '[.[].name]' > /tmp/keys.json
pnpm wrangler kv bulk delete /tmp/keys.json --binding KV --remote --config wrangler.deploy.jsonc
```

## Analytics

Available in the dashboard, filterable by link and time range: total views and visitors, views over time, heatmap, countries/regions/cities, referrers, device types and models, browsers, operating systems, languages, recent events and a live globe.

**CSV export** is aggregated per link (slug, URL, visitors, views, referrers), not one row per visit.

Things to know:

- Data is kept for **3 months**. Export what you want to keep.
- Analytics Engine uses adaptive **sampling** under high volume, so counts can be estimates. Sink weights by `_sample_interval`.
- New events can take a minute or more to appear.
- **Sampling can happen even at tiny volumes.** A quick burst of clicks on one link may be stored as fewer rows with a higher weight. Totals stay close, but a rare browser, OS or referrer can vanish from the breakdowns, and **recent events** and the globe may show fewer visits than the counters.
- Visitor **IP addresses and user agents are stored** in the dataset. Consider your privacy obligations.
- Bots are counted unless you set `NUXT_DISABLE_BOT_ACCESS_LOG=true`.
- Very long target URLs (near 16 KB) can exceed the data point limit; the redirect works but the click isn't recorded.

## Free-tier limitations

Checked December 2026. Daily limits reset at 00:00 UTC. On the Free plan, exceeding a limit causes errors or dropped data, **not charges**.

| Service          | Free limit                                 | When exceeded                                  |
| ---------------- | ------------------------------------------ | ---------------------------------------------- |
| Workers          | 100,000 requests/day, 10 ms CPU/request    | Error 1027 (quota) or 1102 (CPU)               |
| KV reads         | 100,000/day                                | Reads fail; expect redirect errors             |
| KV writes        | 1,000/day                                  | Not cached; served from D1                     |
| KV deletes       | 1,000/day                                  | **Deleted links may keep redirecting** from KV |
| KV storage       | 1 GB                                       | Writes fail                                    |
| D1 reads/writes  | 5,000,000 / 100,000 rows per day           | Queries fail                                   |
| D1 storage       | 500 MB per database, 5 GB per account      | Inserts fail                                   |
| Analytics Engine | 100,000 points written, 10,000 queries/day | Events or charts unavailable                   |
| Workers Builds   | 3,000 minutes/month, 1 concurrent          | No more builds until reset                     |
| Logs and traces  | 0.5 GB/day, 7 days retention               | Ingestion stops for the day                    |
| Cron triggers    | 5 per account (Sink uses 1)                | Deploy fails                                   |

Cloudflare states Analytics Engine usage is not currently billed. Re-check [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) from time to time.

**Cost: $0/month, $0/year.** To keep it that way, don't upgrade to Workers Paid, don't attach R2 (it needs a payment method and bills past its free allowance), and don't buy a domain.

## Failure scenarios and troubleshooting

| Symptom                                  | Cause and fix                                                                           |
| ---------------------------------------- | --------------------------------------------------------------------------------------- |
| Deploy error `10034`                     | Cloudflare account email not verified                                                   |
| Deploy error `10089`                     | Enable Analytics Engine in the dashboard                                                |
| "register a workers.dev subdomain"       | Run `wrangler deploy` in an interactive terminal and accept the prompt                  |
| "database could not be found" (`7404`)   | Command used `wrangler.jsonc`; add `--config wrangler.deploy.jsonc`                     |
| Build fails at config generation         | A `DEPLOY_*` build variable is missing                                                  |
| Build fails at D1 migration, auth error  | Give the Workers Builds API token **D1: Edit**                                          |
| API returns `423`                        | Open Dashboard → Links once                                                             |
| API returns `401`                        | Wrong site token; check for whitespace                                                  |
| TLS handshake failure on a new subdomain | Certificate still being issued; wait a few minutes                                      |
| Charts empty, redirects work             | Check account ID, analytics token permission, dataset name; wait a few minutes          |
| Analytics SQL `403`                      | Token lacks **Account → Account Analytics → Read** for this account                     |
| Edited or deleted link still redirects   | KV cache (about 60 s at the edge), browser cache of an old `301`, or KV quota exhausted |
| Sporadic `1102`                          | CPU limit; check Worker metrics                                                         |

Logs: `pnpm wrangler tail sink`, or **Workers & Pages → sink → Observability**.

## API examples

```sh
export SINK_URL=https://sink.<your-subdomain>.workers.dev
read -rs SINK_TOKEN   # paste the site token
auth=(-H "Authorization: Bearer $SINK_TOKEN")
json=(-H "Content-Type: application/json")

curl "${auth[@]}" "$SINK_URL/api/verify"

# create (omit "slug" for a random one)
curl "${auth[@]}" "${json[@]}" -X POST "$SINK_URL/api/link/create" \
  -d '{"url":"https://example.com","slug":"demo","comment":"first link","tags":["test"]}'

# read, list, search
curl "${auth[@]}" "$SINK_URL/api/link/query?slug=demo"
curl "${auth[@]}" "$SINK_URL/api/link/list?limit=20"
curl "${auth[@]}" "$SINK_URL/api/link/search?q=demo"

# edit: REPLACES the link. Omitted optional fields are removed (password is kept).
curl "${auth[@]}" "${json[@]}" -X PUT "$SINK_URL/api/link/edit" \
  -d '{"url":"https://example.org","slug":"demo","comment":"updated","tags":["test"]}'

# delete
curl "${auth[@]}" "${json[@]}" -X POST "$SINK_URL/api/link/delete" -d '{"slug":"demo"}'

# analytics
curl "${auth[@]}" "$SINK_URL/api/stats/counters?slug=demo"
curl "${auth[@]}" "$SINK_URL/api/stats/views?slug=demo&unit=day"
curl "${auth[@]}" "$SINK_URL/api/stats/metrics?slug=demo&type=country"   # also: referer, browser, os, deviceType
curl "${auth[@]}" "$SINK_URL/api/logs/events?slug=demo&limit=10"
curl "${auth[@]}" "$SINK_URL/api/stats/export" -o sink-access.csv
```

Interactive API reference: `$SINK_URL/_docs/scalar`.

## Connecting a custom domain later (optional)

The `workers.dev` address is free. A domain is **not**: registering and renewing one costs money. If you already own one:

1. Add it to Cloudflare (Free plan) and switch its nameservers.
2. **Workers & Pages → sink → Settings → Domains & Routes → Add → Custom Domain**, e.g. `s.example.com`. HTTPS certificates are automatic.
3. Test an existing slug on the new host, and again after the next deploy.

Links and analytics carry over, and the `workers.dev` address keeps working so old links don't break.
