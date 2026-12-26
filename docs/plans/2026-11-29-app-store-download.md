# Offer the iPhone and iPad app from the App Store

Issue #136. done 1.0 (build 396) went live on the App Store on 29 Nov 2026: https://apps.apple.com/app/id6840237189. The landing page, Settings in the web app and the README do not mention it; an iPhone visitor is told "Use done in the browser".

## What changes

1. `ui/src/lib/platform.ts`: `Download` gains `'ios'`. `downloadOffer` gives iOS the App Store as its one button ("Download on the App Store", note "For iPhone and iPad."), and every other system gets it as one of the small "Also for" links, last.
2. `ui/src/lib/backend.ts`: `IOS_DOWNLOAD`, beside the Mac and Windows addresses.
3. `ui/src/components/settings.tsx`: the pane is called "Get the app" (it is no longer only desktop), and its first line names the phone app when that is what is offered. The pane is already hidden inside the apps (`!isDesktop`), so the iPhone app never offers itself.
4. `crates/server/src/feedback.html`: the landing page's inline copy of the rule, kept the same as (1), plus the plain link for browsers without scripts.
5. `README.md`: the iPhone and iPad app in Install.

## Decisions

- The address is the country-neutral `https://apps.apple.com/app/id6840237189`. Apple redirects it to the visitor's own storefront; the app is in 174 of 175 (not China mainland).
- A text button, not Apple's black badge. The badge is an image with its own usage rules (clear space, minimum size, localized artwork), and the page's other downloads are plain buttons. Cost if wrong: one asset and a few lines later.
- No Smart App Banner (`apple-itunes-app` meta). The button says the same thing once; the banner would say it twice on the landing page and cover part of the app in the web app.

## Tests

- `platform.test.ts`: iOS is offered the App Store first; Mac, Windows and the browser-only systems list it under "Also for".
- `ui/checks/touch-sizes.cjs` (phone browser, Settings): expects the App Store link and still no "Download for Mac" button.

## Verified / not verified

Verified, 29 Nov:
- The public listing answers at the address used, and Apple's lookup reports version 1.0, free, iOS 16.4 or later.
- `npm run typecheck`, `npm test` (848 pass), `npm run build`.
- `ui/checks/touch-sizes.cjs` passes against the built UI, including the phone browser's Settings.
- The landing page loaded in Chrome as an iPhone, a Mac and an Android phone: the iPhone gets the App Store button with Mac and Windows underneath; the Mac and the Android phone list "iPhone and iPad" under "Also for".

Not verified:
- A real iPhone or iPad opening the link (it should open the App Store app).
- An iPad asking for the desktop site. Chrome's emulation reports one touch point, so the page took it for a Mac; the detection rule itself is unchanged here.
- The Rust server was not rebuilt locally; the landing page was read from `feedback.html` directly.

Also changed: the phone check's wording for the pane, now "Get the app" (it was "Desktop app").
