# SignSeal — Secure Document Signing (fictional concept demo)

Static, self-contained portfolio sample. No real company, clients, documents,
accounts, secrets, or legally binding signatures. Nothing leaves the browser.

## What's interactive
- Document inbox with status filters + validated search; selecting a document
  loads it into the signing room and the hero (shared object).
- Signing flow: identity form validation (name / email / consent), draw-or-type
  signature pad (pointer events, touch-friendly), attempt rate-limit cooldown,
  demo receipt with a SHA-256 signature fingerprint.
- Signing stamps the hero document, flips statuses everywhere, and appends a
  hash-chained audit event; "Verify hash chain" recomputes the chain in-browser.

## Production architecture (showcased on the page)
Next.js on Vercel · Postgres · object storage · KMS envelope encryption
(AES-256-GCM per document) · OIDC/passkey auth, HttpOnly SameSite sessions ·
RBAC checked server-side on every action · zod validation · CSRF tokens ·
rate limiting (429 + Retry-After) · CSP with nonces + HSTS preload ·
HMAC-signed single-use expiring links · hash-chained audit trail ·
GitHub Actions (typecheck, lint, unit/API tests, Playwright, audit) → Vercel.

## Verify
Open `index.html?selftest=1` — it fills the form, draws a signature, signs,
and writes `data-selftest` on `<body>` (signed, strokes, audit count, overflow,
console errors). Content is visible by default; motion is transform/opacity
only and respects `prefers-reduced-motion`.
