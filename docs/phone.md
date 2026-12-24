# The phone (GrapheneOS)

The phone is where most swaps happen one app at a time. Running GrapheneOS, which sandboxes any Google code instead of giving it OS-level privileges — that single choice shaped everything below.

## App store

Google Play Store is disabled (not uninstalled) while **Aurora Store** is live-tested as the installer for the few apps Obtainium doesn't cover. The disabled-not-uninstalled pattern is deliberate: rollback stays one tap away, which makes testing honest — no sunk-cost loyalty to a swap that isn't working.

Confirmed finding (Dec 2026): Aurora hides updates for system-disabled apps from its default updates view; Settings → Updates → "Show updates that may fail" re-surfaces them — and caught stale disabled apps the Play Store didn't show. That setting stays on permanently: with disabled-until-needed apps in the pool (banking apps), Aurora plus the setting is a more complete patch-status surface than Play itself. Updating a disabled app works and it behaves normally after re-enable; occasional failed-install entries on disabled apps are ignorable noise.

One discovered dependency: first-party Google apps (Tasks, Calendar, and almost certainly Keep) won't launch unless the Play Store is installed. So full Play Store removal stays blocked until each of those is replaced — every replacement is an unblock for the uninstall.

## Maps

Live-testing **OsmAnd** with Google Maps disabled. **Organic Maps** was tried first and rejected (Dec 2026). Offline OSM navigation works; the unresolved question is family location sharing — none of the OSM options (Organic Maps, OsmAnd) do live continuous sharing natively. Realistic route is a dedicated companion layer the family would need to tolerate: OwnTracks, Traccar, or Dawarich, all self-hosted. The decision rests on whether that second app is acceptable to the household, not on map quality.

## SMS

**Fossify Messages** replaced Google Messages (Dec 2026). Completed — GrapheneOS's stock Messaging was tried first and superseded within hours; Fossify is simply nicer. Known losses, accepted: no RCS (Google's implementation is a walled garden, so chats with Android contacts degrade to plain SMS) and no crowd-sourced spam filtering. In practice spam still shows filtered, and previously blocked numbers carried over — blocks live in Android's system blocklist, not inside any messaging app.

## Dialer and voicemail

**GrapheneOS's Phone** replaced Google Phone (Dec 2026). The trial ran as a sequence: **Fossify Phone** first (manual number blocking works well), then superseded by GrapheneOS's own Phone after a real-world snag — a voicemail arrived and Fossify had no way to retrieve it. Visual voicemail is a carrier-proprietary protocol that Google's dialer implements and most open-source dialers don't; GrapheneOS's dialer has a VVM tab that worked with the carrier. Priority call: easy voicemail retrieval outranks spam blocking. Accepted loss: no crowd-sourced spam corpus or keyword blocking — manual blocking only.

## Keyboard

**FUTO Keyboard** replaced GBoard. Completed — no regrets so far.

## Camera

GrapheneOS's own **Camera** app replaced Google Camera. Completed.

## Podcasts

**AntennaPod** took podcast listening off YouTube Music entirely. Music/video stays on the household Premium subscription — this is the "easy seam" pattern: carve out the part that doesn't need the subscription, leave the family's subscription intact.

## Loyalty cards

**Catima** replaced the Google Wallet loyalty-card slot. Tap-to-pay went to physical cards plus Privacy.com virtual cards — no third party seeing purchase locations.

## Small swaps

- Calculator → **Fossify Calculator**
- Clock → GrapheneOS's built-in Clock
- Document scanning → **OSS-DocumentScanner**; QR scanning → a privacy-friendly QR scanner — both via Obtainium, covering the two things most people lean on the stock camera app for

## Voice input and speech

Text-to-speech verified as GrapheneOS's built-in engine — no Google TTS installed. Speech-to-text is **FUTO STT**, already the engine behind FUTO Keyboard; Google's Speech Recognition app (present only through sandboxed Play Services) was uninstalled and nothing broke. One caveat: browser sites using the Web Speech API lose microphone input with it.

## Google Play Services — the deliberate holdout

Sandboxed Play Services is still enabled, on purpose. Current stance: permissions gradually tightened to observe what breaks, working toward disable — but full disable is doubted, because banking and ride apps likely keep it load-bearing. The audit method when GrapheneOS gives you no dependency list: disable-and-observe, note what breaks, re-enable, decide case by case. "Uses it" and "needs it" are different lists, and only the second one matters.
