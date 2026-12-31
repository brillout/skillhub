---
name: spotify
description: Open the Spotify music app on Android and iPhone to find and play music and podcasts. Use when the task involves searching for a song, artist, album, playlist or podcast, playing or pausing it, reading the library, handling the signed-out start screen, or following an explicitly requested Android free sign-up.
keywords: [spotify, music, song, artist, album, playlist, podcast, play, pause, library, search spotify]
platform: [android, ios]
app_package: com.spotify.music
bundle_id: com.spotify.client
---

# Spotify

## Opening
- Open it with `phone_open({app: "com.spotify.music"})` on Android or `phone_open({app: "com.spotify.client"})` on iPhone.

## Signed out and explicit sign-up
When no one is signed in, Spotify opens on a start screen on both Android and iPhone, with the Spotify logo, "Millions of songs. Free on Spotify." and only two buttons: a green "Sign up free" button and an outlined "Log in" button. There is no browse or guest option.
- For any ordinary task such as searching, playing, or reading the library, stop and ask the person to sign in. Never tap "Sign up free" or "Log in", create an account, or enter an email, password, code, or birth date.
- Only when the task explicitly asks to sign up for a free Spotify account on Android, follow [references/sign-in-and-guest-gates.md](references/sign-in-and-guest-gates.md) for the step sequence, password handling, date-of-birth picker rules, onboarding defaults, and stop rules.
- On the birth-date screen during an explicit sign-up, default to an age from 24 to 28 years old inclusive as of the run date unless the task overrides it with an exact birth date or custom age range. Verify all three centered wheels before tapping "Next".

## Signed in
- The bottom bar holds Home, Search and Your Library. Pick tabs by label, not position.
- To find music, open Search, tap the search field, type the query and press Enter or tap a suggestion. Results split into filters such as Songs, Artists, Albums, Playlists and Podcasts.
- Tap a song to play it. The mini player above the bottom bar shows the playing title and artist with a play or pause button. Tap the mini player to open the full player with the seek bar, shuffle, repeat and the device picker.
- An artist page shows monthly listeners, Follow and the popular songs. An album or playlist page lists its tracks with their order.
- Your Library lists saved playlists, albums, artists and podcasts, with filter chips at the top.

## Do not act for the person
- Never follow an artist, like a song, add to a playlist, or create or delete a playlist unless the task asks.
- Never start a Premium trial or subscription. Close Premium offers with "Dismiss" or the X.
- The device picker sends playback to another speaker or computer. Don't switch devices unless the task asks.

## Interruptions
- A notification prompt: tap Don't allow.
- An ad between songs on the free plan: wait for it to end. Never tap the ad's link.

## Reference guides
- [references/sign-in-and-guest-gates.md](references/sign-in-and-guest-gates.md): the signed-out start screen on Android and iPhone, the explicit Android free sign-up flow, password handling, date-of-birth defaults and picker operation, and onboarding completion rules.

## Before reporting
Report the exact title and artist as the screen shows them, and say whether playback is playing or paused.
