# RAMOAS Storefront

A responsive, single-page RAMOAS product website built with HTML, CSS and vanilla JavaScript.

## Included

- RAMOAS branding using the two supplied images.
- A starter product: **RAMOAS Card Game — 150 EGP**.
- Admin panel to add, edit and delete products.
- Product fields: name, EGP price, emoji/icon, description and product photo.
- Multiple buying places per product, including shop name, city/area, address, optional order URL and extra information.
- Google Maps directions links are generated automatically when an address is entered.
- Catalogue is saved in the current browser using `localStorage`.
- Admin can export and import a JSON catalogue backup.

## Open it

Keep `index.html` beside the `assets` folder. Open `index.html` in a modern browser, or serve the folder locally. For the admin password check, use a modern browser over HTTPS (GitHub Pages is HTTPS) or `localhost`.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html`, `README.md`, and the whole `assets` folder (do not upload only the HTML file).
3. In the repository, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Open the published URL after GitHub Pages finishes deploying.

## Important: saving and security

This is a static starter website. Catalogue edits are saved in **the browser and device that made them**. They do not automatically appear for other customers or sync to another phone/computer. The export/import buttons let an admin move a catalogue backup manually.

The admin password check is client-side because this version has no server. A technically skilled visitor can inspect or bypass front-end code, so this is **not secure authentication for a public commercial store**. Before using it as a real shared shop, connect a backend database (for example Supabase or Firebase) and enforce admin sign-in and write permissions on the server/database. Do not store secret credentials in front-end JavaScript.

## Buying places

The initial RAMOAS item is listed at **150 EGP**. No seller or shop address was supplied, so its buying-place list starts empty. Sign in to the Admin panel and add the real shop name, area/address and (optionally) an order link. The website will then show customers where to buy it.
