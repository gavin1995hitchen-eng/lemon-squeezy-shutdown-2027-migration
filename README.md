# Lemon Squeezy Shutdown (March 31, 2027) — Migration Guide & MIT D1 Importer

[![Watch 37s ZeroRail Edge Walkthrough](https://zerorail-demo.cojenapps.workers.dev/media/zerorail-poster.png)](https://zerorail-demo.cojenapps.workers.dev/videos.html)

*Related guides: [Video Walkthrough Hub](https://zerorail-demo.cojenapps.workers.dev/videos.html) · [Migration Playbook](https://zerorail-demo.cojenapps.workers.dev/solutions/lemon-squeezy-migration.html) · [Gumroad Ping vs Polar.sh Webhooks](https://zerorail-demo.cojenapps.workers.dev/guides/gumroad-ping-vs-polar-webhooks-d1.html) · [Keygen.sh Alternative on Cloudflare D1](https://zerorail-demo.cojenapps.workers.dev/guides/keygen-sh-alternative-cloudflare-d1.html) · [DEV.to Deep-Dive Tutorial](https://dev.to/cojenapps/lemon-squeezy-shuts-down-march-31-2027-self-hosting-license-keys-on-cloudflare-workers-d1-with-14ab)*

Lemon Squeezy is shutting down permanently on **March 31, 2027**. This repo keeps the verified timeline, honest caveats around Stripe Managed Payments, a neutral comparison of replacement Merchant of Record (MoR) platforms, and a zero-dependency MIT script for migrating existing license keys into **Cloudflare D1** without ever storing plaintext keys in SQL dumps.

> **Free browser version (zero uploads):** If you prefer converting your CSV right in the browser using Web Crypto HMAC-SHA256 (no server requests, nothing leaves your machine), use the free converter at [zerorail-demo.cojenapps.workers.dev/tools/lemonsqueezy-to-d1.html](https://zerorail-demo.cojenapps.workers.dev/tools/lemonsqueezy-to-d1.html).

---

## Verified Shutdown Timeline

- **2024:** Lemon Squeezy acquired by Stripe.
- **November 16, 2026:** New Lemon Squeezy store sign-ups closed.
- **December 2, 2026:** Stripe Managed Payments migration tooling launched.
- **Mid-January 2027 (recommended start):** Lemon Squeezy advises starting your move no later than mid-January because full migrations typically take **4–8 weeks**.
- **March 31, 2027 (final deadline):** Lemon Squeezy shuts down permanently (no extensions announced).

Always double-check your store dashboard and official Lemon Squeezy notices for any account-specific cutover dates.

---

## Before You Default to Stripe Managed Payments

Stripe Managed Payments (SMP) is the built-in migration path and works well if you only need card-based checkout + MoR tax handling:

- **What moves smoothly:** Active card-based subscriptions can generally migrate without asking customers to re-enter card details. Migrating merchants are eligible for promotional pricing (`1.5% + processing fees`) running through **December 1, 2027**.
- **Important caveats:**
  - **~37 supported countries only.** If your entity is registered outside SMP's supported jurisdictions, you cannot migrate there.
  - **PayPal subscriptions cannot be migrated.** Those subscribers have to re-subscribe manually on your new checkout.
  - **No built-in storefronts, digital file delivery, native license keys, affiliate management, or overlay checkouts** out of the box — you'll wire those up separately alongside Stripe Checkout or Payment Links.

---

## Neutral Comparison of Alternatives

Check each provider's current pricing, supported payout countries, and terms before committing — rates and eligibility change.

| Platform | Role / Scope | Built-in License Keys / File Delivery | Best Fit | Watch-Outs |
| --- | --- | --- | --- | --- |
| **Stripe Managed Payments** | MoR on top of Stripe Checkout / Links | No (build or bolt on separately) | Card-heavy SaaS in ~37 supported countries wanting minimal re-billing | No PayPal migration; no native files, license keys, or affiliate suite |
| **Paddle** | Established MoR for SaaS & software | No native consumer file storefront; use own licensing layer | B2B SaaS / growing teams needing mature global MoR tax & billing | Stricter product approval; verify fit for one-off downloads |
| **Polar.sh** | Developer-focused MoR | Yes (license keys, file downloads, Standard Webhooks) | Indie devs & OSS maintainers shipping APIs, SaaS, and digital tools | Confirm payout/Stripe Express eligibility for your country |
| **Gumroad** | MoR + hosted storefront | Yes (file hosting, unique license keys, Ping webhooks) | Solo builders selling digital downloads, desktop apps, or starter kits without Stripe | Higher fee structure than dev-first MoRs; verify payout options |
| **Creem** | MoR for SaaS & digital products | Check current feature list for your stack | Indie makers outside SMP coverage evaluating lighter MoRs | Newer platform; evaluate payout reliability and tax coverage |
| **Dodo Payments** | MoR for SaaS & digital goods | Check current SDK/webhook docs | Global founders seeking alternatives outside SMP's 37-country list | Verify supported currencies, refunds, and webhook guarantees |

---

## Zero-Key-Leak Migration Runbook (Cloudflare D1)

A common mistake during rush migrations is dumping raw Lemon Squeezy license keys into a SQL file and committing it or leaving it in backups. This repo's MIT importer hashes every key locally with **`HMAC-SHA256(LICENSE_HASH_PEPPER, UPPER(key))`** and stores only the hash plus a masked hint (`EXAMPL...2222`).

### Included Files

- `scripts/import_lemonsqueezy.py` — Zero-dependency Python 3.10+ stdlib script that reads a Lemon Squeezy license export CSV and outputs transactional D1 SQL (`INSERT OR IGNORE`).
- `migrations/0001_init.sql` — Cloudflare D1 SQLite schema with idempotent `webhook_events`, monotonic `orders`, pepper-hashed `licenses`, `license_activations`, and zero-PII `daily_visits`.
- `fixtures/sample_lemonsqueezy_licenses.csv` — Synthetic `@example.com` sample input for safe testing.

### 1. Test with synthetic fixture data first

```bash
python3 scripts/import_lemonsqueezy.py --dry-run --out ./demo-migration.sql
```

Inspect `./demo-migration.sql` and confirm:
- No raw `EXAMPLE-...` keys appear in the output.
- Active rows map to `paid` / `fulfilled` / `active`, and disabled rows map to `refunded` / `revoked`.

### 2. Convert your real export locally (never commit the CSV or output SQL)

```bash
# Use the exact same pepper configured in your Worker secrets
export LICENSE_HASH_PEPPER="your-long-random-production-pepper"

python3 scripts/import_lemonsqueezy.py \
  --input ./ls_licenses.csv \
  --env live \
  --team-keyword team \
  --out ./migration.sql
```

*(On Windows PowerShell: `$env:LICENSE_HASH_PEPPER = "your-long-random-production-pepper"`, then run `python scripts/import_lemonsqueezy.py --input .\ls_licenses.csv --env live --out .\migration.sql`.)*

### 3. Apply schema & hashed rows to Cloudflare D1

```bash
npx wrangler d1 execute YOUR_DB_NAME --remote --file=./migrations/0001_init.sql
npx wrangler d1 execute YOUR_DB_NAME --remote --file=./migration.sql
```

### 4. Cutover checklist before March 31, 2027

1. **Dual-run verification:** Validate migrated keys against your Worker before flipping checkout links.
2. **Email PayPal subscribers early:** If moving to SMP (or any provider where PayPal subscriptions don't carry over), send a clear manual re-subscribe notice with at least 2–3 weeks of runway.
3. **Keep order state transitions monotonic:** Ensure a delayed `order.paid` replay cannot revive an order already marked `refunded` or `disputed`.
4. **Enforce atomic seat caps:** Use conditional SQL (`WHERE activation_count < max_activations`) and check `meta.changes === 0` instead of read-then-write.
5. **Re-test refund revocation end-to-end:** Trigger a sandbox refund and confirm the migrated/new license returns `403` immediately.
6. **Delete local CSV exports & SQL dumps** once verified in D1 (and shred/rotate any temporary test peppers).

---

## License

MIT License — see [LICENSE](./LICENSE). No external Python packages required.

---

## Honest Disclosure

This guide and the MIT importer scripts are provided as technical migration notes — **not legal, tax, or financial advice**. Independent project, not affiliated with Lemon Squeezy, Stripe, Paddle, Polar.sh, Gumroad, Creem, Dodo Payments, or Cloudflare.

## Free vs Paid Scope

| Component | Free (This Repo + `zerorail-lite` MIT) | Paid (`ZeroRail Edge` Solo / Team) |
| --- | --- | --- |
| LS shutdown timeline, MoR matrix & cutover checklist | Included | Included |
| `scripts/import_lemonsqueezy.py` + free [browser wizard](https://zerorail-demo.cojenapps.workers.dev/tools/lemonsqueezy-to-d1.html) | Included | Included |
| `migrations/0001_init.sql` + MIT `crypto.ts` subset | Included | Included |
| Deployable Worker router (`worker/index.ts`) | **Not included** (build your own) | **Included** |
| Gumroad Ping + Polar.sh webhook handlers & race guards | **Not included** | **Included** |
| Atomic D1 seat caps, `/api/license/deactivate` & ES256 issuer | **Not included** | **Included** |
| Guided sandbox UI + Vitest & pytest suites | **Not included** | **Included** |

If you're looking for the author's other tools:
- **Free MIT building blocks & D1 schema (`zerorail-lite` — NOT a deployable Worker):** [github.com/gavin1995hitchen-eng/zerorail-lite](https://github.com/gavin1995hitchen-eng/zerorail-lite)
- **Free zero-upload browser CSV → D1 SQL converter:** [zerorail-demo.cojenapps.workers.dev/tools/lemonsqueezy-to-d1.html](https://zerorail-demo.cojenapps.workers.dev/tools/lemonsqueezy-to-d1.html)
- **YouTube Walkthroughs:** [4:25 Migration & D1 Sandbox Demo](https://youtu.be/fy87xRcDTU4) · [23s Lemon Squeezy Shutdown Short](https://youtube.com/shorts/VbbHuRB0qBM)
- **Optional paid starter kit (ZeroRail Edge):** If you'd rather skip building the full Gumroad Ping + Polar.sh Standard Webhooks handlers, atomic `/api/license/deactivate`, and 72h ES256 offline leases yourself, I maintain ZeroRail Edge ([live D1 sandbox](https://zerorail-demo.cojenapps.workers.dev), `100.00/100` on [Open Project Directory](https://unaveragetech.github.io/open-project-directory/project/zerorail-edge/) — currently US$18.85 one-time with code `MIGRATE27` at [cojen.gumroad.com/l/qiesnh/MIGRATE27](https://cojen.gumroad.com/l/qiesnh/MIGRATE27)). Everything needed to migrate your existing keys manually is right here for free.
