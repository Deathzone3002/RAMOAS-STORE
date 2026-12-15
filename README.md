# RAMOAS Storefront

A responsive RAMOAS product storefront built with HTML, CSS and vanilla JavaScript, hosted on GitHub Pages and connected to Supabase for shared catalogue data, product photos and administrator authentication.

## Customer storefront

- RAMOAS branding and product catalogue.
- Starter product: **RAMOAS Card Game — 150 EGP**.
- Product prices and buying locations are loaded from the shared Supabase database.
- Each product can list multiple shops, addresses, map directions and optional order links.
- Product photos are served from the public Supabase Storage bucket.

## Administrator panel

- Username: **RAMOAS ADMIN**.
- Password: use the admin password previously configured for this store.
- Add, edit and delete products.
- Set product name, EGP price, icon, description and multiple buying locations.
- Select product photos directly from a phone gallery or computer. The site compresses and uploads them to Supabase Storage; no image URL is needed.
- Export and import JSON catalogue backups.

The email-style identity used internally by Supabase Auth is hidden from the admin interface. The administrator signs in with the username above.

## Backend

- Supabase project: `RAMOAS`
- Project reference: `ddjtbxfvycspusnpgkft`
- Region: Frankfurt (`eu-central-1`)
- Database table: `public.products`
- Storage bucket: `product-images`
- Admin login Edge Function: `ramoas-admin-login`

The public website uses only the Supabase publishable key. Admin writes require an authenticated Supabase user with the `admin` app-metadata role. Row Level Security protects the product table, and Storage policies restrict uploads, updates and deletes to that admin role. The service-role key is used only inside the Edge Function and must never be added to website files.

## GitHub Pages

The repository is configured to serve the static website from the `main` branch root. Keep `index.html` and the `assets` folder together. New commits to `main` are published through GitHub Pages.

## Important notes

- Supabase Free is subject to its current usage limits and plan terms; it is not a guarantee of unlimited free hosting or storage.
- The initial product is listed at **150 EGP**. The buying-place list starts empty because no seller or shop address was provided. Add real purchase information through the Admin panel.
- The first successful administrator sign-in completes the one-time account setup. Keep the admin password private and replace it with a strong, unique password after signing in if it is still a phone number or otherwise easy to guess.
