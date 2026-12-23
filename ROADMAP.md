# Roadmap

Statuses mirror the journal: Done · In progress (live testing) · Planned · Middle ground (household keeps it, I opt out where I can).

## Done

- Gmail → [Proton Mail](https://proton.me/mail)
- Drive → [Proton Drive](https://proton.me/drive)
- Android → [GrapheneOS](https://grapheneos.org/)
- Chrome → [Brave](https://brave.com/), [Firefox](https://www.mozilla.org/en-US/firefox/), and [Vanadium](https://grapheneos.org/usage#vanadium)
- Google Camera → GrapheneOS's Camera
- Google Authenticator → [Aegis](https://getaegis.app/)
- Google Search → DuckDuckGo's no-AI endpoint ([noai.duckduckgo.com](https://noai.duckduckgo.com/))
- Google Docs / Sheets → [LibreOffice](https://www.libreoffice.org/) (desktop done; personal data migration still in progress)
- Google Meet → [Signal](https://signal.org/) video calls, [Jitsi](https://jitsi.org/) as the rarely-needed fallback
- Google Pay / Wallet → physical cards for tap-to-pay plus [Privacy.com](https://privacy.com/) virtual cards for minor use
- GBoard → [FUTO Keyboard](https://keyboard.futo.org/)
- Google Wallet (loyalty cards) → [Catima](https://catima.app/)
- YouTube Music (podcasts) → [AntennaPod](https://antennapod.org/) (music/video stays on the household Premium subscription)
- Google Play Books → [Libby](https://libbyapp.com/) and [Hoopla](https://www.hoopladigital.com/) via the library card (never actually used Play Books — logged so the slot is visibly covered)
- Google Speech Services (TTS) → GrapheneOS's built-in TTS engine
- Google Speech Recognition (STT) → [FUTO STT](https://voiceinput.futo.org/), via FUTO Keyboard (Google's engine — present only through sandboxed Play Services — uninstalled, nothing broke)
- Google Calculator → [Fossify Calculator](https://f-droid.org/packages/org.fossify.math/)
- Google Clock → GrapheneOS's Clock
- Google Camera's document scan + QR scan → [OSS-DocumentScanner](https://github.com/ossappscollective/OSS-DocumentScanner) and a privacy-friendly QR scanner (both via Obtainium)
- Google Calendar → [Proton Calendar](https://proton.me/calendar) — entries and subscribed calendars migrated, zip backup taken to Proton Drive first, then the primary Google calendar deleted and the app removed from the phone (caveat: no CalDAV or API — external interop is read-only ICS only)

## In progress

- Google Photos → [Immich](https://immich.app/) (self-hosted) — almost there: full Takeout import verified, Photos app off the phone, album sharing and cross-user upload tested; holding before the final cutover
- Google Play Store → [Aurora Store](https://auroraoss.com/) — live testing; Play Store disabled (not uninstalled). Full uninstall is blocked until Tasks is replaced (first-party Google apps won't launch without it)
- Google Maps → [Organic Maps](https://organicmaps.app/) — live testing; Maps disabled (not uninstalled); family location sharing is the open question
- Google Messages → [Fossify Messages](https://f-droid.org/packages/org.fossify.messages/) — live testing; no RCS (chats degrade to plain SMS), no crowd-sourced spam filtering, but OS-level blocked numbers carry over
- Google Phone (dialer) → GrapheneOS's built-in Phone — live testing; chosen for visual voicemail over third-party blocking; Google Phone disabled for rollback
- Google Play Services — still enabled by choice; permissions gradually tightened toward disable, though full disable is doubted (banking/ride apps likely keep it load-bearing)

## Planned

- Google Fi — the hardest one; pricing hard to match
- Google Tasks — parked: [Proton Calendar](https://proton.me/calendar) has no integrated tasks (task development only starts after its v6 rewrite ships, rollout aimed early 2027), so the tasks-and-calendar pairing gets re-decided post-overhaul. Until then Google Tasks stays the working tool. (Calendar itself is done — moved to Proton in December 2026 without waiting for the rewrite.)
- Contacts sync → [DAVx5](https://www.davx5.com/) + a self-hosted [Nextcloud](https://nextcloud.com/) CardDAV host (sufficiency-first)
- Firebase / Analytics / reCAPTCHA audit on my own websites → [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/)
- Residual Google account → drained, kept lean (Takeout first)

## Middle ground

- YouTube / YouTube Music — household pays for Premium and enjoys it; my mobile client is a third-party YouTube client; goal is leaning harder on self-hosted [Jellyfin](https://jellyfin.org/) without yanking YouTube from the family
- Google Home / Nest thermostat — Home Assistant evaluated and dropped after surveying the device fleet; the thermostat stays on Google for now, and future smart devices will be chosen for local control
- Google Keep — shared with the household; app already uninstalled, interim is the web app in a browser; a real replacement must be *more* featureful and easily synced or the household won't convert
- Google Voice — the number exists only so a [Signal](https://signal.org/) account does; free, so it stays put for now
