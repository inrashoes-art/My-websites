# RMB V4.3 audit

## What V4.3 contains
10 files: storefront (index.html, app.js, styles.css), admin (admin-login.html, admin.html, admin.js, admin.css),
rmb-storage.js, logo (1536×1024), README. No server, database or build step.

## What worked
Luxury black/gold design and 3D logo; catalogue with filter, search and sort; quick view with rotating preview and
full-image lightbox; cart drawer; admin add/edit/delete; image resizing and edge-colour background removal;
JSON export/import.

## Gaps
| Area | V4.3 | Stage 1 |
|---|---|---|
| Admin security | Access code visible in page source | Hashed passwords, sessions, roles |
| Products | Stored in one browser | PostgreSQL |
| Embroidery files | Only file names recorded; files not saved | Private storage, type checks |
| Checkout | Placeholder message | Safepay (needs your keys and a sandbox test) |
| Orders, downloads | None | Orders, expiring and limited downloads, revoke |
| Customer accounts | None | Register, verify, reset, history |
| Newsletter, contact | Placeholder / example address | Stored sign-ups and messages |
| Legal pages, SEO | Missing | Draft pages, sitemap, structured data |
| Tests | None | Integration and browser tests |

## Code risks found
- Product image values were inserted into HTML without escaping, so a crafted JSON import could run script.
- Prices and cart lived in the browser and could be edited by a visitor.

## Data
The ZIP holds only 8 sample products and no product images or design files. Any real products you added are in your
browser. In the old admin use **Export catalogue JSON**, then import it in Admin > Products. They arrive as drafts;
attach the real embroidery files and publish.

## Behaviour changes
- One licence per design per order (no quantities: the file is the same).
- A design cannot be published without a preview image and at least one file.
- Samples are kept as hidden drafts.
