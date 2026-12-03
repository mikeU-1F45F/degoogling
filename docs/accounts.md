# Accounts and services

The account-level layer: mail, files, calendars, photos — where the migrations are bigger and slower than phone apps.

## Mail, Drive → Proton

Gmail and Drive are fully migrated to Proton Mail and Proton Drive. Completed. The residual Google account itself stays for now, drained and kept lean — Takeout is integral to the Photos migration, and keeping the account (like a lean GitHub account) beats deleting recovery options.

## Docs / Sheets → LibreOffice

Personal docs moved to LibreOffice on a Linux desktop. Work documents are employer Microsoft infrastructure — out of scope by definition.

## Meet → Signal

Signal video calls, with Jitsi as the rarely-needed fallback. Completed.

## Search → DuckDuckGo

Default is DuckDuckGo's no-AI endpoint (noai.duckduckgo.com). Standing preference: AI-free search results.

## Photos → Immich (the big one)

Planned: **Immich**, self-hosted, with mobile auto-upload on GrapheneOS. This is the largest remaining project — a genuine migration of family photo history, not an app swap.

## Fi, Messages, Calendar, Keep, Tasks

- **Google Fi** — the hardest replacement; pricing is hard to match, and staying on Fi constrains other choices.
- **Messages** — non-Google SMS apps block spam less well; constrained by Fi.
- **Calendar / Tasks** — likely a joint migration to self-hosted Nextcloud Tasks or Vikunja. An earlier Proton Calendar trial was rejected on speed and integration grounds; re-evaluate only if materially improved.
- **Keep** — used regularly by both of us. The gate for any replacement: more featureful AND easily synced. Privacy alone won't sell it, and that's the honest test.

## Contacts

Proton has no CardDAV exposure, so most contacts sit in Proton with ~20 minimal ones living phone-local. Plan: DAVx5 as the Android sync client plus a self-hosted CardDAV host — Nextcloud, since the home server already runs it. The open decision: consolidate all contacts on the host, or keep Proton as source of truth.

## My own websites

Analytics already moved to Cloudflare. Remaining audit: Firebase, Google Analytics embeds, and reCAPTCHA across my sites — replacements are Cloudflare Turnstile or hCaptcha. Google Fonts self-hosting is the same sweep: a third-party call removed from every visitor pageview.
