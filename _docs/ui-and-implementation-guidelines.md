# UI and Implementation Guidelines

Studio-wide rules for every VersaGal Digital app. New apps follow them from day one; older apps adopt
them as screens are touched. Each rule names a reference implementation to copy (Quick Splitter,
repo `cindyisip/QuickSplit`, unless noted).

_Started December 7, 2026. Add new rules at the end of the right section with the date._

## 1. Look

- **Font:** system font only (`-apple-system, system-ui, …`). No bundled fonts, never Avenir Next.
- **Weight:** nothing heavier than 700.
- **Light and dark mode** for every screen, from the first build. Colors come from CSS variables
  (tokens), never hard-coded in a component.
- **Short labels, no paragraphs on screens.** Headings and buttons are a few words.
- **Tap targets** at least 44 × 44 pt, even when the icon is smaller.

## 2. Help text lives behind a folded ⓘ

- Any info or instructions sit behind a small tappable **ⓘ** next to a short label ("Pay up ⓘ").
- Folded by default. Opens only when tapped, closes on a second tap.
- The ⓘ is a real button with `aria-label="About <label>"` and `aria-expanded`.
- Reference: `InfoLabel` in `src/components/ui.tsx`.

## 3. Card actions go in a ⋮ menu

- Actions for one item (edit, rename, move, delete, mark paid, share) live in a **vertical ellipsis
  (⋮)** button on the card's right edge, not as rows of buttons on the card.
- Tapping the card itself does the main thing (usually open it). The ⋮ holds everything else.
- Destructive items (Delete, Remove) are last, in red, and ask to confirm.
- `aria-label="More options for <item name>"`.
- Reference: the ⋮ menu on payments in `src/components/pay-up.tsx`.

## 4. Sections are collapsible, collapsed by default

- Group long screens into sections with a header row (title, count or total, chevron).
- **Collapsed by default** so the screen stays short and calm. The most important section may open
  by default when the screen would be empty otherwise; say so in the code comment.
- Remember a section's open/closed state while the user stays in the app.
- Header is a button with `aria-expanded`; the whole row is tappable.

## 5. Shared, changeable data gets a Refresh button on top

- Any screen showing data that other people (or other devices) can change has a **refresh icon** in
  the top bar. It spins while loading.
- Also support pull-to-refresh, and refresh quietly when the app comes back to the foreground.
- Reference: `RefreshButton` and `usePullToRefresh` in `src/components/refresh.tsx`,
  `refreshOnReturn` in `src/lib/refresh.ts`.

## 6. Shared info gets a Share icon on top

- Any screen whose content is shared among participants (an event, a bill, a group) has a **share
  icon** in the top bar, next to Refresh.
- It opens the native share sheet with a short plain-text summary and one link at the end
  (see [the share how-to](how-to/share-invite-smart-link.md)).
- Reference: `shareText` in `src/lib/share.ts`, summaries in `src/lib/summary.ts`.

## 7. Every action confirms with a banner on top

- After create, edit, move, delete, join, pay, etc. show a **banner at the top** of the screen:
  - **Success:** check icon, short title, one line of detail that names *what* and *where*,
    for example "Bill saved" / "Dinner at Nobu, under Tahoe Trip".
  - **Failed:** red icon, "Couldn't save the bill" / a short reason or what to try.
- Then **point at the item**: scroll to it and briefly highlight the row that was added or changed.
- Banners disappear on their own (about 3 seconds) and never block taps.
- Never show raw error text from the server. Map it to plain words; log the details.
- Reference: `flash(title, detail, tone)` in `src/lib/flash.ts`, shown by
  `src/components/flash-toast.tsx`.

## 8. Implementation habits

- Branch + PR with tests for every change; ask Cindy before merging unless the app is handed over.
- Bump the build number with every change (several fixes can share one build).
- Database writes go through idempotent RPCs with RLS; SQL tests roll back.
- Things that change at launch (store links, "beta" wording) are switches in the database, not
  constants, so launch needs no new build. See the share how-to.

## Change log

- **December 7, 2026:** Started: look rules, ⓘ help, ⋮ card menus, collapsible sections, Refresh,
  Share, action banners, implementation habits.
