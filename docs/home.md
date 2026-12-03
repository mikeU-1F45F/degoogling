# The household surface

The genuinely hard part of de-Googling isn't apps — it's everything the family shares. The rule: nobody is being forced along, so every plan here has to work alongside household members who stay on Google.

## Google Home / Nest → Home Assistant

Confirmed target: **Home Assistant** on the existing home server — the landing spot was chosen sufficiency-first, because the infrastructure already exists. First steps: identify the thermostat model and check its integration support, preferring integrations that don't route control through Google's cloud. Doorbell and cameras are already Wyze — out of scope.

## YouTube / YouTube Music — deliberate middle ground

The household pays for Premium and enjoys it; the journal's author watches via a third-party YouTube client on the phone, which Google periodically complains about — confirmation it's working. Podcasts already moved to AntennaPod (see [phone.md](phone.md)). The direction: lean harder on self-hosted Jellyfin for library content, without yanking YouTube from the family. Not every Google surface needs a hard cut; some need a managed shrink.

## One open question

A rarely-used ChromeOS Flex laptop (a Google-adjacent OS kept alive to avoid e-waste) is still in scope-limbo: decide whether a Google-adjacent device that's almost never used counts against the mission.
