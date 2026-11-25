# SiyaRent: back office for car-rental agencies

**Live:** [siyarent.com](https://siyarent.com) · **Status:** in production since November 2026 · **Built by:** [Abdelhaq Laachari](https://github.com/abdelhaq-laachari)

SiyaRent replaces the paper notebook and the Excel file in small car-rental agencies in Morocco: bookings, contracts,
hand-over and return, payments, maintenance, and the register the police ask for. It runs in the browser, in French and English.

![SiyaRent website](screenshots/00-website.jpg)

> The source code is private (commercial product). I'm happy to walk through it in a call or share access with a recruiter on request.

---

## Why it exists

A car-rental agency owner asked me for a system to manage his agency. When it was almost finished, he stopped answering.
Instead of throwing the work away, I turned it into a multi-tenant SaaS product that any agency can subscribe to.

## Screenshots (demo agency, fake data)

| Dashboard | Find a free car |
|---|---|
| ![Dashboard](screenshots/01-dashboard.png) | ![Find a car](screenshots/02-find-a-car.png) |

| Rental page |
|---|
| ![Rental](screenshots/03-rental.png) |

## What it does

- **No double bookings:** you pick the dates first, and only the free cars can be booked.
- **Driver checks:** minimum age and years with a licence, checked automatically (each agency sets its own rules).
- **French PDF contracts** with the agency's legal details, a car drawing showing existing damage, the agency stamp and the customer's signature.
- **Remote e-signature:** the customer signs on their own phone (WhatsApp link or QR code) and gets a proof certificate.
- **Hand-over and return:** km, fuel and damage marked on a car diagram. At the return, the app shows the differences (extra km, hours late, missing fuel, new damage).
- **Money:** payments, what each customer still owes, deposits, refunds, and discounts with who gave them.
- **Alerts:** late returns, insurance or technical inspection about to expire, oil changes and tyres due.
- **Police register:** "who had car X on day Y at hour Z?" answered in seconds.
- **Reports and activity log:** every important action is recorded per agency.

## Tech stack

| Layer | Tech |
|---|---|
| Back end | PHP 8, Laravel 13, REST API, Sanctum (SPA auth), MySQL |
| Front end | Vue 3, TypeScript, Vite, Vuetify, Pinia, Vue Router |
| Tests | 700+ automated tests (PHPUnit, feature and unit) |
| Hosting | Linux VPS, Nginx, HTTPS |
| Languages | French and English (Darija planned) |

## Engineering decisions I'm proud of

- **Tenant isolation by default.** Every agency-owned model uses a `BelongsToAgency` trait with a global scope, so a query can't return another agency's data unless someone explicitly asks for it. Tests check that agency A can never see agency B.
- **Three apps, one codebase, separated by domain.** The agency app, the internal admin app (its own Vue entry, so the admin code never ships to agencies) and the public marketing website (no session, no cookies, no forms) each answer only on their own domain.
- **Contracts are frozen at hand-over.** The contract data is snapshotted when the car leaves, so later changes (prices, agency details, a new stamp) never rewrite a contract the customer already signed. Old stamp images are never deleted, because frozen contracts still point to them.
- **Untrusted files stay in the browser.** An agency can upload its stamp as a scanned PDF. The first page is turned into an image *in the browser* (pdf.js), so the server never parses a PDF. Uploaded images are re-encoded and resized on the server.
- **Privacy by design.** Built to follow Moroccan data-protection law 09-08: per-agency data, an activity log, a privacy page.
- **A safe demo agency.** An Artisan command builds a realistic demo agency with fake data for sales presentations. It refuses to touch any agency that isn't marked as a demo.

## How I built it

I designed and built SiyaRent alone, using AI pair-programming (Claude Code) to move fast. I owned the product,
the architecture and the security decisions; the AI wrote much of the code under my direction and review. I can
walk through any part of it: the data model, the multi-tenancy, the signature flow, the deployment.

## Contact

[LinkedIn](https://www.linkedin.com/in/abdelhaq-laachari/) · [GitHub](https://github.com/abdelhaq-laachari) · [Portfolio](https://abdelhaqlaachari.vercel.app)
