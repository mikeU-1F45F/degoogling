# The phone (GrapheneOS)

Most swaps happen one app at a time. The phone runs [GrapheneOS](https://grapheneos.org/), which sandboxes any Google code instead of giving it OS-level privileges.

## App store

Google Play Store is disabled, not uninstalled, while **Aurora Store** is on trial for the few apps Obtainium does not cover. Disabling keeps rollback one tap away — no sunk-cost loyalty to a swap that is not working.

Aurora finding (Dec 2026): it hides updates for system-disabled apps by default. Settings → Updates → "Show updates that may fail" brings them back — and caught stale apps Play did not show. That setting stays on. With disabled-until-needed apps such as banking apps, Aurora plus the setting gives a more complete patch view than Play.

One dependency found: first-party Google apps (Tasks, Calendar, almost certainly Keep) will not launch unless Play Store is installed. Full removal waits until each is replaced.

## Maps

[OsmAnd](https://osmand.net/) replaced Google Maps (Dec 2026) and is the daily driver for getting around; Organic Maps was tried first and rejected. Google Maps stays installed but disabled: the family uses it, and a second location-sharing app was ruled out, so family location sharing stays there.

Accepted losses: live traffic and traffic-aware routing, in-app family location sharing.

Kept vs Organic Maps: turn-by-turn with road names, lane identifiers, terrain and plugins, better search. New vs both Google Maps and Organic Maps: pedestrian crossing notifications, more accurate speed identification, travel guides, offline support, local private backup of data.

## SMS

[Fossify Messages](https://www.fossify.org/apps/messages/) replaced Google Messages (Dec 2026); GrapheneOS's stock Messaging lost within hours — Fossify is nicer. Accepted losses: no RCS (chats with Android contacts fall back to plain SMS) and no crowd-sourced spam filtering. Spam still shows filtered, and blocked numbers carry over — blocks live in Android's system blocklist, not inside any messaging app.

## Dialer and voicemail

[GrapheneOS's Phone](https://grapheneos.org/) replaced Google Phone (Dec 2026). The trial ran Fossify Phone first (manual blocking works well), then GrapheneOS's Phone after a real voicemail could not be retrieved in Fossify. Visual voicemail is a carrier-proprietary protocol most open-source dialers do not implement; GrapheneOS's dialer has a VVM tab that worked. Easy voicemail beats spam blocking. Accepted loss: no crowd-sourced spam corpus or keyword blocking.

## Keyboard

[FUTO Keyboard](https://keyboard.futo.tech/) replaced GBoard. Completed — no regrets.

## Camera

GrapheneOS's [Camera](https://grapheneos.org/) replaced Google Camera. Completed.

## Podcasts

[AntennaPod](https://antennapod.org/) took podcast listening off YouTube Music entirely. Music and video stay on the household Premium plan — the "easy seam" pattern: carve out the part that does not need the subscription.

## Loyalty cards

[Catima](https://catima.app/) replaced the Google Wallet loyalty-card slot. Tap-to-pay moved to physical cards plus [Privacy.com](https://privacy.com/) virtual cards — no third party sees purchase locations.

## Small swaps

- Calculator → [Fossify Calculator](https://www.fossify.org/apps/calculator/)
- Clock → GrapheneOS's Clock
- Document scanning → [OSS-DocumentScanner](https://github.com/ossappscollective/OSS-DocumentScanner); QR scanning → [privacy-friendly QR scanner](https://github.com/SecUSo/privacy-friendly-qr-scanner) — both via Obtainium, covering what most people use the stock camera app for

## Voice input and speech

Text-to-speech is GrapheneOS's built-in engine — no Google TTS installed. Speech-to-text is [FUTO STT](https://voiceinput.futo.tech/), the engine behind FUTO Keyboard. Google's Speech Recognition app (present only through sandboxed Play Services) was uninstalled and nothing broke. Caveat: browser sites using the Web Speech API lose microphone input.

## Google Play Services — the deliberate holdout

Sandboxed Play Services is still enabled on purpose. Permissions are tightened step by step to see what breaks, working toward disable — though full disable is doubted, because banking and ride apps likely keep it load-bearing. The audit method, since GrapheneOS gives no dependency list: disable and observe, note what breaks, re-enable, decide. "Uses it" and "needs it" are different lists.
