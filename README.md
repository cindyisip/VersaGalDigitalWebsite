# VersaGal Digital website

## December 27, 2026: VersaPep beta pages

- New `/versapep/get/` (the "Join the beta" link: sends each phone to its test) and `/versapep/android/` (3 steps), modeled on
  VersaLedger's. VersaPep has no server, so the links are constants in `versapep/get/index.html`, not a database switch.
- Android is on Google Play **internal testing**, which takes email lists only. So step 1 is an email to support@, and each
  address is added to the "VersaPep testers" list by hand. **To do:** when VersaPep moves to closed testing, change step 1 to the
  shared Google Group and step 2 to `https://play.google.com/apps/testing/com.versagaldigital.versapep`.
- iPhone opens the public TestFlight link (https://testflight.apple.com/join/v18ZYzER, "Friends" group, up to 100 testers). At launch, fill in
  `APP_STORE` and `PLAY_STORE` in `versapep/get/index.html`.
- VersaPep overview, FAQ, Privacy, Home and Apps now mention the Android test.

## December 26, 2026: VersaPep on the Home and Apps pages

- Home and Apps have a VersaPep card marked "In testing · iPhone & iPad", linked to `/apps/versapep/`, plus footer links and an
  icon in the Apps shortcuts. No download link or release date.
- Card styles (`.pep-*`) are at the end of `styles.css`, with a new `?v=` on these two pages.
- **To do at the public launch:** `sitemap.xml`, store links and the "In testing" wording.

## December 26, 2026: VersaPep pages

- New `/apps/versapep/` with `support/`, `faq/`, `privacy/` and `terms/`, for TestFlight and App Store Connect. The app is in
  testing on iPhone and iPad and has no store link yet.
- Matches app build 5: entries stay on the phone, no account, no dose calculator. No delete-account page, because there are no accounts.
- Styles are in `assets/versapep.css` (light and dark). The screenshots in `assets/versapep-screenshots/` use made-up entries.

## December 20, 2026: VersaLink Keeper screenshots updated to 2.4

- `/apps/versalink/`: the hero, the "A look inside" gallery, and the iPad image now use VersaLink Keeper 2.4
  screens (the same captures as the App Store 2.4 submission, iOS build 11), showing Shelby the turtle, the
  free-links meter, folder icons and colors, and the new header.
- Gallery grew from 5 to 7 screens: Home, a folder, Favorites, Edit Folder, Add Link, Search, Link Details.
- New files are `assets/screenshots/keeper24-*-{480,800}.webp` and `keeper24-ipad-{600,1000}.webp`; the old
  `keeper-*` screenshot files were removed (nothing else referenced them). Folder feature copy mentions icons.
- No other app's pages changed.

## December 14, 2026: Tester group links open the group's About page

- Every "Join the tester group" button (Quick Splitter, VersaLedger, VersaLink, VersaTally, Versa Squabble Duo,
  Wake Up Words, Wake Up Verse Android pages) and the link on `/testers/android/` now go to
  `groups.google.com/g/versagal-wakeup-testers/about`. The plain group link opened the message board, which
  showed "requested URL was not found" to people not yet in the group, so they never saw Join group.

## December 12, 2026: VersaLink Keeper Android beta and test guide

- New `/versalink/android/`, the same 3 steps as `/versaledger/android/` (join versagal-wakeup-testers,
  Become a tester for com.versagaldigital.versalink, Install), in VersaLink's plum colors, with the App Store
  link (https://apps.apple.com/us/app/versalink-keeper/id6814263200) for iPhone.
- Badges now say "On the App Store · Android beta open" on Home, Apps and the VersaLink overview. Every
  VersaLink "Join the Android test" button (Home, Apps, overview hero and closing section) opens the new page.
  iPhone buttons all say "Get it on the App Store".
- Overview: "What's new in version 2.0" became "Share a link straight to Keeper", covering iPhone and Android
  sharing; notes that previews work for http:// sites, backups move between iPhone and Android, and App Store
  and Google Play unlocks are separate.
- Support: Android sharing (saved straight to the library, duplicate check), pinning Keeper in Android's share
  menu, restoring a Google Play purchase, Android device info for support emails.
- Privacy (effective December 12, 2026): covers Android and Google Play test versions, Google Play Billing,
  Android preview fetching and 7-day cache, Android backup (recovery copies excluded), the single internet
  permission, no accounts to delete, Clear storage.
- Android Tester Guide: VersaLink Keeper added to the app list, what to try, and purchases.
- Matches the other Android apps: overview status line links the step-by-step guide, Support's contact card
  has App Store and "Join the Android test" buttons, the Apps card lists Android, and About mentions Android.
- No delete-account page: VersaLink has no accounts (like Wake Up Verse, Wake Up Words and Squabble Duo); the
  privacy policy's Retention section explains how to delete data.

## December 11, 2026: Quick Splitter is on the App Store

- Apple released Quick Splitter 1.0.0 on December 10. Every Quick Splitter iPhone button now says
  "Get it on the App Store" and opens https://apps.apple.com/app/id6843194037 instead of the
  TestFlight beta: home page and Apps page featured card (badge now "On the App Store · Android
  test open", tester-guide link swapped for Support), the overview hero, closing call to action and
  page description, and the "On iPhone?" line on `/quicksplit/android/`.
- Invite pages: `/quicksplit/join/` has `APP_STORE` filled in, and `/quicksplit/get/` always sends
  iPhones to the App Store. Android is unchanged (closed test until Google Play launches).
- The iPhone Tester Guide still has its Quick Splitter TestFlight section for beta testers.

## December 11, 2026: Android tester pages for every app in the Play test

- New `/wakeupverse/android/`, `/wakeupwords/android/` and `/versasquabbleduo/android/`, the same 3 steps as
  `/quicksplit/android/` (join versagal-wakeup-testers, Become a tester, Install), in each app's colors, with
  its App Store link for iPhone.
- Every "Join the Android test" button for those apps (Home, Apps, app pages, Squabble Duo support) now opens
  its short page. The Android Tester Guide rows link them too.
- VersaLive Poker has no Android test on the site yet, so it has no page.

## December 11, 2026: VersaTally Android tester page

- New `/versatally/android/` (same 3 steps as `/quicksplit/android/` and `/versaledger/android/`): join the
  tester Google Group (versagal-wakeup-testers), Become a tester (com.versagal.versatally), Install. iPhone
  users get the App Store link.
- VersaTally "Join the Android test" buttons (Home, Apps, VersaTally overview) now open that page instead of
  the full Android Tester Guide.
- Android Tester Guide: VersaTally and VersaLedger rows link their short guides (`.wu-guide-app p` style in
  styles.css).

## December 11, 2026: VersaLedger Android tester page

- New `/versaledger/android/` (same 3 steps as `/quicksplit/android/`): join the tester Google Group
  (versagal-wakeup-testers, one group for all apps), Become a tester, Install. The Play opt-in link alone
  showed "not available" to anyone outside the group.
- `/versaledger/get/`: `ANDROID_TEST` now points to `/versaledger/android/`, so every VersaLedger invite
  and "Join the beta" button on Android goes through the group first.
- Android Tester Guide (`/testers/android/`): VersaLedger added to the app list.

## December 11, 2026: VersaLedger pages match app build 159

- Overview: badges say iPhone and iPad (build 157 supports iPad). Features rewritten for the current app:
  budgeting styles, budget buckets, Budget Buddy, Budget together (partner invite code), bill calendar
  and pay that logs itself, one pot of income, feature switches. Gallery replaced by
  the 8 App Store screenshots from build 156 (`assets/versaledger-screenshots/*.webp?v=157`); old
  Nov 30 shots removed. Hero re-cut from the new home shot. Still "Coming soon", no App Store link
  (iOS 1.0.0 is in Apple review).
- Support FAQ: budgeting styles, how money moves, buckets, Budget Buddy, feature switches, and five
  sharing answers (invite code, 1/7/30 days, joining from the first screen or Profile, Full access vs
  View only, one budget at a time). Card payment and trip answers follow the one-income-pool rules.
- Privacy (effective December 11, 2026): a partner you invite can see your budget; you see when they
  last opened it; Budget Buddy runs on the device; a saved scanned receipt's photo is attached to the
  expense and stored privately (the app does this; the old text said photos were never uploaded).
- Delete account: what happens to a shared budget; receipt photos listed.
- `/versaledger/join/`: how to enter the code on the first screen or in Profile › Share your budget ›
  Join someone's budget.
- Home and Apps cards: iPhone and iPad, Budget Buddy, partner sharing.
- "Coming soon" badges replaced by "Beta open · iPhone, iPad & Android" on Home, Apps and the overview,
  with "Join the beta" buttons to `/versaledger/get/` (TestFlight or the Play test by phone). No App Store
  link yet.

## December 9, 2026: Quick Splitter pages match build 104

- Overview gallery (`assets/quicksplit-store/*.webp`) now shows the 8 App Store screenshots made from
  build 104 (Share button, step-by-step New event, "Where was it?", Find a Splitter by email, folded
  Claim items). Hero phone (`assets/quicksplit-screenshots/home-*.webp`, also on the home page and
  Apps page) re-shot from build 104. Image links carry `?v=104` so browsers fetch the new files.
- Overview features: new cards for Step by step (guided bill and event), Several payers and Add
  friends anytime; Claim items and How it works now say items can be claimed later.
- Support FAQ: the split-a-bill answer follows the guided steps; new answers for several payers and
  adding a bill with unclaimed items; events answer explains the 3-step Create an event.
- Terms (effective date now December 9, 2026) and Support match the app rule from December 9: after the 3
  free events, an event can still be created without Pro or an Event Pass while you have free bills
  left that month. It isn't unlocked, so its bills count toward the free bills of whoever adds them.
  Only unlocked events (free, Pro or Event Pass) have free bills for everyone.

## December 8, 2026: VersaLedger iPhone beta link

- `/versaledger/get/`: filled in `TESTFLIGHT` with the public TestFlight link
  (https://testflight.apple.com/join/d8CSMeA2, "Friends & Family" group, up to 100 testers), so
  iPhone visitors see "iPhone: join the beta".
- Filled in `ANDROID_TEST` with the Play closed-test opt-in link
  (https://play.google.com/apps/testing/com.versagaldigital.versaledger), so Android visitors see
  "Android: join the test". It works only after Google approves the closed test.

## December 7, 2026: Quick Splitter Android test is open

- Google approved the Quick Splitter closed test. Removed the "Google is still reviewing" note from
  `/quicksplit/android/`, and the Android Tester Guide and Quick Splitter overview now say the test is open.

## December 7, 2026: VersaLedger invite links

- New `/versaledger/get/`: the one link at the end of every VersaLedger share and invite (app build
  103+, studio how-to "share and invite with one smart link"). Reads the store switches from
  versaledger-dev (`rpc store_status`, publishable key, 1.5 s timeout). iPhone/Android links are
  empty until the public TestFlight link and Android test page exist, so the buttons say "coming
  soon" instead of going nowhere. **To do:** fill in `TESTFLIGHT` and `ANDROID_TEST` (and
  `APP_STORE` at launch) in `versaledger/get/index.html`.
- New `/versaledger/join/?code=…`: shared-budget invite page. "Open the invite in the app"
  (`versaledger://join/<code>`, Android intent with a fallback to `/versaledger/get/`), the code to
  type in Profile › Share your budget, and a "Get VersaLedger" link. `404.html` now also forwards
  `/versaledger/join/<code>`.
- `.well-known/apple-app-site-association`: VersaLedger (`/versaledger/join/*`). The app still needs
  the Associated Domains capability; `assetlinks.json` waits for the Play app-signing SHA-256.
- Join card styles at the end of `assets/versaledger.css` (`.vl-join*`, `?v=4`).

## December 6, 2026: Quick Splitter-only Android test page

- New `/quicksplit/android/`: one card with three buttons (join the tester group, become a tester,
  install), the 14-day ask, and an iPhone beta link. Quick Splitter app invites (build 92) and the
  join page on Android phones point here, so testers don't have to read past the other apps.
- New `/quicksplit/get/`: the one link at the end of every app invite (build 92+). iPhones go to the
  TestFlight beta (App Store once live), Androids to `/quicksplit/android/` (Google Play once live),
  computers see both buttons. It reads the store switches from quick-split-dev
  (`rpc store_status`, publishable key, 1.5 s timeout, then beta links), so launch day needs no
  website change. Its preview card is the app icon with "Join the Quick Splitter beta": change the
  og: title after launch.
- A "Google is still reviewing the test" note (`#and-wait`) sits above the steps: remove it once the
  Play closed test is approved.
- Android Tester Guide: the Quick Splitter card now has the real opt-in and install links plus a link
  to the short page. Home, Apps and the Quick Splitter overview link "Join the Android test" to it.

## December 6, 2026: Quick Splitter invite links open the Android app

- New `/.well-known/assetlinks.json` with Quick Splitter's Google Play app-signing certificate
  (SHA-256 `05:13:C6:…:26:88`), so Android verifies the app and opens `/quicksplit/join/` invite links
  in Quick Splitter instead of the browser. `_config.yml` already publishes `.well-known/`.

## December 6, 2026: Quick Splitter first, with beta buttons

- Home and Apps pages: Quick Splitter is now the first app, in a wide Indigo + Mint featured card
  (light and dark, `assets/quicksplit-featured.css`) with "Join the iPhone beta" (public TestFlight
  link https://testflight.apple.com/join/USkWRHb4) and "Join the Android test" (opens the Android
  tester guide at `#quicksplit`). Quick Splitter is also first in the Apps page shortcuts.
- Tester guides: Quick Splitter added to the iPhone guide (TestFlight button and "What to try") and
  the Android guide ("Android test opening soon": join the tester group now). When the Play test is
  open, swap that note for a `play.google.com/apps/testing/com.versagaldigital.quicksplit` button.
- Quick Splitter Overview: badge "Free beta open", "Join the iPhone beta" in the hero and closing
  section, status line "Free iPhone beta on TestFlight now. Android test opening soon."

## December 6, 2026: Quick Splitter invite links show a picture in Messages

- New `assets/quicksplit-invite-og.jpg` (1200×630, indigo + mint: "You're invited to split the bill"
  beside a bill where friends tap what they had). The join page now carries og:/twitter: title,
  description and this image.
- From app build 86, invite links are `/quicksplit/join/?code=<code>`: GitHub Pages answers that with
  the real join page (HTTP 200) instead of the 404 page, so Messages builds the preview. The page
  already read `?code=`; the AASA `/quicksplit/join/*` pattern covers it.

## December 6, 2026: Quick Splitter invite page leads with getting the app

- `/quicksplit/join/`: the main button is now **Get Quick Splitter (iPhone beta)** (TestFlight;
  App Store / Google Play once `APP_STORE` / `PLAY_STORE` are set). Opening the app moved under
  "Already have the app?" as **Open the invite in the app**, because on an iPhone without the app
  Safari answers the app link with "address is invalid". People with the app normally skip this page
  (iOS opens the app); they land here from Gmail/Yahoo in-app browsers or a link pasted into Safari.
  quicksplit.css cache tag bumped to 20261206-join.

## December 6, 2026: Quick Splitter invite page links the TestFlight beta

- `/quicksplit/join/`: on iPhone, the "get the app" button is now **Get the iPhone beta (TestFlight)**
  (public link testflight.apple.com/join/USkWRHb4) until the App Store listing is live; it used to
  point at the overview page, whose App Store link doesn't open yet. Set `APP_STORE` in the page's
  script at launch and the App Store button replaces it. Help line now reads "Have the app, or
  installed it just now? Tap Open in Quick Splitter." Matches Quick Splitter build 85.

## December 5, 2026: Quick Splitter privacy: crash reports and "how did you hear about us?"

- Privacy (effective December 5, 2026): crash reports through Sentry (error, screen, app version,
  phone model; no name, email, account ID, IP, typed text or invite links), Sentry added to
  service providers, the optional "how did you hear about us?" answer at sign-up (source only,
  private, deleted with the account), and totals per source added to "How we use information".
  Matches Quick Splitter build 70.

## December 5, 2026: Quick Splitter Terms: free limits may change

- Terms: new section #free-limits. VersaGal Digital may change how many free bills a month and free
  events an account gets, at its discretion. Bills and events already created, and Pro or Event Pass
  purchases already made, are not affected.

## December 5, 2026: Quick Splitter first 3 events free

- Terms (#events, #event-pass, effective December 5, 2026), Support FAQ and the Overview pricing cards:
  every account creates its first 3 events for free; they count when created (deleting or archiving
  one doesn't give it back) and follow the 3-month rule. An Event Pass is for events after those 3.

## December 5, 2026: Quick Splitter screenshots with headlines

- The Overview's screens section now shows the 8 App Store screenshots (real app screens with
  sample data and a short headline each: split fast, tap what you had, one tab for the trip,
  fewest payments, scan or type, invite later, any occasion, dark mode), in
  `assets/quicksplit-store/`. The hero phone still uses the plain light/dark Home screen.

## December 4, 2026: Quick Splitter "Trip Pass" is now "Event Pass"

- Cindy renamed the Trip Pass to Event Pass, and every event is gated (the event type is only
  for display). Terms now talk about events instead of trips (section "Events", anchor
  `#event-pass`), with the same rules: Pro or an Event Pass to create an event, bills in it free
  for everyone, up to 3 months while active. Support, Privacy and the pricing cards match.

## December 4, 2026: Quick Splitter Terms: every event is a trip

- Matches app build 60: creating any event needs Pro or a Trip Pass, so the Terms now say every
  event is a trip, and the 5 free bills a month are for bills outside a trip. Removed the line
  saying dinners use free bills.

## December 4, 2026: Quick Splitter trips need Pro or a Trip Pass

- Terms (Cindy's rule): only a Pro member or someone with a Trip Pass can create a trip; once a
  trip exists, every bill in it is free for everyone in it, whoever adds it, for up to 3 months
  while it's active. A Trip Pass is used when the trip is created. Other events use free bills.
- Support FAQ, Overview pricing cards and the Privacy purchase line updated to match.

## December 4, 2026: Quick Splitter plans in the Terms, Privacy and Support

- Terms of Service now cover the paid plans (Cindy's rules): 5 free bills a month (counted when
  added; deleting doesn't free a slot; empty events don't count; joining, claiming and paying are
  free), Quick Splitter Pro ($2.99/month, $19.99/year, auto-renewing, cancel in store settings),
  the $1.99 Trip Pass (one trip, everyone in it, valid until the trip ends and at most 3 months),
  trip limits (end date at most 3 months after start, bills only while the trip is active), what
  happens when Pro ends (active items stay editable; archived ones view-only, can't be restored),
  and refunds through Apple or Google.
- Privacy Policy adds RevenueCat and purchase records; Delete account notes that deleting doesn't
  cancel Pro and that purchase records are kept for tax.
- Support adds four plan FAQs; the overview gets a short pricing section.
- `quicksplit.css?v=20261205-plans` (adds `.qs-price`).

## December 4, 2026: Quick Split is now Quick Splitter

- Renamed the app everywhere it shows on the site (Home and Apps cards, the five
  `/apps/quicksplit/` pages, the join page and `404.html`). URL paths stay `/quicksplit`.
- Wording now matches app build 49: "bill" is the general term and "receipt" means only a
  scanned photo (Support "How do I split a bill?", privacy and delete-account "bills").
- Privacy and delete-account list all four payment details people can add: Venmo, Zelle,
  Cash App and PayPal.
- Refreshed the app screens in `assets/quicksplit-screenshots/` from the current build.

## December 4, 2026: Quick Split pages (Coming soon)

- Added Quick Split, a simple bill-splitting app (iPhone + Android), in its Indigo + Mint look
  with automatic light and dark mode (`assets/quicksplit.css`, system font, weight ≤ 700):
  overview, support/FAQ, privacy, terms and delete-account pages at `/apps/quicksplit/`.
- Assets: `assets/quicksplit-app-icon.svg` (the Split Q), `-180.png`, `.png` (512), and real app
  screens with sample data in `assets/quicksplit-screenshots/` (light and dark versions; the
  page shows whichever matches the visitor's setting).
- Invite links: `/quicksplit/join/<code>` has no file of its own, so the new site-wide `404.html`
  sends it to `/quicksplit/join/?code=<code>`, which offers "Open in Quick Split"
  (`quicksplit://join/<code>`, or an Android intent with a store fallback). Other missing pages
  get a friendly "Page not found". `/quicksplit/` redirects to the overview.
- Universal links: `.well-known/apple-app-site-association` (team G5FGS4H263, paths
  `/quicksplit/join/*`) and `_config.yml` (so GitHub Pages publishes `.well-known`). The app
  still needs the `applinks:versagaldigital.com` entitlement and to share https links.
- Home and Apps cards (status: Coming soon), Apps shortcut, and the five URLs in `sitemap.xml`.
- **When Quick Split is in the stores:** fill in `APP_STORE` / `PLAY_STORE` in
  `quicksplit/join/index.html`, add store buttons, and update the badges. Add
  `.well-known/assetlinks.json` with the Play signing key for Android app links.
- URLs for App Store Connect / Play Console:
  - Marketing: https://versagaldigital.com/apps/quicksplit/
  - Support: https://versagaldigital.com/apps/quicksplit/support/
  - Privacy: https://versagaldigital.com/apps/quicksplit/privacy/
  - Terms: https://versagaldigital.com/apps/quicksplit/terms/
  - Delete account (Google Play): https://versagaldigital.com/apps/quicksplit/delete-account/

## November 30, 2026: VersaLedger pages (Coming soon)

- Added VersaLedger, a friendly monthly budgeting app (spin-off of VersaTally), in its
  Coral Pop look (`assets/versaledger.css`, coral and purple, light page): overview,
  support/FAQ, privacy, and delete-account pages at `/apps/versaledger/`.
- Assets: `assets/versaledger-app-icon.png` (512), `assets/versaledger-app-icon-180.png`,
  and screenshots in `assets/versaledger-screenshots/` (sample data). Dec 1: replaced with
  the 9 App Store screenshots and the "Budget & Expense Tracker" header shot; share image
  `assets/versaledger-share.jpg` (Play feature graphic).
- Home and Apps cards (status: Coming soon, no store link yet), Apps shortcut, footer
  links, and the four URLs in `sitemap.xml`. Catalog card styles are at the end of
  `styles.css` (`.ledger-home-card`, `.ledger-product-card`); `styles.css?v=20261130-ledger`.
- **When VersaLedger is on the App Store:** add the store button and update the badges on
  Home, Apps and the overview page.
- URLs for App Store Connect / Play Console:
  - Marketing: https://versagaldigital.com/apps/versaledger/
  - Support: https://versagaldigital.com/apps/versaledger/support/
  - Privacy: https://versagaldigital.com/apps/versaledger/privacy/
  - Delete account (Google Play): https://versagaldigital.com/apps/versaledger/delete-account/

## November 18, 2026: Wake Up tester guides

- New pages `/testers/iphone/` (TestFlight: install TestFlight, ignore "Redeem", open the
  app link, Accept/Install, feedback, free test purchases) and `/testers/android/`
  (same Google account everywhere, join the Google Group, Become a tester, install,
  14-day requirement, Android unlock is a real purchase). Each has per-app anchors
  `#wakeupverse` and `#wakeupwords`.
- The "Join the iPhone beta" / "Join the Android test" buttons on Home, Apps and both
  Wake Up app pages now open these guides instead of TestFlight / Google Groups.
- **Remove the "Test status" box on the Android guide once Google approves the closed tests.**
- `styles.css?v=20261118-guides`; guide styles are at the end of `styles.css` (`.wu-guide-*`).

## November 17, 2026: Wake Up Words pages

- Added Wake Up Words, the general (non-religious) sister app of Wake Up Verse:
  overview, support, and privacy pages at `/apps/wakeupwords/`, in the app's own
  "sunrise pop" look (`assets/wakeup-words.css`, Google Fonts: Bricolage Grotesque,
  Fraunces, Plus Jakarta Sans).
- Assets in `assets/wakeupwords/`: app icon (180, 512) and a 1200x630 share image.
  The overview's phone screens are drawn in HTML; replace them with real App Store
  screenshots after release.
- Added Wake Up Words cards on Home and Apps (status: Coming soon), footer links
  on Home and Apps, and the three URLs in `sitemap.xml`.
- URLs for App Store Connect:
  - Marketing: https://versagaldigital.com/apps/wakeupwords/
  - Support: https://versagaldigital.com/apps/wakeupwords/support/
  - Privacy: https://versagaldigital.com/apps/wakeupwords/privacy/

## November 10, 2026: Versa Squabble Duo App Store launch

- The game is live on the U.S. App Store: https://apps.apple.com/us/app/versa-squabble-duo/id6819529189
- Added direct App Store download buttons to the Home page, Apps catalog,
  Versa Squabble Duo product page, and Support page.
- Updated product and support copy to show current availability and US$4.99
  one-time pricing.

## November 6, 2026: App catalog themes and Versa Squabble Duo approval

- Updated the Home and Apps catalog cards to use app-specific identity colors:
  navy and teal for Versa Squabble Duo, navy and mint for VersaTally, and forest
  green and emerald for Versa Poker Live Notes and Stats. Existing VersaLink,
  VersaPickle, and Versa Open Play card themes are retained.
- Updated the Versa Squabble Duo product page with its navy and teal theme and
  Apple approval status. At that time, its public App Store link was still pending.
- VersaTally and Versa Poker remain in development.

Static HTML and CSS for https://versagaldigital.com, hosted on GitHub Pages from
`cindyisip/VersaGalDigitalWebsite`. No build step or additional hosting is needed.

## November 7, 2026: Versa Poker website and product marketing

- Added the Versa Poker Live Notes and Stats marketing page, support page, and links on Home, Apps, and site footers.
- Added the app icon and current iPhone screenshots. The app is labeled **In development**; the site does not offer a public App Store download link.
- Expanded the overview to market rapid live-table logging, street-by-street and familiar-player hand histories, position results, premium starting-hand results, core stats, and possible-leak review.
- Added the supplied hand-history, showdown, player-history, and analytics screenshots in optimized WebP format.
- The iOS Build 36 upload to App Store Connect succeeded. TestFlight access and public App Store availability are not represented as open.
- Support and Marketing URLs:
  - Marketing: https://versagaldigital.com/apps/versapoker/
  - Support: https://versagaldigital.com/apps/versapoker/support/
- Updated the sitemap and URL reference. The marketing page describes one free trial session (up to 30 saved hands) and the US$9.99 one-time full-app unlock.

## October 31, 2026: Keeper 2.0 released

- Owner confirmed version 2.0 is released. Updated Home, Apps, the Keeper
  product page, and sharing FAQ from upcoming to available now.
- Retained sharing instructions, App Store links, and version 1.0 screenshot labels.
- Version 2.0.1 title-lookup changes are not advertised as released.
- Text-only update; existing layout, assets, and link targets are preserved.

## October 28, 2026: Keeper 2.0 preview and sharing help

- Added upcoming version 2.0 links on Home and Apps, a product-page feature
  section and sharing walkthrough, and support answers for Share Sheet favorites,
  pending imports, duplicates, and the free limit.
- Version 1.0 remains available; version 2.0 is explicitly awaiting App Store
  release. Do not change that status until the update is publicly released.
- Kept existing App Store links, pricing, screenshots, and hosting. The gallery
  now identifies its screenshots as version 1.0.
- Source: Keeper feature/share-extension through commit
  955c584cfd48821630062f1456c6196bc72db32a and the owner’s device testing.
- Reuses existing responsive components; no CSS, scripts, dependencies, or
  application code changed. New links and section IDs checked against source.
  Browser visual verification was not performed for this text update.

## October 27, 2026: VersaLink Keeper App Store launch

- Updated Home, Apps, the Keeper product page, and Support from pre-release
  wording to public availability for iPhone and iPad.
- Added five download links to the verified US App Store listing:
  https://apps.apple.com/us/app/versalink-keeper/id6814263200
- Apple’s public lookup identifies app ID `6814263200`, bundle ID
  `com.versagal.VersaLink`, seller `CYNTHIA VERGARA ISIP`, and version `1.0`.
  The product listing returned HTTP 200 with the VersaLink Keeper title.
- Added the product page’s native Safari Smart App Banner metadata and updated
  its search/social description. Retained existing screenshots, features,
  10-link free tier, US$9.99 lifetime pricing, support, and privacy content.
- Other apps’ release statuses and existing hosting/domain settings are unchanged.
- Validation: all 671 local asset/link/fragment references across 18 HTML pages
  resolve; all five download links match the verified listing; `git diff --check`
  passes. Chromium responsive checks covered all four edited pages at 320px
  and 390px content widths without horizontal overflow. Product desktop and
  mobile layouts were visually inspected. These are browser checks, not
  physical iPhone or iPad tests.

## October 27, 2026: Versa Squabble Duo current-build refresh

- Replaced the older iPhone and iPad galleries with current app screenshots.
- Updated the product and Support pages for the current automatic claim flow:
  tap **I Found a Word**, select letters immediately, use the brief 3…2…1…
  **Cancel Claim** window for accidental taps, use **Clear** to restart the
  selection, and tap the valid assembled word itself to claim it.
- Documented **I Can’t Find the Word 😢**, configurable 3+ through 7+ minimum
  word lengths, collapsed Game Settings, remembered player name, randomized
  tile orientation in every mode, and the rule that adding only S is not a steal.
- Kept the app marked **Coming soon** and retained the planned US$4.99 one-time
  price. Add the verified App Store link and change the release status only after
  the listing is publicly available.
- Refreshed the Home and Apps summaries so they match the detailed product page.
- This website update does not change the app, online server, Universal Link
  entitlement, or the planned post-launch `/play` landing behavior.

## September 23, 2026: screenshots, demo, and planned Ratings Plus

- Added all seven supplied iPhone screenshots: Home in the product hero, plus
  roster ratings, screenshot import, progress, timeline, partner statistics,
  and match rating history in an accessible horizontally scrolling gallery.
- Each screen has 480px and 800px WebP versions, descriptive alt text, and a
  larger-image link. The screenshot contents are preserved; they show the
  development app before the newer demo and paid-tier controls.
- Added the preferred demo route: Home → Connect your DUPR account → Try Demo
  without signing in. Documented fictional data, Exit/Reset Demo, and Account →
  Demo → Show demo on Home, including its remembered preference and defaults.
- Added a clearly labeled planned Free / Ratings Plus comparison: 3 other
  roster players plus self, latest 5 matches combined, and a fictional Match
  Lookup preview on Free; larger rosters, older history, and real Match Lookup
  on Plus. No price, public purchase link, or release date is promised.
- Updated Support, Privacy, DUPR & your data, Home, and Apps for these features.
  Purchase disclosures describe Apple processing and the stable pseudonymous
  account token when a build has purchases enabled.
- Preserved the existing brand, mobile header, Keeper pages, music, custom
  domain, and GitHub Pages setup. No JavaScript or new website dependency.

### Source and release status

This update starts from repository commit
`126001d39748f2c35676d3d582684fbc8beba52a`. Feature wording was checked against
the shared Demo Mode revision 2 and Ratings Plus Update source packages.
Those are separate app updates; this website change does not merge, build,
or verify their integration in the uploaded iOS binary. Ratings Plus is
therefore labeled **planned for launch**, and support/privacy describe
purchase behavior conditionally. The proposed $9.99 price is not published.

VersaPickle remains **Coming soon for iPhone**, with no App Store download
link. TestFlight review and DUPR integration permission are separate from
website readiness. Do not imply either has been approved until confirmed.

## Preview

From this repository:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. The music page’s Spotify player and external links
require internet access. The other pages use only local assets and no JavaScript.

## Publish on the existing GitHub Pages site

Review the changes in your local repository. Commit only the update files after
checking `git status` and `git diff`. Then push your publishing branch using your
existing GitHub authentication and Pages settings. No DNS change is required.
If using the downloadable update package, its `START-HERE.md` contains exact
installation and commit commands and explains its backup and conflict checks.

A local edit or download does not update the live website. Check the repository’s
Pages deployment status after pushing and verify the public URLs below.

## App Store Connect URLs

| Purpose | URL |
| --- | --- |
| VersaPickle marketing | https://versagaldigital.com/apps/versapickle/ |
| VersaPickle support | https://versagaldigital.com/apps/versapickle/support/ |
| VersaPickle privacy | https://versagaldigital.com/apps/versapickle/privacy/ |
| VersaPickle DUPR disclosure | https://versagaldigital.com/apps/versapickle/data-access/ |
| Keeper marketing | https://versagaldigital.com/apps/versalink/ |
| Keeper support | https://versagaldigital.com/apps/versalink/support/ |
| Keeper privacy | https://versagaldigital.com/apps/versalink/privacy/ |
| Versa Poker marketing | https://versagaldigital.com/apps/versapoker/ |
| Versa Poker support | https://versagaldigital.com/apps/versapoker/support/ |
| Wake Up Verse marketing | https://versagaldigital.com/apps/wakeupverse/ |
| Wake Up Verse support | https://versagaldigital.com/apps/wakeupverse/support/ |
| Wake Up Verse privacy | https://versagaldigital.com/apps/wakeupverse/privacy/ |

Use the Versa Poker Marketing URL and Support URL in their matching App Store Connect fields after the pages are live. A public App Store download link has not been added.

Use the VersaPickle Support URL and Privacy Policy URL in their corresponding
App Store Connect fields **after the pages are live**. The product URL can be
used as the optional Marketing URL. Add an accessible link to the hosted policy
inside the app as well; this website-only change does not modify the iOS app.

## Release and policy maintenance

The VersaPickle privacy and support text describes the current development app:

- Direct DUPR authentication and requests; passwords and verification codes are
  not saved. Session credentials and account identity are in the device Keychain.
- Local roster storage and cached match history, excluded from device backups.
- On-device screenshot text recognition; optional location filtering with Apple
  place services and selected coordinates sent to DUPR.
- Separate Disconnect and Clear history actions. The DUPR identity binding is
  retained; the current app has no control to erase it or switch identities.
  Keychain entries may survive app deletion. Do not claim that clearing history
  or uninstalling erases every stored identifier.
- No VersaPickle server, advertising SDK, analytics service, or cloud sync.
- CSV exports and support correspondence leave the device only through the
  destinations the user chooses. Those services have separate privacy practices.

Before public release, reconcile this wording with the shipping build and any
DUPR-approved integration requirements. Review the retained account identity and
its deletion controls as part of release preparation. The separately prepared
Ratings Plus source uses StoreKit for purchase verification and restoration and sends Apple a stable pseudonymous token
derived from the verified DUPR user ID. The policy now covers that behavior
when enabled. Reconcile it with the combined shipping build before release.

DUPR permission has been requested, not granted. Website readiness does not
establish approval for the app integration or replace App Store review. The
website does not promise that unavailable or restricted history can be unlocked.

Keep these existing contact addresses working:

- `support@versagaldigital.com`
- `privacy@versagaldigital.com`

They were retained from the published source; this update did not test email
delivery. No support messages have been sent.

When the app launches, add its verified App Store listing and update the status
on Home, Apps, the VersaPickle product page, Support, and DUPR & your data. Confirm
that privacy disclosures and App Store Connect answers match actual behavior.

## Validation of this update

- All 318 local references and fragment targets across 11 HTML pages resolve.
- Chromium checks passed for Home, Apps, and the four VersaPickle pages at
  320, 390, 768, and 1440 CSS pixels. Product and privacy also passed at 150%
  root text size on mobile. No page overflow or missing images was found.
- Verified keyboard scrolling in the gallery, larger-image links, and demo
  FAQ expansion. Checked the retained Keeper product page at mobile width.
- Visually inspected desktop and mobile product layouts, the demo guide, and
  the feature comparison. These are Chromium checks, not on-device Safari tests.
- All 14 WebP variants are valid RGB images at their expected dimensions.

Local source edits are not a deployment: check GitHub Pages after committing
and pushing. The delivery package includes the patch and publishing steps.

## Versa Squabble Duo

- Product: `/apps/versasquabbleduo/`
- App Store support URL: `https://versagaldigital.com/apps/versasquabbleduo/support/`
- Privacy URL: `https://versagaldigital.com/apps/versasquabbleduo/privacy/`
- Supports iPhone and iPad. Uses the supplied app icon, four iPhone screenshots at 480/800px, and four iPad screenshots at 600/1000px WebP. Screens retain their original proportions.
- Available now on the U.S. App Store: https://apps.apple.com/us/app/versa-squabble-duo/id6819529189
- U.S. price: US$4.99 one-time purchase.
- Privacy copy reflects local history, server-backed online rooms, and optional WebRTC voice. Update it when data handling changes.

## Versa Open Play — October 22, 2026

- Added Versa Open Play to the homepage and Apps catalog, using its existing
  app icon from `cindyisip/VersaOpenPlay` (`web/public/versa-open-play-icon.png`).
- The homepage uses a two-by-two app grid on desktop and retains the existing
  single-column mobile layout.
- Both listings link to https://versa-open-play-stg.versagal-digital.workers.dev
  and explicitly describe the staging/tester phase.
- Copy covers solo-entered game records, guest claims, opposing-player score
  verification, stats/leaderboards and tournament schedules/results/brackets.
  Checked against the application repository’s current DEVELOPMENT_HANDOFF.md.
- No production launch date, App Store availability, paid subscription offer,
  official rating integration or exhaustive club directory is promised.
- When a production release is ready, replace the testing link and reconcile
  the status and feature copy on both pages.
- Validation: all 410 local file/fragment references across 14 pages resolve.
  Chromium checks passed for Home and Apps at 320, 390, 768 and 1440 CSS pixels:
  four apps per page, working logo assets, correct tester links and no horizontal
  overflow. Desktop and mobile listings were visually inspected.

## Versa Open Play product and help section — October 22, 2026

- Product: `/apps/versaopenplay/`
- Illustrated player guide: `/apps/versaopenplay/guide/`
- Tournament format comparison: `/apps/versaopenplay/tournaments/`
- Searchable FAQ (43 answers): `/apps/versaopenplay/faq/`
- Home and Apps now lead to the product section; existing pages link to its
  Features, Guide and FAQ from their footers. The sitemap includes all four pages.
- All four owner-supplied infographics are included as uncropped, proportionally
  preserved WebP images at 960px and original resolution. Light and dark
  showcases are available; proxy and tournament stories have full-size links.
  Original uploaded source files remain unchanged.
- Club/group walkthrough illustrations are HTML guidance with sample data,
  not screenshots or working account forms. The membership simulator is local
  illustration only. No account, group or club is created by the website.
- FAQ search/category controls progressively enhance native details elements.
  Core answers, walkthroughs and rule tables remain usable without JavaScript.

### Content source and limits

Reviewed the application `feature/v2-tournaments` User Guide, FAQ, current
feature index, operational handoff and current Clubs, Groups, LocationEditor
and InternationalLocationPicker controls on October 22, 2026. Source guide blob:
`86c7773ec10a03867ad627473cca33fd8edb9e6e`; FAQ blob:
`45962ba506eca1512e3ec2829fc1e840cafe372b`.

The existing manual still contains a US-only club paragraph; the website's
Country/Region/selected-city instructions follow the current international
LocationEditor controls instead. Group qualification follows the documented
current accepted-membership behavior, rather than an older at-time-of-play
helper sentence in the group-creation form. The website does not change the app.

The inspected handoff reports staging RC70 deployed, with RC71 cycle-navigation
work not yet deployed. The website explains established KOTC rules without
promising the unreleased cycle-page transition. Update this content alongside
future app changes, rather than automatically exposing development-only changes.

Staging warnings, data-reset/no-production-transfer wording, Free's 14 local
calendar dates and simulated VOP+ with no payment are explicit. No production
price/date, App Store release, official ratings integration, exhaustive venue
coverage, offline saving, manual schedule editor or forfeit handling is promised.

### Validation

Local references/fragments/srcset targets and new WebP decoding were checked.
Chromium: 24 page/viewport checks cover Home, Apps and all four new pages at
320, 390, 768 and 1440 CSS pixels, with no horizontal viewport overflow, missing
images or page errors. Also checked FAQ search/categories/empty state/deep links,
accepted-membership scenarios, JavaScript-disabled content and 150% root text at
390px. Desktop/mobile hero, club instructions, membership example and FAQ were
visually inspected. These are browser checks, not physical-phone acceptance.

Publishing uses the existing GitHub Pages main-branch workflow. No DNS, hosting,
application backend, staging account or production application change is needed.

### Feature showcase appearance switch

The shared light/dark feature infographic is now one viewer with Light and Dark
buttons. Switching updates the image, responsive sources, alt text, caption and
both full-size links together; the selected choice is remembered on this device
when browser storage is available. This changes the infographic preview, not
the whole website theme. Without JavaScript, the light image and direct links
to both versions remain available. Checked both directions, reload persistence,
keyboard operation, no-JavaScript access, and mobile/desktop layout.


## November 7, 2026: VersaTally website and feature showcase

Added a dedicated VersaTally product page at `/apps/versatally/`, using the
navy-and-mint app identity and official VersaTally logo. Home and Apps now link
to the overview; the sitemap includes the new canonical page.

The page introduces Travel, Household, and General expense spaces; receipt
scanning with editable itemized review; equal, custom, and percentage splits;
multiple payers; context balances and suggested payments; partial settlements;
recurring household expenses; and foreign-currency details. Four optimized WebP app screens show the summary, receipt review, suggested
payments, and Household month view. The gallery is labeled as sample app data.

Availability is clearly marked as in development with no public download link.
The current development build is described as storing expense records on the
device; sign-in and device-to-device sync are still in development. Support
links use the existing VersaGal Digital support email.


## November 19, 2026: VersaTally store submission pages

- Rewrote the VersaTally Privacy Policy and Support pages for the release build: email-code and Sign in with Apple accounts, shared Trips and Households stored on Supabase, RevenueCat purchases, on-device receipt scanning and attachments, permanent notes, and account deletion.
- Added Terms of Use (Trip Pass, Unlimited monthly/annual, 7-day trial, auto-renewal and cancellation terms) and a Delete Account page for Google Play.
- Overview, Apps and Home now say "Coming soon" instead of "In development", and link to the VersaTally support page instead of a mailto link. Sitemap includes the new pages.
- Use these URLs in App Store Connect and Google Play after the site deployment completes:
  - Marketing: https://versagaldigital.com/apps/versatally/
  - Support: https://versagaldigital.com/apps/versatally/support/
  - Privacy: https://versagaldigital.com/apps/versatally/privacy/
  - Terms of Use (EULA): https://versagaldigital.com/apps/versatally/terms/
  - Account deletion (Google Play): https://versagaldigital.com/apps/versatally/delete-account/

## November 16, 2026: Wake Up Verse launch pages and App Store screenshots

- Added Wake Up Verse overview, Support, and Privacy pages, and connected them from the Home page, Apps catalog, footer, and XML sitemap.
- Added seven portrait App Store screenshot designs for iPhone (1320 × 2868 PNG), plus optimized WebP versions for the marketing page. The set shows both Forest and Night Glow themes and uses screens supplied for the app.
- Use these URLs in App Store Connect after the site deployment completes:
  - Marketing: https://versagaldigital.com/apps/wakeupverse/
  - Support: https://versagaldigital.com/apps/wakeupverse/support/
  - Privacy: https://versagaldigital.com/apps/wakeupverse/privacy/
- Before submission, verify the App Store privacy answers match both the shipped app and the third-party Bible lookup provider. The provider states that its server logs can include IP address, request URL/query, and other technical metadata, and that logs are deleted after 30 days.
- No mobile app binary or App Store listing was uploaded or released by this website change.


## November 16, 2026: Wake Up Verse website icon correction

- Replaced the temporary website-only sunrise/book graphic with the clock, dove, and open-book emblem visible in the supplied Wake Up Verse app screen.
- The site gallery continues to use the supplied in-app screenshots in Forest and Night Glow themes. A separate AppIcon export is not tracked in the app repository; the website icon is a square crop of the in-app header emblem.


## November 16, 2026: Wake Up Verse mobile logo sizing

- Increased the app emblem size in the marketing-page hero, especially at phone widths, so it fills its square treatment instead of appearing small inside the surrounding space.
- Renamed the Wake Up Verse stylesheet to `wakeup-verse-v2.css` to avoid browsers reusing the previously cached logo sizing.


## November 16, 2026: Wake Up Verse theme preview and catalog consistency
- Added an accessible Forest/Night Glow switcher to the Wake Up Verse marketing page; it changes the page palette and remembers the visitor's selection in that browser.
- Kept the screenshot gallery showing screens from both in-app themes, and rounded the Wake Up Verse icon on the Apps catalog card to match the other app icons.
- Bumped the overview stylesheet query to v4 after improving Night Glow text contrast, so returning mobile browsers fetch the latest colors.


## November 16, 2026: Wake Up Verse brand artwork and site theme

- Replaced the old forest-green mark in the site’s Home, Apps, overview, Support, and Privacy sections with the supplied rounded Wake Up Verse logo.
- Used the supplied wide banner in the overview hero and the feature graphic for Wake Up Verse social previews.
- Applied the artwork’s deep navy, cyan, violet, and gold palette to the Wake Up Verse Home and Apps cards and refined the Night Glow page theme; the Forest/Night Glow preview toggle remains available on the overview.
- Added cache-busting versions to the affected stylesheets so mobile browsers fetch the new artwork and colors.
