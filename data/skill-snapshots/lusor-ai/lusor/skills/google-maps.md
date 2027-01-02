---
name: google-maps
description: Search places and read place details in the Google Maps app on Android and iPhone. Use when the task involves finding a place, business or address, reading its rating, review count, individual reviews by topic or keyword on Android, category or opening hours, checking wheelchair access on Android, browsing nearby categories, or looking up directions. Also covers Android quirks such as occluded search results and the save-to-lists sign-in gate.
keywords: [google maps, maps, map, place, address, directions, rating, reviews, opening hours, nearby, restaurants, hotels, coffee, route, accessibility, wheelchair access]
platform: [android, ios]
app_package: com.google.android.apps.maps
bundle_id: com.google.Maps
---

# Google Maps

## Opening and moving around
- Open it with `phone_open({app: "com.google.android.apps.maps"})` on Android or `phone_open({app: "com.google.Maps"})` on iPhone.
- The bottom bar holds Explore, You and Contribute. Pick tabs by label, not position.
- On Explore the top row is the "Search here" box with voice search and Lens, and the account avatar, which reads "Sign in" when no one is signed in. The app works signed out.
- Under the search box sit category chips such as Restaurants, Hotels, Coffee and Shopping, and a "See nearby attractions" pill. The map buttons are Layers and a directions button.
- Maps may open on a place card left from an earlier session. Close that card before you start a new search.
- Clear search returns to Explore but doesn't focus "Search here". Tap "Search here" again before you type.

## Android-specific quirks (read before running on Android)
- **Search results occlusion.** After a search, the results sheet over the map is often reported as occluded (refs show `[occluded by eNNN]`), and the place names inside the result cards may be missing from the snapshot, so tapping a result by its text can return `not_found` even though the card is visible. Take a `phone screenshot` and tap the visible card by coordinates, or tap "View map" when it is offered to reveal map pins. Do not assume an occluded ref is tappable.
- **Save-to-lists requires sign-in.** On a signed-out device, tapping "Save [place] to lists" on a place sheet opens an "Add account" dialog. Cancel it and do not sign in unless the task explicitly asks. Stop and ask the person if signing in is needed.
- **Directions sign-in nag.** On a signed-out device, the directions screen may show an occluded "Sign in" button. It does not block viewing routes; ignore it unless the task needs saved routes.

## Searching
1. Tap "Search here", type the place name, and press Enter.
2. A name with one clear match opens its place page directly, with no results list. A broader query shows a list of results over the map. Tap the result that matches the task.
3. Check that the title at the top of the place sheet is the place the task names before reading anything.
4. A category search may put one or more Sponsored cards first. Skip them unless the task asks for the first result of any kind.

## Reading a place
- The place sheet shows the name, the rating with the review count in parentheses (for example 4.8 stars (304,429)), the category, and the open status with the next opening or closing time.
- The action buttons under it include Directions, Call and, for some places, Tickets or a Directory. Scroll the row sideways to reach the rest.
- The tabs under the buttons are Overview, Reviews and Photos, with extra tabs such as Tickets for some places. On iPhone the place opens in a half sheet. Swipe the sheet up to reach the tabs.
- On iPhone, tap the open status line to expand the hours for every day. On Android, scroll Overview to the Hours card and tap its arrow. Report the hours as the screen shows them.

## Directions
- Tap Directions to choose a travel mode and read the routes, times and distances.
- Never tap Start to begin turn by turn navigation unless the task asks for it.
- Report the travel time, distance and route name for the mode the task asks for.
- On Android, read [references/android-directions.md](references/android-directions.md) first. Saved route options such as Avoid tolls can change a driving time or be ignored after a cold start.

## Location and privacy
- A location services warning on the map means the phone's location is off. Don't turn it on unless the task needs the phone's own location. If it does, ask the person first.
- Don't report the phone's own location, home or work addresses, or the You tab's history unless the task asks for them.

## Interruptions
- A sign in prompt: close it or tap "Not now" unless the task needs the person's account. If it does, stop and ask the person.
- A notification or location prompt: tap Don't allow unless the task needs it.
- Never write a review, add a photo or edit a place from Contribute unless the task asks.

## Reference guides
- [Android quirks: occlusion, save sign-in gate](references/android-quirks.md): Android-specific watchouts observed during evaluation.
- [Older Android layout and slow screen recovery](references/android-old-layout-recovery.md): read when a search hint fails selection, a screen transition interrupts the tree, Reviews is hidden behind tabs, or multi-stop distance needs verification.
- [Read reviews on Android](references/android-reviews.md) before searching inside one place's reviews, sorting them or changing topics. A previous topic can stay active across sorts.
- [Wheelchair access on Android](references/wheelchair-access.md) explains how to check entrances, parking and toilets when comparing venues.
- [references/android-filters-and-layers.md](references/android-filters-and-layers.md): read this on Android before you filter a search, report a filtered result or change map layers.
- [references/filters-and-layers.md](references/filters-and-layers.md): on iPhone, the layers sheet, Explore chips, category filter chips and the full Filters sheet.
- [references/directions-and-routes.md](references/directions-and-routes.md): the place sheet, directions controls, travel modes and the computed route screen.
- [references/android-stops-along-route.md](references/android-stops-along-route.md): on Android, find fuel, food or another stop on the way, put stops in driving order and report the added time.
- [references/android-directions.md](references/android-directions.md): directions on Android, with route links, saved route options, transit times and stops.
- [references/android-route-identity.md](references/android-route-identity.md) for equal-time driving alternatives, mixed-mode labels and return trips on Android.
- [references/android-transit-timing-and-options.md](references/android-transit-timing-and-options.md): on Android, change transit route preference, preferred modes, and depart, arrive or last available time, with picker controls and readback checks.

## Before reporting
Report the place name with each value you read: rating, review count, category, status and hours as the screen shows them.
