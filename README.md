# OnlineTech — Bilingual E-Commerce Platform

A full-stack e-commerce platform for tech accessories (earphones, smartphones,
cables, power banks, radios, audio), built for the Egyptian market with full
English/Arabic (RTL/LTR) support.

- **Frontend:** Angular 18 (standalone components, signals, no NgRx needed)
- **Backend:** Node.js + Express
- **Database:** MySQL
- **Auth:** JWT + bcrypt (admin only — checkout is guest-based)

---

## Folder structure

```
online-tech/
├── frontend/                        Angular 18 app
│   └── src/
│       ├── app/
│       │   ├── core/
│       │   │   ├── models/          Product, CartItem, Order interfaces
│       │   │   ├── services/        cart, language, theme, auth, product,
│       │   │   │                    order, dashboard — all signal-based
│       │   │   ├── pipes/           translate.pipe.ts
│       │   │   ├── guards/          admin.guard.ts
│       │   │   └── interceptors/    auth.interceptor.ts (attaches JWT)
│       │   ├── shared/components/   header, footer, whatsapp-widget,
│       │   │                        product-card, star-rating, quantity-selector
│       │   ├── pages/
│       │   │   ├── home/
│       │   │   ├── shop/
│       │   │   ├── product-details/
│       │   │   ├── cart/
│       │   │   ├── checkout/
│       │   │   ├── not-found/
│       │   │   └── admin/
│       │   │       ├── login/
│       │   │       ├── admin-layout/   sidebar shell for the admin section
│       │   │       ├── dashboard/
│       │   │       ├── orders/
│       │   │       └── products/
│       │   ├── app.routes.ts
│       │   ├── app.config.ts
│       │   └── app.component.ts
│       ├── assets/i18n/en.json, ar.json
│       └── styles.scss              theme tokens (light/dark), buttons, grids
│
└── backend/                         Express REST API
    ├── server.js
    ├── database/
    │   ├── schema.sql               full MySQL schema (fresh installs)
    │   └── migrations/              additive migrations for existing DBs
    └── src/
        ├── config/db.js             mysql2 connection pool
        ├── controllers/             product, order, auth, review, dashboard, payment
        ├── services/paymob.service.js   Paymob Intention API + HMAC verification
        ├── routes/
        ├── middleware/              JWT auth guard, upload validation, error handler
        └── seed/                    seed.js + starter product catalog (18 SKUs)
```

---

## Getting started

### 1. Database

```bash
mysql -u root -p < backend/database/schema.sql
```

This creates the `onlinetech` database, all tables, and seeds categories/brands.

### 2. Backend

```bash
cd backend
cp .env.example .env      # then edit DB_PASSWORD, JWT_SECRET, Paymob keys, etc.
npm install
npm run seed               # creates the admin account + 18 starter products
npm run dev                 # starts on http://localhost:4000
```

Your admin login will be whatever you set in `.env`
(`SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD`, defaults shown in `.env.example`).

**Upgrading an existing database instead of starting fresh?** Don't
re-run `schema.sql` — it drops everything. Run the additive migration:

```bash
mysql -u root -p onlinetech < database/migrations/002_payments_qna_tickets_tracking.sql
```

This collapses payment methods down to exactly 3 (`cod`/`card`/`vodafone_cash`),
renames the order status `confirmed` to `processing`, adds the new payment/Q&A/ticket
tables, and backfills a payment + status-history row for every order already in your DB.

**Paymob setup:** create an account at paymob.com, grab your Secret Key,
Public Key, HMAC secret, and card Integration ID from the dashboard, and
put them in `.env`. Card checkout won't work until these are set.

**Customer accounts:** set `CUSTOMER_JWT_SECRET` in `.env` to something
different from `JWT_SECRET` (admin). They're intentionally separate secrets
— see `customerAuth.middleware.js` for why.

### 3. Frontend

```bash
cd frontend
npm install
npm start                  # starts on http://localhost:4200
```

If your API isn't on `localhost:4000`, update `src/environments/environment.ts`.

### 4. Product images

The seed data references `/assets/products/*.jpg` filenames. Add your own
photos to `frontend/src/assets/products/` (see the README in that folder),
or point `image_url` at wherever you're already hosting images.

---

## What's implemented

- **Theming:** light/dark toggle via a CSS custom-property token system
  (`src/styles.scss`), persisted to `localStorage`, respects OS preference
  on first visit.
- **i18n:** custom `LanguageService` + `TranslatePipe` load `en.json`/`ar.json`
  and flip `<html dir="rtl|ltr" lang="ar|en">` — no page reload needed.
  One typeface (Cairo) is used for both scripts so type rhythm stays
  consistent across the toggle.
- **Cart & language state:** Angular signals in `CartService` / `LanguageService`
  / `ThemeService`, persisted to `localStorage` — deliberately no NgRx, since
  the state shape is small enough that a store adds ceremony without benefit.
- **WhatsApp widget:** sticky floating button, opens a pre-filled chat.
- **Home:** hero, stats strip, category tiles, featured products grid.
- **Shop:** category filter, dual-thumb price range slider, brand checkboxes,
  debounced search, sort dropdown.
- **Product details:** gallery image, specs table, reviews with a submission
  form, wishlist heart (localStorage-backed), native share sheet w/ clipboard
  fallback.
- **Cart & Checkout:** quantity controls, order summary, shipping form,
  server-side re-pricing on order submission (prices are never trusted from
  the client).
- **Payments (fully wired, frontend + backend):** exactly 3 methods —
  - *Cash on Delivery* — no verification step, order ships as normal.
  - *Visa/Mastercard via Paymob* — checkout creates the order, then redirects
    to Paymob's hosted Unified Checkout; `/checkout/payment-result` shows a
    best-effort status from the return URL, but the webhook (HMAC-verified)
    is what actually confirms payment server-side.
  - *Vodafone Cash* — the checkout form shows the business number and an
    inline screenshot upload (client-side validated for type/size before
    it ever hits the network); `/payment/resubmit-proof` lets a customer
    upload a corrected screenshot if theirs was rejected.
  - Admin gets a **Payments** section in the sidebar — a queue of pending
    Vodafone Cash submissions, each screenshot fetched as an authenticated
    blob (never a public image URL), with one-click approve or reject-with-reason.
  - All order/payment lookups that don't go through the admin JWT are
    authenticated by **order number + phone**, never by sequential ID —
    a guest checkout system never leaks other customers' orders to anyone
    incrementing a URL.
- **Admin:** JWT-protected dashboard (metrics, status pills, recent orders,
  top products), order management (search/filter/status update — now writes
  to `order_status_history` on every change), full product CRUD (including
  per-product spec key/value editor).
- **Customer accounts (backend complete, frontend next):** register/login
  with a JWT that's cryptographically separate from the admin token (own
  secret, not just a role flag — see `customerAuth.middleware.js`), profile
  view/update, password change, and order history. Guest checkout is
  completely unaffected — it's still the default, accounts are additive.
  Registering auto-links any past guest orders placed with the same phone
  number, and checkout auto-attaches `customer_id` when a valid customer
  token is present, but never requires one.
- **Order tracking (backend complete, frontend next):** a `shipment_checkpoints`
  table separate from the internal `order_status_history` audit log —
  checkpoints carry a location and human-readable title ("Departed Benha
  Warehouse"), meant to power a customer-facing timeline. Public lookup at
  `GET /api/orders/track?orderNumber=&phone=`, same order-number-plus-phone
  pairing used everywhere else. Admin can add checkpoints one at a time, or
  use the simpler status dropdown, which now also logs a checkpoint automatically.
- **Product highlights (backend complete, frontend next):** a new
  `highlights_json` column on `products` for a short "Features" bullet list,
  alongside the existing `specs_json` ("Information") and description
  ("Details") — the three sections replacing the old single Specifications table.
- **Facebook highlights (backend complete, frontend next):** a plain Facebook
  Page has no structured "products" via Graph API — that only exists for a
  Meta Commerce Catalog, which this business doesn't have. So `facebook_highlights`
  serves two sources through one shape: admin-curated manual entries (works
  today, no external dependency) and API-synced posts (ready to go once
  Meta's App Review for Page Public Content Access is approved — same table,
  same admin screen either way). `linked_product_id` ties a nice photo to a
  real product row, so price/stock shown is always accurate, never parsed
  out of a caption.

## Notes on the hero design

Rather than reproducing the Android/Apple logos, the hero uses an abstract
signature graphic (two glowing brand-color orbs joined by a cable arc) —
this ties visually into "cables & accessories" as a category without
depending on trademarked logos, while keeping the "Selling The Most
Luxurious Tech Accessories" headline and Soundcore/Anker brand callouts
from the original brief.

## Suggested next steps

- Swap the placeholder product images for real photos.
- Add HTTPS + a real domain before going live; update `CLIENT_ORIGIN`,
  `PUBLIC_API_URL`, and `environment.ts` accordingly (Paymob's webhook
  needs a publicly reachable `PUBLIC_API_URL` — it can't call `localhost`).
- Verify the Paymob webhook's `merchant_order_id` field path against a real
  test transaction in Paymob's dashboard before going live (see the comment
  in `paymob.service.js`).
- Frontend for accounts (login/register/profile/order-history pages),
  order tracking (a lookup form + timeline component), the product
  details page overhaul (Details/Information/Features sections), and the
  Facebook highlights gallery are the next pieces to build.
- AI chatbot backend is still pending — see the conversation for the
  architecture plan (OpenAI Responses API, not Assistants). Needs an
  OpenAI API key before there's anything to test.
- If you want live-synced Facebook posts (not just manual entries), submit
  your Meta App for review requesting Page Public Content Access — until
  that's approved, `POST /api/facebook-highlights/sync` will return a
  clear "not configured" or permissions error, which is expected.
- Q&A and support tickets still just have tables — no endpoints or UI yet.
- Add pagination to the Shop page and Admin product/order tables once your
  catalog grows well past what fits on one screen.
