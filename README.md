# Carteria.shop — Homepage Revamp

A client online store rebuilt from a default theme demo into a Temu-style
marketplace: a split hero, a category grid with pictures that match their
labels, flash deals with a live countdown, a big search bar, and a mobile
experience built around the bottom navigation bar.

**Status:** live client store — https://carteria.shop. Rebuilt 3 December
2026. Screenshots captured 3 December 2026.

![Homepage](screenshots/homepage.png)

## Walkthrough (about 70 seconds)

A narrated slideshow tour of the finished homepage — the hero, the category
grid, the deals row, and the mobile view:
[carteria-walkthrough.mp4](walkthrough/carteria-walkthrough.mp4)

## Why it exists

The store is a general shopping marketplace (fashion and jewellery at its
core, with room to grow), but it still looked like the demo that came with
its e-commerce script: a generic title, lorem-ipsum sliders, demo brands,
banners that linked nowhere, and a flash-deals countdown stuck at zero.
The owner asked for something simple like Temu — a clean top, easy
scrolling, and search front and centre — because that is how her customers
actually shop: on their phones.

Full case study: [case-study.md](case-study.md)

## What was done

- **Homepage rebuilt to match her mockup.** Split hero ("Everything You
  Need. One Store."), two promo cards (Flash Deals up to 60% off, Free
  Delivery over ₦50,000), a 10-tile Shop by Category grid, and a
  Flash Deals / Best Sellers / New Arrivals row with a countdown that
  genuinely ticks (campaign ends 31 December 2026).
- **Header rebuilt.** Thin top bar (free delivery, Track Order, Help
  Center, NGN, social icons), a plain white header with a black-and-orange
  "Carteria Shop" text logo, an orange All Categories button, and a wide
  search bar with an orange button.
- **Search made the star.** Bigger bar, placeholder that rotates through
  what shoppers look for ("ear pods", "gold necklace", "face cream"...),
  and recent searches plus popular categories the moment you tap it.
- **Category pictures that match.** Every tile shows what its label says —
  a laptop for Computers, a washing machine for Appliances, a basketball
  for Sports, a teddy bear for Kids & Baby, a fruit basket for Groceries.
  (The store has no sneaker photo anywhere, so Sports uses a basketball
  like the mockup.)
- **Mobile-first.** The hero stacks, the category band scrolls
  horizontally, and there is a bottom navigation bar (Home, Categories,
  Account, Wishlist, Cart) plus a Load More button instead of endless
  paging.
- **Product cards with proof.** Star rating, review count and In stock /
  Out of stock on every card, on the homepage and in the shop grid.
- **Reachable.** WhatsApp float and a TikTok icon in the top bar and
  footer (the site's icon set had no TikTok glyph, so the mark is an
  inline SVG).
- **Menu trimmed.** The navbar is Home, Shop and Campaign only; Pages,
  Blog and Contact moved to the footer, where they link to real pages.
- **Demo content cleaned up first.** Real title, Ibadan address and phone
  in the footer, fixed services text, three new hero slides, homepage
  sections pointed at Fashion, Jewellery and Beauty, and the expired
  campaign given a real end date so the countdown runs.

## Stack and decisions

- Laravel e-commerce script (OmniMart 6.2, Home 1) — theme views
  customised, core and vendor files untouched, full backup taken first.
- **Customise the theme instead of buying another script.** No script
  matches a custom mockup out of the box; the same edits would still be
  needed, and migrating products, customers and orders would be days of
  work with data-loss risk. The problem was demo content and layout, both
  fixable where the store already lived.
- **Load More instead of true infinite scroll.** The theme's carousels and
  pagination made Load More the reliable fit — it appends 16 products per
  page and Add to Cart works on appended cards.
- **Best Sellers is a most-reviewed proxy.** The script has no
  sales-count field, so popularity is ranked by reviews.
- **No seller sign-up.** The owner is not taking sellers yet; that option
  stays out until she is big enough for it.
- **Demo products stay for now.** She has not posted her own products
  yet, so the homepage uses demo products in Fashion, Jewellery and
  Beauty only. The Jewellery category is empty until she posts her own —
  its column falls back to fashion products meanwhile.

## What this repo holds

The case study, the screenshots and the walkthrough video — **not** a
runnable store. The OmniMart theme files are not in this repo: it is a
paid script, customised under licence for this one store. To build a site
like this, install your own licensed copy of the script and apply the
changes described in [case-study.md](case-study.md).

## Screenshots

| Shot | File |
| --- | --- |
| Homepage, desktop (full page) | [screenshots/homepage.png](screenshots/homepage.png) |
| Homepage, mobile (full page) | [screenshots/homepage-mobile.png](screenshots/homepage-mobile.png) |
| Header + category band | [screenshots/header-band.png](screenshots/header-band.png) |
| Search bar | [screenshots/search.png](screenshots/search.png) |
| Shop by Category grid | [screenshots/category-grid.png](screenshots/category-grid.png) |
| Flash Deals / Best Sellers / New Arrivals | [screenshots/deals-row.png](screenshots/deals-row.png) |
| Footer | [screenshots/footer.png](screenshots/footer.png) |

Built by Oluwasegun Israel Emmanuel — https://israelsegun.name.ng
