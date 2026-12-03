# Hand-off: continuing Alar on your own computer

This file records everything done in the cloud sessions (27 Nov – 3 Dec 2026), how to run it all on your own computer, and what comes next. At the end is a **prompt to paste into Claude Code** so it picks up exactly where the cloud session stopped.

Everything is in this repository. Nothing lives only in the cloud. The only files not committed are the local `.env` files with secrets, which you create from the templates (see "Run it on your computer").

---

## 1. What Alar is (the decisions that bind every story)

- A fashion shop for India: **sarees first**, all garments later. A website, an Android app (iOS later), and an Admin. South India first.
- **Production quality.** Everything is managed from the Admin. AI try-on and a full-saree view are must-haves.
- **Prices** are whole rupees, tax-inclusive, stored as integer paise. **Prepaid only** (Razorpay). No cash on delivery.
- **Weavers** are shown in the Admin only, never to shoppers.
- **Sign-in:** shoppers use a mobile OTP or an email code (the email is an address they give us; this is *not* Google single sign-on). The Admin uses a password plus a code. There are two themed Admins.
- **Look and feel:** a lavender primary, no shadows anywhere, depth from tinted surfaces and fine borders. Glass only on navigation bars and floating controls, never over saree photos. Carousels move only when swiped. Micro-animations, with fonts that cover Tamil, Telugu, Kannada and Malayalam. All of this is in `DESIGN.md` and `EXPERIENCE.md`.
- **AI-generated pictures are never shown as the photo of a saree for sale.** The pictures in the design canvas are mood images for the design only.
- **The product name is configuration, not code** (AD-20). The CI name check fails if "alar" appears anywhere under `apps/` or `packages/`, except the settings seed `apps/commerce/src/settings-data/`.
- **Method:** BMAD, as installed in `_bmad/` and `.claude/skills/`. Each story goes through `bmad-build`: spec → implement → three-layer review → triage → fix → verify → done.
- **Privacy:** never commit `.env` files, keys or screenshots that show a real name or address. Never paste API keys into a chat. Use a secret store or your local `.env`.

## 2. Where everything is

| What | Where |
| --- | --- |
| Product brief, PRD, architecture, research | `_bmad-output/planning-artifacts/{briefs,prds,architecture,research}/` |
| Epics and stories (7 epics) | `_bmad-output/planning-artifacts/epics.md`, `epics-parts/epic-1.md` … `epic-7.md`, `epics-validation.md` |
| UX contracts (final) | `_bmad-output/planning-artifacts/ux-designs/ux-saree-commerce-2026-11-27/DESIGN.md` and `EXPERIENCE.md`, plus `.memlog.md` (every UX decision) |
| Design canvas (the "Figma-like" boards: 72 app, website and Admin screens) | `…/ux-saree-commerce-2026-11-27/.working/design-canvas/project/*.dc.html` + `canvas.json`. `build_boards.py` regenerates them. `assets/` holds the pictures the canvas uses, `source-images/` the full-resolution originals. It is published (private) at https://claude.ai/artifact/CfTWLUpGNegsMFe6PyZECm; the repository copy is identical. |
| Lavender colour directions page | `…/.working/color-themes-1.html` (also published at https://claude.ai/artifact/PK3pTxm5eJLubQfx4irZKq) |
| Story specs (one per finished story, with review logs) | `_bmad-output/implementation-artifacts/spec-*.md` |
| Epic 1 context digest | `_bmad-output/implementation-artifacts/epic-1-context.md` |
| Deferred work (30 recorded items to pick up later) | `_bmad-output/implementation-artifacts/deferred-work.md` |
| How-to docs per area | `docs/` (`starter.md`, `local-environment.md`, `kernel-routes.md`, `settings-and-tax.md`, `designs.md`, `stock.md`, `catalogue-and-bag.md`, `checkout-and-hold.md`, `mobile.md`) |
| Screenshots of what is built | `docs/screenshots/` (website at 390 and 1440 wide, mobile, Admin) |
| Agent instructions for this repo | `AGENTS.md` (commands, conventions, off-limits paths), `CLAUDE.md` points to it |

### Code layout

- `apps/commerce`: the commerce kernel (Medusa 2.23.1). Custom modules are `settings`, `design-attributes`, `price-history`, `stock-ledger`, `checkout` and `hold`. There are also workflows, `/store/shop/*` and `/admin/shop/*` routes, the tax provider, the Admin extensions, a scheduled job, and integration and e2e tests.
- `apps/web`: the website (Next.js 16, Tailwind 4).
- `apps/mobile`: the Android app (Expo 58, React Native 0.88, expo-router). It runs on the real catalogue by default, or on mocked data.
- `packages/contracts`: zod schemas and types shared by everything, the error codes, and the kernel route allow-list.
- `packages/api-client`: the **only** code that talks to the kernel (AD-2).
- `packages/tokens`: the design tokens from `DESIGN.md`.
- `infra/`: `compose.yaml` (PostgreSQL 17, Redis 8, Floci S3 emulator, commerce, web and Caddy), bucket set-up and env template.
- `scripts/`: the name check, compose smoke test, mobile screenshots and lint-boundary tests.
- `.github/workflows/ci.yml`: the full CI pipeline.

## 3. What is finished (Epic 1, stories 1.1 – 1.9, plus the app shell)

Every story below is **done**. That means it has a spec, was reviewed by three independent reviewers, its findings were fixed, and the full checks passed. Each spec's "Review Triage Log" says what was found and decided.

| Story | What it delivers |
| --- | --- |
| 1.1 | Repository from the Medusa DTC starter, reshaped into `apps/commerce`, `apps/web` and `@shop/*` packages. CI includes the name check. |
| 1.2 | `packages/contracts` (zod) and `packages/api-client`, the single seam to the kernel. |
| App shell | `apps/mobile`, the Expo app shell with mocked data, plus screenshots (asked for early so the app could be seen in the cloud). |
| 1.3 | The local environment from one compose file, with JSON request logs and an env check at start-up. |
| 1.4 | The kernel route allow-list. Only listed `/store`, `/admin` and `/auth` routes are reachable, and some are never allowed. |
| 1.5 | Dated shop settings (no back-dated writes) and one tax calculation. Tax bands are in basis points, and kernel tax is matched to the paisa. |
| 1.6 | The Owner creates, prices and publishes a Design from the Admin. Photo uploads are re-encoded and EXIF is stripped. Price history is kept. |
| 1.7 | Stock in Pieces, through an append-only stock ledger, a Redis lock per inventory item and the `adjust-stock` workflow. |
| 1.8 | The website home, the Design page and the Bag. Cart writes are strictly checked, Admin preview links last an hour, and over-stock lines are handled. |
| 1.9 | Begin checkout. The price snapshot becomes a Checkout and the Pieces get a 15-minute Hold (the length is a setting). A recovery file goes to the private `documents` bucket. The Bag is locked while held; Holds are released on cancel or by an every-minute job. Covers the last-Piece race, the "prices changed" flow and the checkout page. |

Last verified state, at commit `23156c8` before this hand-off:

- lint, typecheck, unit tests and build pass;
- 172 commerce integration tests pass;
- the Admin smoke test passes;
- all 19 website e2e tests pass;
- the name check passes.

### Mocked or on hold (you said: develop first, do these in parallel)

1. **Razorpay test keys.** Needed for Story 1.10. Put them in `apps/commerce/.env` locally, never in a chat.
2. **Shipping provider** (account and API key). Needed for Stories 1.15 – 1.18.
3. **Oracle server access.** Needed for Story 1.24, deploying to staging.
4. **A mid-range Android phone.** Needed for Story 1.28 and for testing the app on a real device.

## 4. Run it on your computer

Prerequisites:

- **Node 24** (`.nvmrc` says 24; `nvm use`);
- **pnpm 10.11.1** (`corepack enable`; the root `package.json` pins it);
- **Docker** with Compose v2;
- **git**;
- optionally Android Studio or Expo Go for the app.

```bash
git clone <this repository> alar && cd alar
nvm use            # Node 24
corepack enable    # pnpm 10.11.1
pnpm install
```

### Option A: the whole stack in Docker (closest to staging)

```bash
cp infra/.env.template infra/.env     # fill in the secrets as the comments say (openssl rand -hex 32)
docker compose -f infra/compose.yaml up -d --build
# open http://localhost:8080   (website; Admin at /app)
```

See `docs/local-environment.md` for details, ports and reset.

### Option B: databases in Docker, kernel and website from source (how development was done)

1. Start PostgreSQL, Redis and the S3 emulator. Using the compose services, they are on `127.0.0.1:55432`, `56379` and `4566`:
   ```bash
   cp infra/.env.template infra/.env    # fill in the secrets
   docker compose -f infra/compose.yaml up -d postgres redis floci
   ```
2. Create the env files from the templates and fill them in:
   - `apps/commerce/.env.template` → `apps/commerce/.env`. Set:
     - `DATABASE_URL=postgres://commerce:<POSTGRES_PASSWORD from infra/.env>@localhost:55432/commerce`;
     - `REDIS_URL=redis://localhost:56379`;
     - `JWT_SECRET`, `COOKIE_SECRET` and `PREVIEW_TOKEN_SECRET`;
     - the S3 lines (`S3_ENDPOINT=http://localhost:4566`, `S3_BUCKET=catalog`, `S3_DOCUMENTS_BUCKET=documents`, any emulator keys).
   - `apps/web/.env.template` → `apps/web/.env.local`. Set `NEXT_PUBLIC_MEDUSA_BACKEND_URL=http://localhost:9000`, and the publishable key after step 3.
3. Create the buckets, migrate and seed, then create an Admin user:
   ```bash
   cd apps/commerce
   S3_ENDPOINT=http://localhost:4566 S3_REGION=us-east-1 S3_ACCESS_KEY_ID=<key> S3_SECRET_ACCESS_KEY=<secret> node ../../infra/init/create-buckets.mjs
   # the compose postgres already has the "commerce" database and user (a superuser, so tests can create databases)
   pnpm exec medusa db:migrate                  # migrations + seed: India region, INR, settings, publishable key
   pnpm exec medusa user -e you@example.com -p <password>
   ```
   Copy the publishable key into `apps/web/.env.local`. It is in the Admin under Settings → Publishable API keys, or in the `api_key` table.
4. Run the apps (each in its own terminal):
   ```bash
   pnpm commerce:dev          # kernel http://localhost:9000, Admin http://localhost:9000/app
   pnpm web:dev               # website http://localhost:8000
   EXPO_PUBLIC_STORE_NAME=Alar pnpm --filter @shop/mobile dev    # app: scan the QR code with Expo Go, or press "a" for an emulator
   ```

### Checks (the same ones every story was verified with)

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
FORBIDDEN_NAME=alar node scripts/check-forbidden-name.mjs
cd apps/commerce && DB_HOST=localhost DB_PORT=55432 DB_USERNAME=commerce DB_PASSWORD=<pw> REDIS_URL=redis://localhost:56379/9 pnpm test:integration
ADMIN_E2E_BASE_URL=http://localhost:9000 pnpm --filter @shop/commerce exec playwright test --trace off   # Admin smoke
E2E_BASE_URL=http://localhost:8000 pnpm --filter @shop/web exec playwright test --trace off             # website e2e
```

The cloud runs pointed Playwright at a system Chrome with `E2E_CHROME_PATH=/usr/bin/google-chrome`. Locally, either set that to your Chrome, or run `pnpm exec playwright install chromium` once. Integration tests create their own temporary databases, so they need a PostgreSQL user that can create databases.

## 5. What comes next

### Immediately: Story 1.10, pay with Razorpay; the Order is created from the webhook

In `_bmad-output/planning-artifacts/epics-parts/epic-1.md`, from "Story 1.10" onwards. It builds on Story 1.9:

- Pay against the held Checkout. Prepaid only, in whole rupees.
- Create the Order **only from the verified Razorpay webhook**, idempotently, with the Hold's reservations moving to the Order.
- Add the payment and Order id to the recovery file (the snapshot shape was kept extensible for this).
- Re-check the kernel cart against the snapshot before completing. Story 1.9 already verifies this at begin; keep the guarantee.
- The cart-completion route stays on the never-allowed list. Completion runs server-side inside a workflow (proven in the Story 1.4 spike).
- Use Razorpay **test** keys only. Put them in `apps/commerce/.env` (add them to `env.ts` and `.env.template` as names only). Webhooks reach your computer through a tunnel (e.g. `cloudflared` or `ngrok`) or Razorpay's test webhook replay.

### Then, in order

1.11 failed, pending and late payments · 1.12 daily reconciliation · 1.13 order page and tax invoice · 1.14 invoice file from the shop worker · 1.15 pack and create a shipping label · 1.16 dispatch · 1.17 tracking events · 1.18 Return request and pickup · 1.19 inspect and restock · 1.20 refund with credit note · 1.21 part and full refunds · 1.22 Admin sign-in with second factor and audit trail · 1.23 content application · 1.24 deploy to staging (Oracle) · 1.25 database backup and rehearsed restore · 1.26 size gate · 1.27 end-to-end buy, ship, return · 1.28 Android proof on a real phone. Then Epics 2 – 7.

### Things to keep in mind

- **Deferred work:** `deferred-work.md` lists 30 items. The ones from Story 1.9 (most relevant to the next stories):
  - a sweeper for orphaned Hold reservations;
  - retention and encryption of recovery files;
  - a per-customer Hold cap or rate limit;
  - hardening the expiry job;
  - tests for release-hold compensation;
  - an Admin smoke test for Hold rows in the stock history.

  Pick an item up when its story area comes round, or schedule a small clean-up story.
- **Mobile app:** it shows the catalogue and Design pages (with `held` availability). It has no Bag or checkout yet; that arrives with later stories.
- **Dev database:** the cloud dev database collected many test Designs. A fresh local database starts clean. Integration tests use their own databases.
- **Docker Hub limits:** in the cloud, Docker Hub rate-limited image pulls, so images were pulled through `mirror.gcr.io/library/*`. Locally the default images in `compose.yaml` should pull normally. If they don't, set `POSTGRES_IMAGE` and similar in `infra/.env`.
- **Next.js 16:** `apps/web/AGENTS.md` warns that this Next.js differs from older versions. Read `node_modules/next/dist/docs/` before changing web code.
- **Kernel docs:** `AGENTS.md` explains how to find the Medusa package docs in `node_modules`, and suggests the Medusa MCP server.

---

## 6. The prompt to continue in Claude Code (copy everything inside the block)

```text
You are continuing development of Alar, a fashion e-commerce product for India (sarees first, all garments later): a website, an Android app (iOS later) and an Admin. The work so far was done in Claude Code cloud sessions; I have now cloned the repository to my own computer and we continue here.

START BY READING, in this order:
1. HANDOFF.md (repository root): the full state, decisions, local set-up and next steps.
2. AGENTS.md: commands, conventions, directory structure and off-limits paths. Follow it for all work. Also apps/web/AGENTS.md before touching website code (Next.js 16 differs from what you know).
3. _bmad-output/implementation-artifacts/epic-1-context.md: the Epic 1 digest.
4. The most recent finished spec, _bmad-output/implementation-artifacts/spec-1-9-begin-checkout-hold.md (Code Map, Design Notes, Implementation Notes, Review Triage Log), and docs/checkout-and-hold.md.
5. _bmad-output/implementation-artifacts/deferred-work.md.
Then skim DESIGN.md and EXPERIENCE.md in _bmad-output/planning-artifacts/ux-designs/ux-saree-commerce-2026-11-27/ when a story touches UI.

WHAT IS DONE: Epic 1 stories 1.1 to 1.9 and the mobile app shell are done. Each has a spec with status "done", a three-layer review and a triage log. At commit 23156c8 every check passed:
- lint, typecheck, unit tests and build;
- 172 commerce integration tests;
- the Admin smoke test;
- 19 website e2e tests;
- the name check.

Built so far:
- dated settings and one tax calculation (integer paise, tax-inclusive, rupee prices, refusals for unmatched kernel tax);
- the route allow-list in contracts;
- Design creation and publishing from the Admin;
- stock in Pieces (an append-only ledger and Redis locks);
- the website catalogue, Design page and Bag;
- begin checkout, with a price snapshot, a 15-minute Hold, a recovery file in a private versioned documents bucket, a Bag lock and the expiry job.

DECISIONS THAT BIND EVERY STORY:
- Prices: whole-rupee, tax-inclusive prices, stored as integer paise. Prepaid only (Razorpay); no cash on delivery.
- Market: South India first.
- Weavers: shown in the Admin only.
- Sign-in: a mobile OTP or an email code (not Google SSO) for shoppers; a password plus a second factor for the Admin.
- Everything is manageable from the Admin.
- Must-haves: AI try-on and a full-saree view.
- AI-generated images are NEVER shown as the product photo of a saree for sale.
- Architecture:
  - AD-2: packages/api-client is the only code that calls the kernel.
  - AD-4: every state change is a workflow with compensation.
  - AD-5: one tax calculation, in integer paise.
  - AD-6: stock changes run under the per-inventory-item Redis lock.
  - AD-13: settings are dated.
  - AD-20: the product name is configuration. The CI name check fails if "alar" appears under apps/ or packages/, except apps/commerce/src/settings-data/.
  - AD-21: kernel routes go through the allow-list in packages/contracts, and cart completion stays on the never-allowed list.
  - AD-30: the recovery file.
- UI: lavender primary, zero shadows, glass only on navigation bars, no auto-rotating carousels, one type and spacing scale for app and web, micro-animations, Indic fonts.

HOW WE WORK: follow the BMAD method as installed (.claude/skills, _bmad/). For each story use the bmad-build skill:
1. Write the spec at _bmad-output/implementation-artifacts/spec-<story>.md from the template, with a frozen intent block, Code Map, I/O and edge-case matrix, Tasks and Verification.
2. Implement it.
3. Run the three review layers (blind, edge-case, verification-gap) in parallel.
4. Triage each finding into patch, defer or reject, and log it in the spec's Review Triage Log; deferred items go to deferred-work.md.
5. Fix the patches.
6. Run the full verification yourself: lint, typecheck, test, build, integration, Admin smoke, website e2e and the name check.
7. Mark the spec done and commit, then push when I approve.
Write tests for every matrix row. Take screenshots of new screens at 390 and 1440 wide into docs/screenshots/. Never commit .env files, secrets, or screenshots showing a real person's name or address. Never ask me to paste keys into the chat; I will put them in apps/commerce/.env myself.

ON HOLD (mocked until I provide them):
- Razorpay test keys (Story 1.10);
- the shipping provider (Stories 1.15–1.18);
- Oracle server access (Story 1.24);
- a mid-range Android phone (Story 1.28).
When a story needs one, tell me exactly what to put where, and keep developing with mocks.

FIRST TASKS ON THIS COMPUTER:
1. Help me set up and verify the local environment by following HANDOFF.md section 4. Check Node 24 and pnpm 10.11.1, run pnpm install, start postgres, redis and floci, create the env files from the templates, create the buckets, run db:migrate, create an Admin user, then start the kernel, website and app. Run the full checks and tell me the results. Do not change code to make the set-up pass without telling me why.
2. Then start Story 1.10 ("Pay with Razorpay; the Order is created from the webhook") from _bmad-output/planning-artifacts/epics-parts/epic-1.md with the bmad-build workflow:
   - Write the spec first and show me a short summary of it.
   - Build on Story 1.9's Checkout and Hold.
   - Create the Order only from the verified webhook, idempotently.
   - Re-check the cart against the snapshot.
   - Add the payment and Order id to the recovery file.
   - Use test keys from apps/commerce/.env, with a mock or replay when they are not set yet.
3. After that, continue Epic 1 in order (1.11 to 1.28), checking deferred-work.md items that belong to each story's area.
Explain progress to me in plain language. Recommend; don't make me choose among many options. I want everything production quality with a very good, modern UI and UX.
```
