# agentkit-tastes

A published set of **tastes** — one small markdown file per convention, telling every harness how
work should be done. Nothing here is specific to one team, one business or one stack: each file
states a stance a stranger could adopt verbatim.

A taste is a preference, not a rule an engine enforces for you. It carries the preference, the
reason it holds, and what to do at the moment it matters — so an agent reading it can tell a
genuine exception from a violation.

## What's in the set

| Taste                             | Strength  | About                                                                  |
| --------------------------------- | --------- | ---------------------------------------------------------------------- |
| `architecture-is-the-owners-call` | `require` | Execution is autonomous; direction is not                              |
| `diagrams-over-prose`             | `prefer`  | Lead with a diagram, and match its format to the surface               |
| `no-stopgaps`                     | `require` | Build the correct architecture first; never half a feature             |
| `prove-tests-can-fail`            | `require` | Mutate the code and confirm the new test dies                          |
| `release-tier`                    | `prefer`  | Patch releases by default; the tier is the owner's call                |
| `review-gates-the-merge`          | `require` | The review returns before the merge, never alongside it                |
| `suspect-the-instrument`          | `require` | A suspiciously clean probe is broken more often than the code is right |
| `terse-merge-requests`            | `prefer`  | Short, point-form descriptions, commits and changelog entries          |
| `ui-baseline`                     | `require` | What every app screen offers before it is called done                  |
| `ui-foundation`                   | `require` | One token file, a literal lint, shared states, a11y as a failing test  |

## Subscribing

Declare the set in your repository's `.agentkit/config.yaml`, then sync:

```yaml
taste:
  sources:
    - repo: git@github.com:developerinlondon/agentkit-tastes.git
      ref: main # pin a tag once you have one
      path: tastes/
      mode: vendored
```

```sh
bun ~/.agentkit/skills/taste/scripts/sync.ts .
```

Sync lints the set before copying anything, snapshots the taste files into
`.agentkit/tastes-vendor/agentkit-tastes/`, and writes `.agentkit/tastes.lock` pinning the commit
whose contents you reviewed. Land it as an ordinary merge request: **the diff is the exact text
your agents will start reading**, so approving a version number instead of the words approves
nothing.

Sources are ordered and a later one wins, so a private set declared after this one overrides any
name it also defines. That is the intended way to keep a generic default here and a stricter
house rule there.

## Vendored, not edited

The snapshot under `.agentkit/tastes-vendor/` is regenerated wholesale by the next sync — an edit
there disappears silently. To change what this set says, change it here. To deviate in one
repository, write a project taste of the same `name` under `.agentkit/tastes/`: it wins outright
and shows up in that repository's own diff.

## Contributing

One file per taste, kebab-case and unnumbered, with the `name` matching the filename stem. The
frontmatter contract and a worked example live in the taste skill's `references/format.md`.
Validate before opening a pull request:

```sh
bun ~/.agentkit/skills/taste/scripts/lint.ts tastes
```
