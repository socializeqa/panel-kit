# 01 · What it is and how an app adopts it

## What the kit does and does not do

The kit is the one copy of the admin panel the house's apps moved back onto
(`SEED.md` records where each piece came from). It owns:

- the **look and behaviour**: shell, drawers, lists, fields, dialogs, toast,
  doors, calendar, hiring rooms, phone bar;
- the **house rules**: brand as an accent never a surface, no monospace, no
  all-caps, motion under 300 ms with no `ease-in`, no sparkle or robot icon for
  AI, every word colour at 4.5:1 or better, Arabic that works;
- a **checker**, `panel-kit-check`, that keeps a panel on those rules.

It does not own a database, a server action, a route or a word list. The kit
imports no app module (a test refuses any `@/` import) and nothing that talks to
a database: an app hands in rows and callbacks, and every write is a callback
returning an `ActionResult` (`{ ok: true, message? }` or `{ ok: false, error }`).
A few modules are server-side helpers an app wraps in its own `"use server"`
file (`door-server`, `two-step`). The kit never types a client's colour: the app
supplies one hex and the kit works out the rest.

Websites are out of scope. A panel sits beside a client's own site without
touching it: the strong `ease-out`, the dark values and the shadow names apply
under `.kit` only (a test holds this).

## How it ships

TypeScript and TSX **source**, with two stylesheets (`kit.css`, `calendar.css`)
and the checker (`bin/panel-kit-check.mjs`). There is no build step and no
`dist/`: the app's Next compiles the kit with the app. `package.json`'s `exports`
lists every module under its own name (`@socialize/panel-kit/drawer`) and
points straight at `src/`. There is **no index**, on purpose: one would mix
server and browser modules. Shared class strings (`fieldBox`, `buttonClass`,
`PANEL_SHELL` and the rest) come from `/classes` only, a module with no
`"use client"`; a class string exported from a client module reaches a server
component as a reference and `cn()` drops it silently.

The package ships `src`, both stylesheets, `bin`, `README.md` and
`CHANGELOG.md`. This handbook, the fixture and the tests are not part of an
install.

## What an app needs, and what fails silently without it

The setup steps are the root [README, "Adopting it"](../../README.md#adopting-it).
This list names each one and what happens when it is missing, because most
failures here are quiet.

| Step | Without it |
|---|---|
| Install the pinned tag, and `@socialize/team-kit` as the app's own direct dependency | The kit takes team-kit as a peer; pnpm refuses a git dependency of a dependency, so it cannot come in through the kit |
| The peers: `next`, `react`, `react-dom`, `lucide-react`, three Radix packages, `react-day-picker`, `clsx`, `tailwind-merge` | The build or the first render fails |
| Tailwind 4.1.5 or later | Not declared as a peer; the README states it (chapter 05) |
| `transpilePackages: ["@socialize/panel-kit"]` in `next.config` | Next will not compile the source |
| `@import "@socialize/panel-kit/kit.css"` after Tailwind (and `calendar.css` for the calendar) | No tokens, no motion |
| **`@source "<path to node_modules>/@socialize/panel-kit/src"` in the app's stylesheet** | **Nothing fails**: the build passes and every kit class is missing. The checker looks for the line, and the kit's own CI reads a built stylesheet to prove the mechanism works |
| `brandVars(hex)` on `<html style>` | The house lime stays; a bad or missing colour returns `undefined` |
| `kit` on `<html>`, or leave it off | An app that is only a panel puts it on `<html>`. An app with a website beside the panel leaves it off: the Shell, every kit popup and `DoorPage` carry the class themselves |
| The app's face in `--font-panel` (and `--font-panel-arabic`) | The system sans |
| One client module that renders `PanelProvider` > `ToastProvider` > `Shell` | `PanelProvider` carries functions and icons, which cannot cross from a server component. A move or a booking answers in a toast, so the toast needs its provider |
| `lights` on `PanelProvider` and `.dark` on `<html>` | Dark is opt-in per app; without both the panel stays light |
| `t` on `PanelProvider` and `dir="rtl"` on `<html>` | English only; every word the kit draws goes through `t`, with English as the key |

An app that restarts a dev server after changing a kit file avoids a stale
stylesheet: Tailwind does not rescan `node_modules` while the dev server runs
(from the house's notes; chapter 05).

## Pinning and updating

An app pins a tag: `"@socialize/panel-kit": "github:socializeqa/panel-kit#v0.1.NN"`.
Add it with `pnpm add github:socializeqa/panel-kit#v0.1.NN`; Elite Touch uses
`npm install github:socializeqa/panel-kit#v0.1.NN`. The repository is public, so
any machine installs it with no login. Because the kit ships source with no
build, the install is just a copy of the files at that tag.

To move an app to a newer tag:

1. Read each `CHANGELOG.md` entry between the old pin and the new one. An entry
   says what was added or changed and why; a few change a prop or a class an
   app may already use.
2. Change the pin, install, and read the installed version back from
   `node_modules/@socialize/panel-kit/package.json`.
3. Run the app's typecheck, tests and build, then `panel-kit-check --check`.
   The checker flags leftovers of the app's own old copy as the app moves.
4. Restart the dev server.
5. Look at the rooms that use what changed, in both lights and in Arabic if the
   app speaks it.

An app on an old pin keeps working and simply lacks what came after.

## The checker in one paragraph

`panel-kit-check` reads `panel-kit.config.mjs` at the app's root: what to scan,
the stylesheet to check for `@source`, which rules are on, and every exemption
with its reason. It counts findings per rule and per file against
`panel-kit.baseline.json`; a count may only fall. Chapter 03 has the rules and
the commands.
