# StockFlow 2 — Offline Point of Sale for Small Retail

> Project showcase. The product source code is proprietary and kept in a private repository; this repository presents the product, its architecture and its engineering process.

**Status (December 2026):** MVP checkout flow complete; Ubuntu offline package and updater in audited-candidate stage. **Not yet approved for production.**

## The business problem
Small shops with a single checkout often rely on slow manual price lookups or on heavy ERP systems they do not need. Internet connectivity can be unreliable, and a lost or duplicated sale is a real financial problem. StockFlow 2 is deliberately small: scan, total, sell, print — reliably and offline.

## Implemented features
- Product catalog management and barcode lookup.
- Keyboard-wedge (HID) barcode scanner support with ordered handling of rapid repeated scans and manual entry fallback.
- Cart with quantities; all money stored as integer cents — no floating-point arithmetic on persisted amounts.
- Atomic sale persistence: header and items succeed or fail together; historical name, barcode and price are frozen at sale time.
- Sales history, sale detail and reprintable non-fiscal receipts; printing never creates or duplicates a sale.
- Optional manual 58 mm thermal ticket printing (physical printer validation pending).
- Offline installation on Ubuntu, verified local backups, and an offline updater (audited candidate).

## Technology
TypeScript (strict) · Next.js · React · Prisma ORM · SQLite · Node.js · Vitest · ESLint · Ubuntu (systemd service, CUPS printing) · Windows test environment · VirtualBox lab · Git/GitHub.

## Architecture (overview)
```
Cashier browser UI (Next.js, scanner-focused)
        │  server actions / API (server is authoritative for prices and totals)
        ▼
Application service layer ──► Prisma ──► local SQLite database
        │
        └──► Receipt rendering ──► browser print dialog ──► CUPS ──► 58 mm thermal printer
Deployment: standalone Next.js build packaged for offline Ubuntu installation, run as a local service, with scheduled local backups.
```

## Offline-first development
- The installed system needs no internet connection; packages and printer drivers are bundled for offline installation.
- Releases are built as sealed packages identified by their exact commit and a SHA-256 manifest.
- Install and update scenarios are rehearsed in a virtualized Ubuntu lab before any real installation.

## Testing and audit methodology
- Automated unit and integration tests for money calculation, barcode lookup and sale persistence; lint, typecheck and production build on every candidate.
- Manual cashier-flow checklist (known/repeated/unknown scans, quantity changes, confirmation, printing, reprint, no duplicate sales).
- AI-assisted development (Claude, Codex) under human direction: implementing agents work on isolated branches; a different agent audits each sealed candidate read-only; the owner approves integration.
- Every candidate is labeled **experimental**, **audited** or **production-approved**, and never described above its evidence.
- Verifiable checkpoints: full-history git bundles, SHA-256 manifests and an external, hash-verified backup.

## Verifiable progress
| Item | Evidence |
|---|---|
| MVP stages | Stages 0–5 complete; Stage 6 (manual 58 mm printing) implemented |
| Offline updater candidate R6 | 18/18 sealed lab scenarios, 166 verification receipts; independent audit: lab approved with reservations |
| Offline updater candidate R6.1 | 22/22 sealed lab scenarios, 226 verification receipts; integration conditioned on one open finding |
| Sealed candidate packages | 10 packages, each with a SHA-256 manifest of ~11,500 entries |
| Production | Not approved |

## Roadmap
**1.0**
- [ ] Close the open audit finding and approve the offline updater.
- [ ] Physical validation with the target 58 mm printer and a real scanner.
- [ ] Operational hardening and a client pilot.

**1.1 (in definition — scope proposal under client review)**
- [ ] Prioritized improvements from the 1.1 stage inventory, subject to explicit scope approval.

## Screenshots
All screenshots use synthetic demo data (fictitious products and sales); no client information. Captured from the current lab build (Spanish UI).

| Checkout (scanner-focused cart) | Product catalog | Sales history |
|---|---|---|
| ![Checkout](docs/screenshots/checkout.png) | ![Products](docs/screenshots/products.png) | ![Sales history](docs/screenshots/sales-history.png) |

_Sale detail and 58 mm receipt screenshots are pending._

---
Built by [Emmanuel Jaime](https://github.com/emmanuel-jaime) · [Portfolio](https://portfolio-emmanuel-jaime.vercel.app)
