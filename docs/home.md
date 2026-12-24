# The household surface

The genuinely hard part of de-Googling isn't apps — it's everything the family shares. The rule: nobody is being forced along, so every plan here has to work alongside household members who stay on Google.

## Google Home / Nest — Home Assistant evaluated, not adopted

The plan was to take the Nest thermostat off Google's app by running Home Assistant on the existing home server. A device-by-device survey of the house's smart devices changed the verdict: only the thermostat and the mini-split air conditioner had clean integrations. The appliances would need a paid vendor-API subscription, the cameras work only through flaky community bridges, and the devices sit on an isolated guest network the server can't reach for local control. Home Assistant is not in the cards for this house. The lesson carried forward: select future smart devices for local control and first-class Home Assistant support, not for the vendor's app.

## YouTube / YouTube Music — deliberate middle ground

The household pays for Premium and enjoys it; the journal's author watches via a third-party YouTube client on the phone, which Google periodically complains about — confirmation it's working. Podcasts already moved to AntennaPod (see [phone.md](phone.md)). The direction: lean harder on self-hosted Jellyfin for library content, without yanking YouTube from the family. Not every Google surface needs a hard cut; some need a managed shrink.

## Google Keep — shared notes, still in use

Keep is used regularly by both of us (and sometimes the kids), so it's a household problem, not a personal one. The gate for any replacement is steep: it must be *more* featureful than Keep AND sync effortlessly — privacy alone won't sell it.

A web-app interim was tried and rolled back: accessing shared notes through the browser worked, but the mobile web version lacks drag-and-drop reordering inside a list — too limited for real use, so the app is back on the phone. Expect Keep to stay part of the minimal Google surface kept for the household. Candidate shapes when a real plan is made: a self-hosted shared-projects tool, OneNote, Todoist, or self-hosted notes/deck apps (the weakest on real-time collaborative editing).

## One open question, resolved

A rarely-used ChromeOS Flex laptop (a Google-adjacent OS kept alive to avoid e-waste) was in scope-limbo. Resolved: it stays — the household device serves a real role (keeps old hardware alive, provides a clean "normal" Chromebook fingerprint for web tasks), it's rarely used, and the mission is personal. Noted for the record: openFyde, a Google-free ChromiumOS fork, exists if the household ever wants a de-Googled ChromeOS — with the unverified caveat that its generic-PC support isn't confirmed.
