# The phone (GrapheneOS)

The phone is where most swaps happen one app at a time. Running GrapheneOS, which sandboxes any Google code instead of giving it OS-level privileges — that single choice shaped everything below.

## App store

Google Play Store is disabled (not uninstalled) while I test **Aurora Store** as the installer for the few apps Obtainium doesn't cover. The disabled-not-uninstalled pattern is deliberate: rollback stays one tap away, which makes testing honest — no sunk-cost loyalty to a swap that isn't working.

## Maps

Live-testing **Organic Maps** with Google Maps disabled. Offline OSM navigation works well so far; the unresolved question is family location sharing — none of the OSM options (Organic Maps, OsmAnd) do live continuous sharing natively. Realistic route is a dedicated companion layer the family would need to tolerate: OwnTracks, Traccar, or Dawarich, all self-hosted. The decision rests on whether that second app is acceptable to the household, not on map quality.

## Keyboard

**FUTO Keyboard** replaced GBoard. Completed — no regrets so far.

## Camera

GrapheneOS's own **Camera** app replaced Google Camera. Completed.

## Podcasts

**AntennaPod** took podcast listening off YouTube Music entirely. Music/video stays on the household Premium subscription — this is the "easy seam" pattern: carve out the part that doesn't need the subscription, leave the family's subscription intact.

## Loyalty cards

**Catima** replaced the Google Wallet loyalty-card slot. Tap-to-pay went to physical cards plus Privacy.com virtual cards — no third party seeing purchase locations.

## Text-to-speech

Verified the TTS engine is GrapheneOS's built-in — no Google Speech Services installed. Recorded for completeness; it was a leftover I expected to find.

## Google Play Services — the deliberate holdout

Sandboxed Play Services is still enabled, on purpose. Current stance: permissions gradually tightened to observe what breaks, working toward disable — but full disable is doubted, because banking and ride apps likely keep it load-bearing. The audit method when GrapheneOS gives you no dependency list: disable-and-observe, note what breaks, re-enable, decide case by case. "Uses it" and "needs it" are different lists, and only the second one matters.
