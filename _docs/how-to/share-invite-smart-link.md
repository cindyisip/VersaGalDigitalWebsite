# How-to: share and invite with one smart link

How Quick Splitter's "Share" and "Invite" messages work, and how to give another app the same thing.

_Written December 7, 2026 from Quick Splitter build 93 and this website's `quicksplit/` pages._

## How it works

```
App share sheet                          versagaldigital.com
"Join me on Quick Splitter…            /quicksplit/get/   (anyone, no app yet)
 https://versagaldigital.com/            iPhone  -> TestFlight beta, or App Store once live
 quicksplit/get/"                        Android -> /quicksplit/android/ test page, or Play once live
                                         Computer -> shows both buttons
                                        /quicksplit/join/?code=ABC   (event invite)
                                         App installed -> opens the app on the Join screen
                                         No app -> page with "Get the app" + "Already have the app?"
```

1. **The app can't know the friend's phone**, so every message ends with **one** website link. One
   link at the very end also gives the big preview card in Messages.
2. **The `/get/` page decides.** A tiny script reads the phone type from the browser and sends it on
   with `location.replace` (so Back doesn't loop). Computers see both buttons.
3. **Beta or store is a database switch.** The page and the app both read `rpc store_status`
   (`private.store_status.app_store_live / play_live`). Launch day = one SQL update, no new build, no
   website change. If the database doesn't answer within 1.5 s, the page uses the beta links.
4. **Event invites** use `/quicksplit/join/?code=…`. With the app installed, iOS universal links and
   Android app links open the app straight to the Join screen; without it, the page shows how to get
   the app.

## Where the pieces are

| Piece | Location |
| --- | --- |
| Message text | QuickSplit `src/lib/links.ts` (`GET_URL`, `getAppPitch`), `src/lib/summary.ts`, `src/lib/invite.ts` (`eventLink`) |
| Share sheet | QuickSplit `src/lib/share.ts` (Capacitor Share, Web Share, then copy) |
| Store switch | QuickSplit `supabase/migrations/20261206000200_store_status.sql` + `refreshStoreStatus` in `links.ts` |
| Opening links in the app | QuickSplit `src/lib/native.ts` (`appUrlOpen` → `routeFromUrl`), `ios/App/App/SceneDelegate.swift` |
| iOS associated domain | QuickSplit `ios/App/App/App.entitlements`: `applinks:versagaldigital.com` |
| Android app link | QuickSplit `android/app/src/main/AndroidManifest.xml`: `autoVerify` intent filter for `/quicksplit/join/` |
| Smart link page | this repo `quicksplit/get/index.html` |
| Join page | this repo `quicksplit/join/index.html` |
| Android tester steps | this repo `quicksplit/android/index.html` |
| Domain proofs (shared by all apps) | this repo `.well-known/apple-app-site-association`, `.well-known/assetlinks.json`; `_config.yml` has `include: [".well-known"]` |

## Add it to another app (example: `myapp`)

**Website (this repo, branch + PR, Cindy's OK to merge):**
1. Copy `quicksplit/get/` to `myapp/get/`. Change `TESTFLIGHT`, `APP_STORE`, `ANDROID_TEST`,
   `PLAY_STORE`, and `API` + `KEY` to the app's **own** Supabase project (publishable key only).
   Update the og:/twitter: title, description and icon.
2. Copy `quicksplit/android/` to `myapp/android/` and change the group, opt-in and install links.
3. If the app has invites: copy `quicksplit/join/` to `myapp/join/` and change the scheme
   (`myapp://`), package name and links.
4. Add the app to `.well-known/apple-app-site-association`: a new entry in `applinks.details` with
   `"appIDs": ["G5FGS4H263.com.versagaldigital.myapp"]` and `"components": [{ "/": "/myapp/join/*" }]`.
5. Add the app to `.well-known/assetlinks.json`: a new object in the array with
   `"package_name": "com.versagaldigital.myapp"` and the **Play app-signing** SHA-256 (Play Console →
   Test and release → App integrity), not the upload key.
6. README change-log entry.

**App repo:**
1. Supabase migration: `private.store_status` + `public.store_status()` (copy Quick Splitter's), with
   a rollback-only SQL test.
2. `links.ts`: `GET_URL = 'https://versagaldigital.com/myapp/get/'`, `getAppPitch()`,
   `refreshStoreStatus()` called at app start. Every share text ends with that one link.
3. `share.ts`: copy as is.
4. If the app has invites: `eventLink(code)` = `https://versagaldigital.com/myapp/join/?code=…`,
   `routeFromUrl` + `appUrlOpen` listener (`native.ts`).
5. iOS: Associated Domains capability, `applinks:versagaldigital.com` in `App.entitlements`, custom
   scheme `myapp` in Info.plist, SceneDelegate forwarding `continue userActivity` (as Quick Splitter).
6. Android: `autoVerify` intent filter for `https://versagaldigital.com/myapp/join/` plus a `myapp`
   scheme filter in `AndroidManifest.xml`.
7. Tests: unit tests for the message text and `routeFromUrl`, an e2e test for the share sheet text.

**Launch day:** `update private.store_status set app_store_live = true;` (and `play_live` for
Google Play) in that app's Supabase project. Then change the `/get/` page's og: title from "Join
the … beta" to a launch title.

## Gotchas we hit

- **Use `?code=`, not `/join/CODE`.** The path form is served by `404.html` with HTTP 404, so
  Messages shows no preview.
- **Never make `myapp://` the main button.** On iPhone without the app, Safari says "address is
  invalid". Keep it under "Already have the app?". Android uses an `intent://` link with a
  `browser_fallback_url`.
- **Links open Safari instead of the app?** iOS remembers if someone once chose "Open in Safari":
  long-press the link → Open in the app, or reinstall. Gmail/Yahoo in-app browsers never open apps;
  the page's "Already have the app?" button always works.
- **Apple caches the association file** on its CDN; changes can take a day. Check what Apple sees at
  `https://app-site-association.cdn-apple.com/a/v1/versagaldigital.com`.
- **Apex domain only.** The entitlement is `versagaldigital.com`, not `www.`.
- **iPads say "Macintosh".** The page treats Mac + touch screen as an iPhone/iPad.
- **GitHub Pages skips dot-folders** unless `_config.yml` includes `.well-known`.
- **Android check:** `adb shell pm get-app-links com.versagaldigital.myapp` should say `verified`.
