# Roadmap

Statuses mirror the journal: Done · In progress (live testing) · Planned · Middle ground (household keeps it, I opt out where I can).

## Done

- Gmail → Proton Mail
- Drive → Proton Drive
- Android → GrapheneOS
- Chrome → Brave, Firefox, and Vanadium
- Google Camera → GrapheneOS's Camera
- Google Authenticator → Aegis
- Google Search → DuckDuckGo's no-AI endpoint ([noai.duckduckgo.com](https://noai.duckduckgo.com/))
- Google Docs / Sheets → LibreOffice (desktop done; personal data migration still in progress)
- Google Meet → Signal video calls, Jitsi as the rarely-needed fallback
- Google Pay / Wallet → physical cards for tap-to-pay plus Privacy.com virtual cards for minor use
- GBoard → FUTO Keyboard
- Google Wallet (loyalty cards) → Catima
- YouTube Music (podcasts) → AntennaPod (music/video stays on the household Premium subscription)
- Google Play Books → Libby and Hoopla via the library card (never actually used Play Books — logged so the slot is visibly covered)
- Google Speech Services (TTS) → GrapheneOS's built-in TTS engine
- Google Speech Recognition (STT) → FUTO STT, via FUTO Keyboard (Google's engine — present only through sandboxed Play Services — uninstalled, nothing broke)
- Google Calculator → Fossify Calculator
- Google Clock → GrapheneOS's Clock
- Google Camera's document scan + QR scan → OSS-DocumentScanner and a privacy-friendly QR scanner (both via Obtainium)

## In progress

- Google Play Store → Aurora Store — live testing; Play Store disabled (not uninstalled). Full uninstall is blocked until Tasks and Calendar are replaced (first-party Google apps won't launch without it)
- Google Maps → Organic Maps — live testing; Maps disabled (not uninstalled); family location sharing is the open question
- Google Messages → Fossify Messages — live testing; no RCS (chats degrade to plain SMS), no crowd-sourced spam filtering, but OS-level blocked numbers carry over
- Google Phone (dialer) → GrapheneOS's built-in Phone — live testing; chosen for visual voicemail over third-party blocking; Google Phone disabled for rollback
- Google Play Services — still enabled by choice; permissions gradually tightened toward disable, though full disable is doubted (banking/ride apps likely keep it load-bearing)

## Planned

- Google Photos → Immich (self-hosted; the household migration project)
- Google Fi — the hardest one; pricing hard to match
- Google Calendar / Tasks — parked until Proton's Calendar rewrite ships: a Proton re-try is planned once the overhauled app lands (no tasks in it yet, and task development only starts after the rewrite ships), so the joint Calendar+Tasks decision waits for the post-overhaul landscape
- Google Home / Nest devices → Home Assistant on the home server
- Contacts sync → DAVx5 + a self-hosted CardDAV host (Nextcloud, sufficiency-first)
- Firebase / Analytics / reCAPTCHA audit on my own websites → Cloudflare Turnstile
- Residual Google account → drained, kept lean (Takeout first)

## Middle ground

- YouTube / YouTube Music — household pays for Premium and enjoys it; my mobile client is a third-party YouTube client; goal is leaning harder on self-hosted Jellyfin without yanking YouTube from the family
- Google Keep — shared with the household; app already uninstalled, interim is the web app in a browser; a real replacement must be *more* featureful and easily synced or the household won't convert
- Google Voice — the number exists only so a Signal account does; free, so it stays put for now
