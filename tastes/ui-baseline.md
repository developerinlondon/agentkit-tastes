---
name: ui-baseline
scope: external
category: ui
strength: require
provenance: 2026-12-17 · the same gaps (no inline edit, no delete, no empty state, no sign-out on mobile) recurred in every new surface
---

Every app UI meets this baseline before it is called done. Pair it with `ui-foundation`, which
covers how the UI is built.

- **Inline edit:** any field the user may change is click-to-edit. Enter saves, Esc cancels, the
  save is optimistic with rollback, the field is plain text without permission, and the change is
  recorded in history.
- **Whole rows and cards are the link target:** inner buttons keep their own action; links are real
  hrefs (ctrl-click opens a new tab); hover and focus states are visible.
- **Breadcrumbs:** one shared component; every crumb but the last is a link; the last carries
  `aria-current`.
- **Account menu with Sign out:** reachable with the sidebar folded and on mobile.
- **Avatars:** every person and agent has one, from the upstream source of truth, with an initials or
  identicon fallback, and it can be updated.
- **Delete/remove:** everything the user can create can be removed. Destructive actions are
  confirmed, big ones have a restore window, all are audited.
- **States and access:** empty, loading and error states; keyboard navigation; light and dark;
  usable at 390px wide.
- **Done means clicked through in a real browser**, not only unit tests.

Why: these gaps are cheap to build in at the start and expensive to retrofit.

Re-read before starting and before finishing app UI work (not static doc pages); state in the
hand-off which items were verified in the browser.
