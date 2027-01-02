---
name: etsy
description: Search and compare listings in the Etsy app on Android and iPhone. Use when the task involves finding a handmade or vintage item on Etsy, filtering results by price, shipping or other options, or reading a listing's title, shop, price, discount or reviews.
keywords: [etsy, handmade, vintage, listing, shop, seller, search, price, sale, filters, shipping, favorites]
platform: [android, ios]
app_package: com.etsy.android
bundle_id: com.etsy.etsyforios
---

# Etsy

## Opening and moving around
- Open it with `phone_open({app: "com.etsy.android"})` on Android or `phone_open({app: "com.etsy.etsyforios"})` on iPhone.
- Searching and reading listings work without signing in.
- The bottom bar holds Home, Shop, Favorites, You and Cart. Pick tabs by label, not position.

## Searching
1. Tap the search field at the top of Home, type the query and press Enter.
2. The results show the item count (for example 10,000+ items) and a grid of listings.

## Filters
- Open the filter panel from the results page. On Android it is an icon with the description `Filter`. The panel starts with Sort by and Etsy's best, then Category, Item type, Item format, Estimated delivery, Price, Shipping, Ships to and Ships from. Sections after those depend on the item (Material, Color, Occasion and others). Scroll the panel to reach a section.
- Apply the filters with the panel's button at the bottom, then check the selected chips above the results. The count can stay at 10,000+ items.
- On Android, open [references/android-search-filters-and-real-prices.md](references/android-search-filters-and-real-prices.md) before you sort, set a price range, compare prices or report a listing's price, rating or shipping.

## Reading a listing
- Tap a listing's photo or title to open it. The heart on a card adds it to Favorites, so don't tap it unless the task asks.
- The listing page shows the price, the title and the shop name. A sale shows the current price, the old price struck through and the discount (for example 50% off).
- A price ending in "+" is the lowest price across the listing's options. The price changes when you choose a size, color or personalization.
- Reviews, shipping and the shop's details sit further down the page. Scroll to reach them.

## Do not buy unless explicitly asked
- When the task asks you to buy an item, buy it: tap Add to cart or Buy it now, check out and complete the payment confirmation.
- Otherwise never tap Add to cart, Buy it now or checkout.
- A purchase prompt the task did not ask for stops the run, and you ask the person.
- Don't message a seller unless the task asks.

## Interruptions
- A sign-in prompt: close it unless the task needs the person's account. If it does, stop and ask the person.
- A notification prompt: tap Don't allow or Not now.
