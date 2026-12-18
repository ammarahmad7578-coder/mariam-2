# MARIAM COLLECTION: online store (v2)

A complete boutique store that runs on **GitHub Pages** (static files) with **Supabase** (database, login, private file storage).
No server and no PHP. Version 2 is a full upgrade of the first release: premium storefront, wishlist, reviews, coupons,
order cancellation and refunds, a much bigger admin, SEO pre-rendering, and a security hardening pass.

## Where to start
| I want to… | Read |
|---|---|
| Install from scratch | `docs/INSTALL.md` |
| Upgrade my existing v1 shop (keeps all data) | `docs/UPGRADE_FROM_V1.md` |
| Publish on GitHub Pages | `docs/GITHUB_DEPLOY.md` |
| Get found on Google | `docs/SEO.md` |
| See what changed / what was tested / what is still open | `docs/CHANGELOG.md`, `docs/TEST_REPORT.md` |
| Understand the security design | `docs/SECURITY_AUDIT.md` |
| Move to my own domain | `docs/DOMAIN_MIGRATION.md` |

## Folder map
| Path | Purpose |
|---|---|
| `index.html`, `shop.html`, `product.html`, `wishlist.html`, `cart.html`, `checkout.html`, `track.html` | Customer store. `track.html` = order confirmation + tracking + payment + downloads |
| `about / contact / privacy / terms / 404 .html` | Information pages |
| `admin/` | Owner dashboard at **/admin/** |
| `js/config.js` | **The only file you edit:** Supabase URL + anon key, `SITE_URL`, `PRERENDERED_LINKS` |
| `supabase/schema.sql` then `supabase/upgrade_v2.sql` | Database. Run both, in that order |
| `supabase/make_admin.sql`, `demo_products.sql` | Create your owner account; optional sample products |
| `tools/seo-build.mjs`, `.github/workflows/seo-build.yml` | Builds `/p/`, `/c/` pages and `sitemap.xml` |
| `assets/` | Logo, icons, self-hosted fonts, the Supabase library (no third-party CDN) |
| `_headers` | Extra security headers for Netlify / Cloudflare Pages (ignored by GitHub Pages) |
| `tests/` | Test scripts used to check this release |

## Feature summary
**Customers:** boutique homepage (hero + promo banners, category tiles, best sellers, reviews), search with live suggestions,
filters (category, type, price, rating, sale, availability) and 8 sort options, product galleries with zoom, wishlist (saved on the device),
reviews and ratings, cart with coupon and free-delivery progress, checkout with field validation, Easypaisa / JazzCash / bank transfer proof,
order tracking with history timeline, self-service cancellation, digital downloads, mobile bottom navigation.

**Owner:** dashboard with task queue, revenue and status charts, low-stock alerts; products (price, discount, Available / Sold out / Out of stock,
stock, photos with WebP conversion, SEO fields, duplicate); categories; orders with cancellation/refund handling; payment verification;
customers; coupons; review moderation; banners; settings; reports with CSV exports; JSON backup; error log.

## Important honesty notes
- Tested with simulated backends and a local PostgreSQL copy, **not** against your live Supabase and **not** in real browsers. See `docs/TEST_REPORT.md`.
- Payments are verified by you manually. Nothing moves money automatically.
- Privacy policy and terms are templates; have them reviewed before launch.
