# Photo Showcase — Project Plan

<!-- BOARD-EN-KANEO -->

> ## 📋 The task board lives in Kaneo (since 2026-12-10)
>
> Board: **https://kaneo.alejoframes.com** → workspace `Personal` → project
> `photo-showcase` (`l9zugjc535smuvbyp833258n`). Operated by **MCP** (server `kaneo`).
> `kanban/` is a frozen historical archive: do not edit it. This plan stays the
> source of truth for **design and rationale**; what moves is the card, not the plan.

> Personal photography portfolio + private client gallery delivery.
> Domain: **alejoframes.com** (apex — the photography brand). Sibling project `findash` lives on `findash.alejoframes.com`.

---

## 1. What this is

Two products living under one codebase, sharing infrastructure but serving different audiences:

| Product                      | Audience       | Nature                                                                      |
| ---------------------------- | -------------- | --------------------------------------------------------------------------- |
| **Public portfolio**         | Anyone (SEO)   | Curated showcase of the photographer's own work. Read-only, public.         |
| **Private gallery delivery** | Paying clients | Pixieset-style flow: proofing → selection → editing → delivery. Auth-gated. |

The portfolio is the simple, high-value product. The gallery delivery is where the real complexity lives (state machine, auth, media pipeline).

---

## 2. Domain model — the gallery is a state machine

A gallery is **not** a folder of photos. It is a workflow that advances through states. This drives the entire data model.

```
DRAFT ──▶ PROOFING ──▶ SELECTED ──▶ DELIVERED  (──▶ ARCHIVED, future)
  │           │            │             │
  │           │            │             └─ Client views & downloads final edits freely.
  │           │            └─ Photographer edits selected photos, uploads finals, delivers.
  │           └─ Client browses low-res watermarked proofs, picks which to edit, submits.
  └─ Photographer uploads proofs (auto watermark + downscale). Not yet visible to client.
```

> **Drift (#287, 2026-10-25).** There IS a way back: `DELIVERED ──▶ PROOFING`, admin-only,
> through `reopenDeliveredGallery`. It is a whole-gallery cancellation of the delivered
> cycle, not a status edit — a client who selected photos with closed eyes has to be able
> to change them, and the owner refused an assisted path. In one transaction it clears
> `delivered_at`, seals a fresh (strictly later) `unlocked_at`/`unlocked_by_email`/
> `unlock_reason`, resets the three per-client lock fields on EVERY membership row,
> de-submits EVERY `asset_picks` row into an editable cart, unclaims EVERY unit (legacy
> "Sin registro" included) and detaches every final (`final_key`/`is_edited`/`is_extra`/
> `delivered_for`). `delivered_at` therefore means the LATEST delivery. The physical
> deletion of those finals and their display derivatives is a durable obligation in
> `gallery_final_cleanup`, drained after the commit under the same gallery lock, with a
> distinct `reopened_cleanup_failed` result and an admin retry — never a silent orphan.
> Because `unlocked_at` doubles as that cleanup's epoch, the ordinary `selected`
> `unlockSelection` is REFUSED while an obligation is pending: it is the other writer of
> that column, and advancing it would leave the drainer unable to match (or safely sweep)
> the manifest. Recovery is the cleanup retry first, then the normal unlock.
> Consequences, recorded rather than hidden: billed attribution resets to zero and is
> recomputed on the new submission at the new arrival (old included-slot priority is
> discarded), already-downloaded copies cannot be recalled, and a client tab already
> sitting on `delivered` does not live-sync (it learns on reload or through the email).
>
> **Drift (epic #250, 2026-10-17).** `PROOFING ──▶ SELECTED` is no longer a client
> action. A client's "Enviar" places an order for their own picks and never closes the
> gallery. The gallery closes by itself when every active member is done: no unsent pick,
> and either sent or locked by the photographer (`gallery-client-locks.ts`). An admin
> unlock or removal can reopen it. "Picks which to edit" now means each person asks for
> photos (`asset_picks`); `assets.is_selected` is the resolved claim that §3's count and
> the delivery read.

### Each photo is one asset with two representations

We never model "a photo." We model an **asset** that carries:

- **proof** — low resolution + watermark, protection copy. Exists for every asset from the start.
- **final** — full resolution, no watermark, downloadable. Exists **only** for selected assets, after editing.
- **selection state** — whether the client picked this asset for editing.

The heavy RAW files stay on the photographer's PC and never enter the system.

---

## 3. Business rules — packages & quotas

Every gallery is created bound to a **package**. The package defines the included edited-photo quota (a hard ceiling, not the fuzzy human range).

| Package  | Price (COP) | Session | Included edits | Surcharge starts at |
| -------- | ----------- | ------- | -------------- | ------------------- |
| Básico   | $60,000     | 1 h     | **7**          | photo #8            |
| Estándar | $100,000    | 1.5–2 h | **13**         | photo #14           |
| Premium  | $180,000    | 2–3 h   | **20**         | photo #21           |

- **Extra photo:** $5,000 COP each.
- **The app never charges money.** During selection it shows a live counter and the surcharge total; payment for extras is settled outside the app (WhatsApp / transfer).

```
Estándar · included: 13
Selected: 15
Extras: 2 × $5,000 = $10,000 COP   ← displayed, not charged
```

**Why no payment gateway:** the client pays for the photographer's _time_; the photos are the guaranteed minimum. Removing in-app payment cuts the project in half — no gateway, no webhooks, no PCI — and loses nothing the business needs.

---

## 4. Authentication — passwordless, admin-provisioned

- **Single admin** (the photographer). No client self-registration.
- Admin **creates the client** (name + email). The email _is_ the identity.
- Client logs in via **magic link sent to that email**. No passwords to remember, reset, or leak.
- Because identity = email, a client sees **all their historical galleries** in one place — the benefit of accounts without the friction of registration.

**Security invariants (non-negotiable at implementation time):**

- Magic-link tokens are **single-use** and **short-lived** (~15–30 min).
- Session established via httpOnly, secure cookie after the link is clicked.
- Every resolver / route verifies the session owns the gallery being accessed.

Built on **NextAuth v5** (already in the sibling project) with a magic-link email provider + Drizzle adapter. Email delivery via **Resend**.

---

## 5. Media pipeline

Powered by **`sharp`** (already a trusted dependency in findash). Low volume → **process inline on upload; no queue/Redis needed** for this app.

**Proof upload (photographer → system):**

1. Photographer uploads proof images (exported from Lightroom, RAWs stay on PC).
2. `sharp` resizes to a max long edge (~1600px), applies the **watermark overlay**, strips EXIF, outputs WebP.
3. Stored in R2 at `galleries/{galleryId}/proofs/{assetId}.webp`.

Automatic watermarking is a deliberate choice: the system guarantees protection, the photographer can never forget it.

**Final upload (after editing):**

1. Photographer uploads edited full-quality images for selected assets only.
2. `sharp` strips EXIF, outputs optimized full-res JPEG (no watermark).
3. Stored in R2 at `galleries/{galleryId}/finals/{assetId}.jpg`.

_Drift (#287): a delivered reopen deletes the detached finals AND their `display/`
derivatives, discovering them by listing the gallery's own `finals/`/`display/` prefixes
(never `proofs/`) and re-checking live references under the gallery lock before each
DELETE. The final upload now publishes under that same lock and refuses with
`409 gallery_changed` when the gallery's reopen epoch moved while it was decoding._

**Serving:** R2 objects are **private**. The app issues **short-lived presigned URLs** after verifying the client's session owns the gallery. Cloudflare fronts R2 → free egress + CDN. The droplet never streams image bytes.

_One documented exception (task #29, §11): `GET /api/galleries/[galleryId]/download-all` streams finals through the droplet to assemble a zip archive, after the same ownership check as every other read path. See that route's own header comment and §11's resolved entry for the full reasoning and the measurement behind it._

**File uploads themselves go through small REST route handlers that hand out presigned upload URLs — NOT through GraphQL** (multipart uploads over GraphQL are painful and not worth it).

### Why R2 and not the droplet's 80 GB disk

Considered and rejected. Reasoning:

- **Cost is a non-issue.** At ~6.5 GB/year, R2's 10 GB free tier covers the first ~1.5 years at **$0**, then cents (~$0.33/mo at year 5, ~$0.83/mo at year 10). Egress is always free. DigitalOcean Spaces (the all-DO analog) starts at a flat $5/mo — _more_ than R2 at this scale.
- **Durability is the real reason.** Client photos are irreplaceable professional deliverables. A single droplet disk is a single point of failure (hardware fault, bad rebuild, stray `rm`). Losing a client's wedding gallery is business-ending.
- **You'd need object storage anyway** — those files must be backed up off the droplet, so droplet-disk storage doesn't remove R2, it just adds a fragile primary copy.
- **Serving full-res from the droplet** burns its CPU/transfer and competes with the app; R2 behind Cloudflare offloads it entirely (droplet streams zero image bytes).
- **Deploy safety:** the release-dir + rollback deploy model would require media to live outside the release dir; R2 sidesteps this.
- **Already configured** for findash backups — no new vendor.

---

## 6. Data model (Postgres + Drizzle)

```
clients            packages              galleries                assets
─────────          ─────────             ─────────                ──────
id                 id                    id                       id
name               name                  client_id   ──▶ clients  gallery_id ──▶ galleries
email  (unique)    price_cop             package_id  ──▶ packages  original_filename
created_at         included_photos       title                    proof_key   (R2)
                   extra_photo_price_cop  session_date             final_key   (R2, nullable)
                   duration_label         status (enum)            is_selected (bool)
                                          created_at               selected_at (nullable)
                                          delivered_at             is_edited   (bool)
                                          public_slug              sort_order
```

- `galleries.status`: `draft | proofing | selected | delivered | archived`.
- **Selection count is derived**, not stored: `selected = count(assets where is_selected)`, `extras = max(0, selected − package.included_photos)`, `surcharge = extras × package.extra_photo_price_cop`.
- `packages` is a seeded table (not an enum) so prices/quotas are editable without a migration.
- NextAuth's own tables (users, sessions, verification tokens) handled by its Drizzle adapter. Admin is a user row with `role = admin`.

**Portfolio content** (public work) is a separate, simpler concern — either a `portfolio_items` table or file/CMS-driven. Decided in Phase 1.

---

## 7. GraphQL layer (learning goal)

> **Honest framing:** for ~6 entities, one admin, and clients who browse/select, GraphQL is _not_ technically required — Server Actions or a small REST would suffice. It is included deliberately as a **learning driver** in a low-risk, well-understood sandbox. That is a legitimate reason. We keep it honest: learning, not necessity.

- **Server:** GraphQL Yoga mounted on a Next route handler — `app/api/graphql/route.ts`.
- **Schema:** Pothos (code-first, type-safe) — pairs cleanly with Drizzle + TypeScript.
- **Client:** Apollo Client (what the job market uses) + `graphql-codegen` for typed hooks.
- **Auth context:** NextAuth session injected into the Yoga context; resolvers enforce gallery ownership.
- **Scope:** GraphQL covers **data reads + state mutations**. Binary uploads stay on REST/presigned-URL routes.

Built into the app data layer **from the start of Phase 2** (greenfield) — not a later migration. Don't build the data layer twice.

---

## 8. Tech stack — reuse `findash`, don't reinvent

| Concern                   | Choice                                                      | Source                 |
| ------------------------- | ----------------------------------------------------------- | ---------------------- |
| Runtime / package manager | Bun                                                         | reuse                  |
| Framework                 | Next.js 16 (App Router, `output: standalone`)               | reuse                  |
| UI                        | React 19 + Tailwind 4 + shadcn/ui + Radix + lucide + sonner | reuse                  |
| Database                  | Postgres 17 (peer auth, unix socket) + Drizzle ORM          | new DB `photoshowcase` |
| Auth                      | NextAuth v5 + jose, magic-link email provider               | reuse pattern          |
| Email                     | Resend                                                      | **new dependency**     |
| Images                    | `sharp` (watermark + resize)                                | reuse                  |
| API (learning)            | GraphQL Yoga + Pothos + Apollo Client                       | **new**                |
| Validation                | Zod                                                         | reuse                  |
| Testing                   | Vitest + Playwright                                         | reuse                  |
| Lint / format / hooks     | eslint + prettier + husky + lint-staged                     | reuse                  |

---

## 9. Deployment — delta on the existing droplet

**Start on the current droplet as-is (2 vCPU / 2 GB / 60 GB NVMe, $21/mo).** The resize to 4 GB ($28/mo) is **deferred** until RAM actually justifies it — no paying for capacity before it's needed. Early phases (portfolio only) are light and fit the 2 GB comfortably; RAM pressure only appears in Phase 2/3 when both apps run in full. Mitigations while on 2 GB: photo-showcase processes images **inline** (no Redis/BullMQ), caps its memory (`max_memory_restart`), and RAM is monitored. Resize when the numbers say so.

Photos live in R2, not on droplet disk. Existing topology (Cloudflare → Caddy → Next standalone → Postgres) is replicated for a second site.

**Changes to make:**

1. **DNS (Cloudflare):** point `alejoframes.com` apex (+ `www` redirect) at the droplet IP, proxied.
2. **Cloudflare origin cert:** issue a cert covering the apex `alejoframes.com` (the current one is scoped to the findash subdomain) — or a wildcard.
3. **Caddy:** add a site block for `alejoframes.com` → `reverse_proxy localhost:3200`, TLS via origin cert.
4. **systemd:** `photoshowcase.service` on port 3200 with its own EnvironmentFile.
5. **Postgres:** create DB `photoshowcase` + role `photoshowcase` (peer auth); run Drizzle migrations.
6. **R2:** new bucket (or prefix) for gallery media, private, served via presigned URLs behind Cloudflare.
7. **CD:** replicate the GitHub Actions deploy workflow (standalone build → rsync → release dir → rollback).
8. **Backups:** extend the existing R2 backup script to include the `photoshowcase` DB.

---

## 10. Phased roadmap

**Phase 0 — Foundations & deploy skeleton**
Scaffold Next 16 + Bun + Tailwind + shadcn (copy configs from findash). Drizzle + Postgres DB. Get a "hello world" live on `alejoframes.com` early (DNS, cert, Caddy, systemd, CD). _Deploy early, deploy often._

**Phase 1 — Public portfolio**
Portfolio pages (home, collections, about, contact). Curated public work via `next/image`. Ship the simple product first — immediate value + SEO. No GraphQL here.

**Phase 2 — Auth + data model + GraphQL core**
NextAuth magic-link + admin role + Resend. Schema: clients, packages, galleries, assets. GraphQL (Yoga + Pothos + Apollo) as the data layer from day one. Admin: create client, create gallery (pick package), upload proofs (sharp watermark pipeline), publish. Client: magic-link login, browse proofs.

**Phase 3 — Selection & delivery flow**
Client selection UI with the live counter (included / extras / surcharge). Submit selection → lock + state transition + notify admin. Admin uploads finals for selected assets, delivers → notify client. Client views & downloads finals.

**Phase 4 — Polish**
Email templates, download-all (zip), gallery expiry/archival, favorites, basic analytics, backup coverage.

---

## 11. Open questions / future

- Portfolio content source: DB table vs. file-based vs. lightweight CMS (decide in Phase 1).
- Gallery expiry / archival policy (galleries live forever for now; revisit later).
- ~~Download-all as zip — build on droplet or via a Cloudflare Worker?~~
  **Decided (task #29): the droplet, as a documented, deliberate exception to
  §5's "the droplet never streams image bytes."** A Cloudflare Worker would
  preserve that rule literally, but building one for real needs its own
  `wrangler.toml`, a re-implementation of (or callback into) this app's
  session-based ownership check, R2-scoped credentials issued to the Worker,
  and a second deploy pipeline alongside the existing rsync one
  (`.github/workflows/deploy.yml`) — none of which exists yet, and none of
  which "one download-all route" justifies building on its own. What makes
  the droplet acceptable anyway: the route never buffers — one R2 object is
  streamed at a time (STORE-only, no re-compression of already-JPEG bytes),
  so peak memory stays flat regardless of gallery size instead of scaling
  with total archive size. `scripts/measure-zip-memory.ts` measures this
  directly: a naive buffer-then-respond implementation scales ~2x archive
  size (a modest 800 MiB gallery already costs ~1.6 GiB, well past the 768M
  droplet cap on its own), while the streamed shape this app actually ships
  added only ~15 MiB across an 8x increase in file count/archive size in the
  same run. Full reasoning and the caveat on which numbers are authoritative
  (macOS-measured, not droplet-measured — see kanban #57) live in
  `src/app/api/galleries/[galleryId]/download-all/route.ts`'s own header
  comment and that script's own comments. Revisit the Worker path if this
  app ever needs one for another reason, or if gallery sizes grow enough
  that wall-clock time (not memory) becomes the droplet's bottleneck here.
- ~~Real-time transport — polling, SSE, or a third-party service?~~
  **Decided (task #95): short-interval polling of
  `GET /api/galleries/[galleryId]/selection`, at 5s, only while the gallery is
  in a status where the shared selection can still change, and only while the
  tab is visible.** This app had no real-time transport of any kind before
  #95, so the collaborative selection tray had to introduce one. The decisive
  argument is not memory, it is that **there is no event bus to feed an SSE
  endpoint**: one systemd process, no Redis (§9 keeps image work inline
  precisely to avoid standing one up), so SSE here would either need an
  in-process `EventEmitter` that silently stops working the day this runs as
  more than one instance, or it would poll the database internally anyway —
  polling, with a socket held open on top and a reconnection story to get
  right. The memory was measured rather than asserted, on the same footing as
  #29's zip numbers (bare Bun HTTP server, both socket ends in one process,
  macOS not the droplet — see kanban #57), and re-runnable via
  `bun run measure:selection:transport`: 200 held SSE connections cost
  +68.0 MiB of RSS (~348 KiB/viewer as measured, ~277 KiB marginal — halve
  both for the server's own share, since the harness holds both ends of every
  socket) and, crucially, **effectively none of that came back when they
  closed: 0% reclaimed in 9 of 9 repeated runs**, which under a hard 768M cap
  is a floor only a restart is guaranteed to recover. Stated with the honesty
  the script itself enforces: an earlier SINGLE-SHOT version of the same
  measurement did once read ~45% reclaimed at one connection count, which is
  why the committed script repeats every configuration and prints the spread
  rather than a sample — do not read "never comes back" as a guarantee, read
  it as "not dependably enough to plan capacity around". The polling arm
  retained +2.0 MiB for the same 200 viewers, at 0.09–3.35 ms per request,
  and its burst peak settled back to where it started in every run. The
  measurement also surfaced two costs SSE would have had to answer in
  production instead: Bun kills an idle stream after 10s without a keepalive
  per viewer, and Caddy has its own idle timeout. A
  third-party realtime service was refused on the same grounds #29 refused the
  Cloudflare Worker — real infrastructure, a second failure domain, and "two
  people picking wedding photos together" does not justify it. The cost paid,
  stated plainly: the tray can be up to 5 seconds stale. Full reasoning, the
  numbers, the conflict rule and the live submit lock live in
  `src/app/api/galleries/[galleryId]/selection/route.ts`'s own header comment
  and in `src/components/proof-grid.tsx`'s "LIVE SYNC" section. Revisit if a
  gallery ever routinely has ten-plus simultaneous viewers, or if the interval
  has to drop below ~2s to feel right, and re-run
  `scripts/measure-selection-transport.ts` on the DROPLET (kanban #57) before
  treating any of the numbers above as authoritative there.

  **Superseded (task #114): pushed off Postgres LISTEN/NOTIFY, this same
  route as the fetch target, short-interval polling demoted to a 30s
  fallback.** The measurement above was never wrong — it is kept verbatim,
  above, as the historical record — but the CONCLUSION #95 drew from it was:
  **"there is no event bus to feed an SSE endpoint" is false.** This app has
  run Postgres since Phase 0, and LISTEN/NOTIFY IS an event bus this product
  already owns and already pays for — `postgres` was already `^3.4.9`,
  `sql.listen()`/`sql.notify()` are native to it, and no new dependency was
  needed to use them. It is also strictly BETTER than the in-process
  `EventEmitter` shape #95 rejected above, on the exact axis #95 used to
  reject it: a `NOTIFY` reaches EVERY instance LISTENing on the channel, so
  this gets MORE correct under scaling to more than one systemd process, not
  less — it does not silently stop working the day that happens. Task #114
  was the owner's own request, made after confirming #95 worked correctly in
  production but felt laggy (up to 5s); the cheap fix (lowering
  `SELECTION_POLL_INTERVAL_MS`) was offered and explicitly declined in favor
  of the real thing. The one number #95 could not have measured (nothing real
  fed SSE yet) is now measured too, via the same re-runnable script: one
  dedicated LISTEN connection costs a FIXED **+1.3 MiB, once per app
  instance, regardless of viewer count** — never per viewer, which is the
  whole point of using Postgres as the event bus rather than reinventing one.
  Full corrected reasoning, where NOTIFY fires and why (an application call
  at each write path, not a database trigger), the fan-out shape, and how a
  dropped/reconnected LISTEN connection recovers live in
  `src/app/api/galleries/[galleryId]/selection/route.ts`'s own header
  comment (the corrected record) and `src/lib/selection-events.ts`'s; the
  client half (the SSE wiring, and what "issue clock" means for a pushed
  event) lives in `src/components/proof-grid.tsx`'s "LIVE SYNC" and "PUSH
  TRANSPORT" sections.

- Watermark design (logo, opacity, tiling) — needs the actual brand asset.
