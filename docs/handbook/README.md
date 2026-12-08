# @socialize/panel-kit, explained

A handbook for the people who change the kit and the people who build a panel
on it. The kit is the admin panel every Socialize app shares: the shell (the
rail and the top bar), drawers, lists, fields, dialogs and the toast, the sign-in
doors, the calendar, the hiring rooms, the phone layout, the colour tokens and
motion, and `panel-kit-check`, the checker that keeps a panel on the house
rules. It ships as TypeScript and CSS source; the app's own Next compiles it.

Panels share how they work, not their colours or fonts. The kit brings shapes,
behaviour, motion and words; each app brings its brand colour, palette and face.

Read chapter 01 once. After that, each chapter stands alone.

| Chapter | What it answers |
|---|---|
| [01 · What it is and how an app adopts it](01-what-it-is-and-how-an-app-adopts-it.md) | What the kit will and will not do, the setup an app needs and what silently fails without it, pinning and updating |
| [02 · The modules](02-the-modules.md) | Every module an app can import, grouped, one line each |
| [03 · Tokens, house rules and the checker](03-tokens-house-rules-and-the-checker.md) | The colour and motion contract, what the checker enforces and how an app configures it |
| [04 · Releasing a version](04-releasing.md) | Adding a module, the changelog entry, the tag, and what the kit's own tests and CI prove |
| [05 · Known gaps](05-known-gaps.md) | What is missing, inconsistent or unconfirmed |

## Who uses it

The panels and staff apps the house builds for clients and for itself: the
Socialize panel (its calendar and hiring rooms), Elite Touch, Señorritas, X
Capital, Inception Elite and Lucce. Websites stay custom and do not use it.
Each app pins a tag in its own `package.json`, and an app runs the checker when
it has a `panel-kit.config.mjs` and a `panel-kit-check` script. This handbook
keeps no list of pins: a pin changes with every bump, and the apps' files are
the one home for it.

## Where each fact lives

| Fact | Its one home |
|---|---|
| Full setup, the `PanelProvider` walk-through, the door, hiring, phone and calendar recipes | [`README.md`](../../README.md) at the repo root; this handbook links to its sections |
| What each version added | [`CHANGELOG.md`](../../CHANGELOG.md), one entry per tag |
| Where each file came from and what changed on purpose | [`SEED.md`](../../SEED.md) |
| Which modules exist | `exports` in `package.json` (a test holds it to `src/`) |
| The tokens | `kit.css` |
| The checker's rules | `bin/panel-kit-check.mjs` |

When the code and this handbook disagree, one of them is a bug. Fix whichever
is wrong the same day.
