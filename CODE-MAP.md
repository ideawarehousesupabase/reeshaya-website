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
| **Announcement bar** ("5% off your first order…") | `sections/announcement-bar.liquid` | Section 6 (`:228`) | `initAnnouncement()` (`:108`) | `sections/header-group.json` → `announcement` |
| **Header**: logo, search/account/wishlist/bag icons | `sections/header.liquid` | Section 6: `.site-header` (`:243`), `.logo` | `initHeader()` (`:92`): sticky shadow, `--header-h` | `header-group.json` → `header`; logo in Theme settings |
| **Navigation bar** + dropdowns | `sections/header.liquid` (`<nav class="nav">`) | `.nav` (`:265`, beige background), `.drop` (`:276`) | CSS hover; no JS | **Admin → Navigation → Main menu** |
| Mobile menu drawer | `sections/header.liquid` (`#MenuDrawer`) | `.mnav` (`:296`), drawers section 7 (`:314`) | `Drawer` (`:38`), opened by `[data-open]` (`:61`) | Main menu + Store contact settings |
| Search panel + live suggestions | `sections/header.liquid` (`#SearchDrawer`), `sections/predictive-search.liquid` | `.search-panel` (`:342`), `.predictive` (`:352`) | `initSearch()` (`:562`) | Shopify Predictive Search API |
| Slide-out **bag (cart drawer)** | `sections/cart-drawer.liquid`, `snippets/cart-item.liquid`, `snippets/free-shipping.liquid` | Section 23 Cart (`:862`), `.ship-bar` (`:879`) | `Cart` object (`:196`): add/change/render via Section Rendering API | Shopify cart; threshold in Theme settings → Cart |
| Toast messages ("Saved to wishlist") | `layout/theme.liquid` (`[data-toast]`) | `.toast` (`:335`) | `toast()` (`:26`) | — |
| Image zoom lightbox | `layout/theme.liquid` (`#Lightbox`) | `.lightbox` (`:337`) | `[data-zoom]` handler (`:517`) | — |
| **Footer**: brand, menus, contact, newsletter, policies, payment icons | `sections/footer.liquid`, `snippets/social-links.liquid` | Section 19 (`:634`); block-print border `.band` (`:126`) | — | `sections/footer-group.json`; Footer menu in Admin; contact in Theme settings |
| Oversized footer wordmark (currently **off**) | `sections/footer.liquid` (`.footer__mark`) | `.footer__mark` (`:1043`) | — | Footer setting "Show oversized wordmark" |
| Fade-in on scroll | `class="reveal"` on sections | Section 28 Reveal (`:1139`) | `initReveal()` (`:680`) | Theme settings → Layout → animations |

---

## 3. Homepage, top to bottom

Order and default text: **`templates/index.json`**. Each row below is one entry in that file.

| # | What you see | `index.json` key | Section file | CSS | JS |
|---|---|---|---|---|---|
| 1 | **Hero carousel**, 3 slides, auto-rotates every 2s | `hero` | `sections/hero.liquid` | Section 9 Hero (`:374`), collage (`:420`), Sale + Story slides (section 27c, `:1052`) | `initHero()` (`:134`) |
| 1a | ↳ Slide 1: "Slow prints for sunlit days" (arch photo, print close-up, badge, highlights) | block `slide-1` | `hero.liquid:89` (`slide` block) | `:374`–`:466` | — |
| 1b | ↳ Slide 2: **Sale** ("Flat 20% off", photo, fabric swatches) | block `sale` | `hero.liquid:35` | `/* Sale slide */` (`:1058`) | — |
| 1c | ↳ Slide 3: **Our Story** collage | block `story` | `hero.liquid:65` | `/* Our Story slide */` (`:1101`) | — |
| 1d | ↳ Slide dots | — | `hero.liquid:181` (`.hero__nav`) | `.hero__dot` (`:1053`) | dot clicks in `initHero()` |
| 2 | "A collection for every chapter": arch category tiles | `categories` | `sections/collection-list.liquid` | Section 11 (`:479`) | — |
| 3 | "Trending now": product carousel | `trending` | `sections/featured-collection.liquid` + `snippets/product-card.liquid` | Section 12 cards (`:496`) | `initCarousels()` (`:172`) |
| 4 | "Every print, pressed by hand": craft story with 4 steps | `craft` | `sections/image-with-text.liquid` | Section 13 (`:565`) | — |
| 5 | "Shop by print": circular swatches | `prints` | `sections/print-swatches.liquid` | `.prints` (`:1007`) | — |
| 6 | "Soft girl summer": editorial image + 4 products | `summer` | `sections/featured-collection.liquid` (layout `editorial`) | `.editorial` (`:1027`) | — |
| 7 | "Best sellers" on deep brown | `bestsellers` | `sections/featured-collection.liquid` | Section 12 + `.scheme-brown` | `initCarousels()` |
| 8 | "Clothes that feel like home" on **olive** | `statement` | `sections/rich-text.liquid` (`color_scheme: olive`) | Section 16 (`:609`), `.scheme-olive` | — |
| 9 | "Worn slow, worn often": lookbook gallery | `lookbook` | `sections/gallery.liquid` | Section 15 (`:597`) | — |
| 10 | Promise strip (block printed · cotton · 24–48h · exchange) | `promises` | `sections/usp-bar.liquid` | Section 10 (`:468`) | — |
| 11 | "Join the Reeshaya circle": newsletter | `newsletter` | `sections/newsletter.liquid` | Section 18 (`:628`) | — (native Shopify `customer` form) |

**Hero images:** when no image is chosen in the editor, the hero uses photos bundled in `assets/` (see section 10). That fallback is in `snippets/hero-img.liquid`, controlled by the Hero setting "Use Reeshaya sample photos".

**Hero timing:** the speed is the Hero setting `speed` (stored in `index.json`, currently `2` seconds). Autoplay, pausing and reduced-motion logic are in `initHero()`.

---

## 4. Collection pages (`/collections/...`)

Template: `templates/collection.json`. Main section: **`sections/main-collection.liquid`**.

| UI part | Where in Liquid | CSS | JS |
|---|---|---|---|
| Banner (title, breadcrumb, description, optional image) | top of `main-collection.liquid` | `.coll-banner` (`:674`), `.page-head` (`:669`), `.crumbs` (`:666`) | — |
| Sub-category chips (e.g. Kurtas → Short / Long) | `main-collection.liquid` (uses the Main menu) | `.coll-chips` (`:679`) | — |
| Toolbar: count, Filter button (mobile), Sort | `main-collection.liquid` `.toolbar` | `.toolbar` (`:683`) | sort change → `initFacets()` (`:590`) |
| **Filters sidebar** (Availability, Size, Price, Print): right-hand column on desktop, slide-in drawer from the right on mobile | `main-collection.liquid` `#FacetDrawer` | `.facet*` (`:709`); sidebar sits on the **right** via `.coll-layout--filters` (`:692`) | `initFacets()` (`:590`): auto-apply on change |
| Active filter chips + "Clear all" | `main-collection.liquid` `.active-filters` | `.active-filters` (`:733`) | — |
| Product grid | `main-collection.liquid` → `snippets/product-card.liquid` | `.grid` (`:497`), `.card` (`:515`) | quick add (`:311`), wishlist (`:667`) |
| Pagination | `snippets/pagination.liquid` | `.pagination` (`:741`) | — |
| Empty state | `main-collection.liquid` | `.empty` (`:737`) | — |

Filters themselves (which ones appear) are configured in the **Shopify Search & Discovery app**, not in code.

---

## 5. Product page (`/products/...`)

Template: `templates/product.json` sets the block order. Main section: **`sections/main-product.liquid`**. Each block is a `{% when %}` branch.

| UI part | `main-product.liquid` | CSS | JS |
|---|---|---|---|
| Image gallery (swipe on mobile, grid on desktop, zoom) | top of file, `.gallery` | `.gallery` (`:757`) | `initGallery()` (`:479`), zoom (`:517`) |
| Breadcrumbs | `:61` `breadcrumbs` | `.crumbs` | — |
| Title / price / tax line | `:72` `title`, `:75` `price` → `snippets/price.liquid` | `.product__title`, `.price` (`:558`) | price updates on variant change |
| Stock status ("In stock", "Only 3 left") | `:90` `stock` | `.stock` (`:808`) | `initProduct()` (`:356`) |
| **Size / colour selector** | `:100` `variant_picker` | `.opt` (`:790`), `.pill` (`:796`) | `initProduct()`: finds the variant, updates URL, price, button, image |
| Size guide link + drawer | `:161` `size_guide` + drawer near end of file | `.size-table` (`:849`) | `Drawer` |
| Quantity, **Add to bag**, **Buy it now**, wishlist | `:168` `buy_buttons` | `.qty` (`:217`), `.buy` (`:813`) | submit handler (`:294`) → `Cart.add()` |
| Delivery notes box | `:203` `notes` | `.notes` (`:829`) | — |
| Description / Fabric & care / Shipping tabs | `:212` `collapsible`. "Fabric & care" reads each product's metafield `custom.fabric_care`, with the block's text as fallback | `.acc` (`:834`) | native `<details>` |
| Share | `:248` `share` | `.share` | `[data-share]` in `initProduct()` |
| Sticky "Add to bag" bar (mobile) | bottom of file, `.sticky-atc` | `.sticky-atc` (`:854`) | `initProduct()` |
| Variant data for JS | `<script data-product-json>` at end of file | — | read by `initProduct()` |
| "You may also love" | `sections/product-recommendations.liquid` | Section 12 | `initRecommendations()` (`:534`) |
| Promise strip below | `sections/usp-bar.liquid` | Section 10 | — |

---

## 6. Cart

| UI part | Files | CSS | JS |
|---|---|---|---|
| Slide-out bag | `sections/cart-drawer.liquid` | Section 23 (`:862`) | `Cart` (`:196`) |
| Cart page (`/cart`) | `templates/cart.json` → `sections/main-cart.liquid` | `.cart-summary` (`:897`), `.totals` (`:887`) | qty buttons (`:325`), qty input (`:332`), order note, discount form (`:348`) |
| One cart line (image, size, qty, remove) | `snippets/cart-item.liquid` | `.citem` (`:863`) | `Cart.change()` |
| Free-shipping progress bar | `snippets/free-shipping.liquid` | `.ship-bar` (`:879`) | re-rendered with the cart |
| "Pair it with" upsell under the cart page | `sections/featured-collection.liquid` (in `cart.json`) | Section 12 | `initCarousels()` |
| Checkout, payment | **Shopify hosted checkout**, not part of the theme | — | — |

---

## 7. Other pages

| Page (URL) | Template | Section(s) | CSS |
|---|---|---|---|
| About / Our story (`/pages/about-us`) | `templates/page.about.json` | `hero`, `image-with-text`, `usp-bar`, `rich-text`, `newsletter` | as on the homepage |
| Contact (`/pages/contact`) | `templates/page.contact.json` | `main-page`, `contact-form` | Section 24 `.info-card` (`:911`), `.field` (`:192`) |
| FAQ (`/pages/faq`) | `templates/page.faq.json` | `faq` (Q&As are blocks in the JSON) | `.faq` (`:918`), `.acc` |
| Track order (`/pages/track-order`) | `templates/page.track-order.json` | `track-order` | `.track` (`:924`), `.timeline` (`:930`) |
| Wishlist (`/pages/wishlist`) | `templates/page.wishlist.json` | `main-wishlist` (+ `wishlist-card` rendered per item) | Section 12 cards |
| Generic page | `templates/page.json` | `main-page` | `.page-head`, `.rte` |
| All collections (`/collections`) | `templates/list-collections.json` | `main-list-collections` | Section 11 arches |
| Search results (`/search`) | `templates/search.json` | `main-search` | Section 12 |
| Blog / article | `templates/blog.json`, `templates/article.json` | `main-blog`, `main-article` | Section 26 (`:979`) |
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

CSS: Section 25 Account (`:941`). If the store switches to Shopify's *new customer accounts*, Shopify hosts these pages itself and these templates go unused.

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
| Change the sale offer ("Flat 20% off", button link) | Theme editor → Hero → "Sale / offer slide" block |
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
