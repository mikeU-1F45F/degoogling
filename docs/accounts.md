# Accounts and services

The account layer: mail, files, calendar, photos — slower migrations than app swaps.

## Mail, Drive → Proton

Gmail and Drive are fully migrated to [Proton Mail](https://proton.me/mail) and [Proton Drive](https://proton.me/drive). The residual Google account stays for now, drained and kept lean — Takeout is integral to the Photos migration, and keeping the account (like a lean GitHub account) beats deleting recovery options.

## Docs / Sheets → LibreOffice

Personal docs moved to [LibreOffice](https://www.libreoffice.org/) on a Linux desktop. Work documents are employer Microsoft infrastructure, out of scope. Remaining: a small set of personal docs and sheets to export; the mobile Sheets app is already off the phone.

## Meet → Signal

[Signal](https://signal.org/) video calls, with [Jitsi](https://jitsi.org/) as the rarely-needed fallback.

## Search → DuckDuckGo

Default is [DuckDuckGo's no-AI endpoint](https://noai.duckduckgo.com/). AI-free search results, by preference.

## AI → OpenRouter

Never really used Gemini or Google's AI hosting, so there was nothing to migrate — listed so the AI slot is visibly covered. The AI work runs through [OpenRouter](https://openrouter.ai/), pinned to zero-retention model providers, with a self-hosted agent ([Hermes](https://hermes-agent.nousresearch.com/docs)) as the assistant. The closest comparison for the agent is a vendor assistant (Copilot, Claude, Grok), not Gemini the model; this is a de-Googling note, not a like-for-like swap.

## Photos → Immich (almost there)

Immich, self-hosted, with mobile auto-upload on GrapheneOS — the largest project, a real library migration. The library imported from a Google Takeout (dates, GPS, albums verified), the Photos app is off the phone, and album sharing plus cross-user upload tested working. Holding before final cutover; the Google cloud library stays as a dormant copy.

## Calendar → Proton (done) · Tasks — in progress

Calendar is fully migrated to [Proton Calendar](https://proton.me/calendar): entries and subscribed calendars moved, a zip backup taken to Proton Drive first, then the primary Google calendar deleted and the app removed from the phone. Feature complete: a read-only ICS feed keeps my assistant in sync (polled hourly), and single-event .ics files handle additions.

Tasks took a different route. Proton Calendar still has no integrated tasks, so this one is assembled rather than bought: the task list lives in [Obsidian](https://obsidian.md) as plain markdown notes, and scheduled due-date reminders go out through [ntfy](https://ntfy.sh/) — open-source push notifications, phone app from F-Droid, no Google services. It runs in parallel with Google Tasks for now; the Google side goes once a couple of weeks side by side proves it out. No single product to link for this one — that is the honest state of tasks in early 2027.

Worth knowing if you try Proton Calendar: external interop is read-only ICS. Share-by-link exists on paid plans, but a "full view" link contains the calendar's decryption key — treat it like a password — and updates can take hours. No API.

## Fi, Messages, Voice

- **Google Fi** — the hardest replacement; pricing is hard to match, and staying on Fi constrains other choices.
- **Messages** — replaced by [Fossify Messages](https://www.fossify.org/apps/messages/) on the phone (see [phone.md](phone.md)); completed.
- **Voice** — the Google Voice number exists only so a Signal account does; free, so it stays put for now.

## Contacts

Settled: Proton is the source of truth. No CardDAV host, no sync client. Only daily or important contacts live on the phone (GrapheneOS Contacts) as first name plus last initial (e.g. A. B.); everything else is looked up in Proton.

## My own websites

Analytics already moved to Cloudflare. Remaining audit: Firebase, Google Analytics embeds, and reCAPTCHA on my sites — replacements are Cloudflare Turnstile or hCaptcha. Self-hosting Google Fonts is the same sweep: a third-party call removed from every pageview.
