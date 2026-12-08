# Reeshaya theme: where each part of the UI lives

This file maps every visible part of the Reeshaya website to the code that builds it, so a developer can find and change things quickly.

- **Platform:** Shopify Online Store 2.0 theme. Liquid templates, one CSS file, one JS file. No build step, no framework, no npm needed for the theme itself.
- **Theme folder:** `reeshaya-theme/`. Everything that gets uploaded to Shopify lives here.
- **Line numbers** (`file:123`) are accurate as of this version but drift as code changes. The CSS sections have numbered headers like `/* ---------- 9. Hero ---------- */`; search for those instead.

---

## 1. How a page is put together

```
layout/theme.liquid              ← the <html> shell on every page: <head>, fonts, CSS/JS, header group, main, footer group, cart drawer
 ├─ sections/header-group.json   ← which sections sit at the top of every page (ribbon → announcement → header)
 ├─ templates/<page>.json        ← which sections make up that page, in what order, with what default text
 │    └─ sections/<name>.liquid  ← the HTML for one section + its {% schema %} (settings shown in the Shopify theme editor)
 │         └─ snippets/<name>.liquid   ← reusable pieces (product card, price, icons…)
 ├─ sections/footer-group.json   ← footer on every page
 └─ sections/cart-drawer.liquid  ← slide-out bag (static section, re-rendered by JS after add-to-bag)

assets/base.css   ← ALL styling (design tokens, every component), mobile-first
assets/theme.js   ← ALL interactivity (vanilla JS, no dependencies)
config/settings_schema.json  ← global Theme settings (colours, fonts, logo, cart, wishlist, contact, social)
config/settings_data.json    ← the saved values of those settings
```

**Editing rule of thumb**
- **Text and images:** change them in **Shopify Admin → Online Store → Themes → Customize**, not in code. The values are stored in `templates/*.json` and `sections/*-group.json`.
- **Layout or markup:** edit `sections/*.liquid` or `snippets/*.liquid`.
- **Look and spacing:** edit `assets/base.css`.
- **Behaviour:** edit `assets/theme.js`.
- **Products, prices, menus, collections, policies:** these live in Shopify Admin, not the theme.

---

## 2. Global parts (on every page)

| UI part | Liquid (markup) | CSS (`assets/base.css`) | JS (`assets/theme.js`) | Where the content comes from |
|---|---|---|---|---|
| Page shell, `<head>`, SEO tags, fonts | `layout/theme.liquid`, `snippets/meta-tags.liquid`, `snippets/theme-fonts.liquid` | — | `window.theme` config in `layout/theme.liquid` | Theme settings → Typography |
| Colour/font/size tokens (CSS variables) | `snippets/css-variables.liquid` | `:root` + colour schemes `.scheme-*` (`:36`) | — | Theme settings → Colours / Typography / Layout |
| Terracotta scrolling **ribbon** (top-most strip) | `sections/ticker.liquid` | `.ticker` (`:997`, section 27b) | CSS animation only | `sections/header-group.json` → `ribbon` |
| **Announcement bar** ("5% off your first order…") | `sections/announcement-bar.liquid` | Section 6 (`:227`) | `initAnnouncement()` (`:108`) | `sections/header-group.json` → `announcement` |
| **Header**: logo, search/account/wishlist/bag icons | `sections/header.liquid` | Section 6: `.site-header` (`:243`), `.logo` | `initHeader()` (`:92`): sticky shadow, `--header-h` | `header-group.json` → `header`; logo in Theme settings |
| **Brand logo** (Reeshaya logo artwork: dress + R + "eeshaya") in header, mobile menu, footer, password page, gift card | `snippets/brand-mark.liquid` (rendered by `header.liquid`, `footer.liquid`, `main-password.liquid`, `templates/gift_card.liquid`); images `assets/logo-reeshaya.png` (on light backgrounds) and `assets/logo-reeshaya-light.png` (footer) | `.brand` (`:657`), `.brand__img` | — | Theme settings → Logo & favicon: "Use the Reeshaya logo artwork". An uploaded logo image (Theme settings → Logo, or Header → Logo override) replaces it in the header |
| **Navigation bar** + dropdowns | `sections/header.liquid` (`<nav class="nav">`) | `.nav` (`:265`, beige background), `.drop` (`:276`) | CSS hover; no JS | **Admin → Navigation → Main menu** |
| Mobile menu drawer | `sections/header.liquid` (`#MenuDrawer`) | `.mnav` (`:296`), drawers section 7 (`:314`) | `Drawer` (`:38`), opened by `[data-open]` (`:61`) | Main menu + Store contact settings |
| Search panel + live suggestions | `sections/header.liquid` (`#SearchDrawer`), `sections/predictive-search.liquid` | `.search-panel` (`:342`), `.predictive` (`:352`) | `initSearch()` (`:600`) | Shopify Predictive Search API |
| Slide-out **bag (cart drawer)** | `sections/cart-drawer.liquid`, `snippets/cart-item.liquid`, `snippets/free-shipping.liquid` | Section 23 Cart (`:880`), `.ship-bar` (`:896`) | `Cart` object (`:231`): add/change/render via Section Rendering API | Shopify cart; threshold in Theme settings → Cart |
| Toast messages ("Saved to wishlist") | `layout/theme.liquid` (`[data-toast]`) | `.toast` (`:335`) | `toast()` (`:26`) | — |
| Image zoom lightbox | `layout/theme.liquid` (`#Lightbox`) | `.lightbox` (`:337`) | `[data-zoom]` handler (`:552`) | — |
| **Footer**: brand, menus, contact, newsletter, policies, payment icons | `sections/footer.liquid`, `snippets/social-links.liquid` | Section 19 (`:648`); block-print border `.band` (`:126`) | — | `sections/footer-group.json`; Footer menu in Admin; contact in Theme settings |
| Oversized footer wordmark (currently **off**) | `sections/footer.liquid` (`.footer__mark`) | `.footer__mark` (`:1060`) | — | Footer setting "Show oversized wordmark" |
| Fade-in on scroll | `class="reveal"` on sections | Section 28 Reveal (`:1157`) | `initReveal()` (`:718`) | Theme settings → Layout → animations |

---

## 3. Homepage, top to bottom

Order and default text: **`templates/index.json`**. Each row below is one entry in that file.

| # | What you see | `index.json` key | Section file | CSS | JS |
|---|---|---|---|---|---|
| 1 | **Hero carousel**, 3 slides, auto-rotates every 2s (waits ~4s after mouse movement or a tap, then carries on) | `hero` | `sections/hero.liquid` | Section 9 Hero (`:374`), collage (`:420`), Sale + Story slides (section 27c, `:1052`) | `initHero()` (`:134`) |
| 1a | ↳ Slide 1: "Slow prints for sunlit days" (arch photo, print close-up, badge, highlights) | block `slide-1` | `hero.liquid:89` (`slide` block) | `:374`–`:466` | — |
| 1b | ↳ Slide 2: **Sale** ("Flat 10% off", photo, fabric swatches) | block `sale` | `hero.liquid:35` | `/* Sale slide */` (`:1076`) | — |
| 1c | ↳ Slide 3: **Our Story** collage | block `story` | `hero.liquid:65` | `/* Our Story slide */` (`:1119`) | — |
| 1d | ↳ Slide dots | — | `hero.liquid:181` (`.hero__nav`) | `.hero__dot` (`:464`) | dot clicks in `initHero()` |
| 2 | "A collection for every chapter": arch category tiles | `categories` | `sections/collection-list.liquid` | Section 11 (`:481`) | — |
| 3 | "Shop by print": round fabric covers (Ikkat, Kalamkari, Bagru, Dabu, Vanaspati) | `prints` | `sections/print-swatches.liquid` | `.prints` (`:1024`) | — |
| 4 | "Every print, pressed by hand": craft story with 4 steps | `craft` | `sections/image-with-text.liquid` | Section 13 (`:567`) | — |
| 5 | "Best sellers" on deep brown | `bestsellers` | `sections/featured-collection.liquid` | Section 12 + `.scheme-brown` | `initCarousels()` |
| 6 | "Clothes that feel like home" on **olive** | `statement` | `sections/rich-text.liquid` (`color_scheme: olive`) | Section 16 (`:623`), `.scheme-olive` | — |
| 7 | Promise strip (block printed · cotton · 24–48h · exchange) | `promises` | `sections/usp-bar.liquid` | Section 10 (`:468`) | — |
| 8 | "Join the Reeshaya circle": newsletter | `newsletter` | `sections/newsletter.liquid` | Section 18 (`:642`) | — (native Shopify `customer` form) |

**Not on the homepage right now (but still in the theme):** "Trending now" (`featured-collection.liquid`, carousel layout), "Soft girl summer" (`featured-collection.liquid` with the **Editorial** layout) and the "Worn slow, worn often" photo gallery (`gallery.liquid`). Add either back from **Theme editor → Add section**.

**Hero images:** when no image is chosen in the editor, the hero uses photos bundled in `assets/` (see section 10). That fallback is in `snippets/hero-img.liquid`, controlled by the Hero setting "Use Reeshaya sample photos".

**Hero timing:** the speed is the Hero setting `speed` (stored in `index.json`, currently `2` seconds). Autoplay, pausing and reduced-motion logic are in `initHero()`.

---

## 4. Collection pages (`/collections/...`)

Template: `templates/collection.json`. Main section: **`sections/main-collection.liquid`**.

| UI part | Where in Liquid | CSS | JS |
|---|---|---|---|
| Banner (title, breadcrumb, description, optional image) | top of `main-collection.liquid` | `.coll-banner` (`:691`), `.page-head` (`:686`), `.crumbs` (`:683`) | — |
| Sub-category chips (e.g. Kurtas → Short / Long) | `main-collection.liquid` (uses the Main menu) | `.coll-chips` (`:696`) | — |
| Toolbar: count, Filter button (mobile), Sort | `main-collection.liquid` `.toolbar` | `.toolbar` (`:700`) | sort change → `initFacets()` (`:628`) |
| **Filters sidebar** (Availability, Size, Price, Print): right-hand column on desktop, slide-in drawer from the right on mobile | `main-collection.liquid` `#FacetDrawer` | `.facet*` (`:728`); sidebar sits on the **right** via `.coll-layout--filters` (`:710`) | `initFacets()` (`:628`): auto-apply on change |
| Active filter chips + "Clear all" | `main-collection.liquid` `.active-filters` | `.active-filters` (`:750`) | — |
| Product grid | `main-collection.liquid` → `snippets/product-card.liquid` | `.grid` (`:497`), `.card` (`:515`) | quick add (`:346`), wishlist (`:702`) |
| Pagination | `snippets/pagination.liquid` | `.pagination` (`:758`) | — |
| Empty state | `main-collection.liquid` | `.empty` (`:754`) | — |

Filters themselves (which ones appear) are configured in the **Shopify Search & Discovery app**, not in code.

---

## 5. Product page (`/products/...`)

Template: `templates/product.json` sets the block order. Main section: **`sections/main-product.liquid`**. Each block is a `{% when %}` branch.

| UI part | `main-product.liquid` | CSS | JS |
|---|---|---|---|
| Image gallery (swipe on mobile, grid on desktop, zoom) | top of file, `.gallery` | `.gallery` (`:774`) | `initGallery()` (`:517`), zoom (`:552`) |
| Breadcrumbs | `:61` `breadcrumbs` | `.crumbs` | — |
| Title / price / tax line | `:72` `title`, `:75` `price` → `snippets/price.liquid` | `.product__title`, `.price` (`:558`) | price updates on variant change |
| Stock status ("In stock", "Only 3 left") | `:90` `stock` | `.stock` (`:825`) | `initProduct()` (`:394`) |
| **Size / colour selector** | `:100` `variant_picker` | `.opt` (`:807`), `.pill` (`:813`) | `initProduct()`: finds the variant, updates URL, price, button, image |
| Size guide link + drawer | `:161` `size_guide` + drawer near end of file | `.size-table` (`:866`) | `Drawer` |
| Quantity, **Add to bag**, **Buy it now**, wishlist | `:168` `buy_buttons` | `.qty` (`:217`), `.buy` (`:830`) | submit handler (`:329`) → `Cart.add()` |
| Delivery notes box | `:203` `notes` | `.notes` (`:846`) | — |
| Description / Fabric & care / Shipping tabs | `:212` `collapsible`. "Fabric & care" reads each product's metafield `custom.fabric_care`, with the block's text as fallback | `.acc` (`:851`) | native `<details>` |
| Share | `:248` `share` | `.share` | `[data-share]` in `initProduct()` |
| Sticky "Add to bag" bar (mobile) | bottom of file, `.sticky-atc` | `.sticky-atc` (`:871`) | `initProduct()` |
| Variant data for JS | `<script data-product-json>` at end of file | — | read by `initProduct()` |
| "You may also love" | `sections/product-recommendations.liquid` | Section 12 | `initRecommendations()` (`:572`) |
| Promise strip below | `sections/usp-bar.liquid` | Section 10 | — |

---

## 6. Cart

| UI part | Files | CSS | JS |
|---|---|---|---|
| Slide-out bag | `sections/cart-drawer.liquid` | Section 23 (`:880`) | `Cart` (`:231`) |
| Cart page (`/cart`) | `templates/cart.json` → `sections/main-cart.liquid` | `.cart-summary` (`:914`), `.totals` (`:904`) | qty buttons (`:360`), qty input (`:367`), order note, discount form (`:383`) |
| One cart line (image, size, qty, remove) | `snippets/cart-item.liquid` | `.citem` (`:880`) | `Cart.change()` |
| Free-shipping progress bar | `snippets/free-shipping.liquid` | `.ship-bar` (`:896`) | re-rendered with the cart |
| "Pair it with" upsell under the cart page | `sections/featured-collection.liquid` (in `cart.json`) | Section 12 | `initCarousels()` |
| Checkout, payment | **Shopify hosted checkout**, not part of the theme | — | — |

---

## 7. Other pages

| Page (URL) | Template | Section(s) | CSS |
|---|---|---|---|
| About / Our story (`/pages/about-us`) | `templates/page.about.json` | `hero`, `image-with-text`, `usp-bar`, `rich-text`, `newsletter` | as on the homepage |
| Contact (`/pages/contact`) | `templates/page.contact.json` | `main-page`, `contact-form` | Section 24 `.info-card` (`:929`), `.field` (`:192`) |
| FAQ (`/pages/faq`) | `templates/page.faq.json` | `faq` (Q&As are blocks in the JSON) | `.faq` (`:935`), `.acc` |
| Track order (`/pages/track-order`) | `templates/page.track-order.json` | `track-order` | `.track` (`:941`), `.timeline` (`:947`) |
| Wishlist (`/pages/wishlist`) | `templates/page.wishlist.json` | `main-wishlist` (+ `wishlist-card` rendered per item) | Section 12 cards |
| Generic page | `templates/page.json` | `main-page` | `.page-head`, `.rte` |
| All collections (`/collections`) | `templates/list-collections.json` | `main-list-collections` | Section 11 arches |
| Search results (`/search`) | `templates/search.json` | `main-search` | Section 12 |
| Blog / article | `templates/blog.json`, `templates/article.json` | `main-blog`, `main-article` | Section 26 (`:997`) |
| 404 | `templates/404.json` | `main-404` | `.empty` |
| Password (pre-launch) | `templates/password.json` + `layout/password.liquid` | `main-password` | Section 27 |
| Gift card | `templates/gift_card.liquid` (standalone) | — | Section 27 |

**Wishlist logic:** stored in the shopper's browser (`localStorage`). The code is the `Wishlist` object in `theme.js` (`:618`). The heart button is `snippets/wishlist-button.liquid`.

---

## 8. Customer account pages

All live under `templates/customers/*.json`, each pointing to one section.

| Page | Section | Notes |
|---|---|---|
| Log in + forgot password | `sections/main-login.liquid` | |
| Register | `sections/main-register.liquid` | |
| My account (order history, payment and fulfilment status) | `sections/main-account.liquid` | status pills `.status` |
| Order details (items, tracking links, totals, addresses) | `sections/main-order.liquid` | tracking from Shopify fulfilments |
| Addresses | `sections/main-addresses.liquid` + `snippets/address-fields.liquid` | uses Shopify's `shopify_common.js` for country/state |
| Activate account / reset password | `sections/main-activate-account.liquid`, `sections/main-reset-password.liquid` | |

CSS: Section 25 Account (`:959`). If the store switches to Shopify's *new customer accounts*, Shopify hosts these pages itself and these templates go unused.

---

## 9. Shared snippets (`reeshaya-theme/snippets/`)

| Snippet | What it renders | Used by |
|---|---|---|
| `product-card.liquid` | Product tile: images, hover image, badges (Sale / New / Sold out), wishlist heart, quick-add sizes, price | every product grid and carousel |
| `price.liquid` | Price, compare-at price, "% off" | cards, product page |
| `cart-item.liquid` | One line in the bag | cart drawer, cart page |
| `free-shipping.liquid` | "₹X away from free shipping" bar | cart drawer, cart page |
| `section-head.liquid` | Eyebrow + heading + divider + "View all" | most homepage sections |
| `hero-img.liquid` | Hero image with fallback to the bundled photo | `hero.liquid` |
| `brand-mark.liquid` | Brand logo artwork image (alt text = shop name); size follows the font-size where it is used. `variant: 'light'` uses the cream version for dark backgrounds | header, mobile menu, footer, password page, gift card |
| `icon.liquid` | All line icons (search, bag, heart, truck, WhatsApp…) | everywhere |
| `motif.liquid` | Block-print rosette, divider, buti ornaments | headings, hero, ribbon |
| `wishlist-button.liquid` | Heart button | cards, product page |
| `social-links.liquid` | Instagram / Facebook / WhatsApp circles | footer, mobile menu |
| `pagination.liquid` | Page numbers | collection, search, blog, account |
| `address-fields.liquid` | Address form fields | account → addresses |
| `meta-tags.liquid`, `theme-fonts.liquid`, `css-variables.liquid` | `<head>` content | `layout/theme.liquid` |

---

## 10. Design system quick reference

| Thing | Where to change it |
|---|---|
| Brand colours (ivory, beige, brown, terracotta, olive, sale red) | Theme settings → Colours (`config/settings_schema.json`, output as variables by `snippets/css-variables.liquid`) |
| Section colour schemes (ivory / sand / brown / terracotta / olive) | `.scheme-*` in `base.css:36`; each section has a "Colour scheme" setting |
| Fonts (Cormorant Garamond + Jost, loaded from Google Fonts) | Theme settings → Typography; loader in `snippets/theme-fonts.liquid` |
| Buttons | `.btn` (`base.css:154`), corner style in Theme settings → Layout |
| Section spacing | per-section "Top/Bottom spacing" settings; global scale in `.section` (`base.css:113`) |
| Block-print pattern background / border | `.pattern-bg` (`:123`), `.band` (`:126`) (inline SVG data URIs) |
| Arch / pointed-arch image shapes | `.shape-arch`, `.shape-mehrab` (`:139`) |
| Product card image ratio | Theme settings → Product cards |
| Breakpoints | mobile-first; `750px` tablet, `990px` desktop, `1200px` wide |

### Images bundled in `reeshaya-theme/assets/`

| File | Used in |
|---|---|
| `hero-reeshaya.jpg`, `hero-detail.jpg` | Hero slide 1 (main photo, print close-up) |
| `sale-models.jpg`, `sale-swatch-1/2/3.jpg` | Hero slide 2 (Sale) |
| `story-1.jpg` … `story-6.jpg` | Hero slide 3 (Our Story collage) |
| `craft-dabu.jpg`, `craft-block.jpg` | Homepage craft section ("Dabu" image-with-text: model in the arch frame, printing block in the square) |
| `logo-reeshaya.png`, `logo-reeshaya-light.png` | Brand logo (original colours for light backgrounds; cream + blush for the footer) via `snippets/brand-mark.liquid` |
| `print-ikkat.jpg`, `print-kalamkari.jpg`, `print-bagru.jpg`, `print-dabu.jpg`, `print-vanaspati.jpg` | "Shop by print" round covers (each print block's "Bundled cover file"; choosing a Cover image in the editor replaces it) |
| `favicon-r.png` | Browser-tab icon and Apple touch icon, used when no Favicon is chosen in Theme settings |

Replace them in the theme editor by choosing images on the slide. No code change is needed.

---

## 11. Files outside the theme (project root)

| Path | Purpose |
|---|---|
| `reeshaya-theme.zip` | Upload-ready theme (Admin → Online Store → Themes → Upload zip) |
| `shopify-redirects.csv` | Old WordPress URLs → new Shopify URLs (Admin → Navigation → URL Redirects → Import) |
| `README.md` | Store setup checklist (payments, shipping, collections, pages, migration) |
| `CODE-MAP.md` | This file |
| `local-preview/` | **Dynamic local preview**, not part of the theme and never uploaded. It renders the real theme files on every request with Reeshaya's actual catalogue, so the whole store is clickable without a Shopify store. Run `npm run dev` in the project root, then open http://localhost:4173. See the table below. |
| `package.json` | `npm run dev` starts the local preview; `npm run refresh-products` re-downloads the catalogue from reeshaya.com |

### `local-preview/` files

| File | What it does |
|---|---|
| `server.js` | HTTP server + URL routing that mirrors Shopify: `/products/<handle>`, `/collections/<handle>` (with `?filter.*`, `?sort_by`, `?page`), `/search`, `/pages/<handle>`, `/cart`. Also emulates Shopify's AJAX APIs the theme uses: `/cart/add`, `/cart/change`, `/cart/update`, `/cart.js`, `/discount/<code>` (FIRST5 = 5%), `/search/suggest`, `/recommendations/products`, and the Section Rendering API (`?section_id=` / `sections`). The cart lives in memory and resets when the server restarts. |
| `engine.js` | Liquid engine (liquidjs) with Shopify's filters and tags (`image_url`, `money`, `form`, `paginate`, `section(s)`, `metafield_tag`…). Re-reads theme files on every request, so edits show on refresh. |
| `catalog.js` | Turns `catalog.json` into Shopify-shaped `product` / `collection` objects: variants per size, stock, categories → collections, filters (size, availability, price, print), sorting, search and recommendations. Normalises inconsistent WooCommerce sizes ("s" → "S"). |
| `catalog.json` | The 42 real products scraped from reeshaya.com: titles, prices, all photos, sizes and stock, categories, descriptions. |
| `fetch-products.js` | Rebuilds `catalog.json` from the live reeshaya.com shop (`npm run refresh-products`). |

Only checkout and payments are not emulated: "Checkout" shows a summary page, because on the live store that step is Shopify's hosted checkout.

---

## 12. Common changes and where to make them

| I want to… | Do this |
|---|---|
| Change hero text, photos or slide speed | Theme editor → Hero (or `templates/index.json` → `hero`) |
| Change the sale offer ("Flat 10% off", button link) | Theme editor → Hero → "Sale / offer slide" block |
| Change the logo | Upload a logo image in Theme settings → Logo, or replace `assets/logo-reeshaya.png` / `logo-reeshaya-light.png` (keep transparent backgrounds) |
| Edit the scrolling ribbon or announcement text | Theme editor → Header group, or `sections/header-group.json` |
| Add or rename menu items | Shopify Admin → Navigation (not code) |
| Reorder or remove homepage sections | Theme editor (drag), or the `order` array in `templates/index.json` |
| Change colours site-wide | Theme settings → Colours |
| Change the product page layout or tabs | Theme editor → Product template, or `templates/product.json` blocks |
| Change how product cards look | `snippets/product-card.liquid` + `.card` in `base.css` |
| Change add-to-bag / cart behaviour | `Cart` object in `assets/theme.js` |
| Change filters shown on collections | Shopify Search & Discovery app |
| Add a new section type | New file in `sections/` with a `{% schema %}` + `presets`; it then appears in "Add section" |

**Before uploading changes:** run Shopify Theme Check (`shopify theme check` with the Shopify CLI) to catch Liquid or schema errors.
