# The household surface

The hard part of de-Googling is not apps. It is everything the family shares. Nobody is being forced along, so every plan here has to work alongside family members who stay on Google.

## Google Home / Nest — Home Assistant evaluated, not adopted

The plan was to move the Nest thermostat off Google's app with Home Assistant on the home server. A device-by-device survey changed the verdict: only the thermostat and the mini-split air conditioner integrated cleanly. The appliances needed a paid vendor API, the cameras only flaky community bridges, and the devices sit on an isolated guest network the server cannot reach. Home Assistant is not in the cards for this house. The lesson: pick future smart devices for local control and first-class Home Assistant support.

## YouTube / YouTube Music — deliberate middle ground

The household pays for Premium and enjoys it. I watch on the phone through a third-party YouTube client, which Google occasionally complains about. Podcasts already moved to AntennaPod (see [phone.md](phone.md)). The direction is to lean more on self-hosted Jellyfin for library content without taking YouTube from the family.

## Google Keep — shared notes, still in use

Keep is used regularly by both of us, and sometimes the kids. Any replacement must be more featureful than Keep and sync easily — privacy alone will not sell it. A web-app interim was tried and rolled back: the mobile web version lacks drag-and-drop reordering inside a list, so the app is back on the phone. Expect Keep to stay part of the minimal Google surface kept for the household. Shapes if a plan is made: a self-hosted shared-projects tool, OneNote, Todoist, or self-hosted notes.

## One open question, resolved

A rarely-used ChromeOS Flex laptop — Google-adjacent, kept alive to avoid e-waste — was in scope limbo. It stays: old hardware stays useful, and it gives a clean, normal Chromebook browser fingerprint for web tasks. The mission is personal. For the record, openFyde, a Google-free ChromiumOS fork, exists if the household ever wants one — with an unverified caveat that generic-PC support is not confirmed.
