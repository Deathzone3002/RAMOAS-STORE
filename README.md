# RAMOAS Storefront

A responsive bilingual RAMOAS storefront hosted on GitHub Pages and connected to Supabase for shared product data, gallery photo uploads and administrator authentication.

## Customer features

- RAMOAS branding and responsive desktop/mobile layout.
- English / Arabic language switch with a remembered choice and right-to-left Arabic layout.
- Starter product: **RAMOAS Card Game — 150 EGP**.
- Shared product prices and buying locations loaded from Supabase.
- Multiple buying places per product, with map directions and optional order links.
- Arabic and English product names/descriptions.
- Product photos are chosen directly from a phone gallery or computer, compressed in the browser, and uploaded to shared Supabase Storage.

## Administrator panel

- Username: **RAMOAS ADMIN**.
- Password: the original administrator password already configured for this store.
- Add, edit and delete products.
- Set English and Arabic names/descriptions, EGP price, emoji/icon and buying places.
- Upload the product photo directly; no image URL is required.
- Export/import a JSON catalogue backup.

The admin sign-in uses a Supabase Edge Function to bootstrap a Supabase Auth administrator on the first successful login. The internal email identity is hidden from the login interface. Product editing is protected by Supabase Auth app metadata and Row Level Security.

## Backend

- Supabase project: `RAMOAS`
- Project reference: `ddjtbxfvycspusnpgkft`
- Region: Frankfurt (`eu-central-1`)
- Database table: `public.products`
- Photo bucket: `product-images`
- Admin login Edge Function: `ramoas-admin-login`

The browser uses only the Supabase publishable key. The Supabase service-role credential must remain in Edge Function secrets and must never be placed in public website code.

## GitHub Pages

The site is published from the `main` branch root. Keep `index.html` next to the `assets` directory. Each push to `main` triggers a GitHub Pages deployment.

## Notes

- Supabase Free is subject to current quotas and plan terms; it does not mean unlimited storage or traffic.
- The starting product price is 150 EGP. The starting buying-place list is empty until the store admin enters real seller details.
