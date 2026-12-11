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

## Photos → Immich (the big one)

Planned: **Immich**, self-hosted, with mobile auto-upload on GrapheneOS. This is the largest remaining project — a genuine migration of family photo history, not an app swap.

## Calendar / Tasks — parked

An earlier Proton Calendar trial was rejected on speed and integration grounds — and a re-try is now planned, but deliberately parked: Proton is mid-rewrite (a from-scratch Calendar was previewed in Nov 2026, general rollout aimed at early 2027). The overhauled app has **no tasks**, and task development only starts after the rewrite ships; CalDAV has no announced date. So both the app choice and the tight tasks-and-calendar pairing get re-decided in the post-overhaul landscape. Until then Google Tasks stays the working tool.

Worth knowing if you try Proton Calendar: external interop is read-only ICS only. Share-by-link exists on paid plans, but a "full view" link contains the calendar's decryption key — treat it like a password — and updates can take hours to propagate. There is no API. Unofficial CalDAV bridges exist but reverse-engineer the encryption; that's a different risk appetite.

## Fi, Messages, Voice

- **Google Fi** — the hardest replacement; pricing is hard to match, and staying on Fi constrains other choices (including the Messages swap).
- **Messages** — now live on Fossify Messages (see [phone.md](phone.md)); constrained by Fi either way.
- **Voice** — the Google Voice number exists only so a Signal account does; no regular calls or texts run through it. Free, so it stays put for now.

## Contacts

Proton has no CardDAV exposure, so most contacts sit in Proton with ~20 minimal ones living phone-local. Plan: DAVx5 as the Android sync client plus a self-hosted CardDAV host — Nextcloud, since the home server already runs it. The open decision: consolidate all contacts on the host, or keep Proton as source of truth.

## My own websites

Analytics already moved to Cloudflare. Remaining audit: Firebase, Google Analytics embeds, and reCAPTCHA across my sites — replacements are Cloudflare Turnstile or hCaptcha. Google Fonts self-hosting is the same sweep: a third-party call removed from every visitor pageview.
