---
name: youtube
description: Search, watch and read video, channel, description, comments, player settings and Shorts details in the YouTube app on Android and iPhone. Use when the task involves finding a video, channel or creator playlist, applying search filters, reading a video's title, views, likes, upload date, chapters, transcript or comments, checking player quality or speed, browsing Shorts, or checking subscriptions.
keywords: [youtube, video, shorts, channel, subscribe, subscriptions, views, likes, comments, chapters, transcript, search filters, playlist, search youtube]
platform: [android, ios]
app_package: com.google.android.youtube
bundle_id: com.google.ios.youtube
---

# YouTube

## Opening and moving around
- Open it with `phone_open({app: "com.google.android.youtube"})` on Android or `phone_open({app: "com.google.ios.youtube"})` on iPhone.
- The bottom bar holds Home, Shorts, the Create button (+), Subscriptions and You. On newer Android 16 builds (YouTube 21.51.370), the bottom bar shows four tabs (Home, Shorts, Create and You) and Subscriptions moves to the top horizontal bar as "Subs". Pick tabs by label, not position.
- Search is the magnifying glass at the top right. Type the query and press Enter.
- On Android, read [references/android-search-and-filters.md](references/android-search-and-filters.md) for the tablet Filter button and read-only playlist menu checks, and before applying Search filters, skipping Sponsored results, sorting a channel's Videos tab or checking the contents of a creator playlist.
- On iPhone, read [references/ios-search-and-filters.md](references/ios-search-and-filters.md) for the four-tab pivot bar, full-screen Search filters (no Apply button), space-drop verification after typing, and transient accessibility label degradation.
- You holds the history, playlists, Watch later and the account switcher.

## Watching a video
- Tap a result's thumbnail or title to open the player. On Android 21.51.x, the title sits above a compact line with the @handle, abbreviated views, likes, upload age and "more", followed by the channel row with Subscribe, thumbs up, Dislike, Share, Ask Gemini (labeled "Ask" on some locales such as en-IN) and overflow "More actions" (Save sits behind "More actions").
- Tap "more" on the metadata line to open the full description sheet for the exact date, view count, like count, chapters and transcript.
- Comments sit below the action row in a collapsed preview card that shows the total comment count.
- Tap the video once to show the controls: play or pause in the center, the seek bar and time at the bottom, full screen at the bottom right, and the settings gear (labeled "More options" on Android) for quality, speed and captions. Controls hide again after a few seconds.
- Swipe the player down to shrink it into the mini player. Tap the mini player to open it again, or tap "Close minimized player" (X) to dismiss it.
- On Android, read [references/android-description-and-player.md](references/android-description-and-player.md) before expanding the description sheet, opening Chapters or Show transcript, or catching the auto-hiding player Settings sheet.
- On Android, use [references/android-cli-reliability.md](references/android-cli-reliability.md) for cold CLI recovery, verified media-key playback, chapter selection with missing labels, scrim occlusion, channel tabs and transcript discovery when accessibility output disagrees with the screen.
- On Android, read [references/android-comments.md](references/android-comments.md) before sorting comments or expanding reply threads.
- On Android 16 or en-IN/en-GB locales, read [references/android-16-stress-and-nested-sheets.md](references/android-16-stress-and-nested-sheets.md) before handling unlabeled 2-column Shorts search grids, nested Quality or Playback speed sheets, horizontal channel tab overflow or localized button labels.
- On iPhone, read [references/ios-player-comments-and-shorts.md](references/ios-player-comments-and-shorts.md) for the unnamed Subscribe button trap, warm-daemon overlay capture, sticky footer occlusion, single-tap Close on Transcript, Comments sorting, mini player, and Shorts controls.

## Ads
- An ad shows "Sponsored" or "Ad" and a countdown. When "Skip" or "Skip ad" appears at the lower right, tap it. On Android 21.51.x, two overlapping "Skip ad" accessibility nodes share the button bounds, so target the first match by index or resource ID. If no Skip button appears, wait for the ad to end.
- Search results often place a Sponsored card above organic videos and channel cards. Scroll past it before selecting the first organic result.
- Never tap an ad's own link, "Sign up" card or "Visit advertiser" button.

## Shorts
- Each Short fills the screen. Swipe up for the next one, and swipe down to go back one.
- Bottom left: the channel avatar, the @handle and Subscribe, with the title or caption on the line below. The sound credit underneath is not the caption.
- The right rail, top to bottom: the thumbs up with the like count, Dislike, the speech bubble with the comment count, Share, and Remix. A button that reads "Like" or "Comment" instead of a number has no count shown.
- The labels on a playing Short may be missing or out of date. Read the handle, caption and counts from a screenshot of the current Short.
- On Android, read [references/android-shorts.md](references/android-shorts.md) before opening a Short from Search or in Incognito, reading its counts, or opening its comments or description.

## Interruptions and permission gates
- Sign in to YouTube: close it or tap "Not now" unless the task needs the person's account. If it does, stop and ask the person.
- A notification prompt: tap "No thanks" or Don't allow.
- "Turn on accessibility controls for the video player?" mealbar (appears on Android when an accessibility helper is attached): tap "Dismiss". Never tap "SETTINGS" unless the user asks to change YouTube accessibility settings.
- A YouTube Premium offer: tap "No thanks" or close it. Never start a trial or a subscription.
- A privacy or terms screen ("Before you continue to YouTube"): stop and ask the person.
- Ask the user before liking, disliking, subscribing, turning on notifications, commenting, replying, sharing, saving or changing playback or account settings.

## Reference guides
- [references/android-search-and-filters.md](references/android-search-and-filters.md): search input quirks, exact Search filters dropdown labels, Sponsored result handling, channel sorting and playlist verification on Android.
- [references/android-description-and-player.md](references/android-description-and-player.md): description sheet sticky footer occlusion, Chapters and Show transcript access, auto-hiding player controls, Settings sheet labels and mini player control on Android.
- [references/android-cli-reliability.md](references/android-cli-reliability.md): Android emulator and real-phone findings for live selectors, full snapshots, ad-aware playback verification, visible but unlabeled chapter rows, explicit panel dismissal and read-only channel navigation.
- [references/android-comments.md](references/android-comments.md): collapsed comment count, Top and Newest sorting, unnamed reply toggles and read-only sheet dismissal on Android.
- [references/android-shorts.md](references/android-shorts.md): starting a Short from Search or in Incognito, reading unnamed counts, the covered Next Video control, comments and exact stats on Android.
- [references/android-16-stress-and-nested-sheets.md](references/android-16-stress-and-nested-sheets.md): Android 16 real-phone findings for unlabeled 2-column Shorts search grids, filter reset after Clear, nested Quality and Playback speed sheets, en-IN/en-GB label drift, channel tab overflow and SystemUI focus recovery.
- [references/ios-search-and-filters.md](references/ios-search-and-filters.md): four-tab pivot bar, full-screen Search filters with no Apply button, multi-word typing verification, and transient accessibility degradation on iPhone.
- [references/ios-player-comments-and-shorts.md](references/ios-player-comments-and-shorts.md): unnamed Subscribe safety trap, warm-daemon overlay capture, pre-roll ad panels, sticky footer occlusion, Transcript single-tap Close, Comments sort state, mini player, and Shorts on iPhone.

## Before reporting
Report counts as the screen shows them (for example 1.2M views or 114,068 views), with the video title or Short handle they belong to. When a child text node disagrees with the accessibility description inside an animated sheet, prefer the settled screenshot or full description label.
