# Carteria.shop — Homepage Revamp: Case Study

**Client:** an online store owner in Ibadan, Nigeria.
**Store:** https://carteria.shop — a general shopping marketplace, fashion
and jewellery at its core.
**Built:** 3 December 2026, in one day, in three phases plus a fixes round.
**Stack:** OmniMart 6.2 (Laravel e-commerce script), Home 1 layout.

## The brief

She sent two pictures: a desktop mockup of the store she wanted, and a
screenshot of Temu on a phone. Her question, in her own words, was whether
a simple homepage like that — unlimited scrolling, without too many
distractions at the beginning of the page — was even possible, or whether
the site would have to stay the way it was.

It was possible. The layout she had was the script's default theme, not a
limitation of the platform. What she wanted, in plain terms:

- A marketplace that looks like Temu, not like a demo.
- Search as the star of the page — the way people actually shop.
- A simple top, product-heavy below, easy to scroll on a phone.
- A mobile bottom navigation bar: Home, Categories, Account, Wishlist,
  Cart.
- A WhatsApp button so customers can reach the shop.
- Product cards that show a rating, a review count and whether the item
  is in stock.

She had not posted any of her own products yet, so the revamp had to work
with demo content in Fashion, Jewellery and Beauty — and look beautiful
anyway. She would post her own products later and delete the demo herself.

## Before: what was wrong

The store was a working shop wearing a demo's clothes:

- Title: "Ecommerce Shopping Platform".
- Sliders with lorem ipsum, two of them blank; every banner linked to "#".
- Demo brands (Nike, Samsung, Adidas) that had nothing to do with her.
- A flash-deals countdown reading 00:00:00:00 — the campaign behind it
  had expired in October 2022.
- Babies & Kids full of phones and cameras; Toy & Games showing
  website-builder products.
- Services promising "$100" shipping; a footer with an Orlando, Florida
  address and a fake phone number.
- Search worked, but quietly — a small bar with a generic placeholder.
- No bottom navigation, no infinite scroll, no WhatsApp button.

None of this was broken code. It was unfinished content on a default
layout.

## Phase 1 — clean up the content (admin only, no code)

Title, footer, services, sliders and homepage sections, all from the
admin panel; nothing deleted, no prices changed:

- Title became "Carteria Shop - Fashion, Jewellery & Beauty". Footer
  became Ibadan, Nigeria, with her real phone number.
- Three new hero slides with fresh images (Fashion, Jewellery, Beauty),
  linked to their categories.
- Every homepage section pointed at Fashion, Jewellery and Beauty.
- The "Deals Of The Week" campaign got a real end date (31 December
  2026), so the countdown runs; its items became fashion and beauty.
- Product flags (Featured, Best, Top, New) set across Fashion and Beauty.
- Samsung and Yamaha brands disabled (reversible, not deleted).

Two honest catches surfaced here. The Jewellery category is empty — not
one jewellery product exists in the whole catalogue — so its homepage
column falls back to fashion products until she posts her own. And the
two old demo slides could not be switched off in the admin at all; the
script has no disable control for sliders.

## Phase 2 — the theme work

Full files-plus-database backup first (439 MB), then edits to the theme
views only — core files, vendor code, the database and the environment
file untouched, every file copied to a backup before it was touched:

- **Mobile bottom nav** — Home, Categories, Account, Wishlist, Cart,
  orange, under 768px only, real routes, active page highlighted.
- **Load More** — the homepage and shop append 16 products per page.
  True infinite scroll was the request; Load More was the reliable fit,
  because the theme's carousels and pagination fight a scroll listener.
  Add to Cart works on appended cards.
- **Search extras** — placeholder "Products, brands & categories";
  tapping the bar shows popular categories and the last five recent
  searches; the native autocomplete (products with thumbnails, ratings
  and prices) untouched.
- **Product cards** — star rating, review count and In stock / Out of
  stock on every card partial and in the shop grid.
- **WhatsApp float** — bottom-right, above the bottom nav on mobile.
- **Old slides hidden** in the theme (still in the admin, not deleted).
- **Flash Deal section** — now renders only when a future-dated flash
  deal exists, instead of showing 00:00:00:00 forever.

## Phase 3 — rebuild the layout to match the mockup

Phases 1 and 2 changed content, not layout. The homepage was still the
default Home 1 structure, so the layout itself was rebuilt:

- **Split hero** — left: "WELCOME TO CARTERIA", "Everything You Need.
  One Store.", "Shop thousands of quality products at the best prices.",
  Shop Now / Explore Deals, a collage image; right: Flash Deals "Up to
  60% OFF" and Free Delivery "On Orders Over ₦50,000" cards. It stacks
  on mobile.
- **Shop by Category** — a 10-tile grid with real product photos.
- **Three-column row** — Flash Deals (live countdown), Best Sellers
  (most-reviewed, the script's closest proxy for popularity) and New
  Arrivals, each with rating, review count, stock and price.
- **Category nav row** under the header, then a full white band with
  icons; **search made bigger** (54px, orange border) with a placeholder
  that rotates every three seconds through what shoppers look for.
- **Header rebuilt** — thin top bar, plain white header, "Carteria"
  in bold black over "Shop" in orange as a text logo, an orange All
  Categories button, and Compare, Wishlist, Account and Cart on the
  right.

One build error on the way: a helper the theme called did not exist, and
the homepage returned a 500 until it was replaced with the helpers the
script actually ships. Five tile images were also wrong (filenames read
off a lossy screenshot) and were corrected from the store's own
search-suggest endpoint.

## Round 2 — the fixes that finished it

After seeing it on her phone and on desktop, the owner asked for four
corrections, and all four landed the same day:

1. **The WhatsApp number changed** (button and footer) to her new
   number.
2. **Five tile pictures corrected** — Computers had shown an iPhone,
   Appliances a phone, Sports a phone, Kids & Baby a camera, Groceries a
   woman in leggings. Four were replaced with generated images (laptop,
   washing machine, teddy bear, fruit basket). Sports had no sneaker
   photo anywhere in the store — the category is empty and no product
   photo matched — so it uses a basketball, like the mockup.
3. **A TikTok icon** in the top bar and footer, linking to her TikTok
   handle as a placeholder until she opens the account. The site's icon
   set was too old to include TikTok, so the mark is an inline SVG.
4. **The menu trimmed** — the navbar is Home, Shop and Campaign only;
   Pages, Blog and Contact moved to the footer, where they link to real
   pages.

One snag on the way: the panel's file editor refused to save one file
for thirteen minutes, with the edits stuck in its buffer. A fresh editor
session saved in seconds, and the remaining insertions were done from
the panel terminal and verified on disk. Nothing was lost.

## After: what the store is now

- A homepage that matches the mockup she sent: split hero, category
  grid, deals row, category band, orange header.
- Search a shopper can find blindfolded, with suggestions the moment
  they tap it.
- Category pictures that match their labels — all ten of them.
- A countdown that ticks, product cards that show ratings and stock, and
  a Load More button that keeps the page going.
- A phone experience with a bottom nav, stacked hero and WhatsApp in
  reach.
- Footer with her real number, her TikTok, and Blog and Contact links
  that open real pages.

## What is still open

- She has not posted her own products yet. The Jewellery category is
  empty, and a few tiles (Computers, Groceries) point at the full shop
  because no such category exists — both fix themselves when real
  products arrive.
- The Contact page's own address card still shows the old phone number;
  it comes from the site settings, not the theme, so it needs a settings
  change.
- No seller sign-up. She is not taking sellers yet; that option stays
  out until she is big enough for it.

## Decisions, kept short

- **Customise, don't re-platform.** No script matches a custom mockup
  out of the box; the same edits would still be needed, and migrating 53
  products, 302 customers and 64 orders would be days of work with
  data-loss risk.
- **Disable, don't delete.** Old slides, old brands and demo products
  were hidden or disabled so they can come back; only she deletes her
  own demo content.
- **No invented anything.** No fake testimonials, no made-up numbers, no
  prices quoted anywhere in this write-up.

Built by Oluwasegun Israel Emmanuel — https://israelsegun.name.ng
