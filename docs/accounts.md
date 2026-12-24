# Accounts and services

The account-level layer: mail, files, calendars, photos — where the migrations are bigger and slower than phone apps.

## Mail, Drive → Proton

Gmail and Drive are fully migrated to Proton Mail and Proton Drive. Completed. The residual Google account itself stays for now, drained and kept lean — Takeout is integral to the Photos migration, and keeping the account (like a lean GitHub account) beats deleting recovery options.

## Docs / Sheets → LibreOffice

Personal docs moved to LibreOffice on a Linux desktop. Work documents are employer Microsoft infrastructure — out of scope by definition. Remaining: a small set of personal docs/sheets still to export; the mobile Sheets app is already off the phone.

## Meet → Signal

Signal video calls, with Jitsi as the rarely-needed fallback. Completed.

## Search → DuckDuckGo

Default is DuckDuckGo's no-AI endpoint (noai.duckduckgo.com). Standing preference: AI-free search results.

## Photos → Immich (almost there)

**Immich**, self-hosted, with mobile auto-upload on GrapheneOS — the largest remaining project, a genuine migration of family photo history, not an app swap. The whole library has been imported from a Google Takeout (dates, GPS and albums verified), the Google Photos app is off the phone, and album sharing plus cross-user upload tested working. Holding before the final cutover pending more testing; the Google cloud library stays as a dormant copy until then.

## Calendar → Proton (done) · Tasks — parked

Calendar is fully migrated to [Proton Calendar](https://proton.me/calendar): all entries and subscribed calendars moved, a zip backup taken to Proton Drive first, then the primary Google calendar deleted and the app removed from the phone. This went ahead of Proton's v6 rewrite (from-scratch Calendar previewed Nov 2026, general rollout aimed early 2027) — an earlier Proton trial had been rejected on speed and integration grounds, but the app matured enough to commit. Feature complete: a read-only ICS feed keeps my assistant in sync (polled hourly into a local database), and single-event .ics files handle additions.

Still parked: **tasks**. Proton Calendar has no integrated tasks, and task development only starts after the rewrite ships; until then Google Tasks stays the working tool, and the tight tasks-and-calendar pairing gets re-decided post-overhaul.

Worth knowing if you try Proton Calendar: external interop is read-only ICS only. Share-by-link exists on paid plans, but a "full view" link contains the calendar's decryption key — treat it like a password — and updates can take hours to propagate. There is no API. Unofficial CalDAV bridges exist but reverse-engineer the encryption; that's a different risk appetite.

## Fi, Messages, Voice

- **Google Fi** — the hardest replacement; pricing is hard to match, and staying on Fi constrains other choices (including the Messages swap).
- **Messages** — replaced by Fossify Messages on the phone (see [phone.md](phone.md)); completed. Fi still constrains the wider choice.
- **Voice** — the Google Voice number exists only so a Signal account does; no regular calls or texts run through it. Free, so it stays put for now.

## Contacts

Settled: **Proton is the source of truth**. No CardDAV host and no sync client — Proton has no CardDAV exposure, so that plan is dropped. Only daily or important contacts are saved on the phone (GrapheneOS Contacts), with minimal info: first name plus last initial (e.g. A. B.). Everything else lives in Proton and is looked up there.

## My own websites

Analytics already moved to Cloudflare. Remaining audit: Firebase, Google Analytics embeds, and reCAPTCHA across my sites — replacements are Cloudflare Turnstile or hCaptcha. Google Fonts self-hosting is the same sweep: a third-party call removed from every visitor pageview.
