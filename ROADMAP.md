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

## In progress

- Google Play Store → [Aurora Store](https://auroraoss.com/) — live testing; Play Store disabled (not uninstalled). Full uninstall is blocked until Tasks and Calendar are replaced (first-party Google apps won't launch without it)
- Google Maps → [Organic Maps](https://organicmaps.app/) — live testing; Maps disabled (not uninstalled); family location sharing is the open question
- Google Messages → [Fossify Messages](https://f-droid.org/packages/org.fossify.messages/) — live testing; no RCS (chats degrade to plain SMS), no crowd-sourced spam filtering, but OS-level blocked numbers carry over
- Google Phone (dialer) → GrapheneOS's built-in Phone — live testing; chosen for visual voicemail over third-party blocking; Google Phone disabled for rollback
- Google Play Services — still enabled by choice; permissions gradually tightened toward disable, though full disable is doubted (banking/ride apps likely keep it load-bearing)

## Planned

- Google Photos → [Immich](https://immich.app/) (self-hosted; the household migration project)
- Google Fi — the hardest one; pricing hard to match
- Google Calendar / Tasks — parked until Proton's Calendar rewrite ships: a [Proton Calendar](https://proton.me/calendar) re-try is planned once the overhauled app lands (no tasks in it yet, and task development only starts after the rewrite ships), so the joint Calendar+Tasks decision waits for the post-overhaul landscape
- Google Home / Nest devices → [Home Assistant](https://www.home-assistant.io/) on the home server
- Contacts sync → [DAVx5](https://www.davx5.com/) + a self-hosted [Nextcloud](https://nextcloud.com/) CardDAV host (sufficiency-first)
- Firebase / Analytics / reCAPTCHA audit on my own websites → [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/)
- Residual Google account → drained, kept lean (Takeout first)

## Middle ground

- YouTube / YouTube Music — household pays for Premium and enjoys it; my mobile client is a third-party YouTube client; goal is leaning harder on self-hosted [Jellyfin](https://jellyfin.org/) without yanking YouTube from the family
- Google Keep — shared with the household; app already uninstalled, interim is the web app in a browser; a real replacement must be *more* featureful and easily synced or the household won't convert
- Google Voice — the number exists only so a [Signal](https://signal.org/) account does; free, so it stays put for now
