# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS, no build step (owner's choice, 2026-11-26). Hosted on GitHub Pages from the public repo `marinh/limun.app` with the custom domain `limun.app` (registered on Cloudflare, 2026-11-26).

## Users

- Collectors arriving from the Brick by Brick App Store listing or a web search for a LEGO collection app, deciding whether to install it.
- Existing Brick by Brick users (the app has about 1,750 App Store ratings, average 4.6, on the legacy 2.x app) looking for support or the privacy policy.
- Ad networks: AdMob crawls `limun.app/app-ads.txt`.

## Product Purpose

The studio site for Limun Studio (a one-person app studio). It exists to get people to install Brick by Brick, to give its users a support address and privacy policy, and to host `app-ads.txt` for AdMob. Success: a visitor understands what the app does within seconds and taps the App Store badge.

## Positioning

Brick by Brick is a native iPhone and iPad app (also Mac) for LEGO set collectors, built on the visitor's own Brickset account: the collection they already keep on Brickset, made fast, offline and pleasant on the phone. It is independent: not affiliated with, authorized or endorsed by the LEGO Group, and not made by Brickset.

## Operating Context

- Brick by Brick 3.0.0 is a ground-up rebuild (SwiftUI) of a long-running App Store app; App Store ID 525328219.
- Collection and wishlist live in the user's free Brickset account; the app requires one and links to Brickset sign-up.
- 3.0.0 is free with a Catalog banner ad and a one-time Remove Ads purchase.

## Capabilities and Constraints

Confirmed app features: owned and wishlist collections grouped by theme with search and filters (theme, subtheme, year, cost, status: available, retiring soon, retired); catalog browsing of every theme with subtheme and year drill-down; set pages with photos, pieces, minifigs, retail price and reviews; your own purchase costs compared with original retail; a dashboard of sets, pieces, minifigs, retail value and spending; barcode scanner; building instructions saved for offline reading; Brickset news with optional notifications; retirement reminders for wishlist sets; English, German, French, Italian, Simplified Chinese and Korean.

Constraints: no LEGO trademark in the site name or logo, and nothing that imitates LEGO's own brand (their red and yellow, minifigure styling) or Brickset's site. The non-affiliation line appears on every page. English only for now. Pages: studio root, `/brick-by-brick` (features, screenshots, App Store badge), support, privacy (policy text from `marinh/brick-by-brick`, updated for ads before 3.0.0), and `/app-ads.txt`. Contact: `support@limun.app`.

Undecided: the App Store name for 3.0.0 (the current listing says "Brick by Brick for LEGO sets").

## Brand Commitments

- Studio name "Limun Studio" (App Store copyright line), bundle IDs `hr.limun-studio.*`.
- Brick by Brick app icon: four top-down studs on a blue-to-cyan field (`#1AA6D8` to `#083F92`), Icon Composer source in the BrickByBrick repo. App accent cyan `rgb(20,184,214)`.
- The studio page lists only public apps; Brick by Brick is the only one for now.

## Evidence on Hand

- App Store screenshots, iPhone 6.9" and iPad 13", six each (Collection, Filters, Set detail, Purchase history, News, Dashboard): `BrickByBrick/docs/app-store/screenshots/en-US/`. Taken 2026-11-05, before the wishlist heart and year labels.
- Rating: 4.6 average from about 1,750 ratings (legacy app, App Store lookup 2026-11-25).
- No testimonials, press or user counts beyond that may be invented.

## Product Principles

- The collection comes first; everything else supports it.
- Honest about what it is: independent, needs a free Brickset account, ads removable once.
- Native Apple polish over feature lists.
- Privacy-respecting by default: purchase costs stay on the device.
