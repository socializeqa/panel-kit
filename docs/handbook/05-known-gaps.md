# 05 · Known gaps

What is missing, inconsistent or unconfirmed in the kit. Each line says what the
code does and what is left open. A line leaves this page when it is fixed.

## Where the README and the code disagree

The code and its tests are the authority; the root README is the part that has
drifted.

- **`ease-out` is described as app-wide.** The README says `kit.css` makes
  Tailwind's `ease-out` the strong curve app-wide. The code sets
  `--ease-out` on `.kit` only, and a test holds it there, so an app's website
  keeps Tailwind's own.
- **The shadow and token names.** The README lists `--shadow-panel`, `-menu`,
  `-tile`, `-lift` and `-focus`. The utilities are `shadow-kit-*`, built from
  `--kit-shadow-*` variables. The README's token list also leaves out
  `--brand-bright-ink`, `--kit-dir` and the `--animate-*` names (chapter 03 has
  them).
- **Dark tokens.** The README tells an app to restate a token "again on `.dark`"
  and says a token set only on `:root` "wins in the dark too". The kit's dark
  values for `ink`, `quiet`, `ground`, `surface`, `surface-2`, `rail`, `on-rail`
  and the four states sit on `.kit.dark, .dark .kit`, which is more specific than
  a bare `:root` or `.dark`. From the selectors, an app's override of those
  eleven tokens in the dark must use a selector at least as specific, and an
  app's value on `:root` does not reach them in the dark. This was read from the
  CSS and not seen in a browser. Open question: correct the README's wording, or
  lower the kit's specificity.
- **`source-present` is listed among the rules.** The checker raises it as a
  finding but it is not in the rule list, so `rules: { "source-present": … }`
  throws "no rule". Open question: say so in the README or make it switchable.
- **The README's module table is behind.** Its "What's in it" table names 126 of
  the 138 modules; `check-list`, `click-row`, `door-server`, `interview-card`,
  `interview-columns`, `notification-bell`, `photo-list`, `reorder-list`,
  `reply-writer`, `socialize-mark`, `translate` and `two-step` are missing. A
  branch carries a commit titled to list every shipped module (below). The table
  and chapter 02 are also two groupings of the same list. Open question: let the
  README point at chapter 02 and drop its own table.
- **Commit subjects.** The history prefixes the version number to the subject
  ("0.1.33: …"); the house commit rule says the version lives in the tag and
  `package.json` and the subject says the change.

## Where the code falls short

- **Tailwind is not a declared peer.** The README asks for Tailwind 4.1.5 or
  later, but `peerDependencies` does not list `tailwindcss`, so a package manager
  never warns an app that lacks it or has an older one. The fixture's own
  `devDependencies` hold it.
- **`parseDialNumber` ignores the panel's countries.** The phone field and
  picker use `PanelProvider`'s `countries` when it is given. `parseDialNumber`
  (used by `PhoneValue` and the field) always splits a full number against
  team-kit's list, which is 30 countries, Gulf first, with no Romania, and finds
  a bare local number's country in that same list by the fallback code. A panel
  outside the Gulf that passes its own list gets a `null` country for any
  country team-kit lacks. Open question: let `parseDialNumber` take the list, or
  widen team-kit's.
- **Two week-start defaults.** `PanelProvider` defaults `weekStartsOn` to
  Saturday (6) and the time zone to `Asia/Qatar`. The calendar's pure helpers
  (`calendar-time`) default to Sunday (0) with a Friday and Saturday weekend and
  a +3 hour offset when called with no clock. The `Calendar` component passes the
  panel's value, so rooms agree; a direct call to a helper does not. Open
  question: which default the pure helpers should have, and where an app outside
  Doha is told to set them.
- **The checker only holds a ceiling.** `--check` fails when a count rises. A
  count that falls leaves the old ceiling in place until someone reruns
  `--baseline`, so a fix can be undone later without a failure. Open question:
  tighten the baseline automatically when a count falls.
- **No `engines` field.** Next 16 and React 19 set the floor, and CI runs a
  current Node. Open question: the lowest Node an app may run.
- **The fixture and the dev dependency pin an old team-kit.** `devDependencies`
  and `fixture/package.json` pin `@socialize/team-kit` at a version well below
  what the apps now run, while the peer range is `>=2.0.0`. Tests and the
  fixture never meet a newer team-kit. Open question: whether the kit's use of
  `team-kit/phone` and `team-kit/money` holds across the whole peer range, and
  whether the pin should follow the apps.
- **Leftover lines in `pnpm-workspace.yaml`.** A `minimumReleaseAgeExclude` list
  exists for one Next version, and the file's own comment says the lines do
  nothing once that version is old enough and can go.
- **Tag types differ.** Of the tags, 15 are lightweight and 19 are annotated.

## Apps and the checker

- **Apps pin tags well behind the latest.** The apps' `package.json` files hold
  the pins; most sit many releases back, so fixes in the changelog (a header
  menu that hangs from the strip, the translator, the language row) are not in
  those panels. This handbook keeps no pin list, since it would be stale at the
  next bump. Open question: whether a bump is scheduled per app.
- **Two apps do not run the checker.** `panel-kit-check` runs only where an app
  has a `panel-kit.config.mjs` and a script that calls it. Of the six apps, two
  have neither, so the house rules are not kept there by machine.

## Branches that are not on `main`

- **`tidy/clean-code`** (checked out in a local worktree, not on the remote): four
  commits on top of the current `main`. They merge repeated header-menu, tab and
  field code, remove an unused import and a stale pnpm exclude, list every
  shipped module in the README, and trim comments to the reason that still holds.
  Open question: merge or drop. Merging it also settles part of the module-table
  gap above, and a merge changes `src/`, so it is a release with its own
  changelog entry and handbook update.

## Unconfirmed in this read

Each of these is recorded as house experience and was not reproduced here:

- Tailwind does not rescan `node_modules` while a dev server runs, so a changed
  kit file shows only after a restart.
- A drawer's scroll boxes can take a sideways drag, and the fix is touch events
  with a non-passive `touchmove`; a Radix portal mounts its content a beat late.
- One `admin-rows` cookie serves every list, so rooms with different card heights
  repage once on a switch; the page-meta seats reach the top bar one render after
  the list.
- Kit pieces translate props and the hint's text but not a `Button`'s children.
- A plain `npm install` after editing a git tag can keep the old commit; the
  version read-back in `node_modules` is the safe step either way.

What the code does show: `DataTable` draws each row twice (a table and a stack of
cards, switched on the list's own width by CSS), so a test that counts rows
filters to the visible set; and `ChoicePills` wrap a visually hidden radio or
checkbox in a label, so a test clicks the label.

In this read the typecheck passed, all 22 test files (327 tests) passed, and
`panel-kit-check --check` on the kit itself exited 0. The fixture's build and
`css-proof` were not run here; CI runs them.
