# Cursor Invoice Mailer

Automates fetching your latest Cursor billing invoice(s) and payment
receipt(s), and emailing them as PDF attachments. Built with Playwright +
TypeScript, deployed as a Vercel Cron job.

- **Session reuse, not password automation on every run.** You log in once,
  locally, in a real browser (`npm run bootstrap-login`). The resulting
  session is encrypted and stored in Vercel Blob. The scheduled job reuses
  that session — it never re-types your password unattended.
- **Daily cron, one email per new invoice.** Vercel Cron triggers the job
  daily. A ledger (also in Vercel Blob) tracks every invoice already emailed,
  so each invoice is sent exactly once. If two new invoices appear the same
  day, you get two emails — and neither is sent again tomorrow.
- **Configurable invoice source.** The billing page URL and the CSS
  selectors used to find invoice rows/dates/download links are all
  environment variables — no code changes needed if Cursor's page layout
  differs from the defaults.
- **Pluggable email delivery.** SMTP (via nodemailer) or an email API
  (Resend or SendGrid), selected via `MAIL_PROVIDER`.
- **Retries, structured logs, dry-run.** Every network-ish step retries with
  exponential backoff; every run emits structured JSON logs tagged with a
  run ID; `DRY_RUN=true` (or `--dry-run`) runs the full pipeline without
  sending mail or marking anything as sent.

## How it works

```
scripts/bootstrap-login.ts   (run once, locally, headed browser)
        │  log in manually, including any 2FA/verification step
        ▼
  encrypted session  ──────────────►  Vercel Blob
        ▲
        │  loaded + decrypted each run
api/cron/invoice-mailer.ts   (Vercel Cron, daily)
        │
        ▼
  src/job.ts
   1. load + decrypt session
   2. launch headless Chromium (playwright-core + @sparticuz/chromium)
   3. navigate to INVOICE_SOURCE_URL
   4. scrape all invoice rows (INVOICE_COUNT=0 means every visible row)
   5. first run after this change: seed existing rows into the ledger (no email)
   6. skip invoices already recorded in the ledger; record rows dated before
      the newest recorded invoice without emailing (format-change safety net)
   7. for each new invoice: download invoice + receipt PDFs
   8. DRY_RUN? → log what would be sent per invoice, stop here
   9. email that invoice's PDFs (one email per invoice)
  10. record that invoice id in the ledger immediately
```

## Stripe hosted invoices (important)

Cursor bills through Stripe, and the "View" link next to each invoice on the
billing page is a **Stripe Hosted Invoice Page**
(`https://invoice.stripe.com/i/...`), not a direct PDF link. Stripe only
exposes the real PDF download controls *on* that hosted page, and explicitly
blocks non-browser HTTP clients (e.g. plain `fetch`/`curl`) from requesting
PDF URLs directly as an anti-scraping measure.

To handle this correctly, `downloadInvoice()` (`src/browser/invoices.ts`):

1. Opens the row's "View" link in a new browser tab (a real navigation, not
   a raw HTTP request).
2. Locates the invoice PDF download control via `INVOICE_PDF_LINK_SELECTOR`
   and the receipt PDF control via `RECEIPT_PDF_LINK_SELECTOR`.
3. Clicks each in turn and captures Playwright's native `download` event —
   this looks like genuine browser behavior to Stripe, unlike a scripted
   fetch.

Both download controls are `<button>`s with no `href` (Stripe generates the
PDFs client-side), not `<a>` tags — the selectors match on "Download
invoice" / "Download receipt" text accordingly. Each emailed billing period
therefore includes two attachments: `invoice-<date>.pdf` and
`receipt-<date>.pdf`.

If invoice rows are found but PDF downloads fail or time out, inspect the
hosted invoice page directly (open one "View" link in your own browser,
right-click the actual download button → Inspect) and update
`INVOICE_PDF_LINK_SELECTOR` / `RECEIPT_PDF_LINK_SELECTOR` to match.

## Prerequisites

- Node.js 18.18+
- A [Vercel](https://vercel.com) project + a **private** [Vercel Blob](https://vercel.com/docs/vercel-blob/private-storage)
  store (used to persist the encrypted session and the sent-invoice ledger).
  Private storage is a store-level setting — create the store with
  `vercel blob create-store <name> --access private`, or via the dashboard's
  Storage tab (Create Database → Blob → set access to Private).
- An SMTP account, or a [Resend](https://resend.com) / [SendGrid](https://sendgrid.com) API key

## Setup

### 1. Install

```bash
npm install
npx playwright install chromium   # local browser, used by bootstrap-login & run-once
```

### 2. Configure environment

```bash
cp .env.example .env
```

Fill in `.env`, in particular:

- `CURSOR_LOGIN_EMAIL` / `CURSOR_LOGIN_PASSWORD` — used only by the local
  bootstrap script, never deployed.
- `RECIPIENT_EMAIL` (comma-separated for multiple addresses), `MAIL_PROVIDER`
  and the matching provider settings.
- `SESSION_ENCRYPTION_KEY` — generate one with:

  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

- `BLOB_READ_WRITE_TOKEN` — from your Vercel project's Blob store settings.
- `CRON_SECRET` — any random string; used to authenticate Vercel's cron
  requests to the API route (see [Security](#security)).

### 3. Capture your login session

```bash
npm run bootstrap-login
```

A real Chrome window opens at your invoice page. If it redirects to a login
form, your email/password are auto-filled where possible — but **you**
complete anything automation shouldn't: a verification code, 2FA, a
CAPTCHA, whatever Cursor throws at that particular login. Once you're
looking at the billing/invoice page, go back to the terminal and press
Enter. Your session is encrypted and uploaded to Vercel Blob.

### 4. Verify the scrape locally (dry run)

```bash
npm run run-once -- --dry-run
```

This loads the session, navigates to the invoice page, scrapes rows, and
downloads PDF(s) to a temp directory — but does **not** send email or update
the ledger. Check the logged output:

- If no rows are found, adjust `INVOICE_ROW_SELECTOR` / `INVOICE_DATE_SELECTOR`
  / `INVOICE_DOWNLOAD_SELECTOR` in `.env` to match the actual page markup
  (open browser devtools on the real billing page to find the right
  selectors), then re-run.
- If rows are found but a PDF download fails, adjust
  `INVOICE_PDF_LINK_SELECTOR` / `RECEIPT_PDF_LINK_SELECTOR` — see
  [Stripe hosted invoices](#stripe-hosted-invoices-important) below.
- If it reports the session looks expired, re-run `npm run bootstrap-login`.

### 5. Try a real send (optional, local)

```bash
npm run run-once
```

This will actually send mail (or, on the first run after upgrading to
per-invoice tracking, seed existing invoices as already sent without
emailing) using your configured `MAIL_PROVIDER`.

### 6. Deploy to Vercel

1. Push this project to a Git repo and import it into Vercel, or run
   `vercel deploy` from this directory.
2. Add every variable from `.env` (except you can omit
   `CURSOR_LOGIN_EMAIL`/`CURSOR_LOGIN_PASSWORD` — they're only used locally)
   as Vercel **Project Environment Variables**.
3. Deploy. `vercel.json` registers the daily cron:

   ```json
   { "crons": [{ "path": "/api/cron/invoice-mailer", "schedule": "0 9 * * *" }] }
   ```

4. The **first** cron run after this change seeds every invoice currently
   on the billing page as already sent (no historical email flood). From
   then on, whenever a new invoice appears, the next daily run will
   detect, download, and email **one mail per invoice** — and won't email
   that invoice again.

## Configuration reference

| Variable | Purpose | Default |
|---|---|---|
| `INVOICE_SOURCE_URL` | Billing/invoice page to scrape | `https://cursor.com/dashboard/billing` |
| `INVOICE_ROW_SELECTOR` | CSS selector matching each invoice row | `table:has(th:has-text("Invoice")) tbody tr, table:has(th:has-text("Date (UTC)")) tbody tr` |
| `INVOICE_DATE_SELECTOR` | Selector (scoped to a row) for the invoice date | `td:nth-child(1)` |
| `INVOICE_DESCRIPTION_SELECTOR` | Selector (scoped to a row) for the description (used in the stable send-once fingerprint) | `td:nth-child(2)` |
| `INVOICE_AMOUNT_SELECTOR` | Selector (scoped to a row) for the amount (used in the stable send-once fingerprint) | `td:nth-child(4)` |
| `INVOICE_DOWNLOAD_SELECTOR` | Selector (scoped to a row) for the "View" link (Stripe Hosted Invoice Page) | `td:last-child a[href], a[href*="invoice.stripe.com"]` |
| `INVOICE_PDF_LINK_SELECTOR` | Selector for the invoice PDF download control, evaluated on the hosted invoice page | `button:has-text("Download invoice"), a[href*="/pdf"], a[href$=".pdf"]` |
| `RECEIPT_PDF_LINK_SELECTOR` | Selector for the receipt PDF download control, evaluated on the hosted invoice page | `button:has-text("Download receipt")` |
| `INVOICE_COUNT` | How many latest invoices to check each run. `0` = every visible row; `N > 0` caps at the N newest | `0` |
| `RECIPIENT_EMAIL` | Destination address(es) for invoice/receipt PDFs, comma-separated | — |
| `ADMIN_EMAIL` | Ops admin address(es) alerted when the Cursor session is missing, expired, or blocked — not the invoice recipient | `damon.basler@brandpfeil.de` |
| `MAIL_PROVIDER` | `smtp` \| `resend` \| `sendgrid` | `smtp` |
| `MAIL_FROM` | From address/name | — |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | SMTP settings | — |
| `RESEND_API_KEY` | Resend API key | — |
| `SENDGRID_API_KEY` | SendGrid API key | — |
| `SESSION_ENCRYPTION_KEY` | 32-byte hex key for AES-256-GCM | — |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob token | — |
| `SESSION_BLOB_KEY` | Blob pathname for the encrypted session | `cursor-invoice-mailer/session.enc` |
| `LEDGER_BLOB_KEY` | Blob pathname for the sent-invoice ledger | `cursor-invoice-mailer/ledger.json` |
| `CRON_SECRET` | Verifies Vercel Cron requests | — |
| `DRY_RUN` | Skip sending/ledger updates when `true` | `false` |
| `MAX_RETRIES` | Retry attempts per step | `3` |
| `RETRY_DELAY_MS` | Base retry delay (doubles each attempt) | `1000` |
| `LOG_LEVEL` | pino log level | `info` |

## Security

- **No password on the server.** `CURSOR_LOGIN_EMAIL`/`CURSOR_LOGIN_PASSWORD`
  are read only by the local `bootstrap-login` script and are never uploaded
  or used by the deployed cron job.
- **Session is encrypted at rest, and the blob store is private.** The
  Playwright `storageState` (cookies) is encrypted with AES-256-GCM
  (`SESSION_ENCRYPTION_KEY`) before being written to Vercel Blob, and both
  the session and the ledger are stored with `access: "private"` — reads
  require an authenticated `get()` call with `BLOB_READ_WRITE_TOKEN`, there
  is no publicly reachable URL. Keep `SESSION_ENCRYPTION_KEY` and
  `BLOB_READ_WRITE_TOKEN` as secrets, never commit them.
- **Cron route is authenticated.** `api/cron/invoice-mailer.ts` rejects any
  request whose `Authorization` header doesn't match `Bearer $CRON_SECRET`,
  which Vercel sends automatically for cron-triggered invocations once
  `CRON_SECRET` is set as a project env var.
- **Session expiry and empty invoice tables fail loudly and email the ops admin.**
  If the stored session no longer works (logged out, revoked, password
  changed, or blocked by Cloudflare), or if the billing page loads with
  Invoices headers but no rows, the job throws a clear error and emails
  `ADMIN_EMAIL` (not `RECIPIENT_EMAIL`). Check the Vercel function logs as
  well; a headers-but-no-rows result is not treated as a successful empty run.

## Known limitations / things to verify for your account

- `INVOICE_ROW_SELECTOR`, `INVOICE_DATE_SELECTOR`, and `INVOICE_DOWNLOAD_SELECTOR`
  defaults are confirmed against real Cursor billing page markup (a `<table>`
  with one row per invoice). The billing page also renders a separate,
  unrelated per-model usage cost breakdown `<table>` above the invoices
  table, so `INVOICE_ROW_SELECTOR` is scoped to the table whose header row
  contains "Invoice" (`table:has(th:has-text("Invoice")) tbody tr`) rather
  than matching every `<table>` on the page. `INVOICE_PDF_LINK_SELECTOR`
  and `RECEIPT_PDF_LINK_SELECTOR` (which target the separate Stripe Hosted
  Invoice Page) are confirmed against real markup too — see
  [Stripe hosted invoices](#stripe-hosted-invoices-important) for why they
  target `<button>`s by text rather than `<a href>`. Run
  `npm run run-once -- --dry-run` after bootstrapping and adjust selectors
  if your account's page differs.
- The billing dashboard is client-rendered: the invoice table often has
  empty placeholder rows at `domcontentloaded`. `scrapeInvoices`
  (`src/browser/invoices.ts`) waits up to 45s for a real Stripe invoice
  link, then falls back to collecting `invoice.stripe.com` links on the
  page. If the Invoices heading / column headers are visible but no usable
  rows appear, the job errors instead of reporting a successful empty run.
- Vercel Cron's minimum interval is daily; send-once delivery is achieved
  by the ledger (one email per invoice fingerprint: parsed date + amount in
  cents, e.g. `2026-11-17|2527`), not by the schedule itself. Stripe "View"
  URLs rotate and are not used as the identity, and neither is the row's
  display text: Cursor has changed it before ("Oct 02" → "Oct 2",
  "53.95 USD" → "$53.95", a "Latest" badge in the date cell), which made
  every historical invoice look new and re-sent the backlog in daily
  batches. Older ledger entries are converted to the parsed form on load.
- As a second guard, an unrecognized row dated **before** the newest
  invoice already in the ledger is recorded without emailing, and an
  unrecognized row whose date can't be parsed stops the run (admin alert,
  nothing emailed) instead of being sent.
  The first run after upgrading seeds every currently visible invoice as
  already sent so historical rows are not emailed.
- Running a full Chromium browser in a serverless function can exceed the
  Vercel Hobby plan's default execution time limit. `vercel.json` requests
  `maxDuration: 120` for the cron function, which requires a Pro plan (or
  Fluid Compute) — lower it if you're intentionally staying on Hobby and
  confirm the job still completes in time via the function logs.

## Local commands

| Command | Description |
|---|---|
| `npm run bootstrap-login` | One-time interactive login, captures + uploads encrypted session |
| `npm run run-once` | Runs the full job locally once (seeds historical invoices on first run; otherwise sends one email per new invoice) |
| `npm run run-once -- --dry-run` | Same, but never sends email or updates the ledger |
| `npm run typecheck` | TypeScript type checking |
| `npm run lint` | ESLint |
