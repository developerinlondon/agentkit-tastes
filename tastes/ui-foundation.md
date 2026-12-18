---
name: ui-foundation
scope: external
category: ui
strength: require
provenance: 2026-12-18 · one console had grown four separate palettes, and every pane hand-wrote its own empty and error markup
---

Build every app UI as one system, enforced by tooling rather than by review. `ui-baseline` says
what a screen offers; this says how it is put together. Applies to web and to native/Expo apps.

- **One token file.** Every colour, text size, radius, spacing step, control height and animation
  duration is declared once. Themes change values, never declare tokens. No screen has its own
  palette.
- **No literals outside the token file**, checked by a lint in CI (colours, sizes, radii, durations,
  raw controls where a shared one exists). The exception budget is zero; a new exception carries
  its reason in the change.
- **Few primitives, one meaning each.** One primary action per context; destructive styling only
  for destructive work; icon-only buttons always have an accessible label; badges are never
  clickable; a switch applies at once, a checkbox waits for submit; a confirm dialog only for
  irreversible actions, a timed undo for reversible ones. A form field always wires label, hint and
  error to its input.
- **Pick controls from one table** kept with the primitives. Do not improvise a pattern for a
  solved need.
- **One shared component per non-success state**, never a local copy: whole-screen load failure
  (cause, error code, retry); part-of-screen failure (one retry line, the rest stays); offline or
  stale (status line, saved copy stays); action failed (cause, copyable code); form error (under the
  field, draft kept); not available (names the real cause); confirm; not sent (retry and edit on the
  item). Success shows the changed result, not a toast.
- **Reuse order:** project component, then the shared library, then a new primitive. A departure
  says what the preferred layer could not do and how accessibility and theming still hold.
- **Native apps keep platform chrome native** (stacks, headers, tabs, search, pickers, sheets);
  product content comes from the shared layer. Unbounded lists are virtualised.
- **Motion and input:** animations under 300 ms and off under reduced motion; hover styles only for
  fine pointers; a visible focus ring everywhere.
- **Accessibility is a failing test** (axe or equivalent over each screen state in CI), not a review
  comment.
- **Check each component in every state it has** (default, hover, focus-visible, active, disabled,
  loading, empty, error) plus a keyboard pass, in light and dark.
- **Confirm the installed version's API** of a UI library before using it.

Why: consistency that depends on reviewers drifts; consistency enforced by tokens, a lint and shared
state components does not, and it costs little when it exists before the screens do.

Not implied: a framework. Every item works in plain HTML/JS. When a project lacks the token file,
the lint or the shared states, building them is the first slice of its UI work.

Re-read with `ui-baseline` before starting and before finishing app UI work (not static doc
pages).
