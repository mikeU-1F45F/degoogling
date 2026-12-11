# The household surface

The genuinely hard part of de-Googling isn't apps — it's everything the family shares. The rule: nobody is being forced along, so every plan here has to work alongside household members who stay on Google.

## Google Home / Nest → Home Assistant

Confirmed target: **Home Assistant** on the existing home server — the landing spot was chosen sufficiency-first, because the infrastructure already exists. First steps: identify the thermostat model and check its integration support, preferring integrations that don't route control through Google's cloud. Doorbell and cameras are already Wyze — out of scope.

## YouTube / YouTube Music — deliberate middle ground

The household pays for Premium and enjoys it; the journal's author watches via a third-party YouTube client on the phone, which Google periodically complains about — confirmation it's working. Podcasts already moved to AntennaPod (see [phone.md](phone.md)). The direction: lean harder on self-hosted Jellyfin for library content, without yanking YouTube from the family. Not every Google surface needs a hard cut; some need a managed shrink.

## Google Keep — shared notes, interim in place

Keep is used regularly by both of us (and sometimes the kids), so it's a household problem, not a personal one. The gate for any replacement is steep: it must be *more* featureful than Keep AND sync effortlessly — privacy alone won't sell it.

Interim already in place: the Keep app is uninstalled from the phone, and shared notes are accessed via the keep.google.com web app in the browser — which works fine and removes the app dependency. Candidate shapes when a real plan is made: a self-hosted shared-projects tool, OneNote, Todoist, or self-hosted notes/deck apps (the weakest on real-time collaborative editing).

## One open question, resolved

A rarely-used ChromeOS Flex laptop (a Google-adjacent OS kept alive to avoid e-waste) was in scope-limbo. Resolved: it stays — the household device serves a real role (keeps old hardware alive, provides a clean "normal" Chromebook fingerprint for web tasks), it's rarely used, and the mission is personal. Noted for the record: openFyde, a Google-free ChromiumOS fork, exists if the household ever wants a de-Googled ChromeOS — with the unverified caveat that its generic-PC support isn't confirmed.
