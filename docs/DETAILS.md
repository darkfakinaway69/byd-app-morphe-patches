# Details

Why each patch is needed, how it works, and its limits. For installing and using the patches, see the
[README](../README.md).

## Navigation voice engine (Google Maps Automotive)

**Why it's needed.** Maps' device voice only works with Google's TTS app. Right after the voice engine starts, Maps
checks which app answered; any other engine counts as failed and is never asked to speak. On a head unit without
Google's TTS app (most BYD units), the device voice stays silent.

**How it works**

- Every place Maps names Google's TTS app (`com.google.android.tts`) now gets the chosen engine's package, so Maps
  binds that engine and its start-up check accepts it.
- If the engine doesn't have Maps' exact language, Maps is given the closest one it has (or the engine's default
  voice).
- Maps chooses from its server settings whether directions come from Google's online voice, the device voice, or both.
  While another engine is chosen, the patch makes that choice "device voice only", so the chosen engine speaks every
  prompt. This part is ported from fangkampanat's Navigation speech patch (GPLv3).

**Limits**

- Turn off fangkampanat's Navigation speech patch: both change the same code, so with both selected one fails.
- The voice-choice part recognizes the Maps layouts fangkampanat's patch knows (26.36 to 26.43, checked against
  26.10.120003.E). If Google changes that code, patching stops with "Unrecognized navigation TTS layout".

## Saved Home and Work (Google Maps Automotive)

**Why it's needed.** Apps ask for your saved place with `google.navigation:place=home` (or `work`). Maps looks it up
in a list it fills a moment after it starts. A request that arrives before then finds no Home, and Maps searches for
places called "Home" instead.

**How it works.** At the start of Maps' navigation-intent handler, a home / work request waits until the saved place
is loaded, handed to Maps again every 0.4 s, for up to 8 seconds. After that, Maps handles it as before.

**Limits.** Home and Work must be set in Maps (signed in). Checked against Maps 26.10.120003.E; if Google changes that
code, patching stops with a "Saved Home and Work" message.

## Assistant button (Google Maps Automotive)

- A starter (a content provider Android creates when Maps starts) adds the button to the screen that has Maps' zoom
  buttons, found by their ids (`map_buttons_view_zoom_in` / `_zoom_out`), and keeps it above them as Maps' layout
  changes.
- Size and shadow come from Maps' settings button (`map_buttons_view_settings_button`); its space above the zoom
  buttons is twice the space between the settings and speaker buttons. Its colour is read from the settings button
  as it draws (again after a day / night change).
- A tap sends `ACTION_ASSIST` to `com.overlay.byd.destroyer.assistant`, or opens the app if that fails. Maps' manifest
  declares that package so Android 11+ lets Maps see it. The button shows the app's own spark image.

## Now playing card (Google Maps Automotive + YouTube Music)

**How it works**

- Maps connects to YouTube Music's player the way Android Auto does (its media browser service) while Maps is on
  screen, and lets it go 10 seconds after Maps leaves the screen.
- YouTube Music only accepts apps on its allowlist. Google's Maps is on it by Google's signature, which a patched Maps
  no longer has, so the YouTube Music half of the patch accepts Maps again (hook: the start of
  `AllowlistManager.isAllowlistedForMediaBrowser`).
- Lyrics: YouTube Music copies the lyrics Morphe's Third-party lyrics found (every line and its time, with your
  provider choice) and which line is being sung (with your lyrics offset) into its media session's extras, about five
  times a second while a song plays. Maps shows them. Nothing else is looked up.
- The card stays above Maps' Google logo (found by its id); if that logo is removed or renamed, the card keeps its
  usual space from the edge.

**Limits**

- No lyrics show (the song's picture shows instead) without Morphe's Third-party lyrics in YouTube Music, with its
  lyrics turned off there, while it is still looking, or when it found none.
- If Third-party lyrics' "lyrics in media session" setting is on, the card still shows the real title and artist.
- If the card never shows, turn on [Patch log](../README.md#patch-log) for Maps and look for `MapsNowPlaying` (for
  example "refused the connection": YouTube Music was not patched with Now playing card).

## MicroG-RE support (Files by Google)

Files by Google stops at start-up without Google Play services. This patch points it at MicroG-RE
(`app.revanced.android.gms`) instead. The app keeps its own name, so the patched app replaces the original.

## USB drives (Files by Google)

Files by Google only lists USB drives on Android 12 and newer, and on older Android also leaves them out of the SD
card entry. This patch removes that Android 12 check; when Files still finds no USB drive, it falls back to the
system's mounts.

**Limits.** No eject button (only system apps can unmount a drive): eject it from the car's settings, or unplug it.
Checked against Files by Google 1.13298.

## Assistant autoplay (YouTube Music)

**Why it's needed.** Apps ask a music app to play something with a "play from search" request. YouTube Music only
plays the song itself for Google's own apps (Google Assistant, Android Auto); for every other app it opens the search.

**How it works**

- **Background play (main way):** YouTube Music's player only lets apps on its allowlist connect. The patch adds the
  BYD Destroyer Assistant to that list, so it connects to the player and asks for the song directly. Nothing opens on
  screen (hook: the start of `AllowlistManager.isAllowlistedForMediaBrowser`).
- **Backup:** the assistant sends a "play from search" request with `AUTOPLAY` and `BACKGROUND`. The patch plays the
  top result from inside YouTube Music, skips the search page, and moves YouTube Music's screen to the back once the
  song plays.
- If the player can't be reached at all, YouTube Music opens the search as before.

**Limits.** Needs a recent BYD Destroyer Assistant. In the backup way, YouTube Music shows for about a second.

## Patch log

While on, it records everything the app writes to Android's log (including the patches' own messages and crashes)
into the app's storage, up to about 4 MB (the oldest part is dropped). Nothing is recorded while it is off.

## Releasing (developer)

Raise `version` in `gradle.properties` and push: GitHub builds and publishes the release, and Morphe Manager offers
the update.
