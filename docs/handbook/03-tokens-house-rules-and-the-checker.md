# 03 · Tokens, house rules and the checker

The tokens and the motion live in `kit.css`; the rules live in
`bin/panel-kit-check.mjs`. This chapter names what each one holds and how an app
configures the checker. The values stay in those two files, so they are never
copied here.

## The tokens

Components never type a colour. They speak token names, and the names flip with
the lights. An app sets the values it wants after the `kit.css` import, on
`:root` for light.

| Group | Names | Notes |
|---|---|---|
| Words and ground | `ink`, `quiet`, `ground`, `surface`, `surface-2` | `quiet` is secondary words; `surface-2` is a quieter card inside a card |
| The rail | `rail`, `on-rail`, `rail-accent` | The one ink band of the panel, dark in both lights; `rail-accent` defaults to `brand-bright` |
| The brand | `brand`, `brand-ink`, `brand-deep`, `brand-bright`, `brand-soft` | `brand` fills, `brand-ink` is the words on a fill, `brand-deep` is the brand as words on a light page, `brand-bright` is the brand on the dark, `brand-soft` is a wash mixed from `brand` |
| States | `ok`, `warn`, `danger`, `info`, each with a `-soft` wash | `ok` is its own green and never the brand, so success reads the same in every panel |
| Shadows | `shadow-kit-panel`, `-menu`, `-tile`, `-lift`, `-focus` | Built from `--kit-shadow-*` variables; named `kit` so an app's own `shadow-lift` is untouched |
| Radii | `--radius-panel`, `--radius-control` | |
| Faces | `--font-panel`, `--font-panel-arabic` | An app hands in its loaded face; the Arabic one takes over under `dir="rtl"`. `--font-mono` points at the panel face, so no monospace appears |
| Curves | `--ease-drawer`, `--ease-brand`, `--ease-out` | `--ease-out` is the strong curve and is set on `.kit` only |
| Direction | `--kit-dir` | `1` left to right, `-1` right to left; every sideways move multiplies by it |
| Variants | `dark`, `fine` | `dark` matches a `.dark` ancestor or the element itself; `fine` matches a device with a mouse |

`--brand-bright-ink` is a variable the dark rule reads; it has no Tailwind
colour name. The washes are declared on `.kit` as well as `:root`, so a subtree
that stamps its own brand mixes from its own colour.

### The brand colour

`brandVars(hex)` (`/brand`) returns five inline variables to stamp on the root:
`--brand`, `--brand-ink`, `--brand-deep`, `--brand-bright` and
`--brand-bright-ink`. All of it is arithmetic on one hex, so the kit never holds
a client colour:

- `brandInk` picks the house ink or white, whichever reads better on the fill.
- `brandDeep` darkens the colour step by step until it reads at 4.5:1 on white.
- `brandBright` lightens it until it reads at 4.5:1 on the dark; a colour with no
  hue (black or grey) answers in white.

A missing or malformed hex returns `undefined`, so the house lime in `kit.css`
stays in charge. The module also exports `HOUSE_BRAND`, `parseHex`, `contrast`,
`brandInk`, `brandDeep` and `brandBright`.

### Light, dark and Arabic

- **Light is the default.** Dark is opt-in per app: `.dark` on the root plus
  `lights` on `PanelProvider`. Without the class a panel is light whatever the
  operating system says.
- **The dark values sit on `.kit.dark, .dark .kit`.** They set `ink`, `quiet`,
  `ground`, `surface`, `surface-2`, `rail`, `on-rail`, the four states and the
  dark shadows. A second rule on the same selector forces `--brand`,
  `--brand-ink` and `--brand-deep` to the bright pair with `!important`, because
  `brandVars` stamps the brand inline and only an important rule outranks that.
- **Rooms never write `dark:`.** The tokens flip on their own, and the checker
  flags any `dark:` variant in a room.
- **Arabic flips the direction.** `.kit` under `[dir="rtl"]` sets `--kit-dir` to
  `-1` and swaps the face to `--font-panel-arabic`. Drawers arrive from the
  start edge, and a switch's knob travels the right way.

### Motion

Every move is a named `--animate-*` value, so one place holds the numbers.

| Name | Time | Curve |
|---|---|---|
| `menu-in` | 160 ms | `--ease-brand` |
| `menu-out` | 120 ms | `--ease-out` |
| `dialog-in` | 200 ms | `--ease-out` |
| `drawer-in` / `drawer-out` | 280 / 200 ms | `--ease-drawer` |
| `rail-in` | 240 ms | `--ease-drawer` |
| `sheet-in` / `sheet-out` | 280 / 200 ms | `--ease-drawer` |
| `scrim-in` / `scrim-out` | 200 ms | `ease` |
| `fade-in` | 160 ms | `--ease-out` |
| `bar-rise` | 220 ms | `--ease-brand` |
| `bar-nudge` | 260 ms | `--ease-out` |

Nothing passes 300 ms, nothing eases in, and every exit eases out. The keyframes
move only transform and opacity. Drawers and sheets start from where they are on
a close, so one a thumb has half dragged carries on from there.

Under `prefers-reduced-motion: reduce` the same names are swapped on `.kit` for
fades of 160 to 200 ms with every travel removed, and `bar-nudge` becomes a
short blink of the bar (`kit-pulse`). The few moves that stay (a switch's knob,
a pressed button) carry `motion-safe:` in their own class lists, and the door's
glass card falls back to a fade. A `prefers-reduced-transparency` rule turns the
door's glass near solid.

## What keeps this honest

Two test files read `kit.css` as text (`brand.test.ts` and `stays-in-the-panel.test.ts`) and hold three things:

- Every word colour (`ink`, `quiet`, `ok`, `warn`, `danger`, `info`) reads at
  4.5:1 on both the ground and the surface, in light and in dark, and the rail's
  words read on the rail in both.
- The house defaults for the brand equal `brandVars` of the house lime, so a
  panel with no colour wears exactly that.
- The kit stays inside the panel: the strong `ease-out` is set under `.kit` and
  never in the theme, the shadows are named `shadow-kit-*`, and dark switches on
  only under `.kit.dark` and `.dark .kit`. An app's own website, shadows and dark
  theme are never touched.

## The checker

`panel-kit-check` keeps a panel on the kit and on the house rules. It reads
`.ts`, `.tsx`, `.js`, `.jsx` and `.mjs` files under the folders it is told to
scan, and skips `node_modules`, dot-folders and test files. It runs from the
app's root.

```
panel-kit-check              the report, worst files first (12 files per rule)
panel-kit-check --json       the findings as JSON
panel-kit-check --check      exit 1 when any count rises above the baseline
panel-kit-check --baseline   write the baseline from today's counts
```

The baseline (`panel-kit.baseline.json`) holds a count per rule per file. A
`--check` run fails when a file's count for a rule is above the baseline's (a
file the baseline does not name counts from zero, and a missing baseline file
means every finding is new). A count that falls does not lower the ceiling by
itself; rerunning `--baseline` takes the lower count as the new one. An app puts
`--check` in its lint script or CI.

### What each rule reads

A rule reads one of three things: a **class** string (every quoted or
backticked run, since class strings sit in `cn()` calls, constants and ternaries
as often as in `className`), the **code** with its comments blanked, or the
whole **file**. 21 rules are on by default.

| Rule | What it catches |
|---|---|
| `gradient-button` | A hand-rolled gradient button; use `Button emphasis="gradient"` or `buttonClass()` |
| `panel-shell` | A hand-rolled card shell; use `Panel` or `PANEL_SHELL` |
| `chip` | A hand-rolled chip; use `Chip` or `CHIP` |
| `icon-button` | A hand-rolled icon button (a centred square with a hover); use `IconBtn` or `iconBtnClass` |
| `field-box` | A hand-rolled field box; use `fieldBox()`, `Input` or `SelectMenu` |
| `caps` | `uppercase` (except under `first-letter:`) or tracking from 0.1em up: the panels speak sentence case |
| `half-pixel` | Type at a half pixel (`text-[12.5px]`): the scale is whole pixels |
| `brand-slab` | A full brand fill (`bg-brand`, or a `from`/`via`/`to` brand, or a brand wash at 50% or more) outside the kit's own buttons and pills: the brand is an accent, never a surface |
| `font-mono` | `font-mono`, `monospace`, `ui-monospace`, Courier or Geist Mono in code |
| `motion` | `transition-all`, `ease-in`, `scale-0`, `animate-bounce`, `animate-ping`; a transition on a layout property; a duration over 300 ms; a colour fade over 150 ms; hover motion (translate, scale or rotate) without the `fine:` variant |
| `dark-in-rooms` | Any `dark:` variant |
| `typed-colour` | A hex colour or an `rgb`, `hsl` or `oklch` function in code |
| `browser-dialog` | `alert()`, `confirm()` or `prompt()`; use the toast, the gate or the form's own line |
| `ai-icons` | A sparkle, wand or bot glyph imported from `lucide-react`: an AI feature wears its room's icon |
| `local-kit-import` | An import from the app's old copy of the kit (the `legacyKit` prefixes) |
| `table-fills-screen` | A `<DataTable` without `fill`, or in a file with no measured page size (`resolvePageAdaptive`, `resolvePageFromCookie` or `useAdaptiveRows`). Both halves are needed, or a list scrolls or leaves a blank band |
| `raw-table` | A `<table` drawn by hand; use `DataTable` |
| `native-date` | `type="date"`, `"datetime-local"` or `"month"`; use `DateField` |
| `native-check` | A bare `type="checkbox"`; use `Switch` or `ChoicePills` |
| `hand-drawer` | An import of `@radix-ui/react-dialog`; use `Drawer`, `ConfirmDialog`, `PromptDialog` or `PickDialog` |
| `client-exports-class` | A class string exported from a `"use client"` module: it reaches a server component as a reference and `cn()` drops it |

Five more rules are **off by default** because they name an app's own homes. An
app turns on the ones it has with `rules: { id: true }`.

| Rule | What it catches |
|---|---|
| `date-format` | `toLocaleDateString`, `toLocaleTimeString`, `new Intl.DateTimeFormat`: use the app's one date home |
| `date-math` | Days or months counted by hand (`setDate`, `setMonth`, `86400000`, `Date.UTC`) |
| `money-format` | Money formatted by hand (`` `QAR ${ ``, `minimumFractionDigits`, `.toFixed(2)` on an amount-like name); use `formatQAR` from `@socialize/team-kit/money` |
| `helper-copy` | A private function or constant named like a team-kit helper (`formatQAR`, `round2`, `qarInWords`, `lineTotal`, `whatsappLink`) |
| `raw-write` | A database write (`.update`, `.insert`, `.upsert`, `.delete` after `.from("table")`) with no `.select()` to read the row back |

`source-present` is not a rule an app can switch: it is a finding the checker
raises when the stylesheet named by `css` does not import `kit.css` or does not
point `@source` at the kit. A stylesheet that does not exist is reported the
same way.

### The config

`panel-kit.config.mjs` at the app's root default-exports an object. A missing
file gives the defaults. The root [README, "The checker"](../../README.md#10-the-checker)
has a worked example.

| Key | What it holds |
|---|---|
| `scan` | Folders or files to read, from the root (default `["src"]`) |
| `css` | The stylesheet to check for `kit.css` and `@source` (default `src/app/globals.css`); `null` skips the check |
| `legacyKit` | Import prefixes of the app's old kit copy, for `local-kit-import` |
| `rules` | `{ ruleId: true or false }` over the defaults above |
| `homes` | `{ ruleId: [paths] }`: where a shape may live (its own definition). Each path is exempt for that rule with the reason "its home" |
| `exempt` | `[{ match, rules, why }]`: a path (a string names a file or a folder) or a RegExp on the path, the rules it is exempt from, and the reason |
| `baseline` | Where the counts are kept (default `panel-kit.baseline.json`) |
| `custom` | The app's own rules, `[{ id, what, test }]`, each a global regex read over the code |

The checker refuses a config instead of guessing: an unknown rule id in `rules`,
`homes` or `exempt`, an exemption with no `why`, or a custom rule without its
own id, a `what`, or a `/g` regex all throw.

### Exempting one line

A line that cannot come from the kit says so on itself or in the comment block
directly above it:

```
// style-guard-ignore: a printed sheet stays light on paper
```

The reason after the colon is required (an empty one does not count). A finding
is attributed to the line where the match starts, and the ignore is found by
walking up through unbroken comment lines. The marker stays greppable, so each
one is a standing decision.

### The kit runs it on itself

`panel-kit.config.mjs` in this repo scans `src`, sets `css: null` (the kit has no
stylesheet of its own to point `@source`), and names the home of each shape:
`src/classes.ts` for the five hand-rolled shapes, `src/data-table.tsx` for
`raw-table`, `src/drawer.tsx` and `src/modal.tsx` for `hand-drawer`, and five
files for the full brand fills (`classes.ts`, `switch.tsx`, `date-field.tsx`,
`new-record-button.tsx`, `phone-bar.tsx`). One exemption lets `src/brand.ts`
type its colours, since the brand arithmetic reads them. CI runs
`node bin/panel-kit-check.mjs --check` with no baseline file, so the kit may
hold no finding at all. `test/checker.test.ts` gives each rule one break it must
catch and one line it must leave alone, so a rule that stops catching fails the
tests instead of reporting green.
