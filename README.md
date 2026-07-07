# NovaMart — React Edition

Your whole site (storefront + admin panel) converted to React, wired to the
**same Firebase project** your original `admin.html` used. Nothing about the
data or the Firebase project changed — only the front-end is now React.

## Run it

```bash
npm install
npm run dev
```

Then open:
- `http://localhost:5173/` → the storefront
- `http://localhost:5173/admin` → the admin panel (sign in with your existing
  admin email/password, or use "First Setup" the very first time)

To build for production/hosting:

```bash
npm run build
```
This outputs static files to `dist/` which you can deploy anywhere (Firebase
Hosting, Netlify, Vercel, etc).

## What the admin can edit — 100% of it

Everything below is live: the second an admin saves a change, every open
storefront tab updates instantly (Firebase Realtime Database listeners),
no redeploy needed.

- **Products** — full add/edit/delete, price, stock, discount, images, tags, category
- **Categories** — add/edit/delete, icon, sort order
- **Banners** — homepage slider: title, subtitle, gradient colors, image, link
- **Homepage Content** — Flash Sale title/countdown, Deal of the Day copy/countdown
- **Store Settings** — site name, currency, contact info, maintenance mode
- **Orders** — view every order placed on the storefront, update status
  (pending → packing → in delivery → delivered / cancelled)
- **Promo Codes** — create/edit/delete discount codes (% or fixed, min order,
  max uses, expiry)
- **Monthly Reports** — revenue/orders charts computed from real order data
- **Trending** — sort products by sales, rating, reviews, or discount
- **Users** — see everyone who has checked out

## How the storefront connects to real orders

The storefront's cart has a real "Place order" step — it writes a genuine
order into Firebase (`orders/...`), so your Orders panel isn't just a demo;
it's live from day one.

## Project structure

```
src/
  lib/firebase.js       — Firebase config + exports (same project as before)
  hooks/useLiveData.js  — one hook, subscribes to every collection, used by
                           both the storefront and the admin panel
  hooks/useAdminAuth.js — tracks admin sign-in state
  pages/Storefront.jsx  — the public-facing store
  pages/Admin.jsx        — the full admin dashboard (all panels)
  pages/Admin.css        — admin panel design system
  App.jsx                — router: "/" storefront, "/admin" admin panel
```

## Notes

- Admin login uses Firebase Authentication (email/password) — exactly like
  the original admin.html. Your existing admin account still works.
- Image uploads: the original admin.html could upload images to Firebase
  Storage. This version uses image **URLs** instead (paste a link) to keep
  things simple — you can add a Storage upload button back in easily if you
  want direct uploads.
- Customer accounts (sign-up/login on the storefront) weren't in the files
  you shared, so checkout here is guest-checkout (name/email/address) — the
  order still lands in the admin's Orders tab either way.
