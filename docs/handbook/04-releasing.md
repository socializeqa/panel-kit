# 04 · Releasing a version

A release is a commit that carries the change, the new `package.json` version, a
`CHANGELOG.md` entry, and a git tag with the same number. Apps install the tag,
so the tag is the release. The kit ships source, so there is nothing to compile
and no `dist/` to keep in step.

## The steps

1. **Change `src/`** (or `kit.css`, `calendar.css`, `bin/`) and add or update the
   test beside it in `test/` (Vitest).
2. **A new module** is a new file in `src/`. It needs three things in the same
   change:
   - a line in `exports` in `package.json` (`"./name": "./src/name.tsx"`); a
     test fails when a file in `src/` has no entry or an entry points at nothing;
   - `"use client";` as its first line when it uses a hook or reads the browser
     (a test fails when it does not);
   - relative imports only, never `@/` (a test fails on an alias).

   A shared class string goes in `src/classes.ts`, never in a client module.
3. **Check:** `pnpm typecheck`, `pnpm test`, and `pnpm check` (the checker on the
   kit itself, `--check`; it holds no finding).
4. **Build the fixture** when the change touches what an app compiles: from
   `fixture/`, `pnpm build` then `pnpm css-proof` (below).
5. **Version:** set `version` in `package.json`. The versions are `0.1.N`, one
   step per release.
6. **Changelog:** add an entry at the top of `CHANGELOG.md`, headed by the version
   and the day. It says what was added or changed and why, and names a prop or a
   class an app may already use when the release changes one. An app's owner
   reads these entries to decide whether to move (chapter 01).
7. **Handbook:** a commit that changes product code, `kit.css` included, also
   changes `docs/handbook/`, or carries `[skip handbook]` alone on its own line
   when nothing a reader needs changed. The house commit check enforces it. A new
   module's chapter 02 entry and a changed token or rule's chapter 03 entry are
   the usual edits.
8. **Commit** with a short subject that says the change ("Add NotificationBell
   and ReplyWriter"). The version lives in the tag and `package.json`. The house
   commit rules apply: no AI trailer, no `--no-verify`, no force push.
9. **Tag** the commit `v0.1.N` and push the branch and the tag. A release waits
   for the owner's word to push, like every push.
10. **Move the apps**: each app takes the tag on its own schedule, so an old pin
    keeps working until someone bumps it.

The repository is public. No client's real name, phone number, email or password
goes into kit code, a test, a comment or the changelog, and anything copied from
an app is made generic first.

## What CI proves (`.github/workflows/ci.yml`)

On every push to `main` and every pull request, on Linux with pnpm:

1. `pnpm install --frozen-lockfile`
2. `pnpm run typecheck`: `tsc --noEmit` over `src` and `test`.
3. `pnpm run test`: the Vitest suite.
4. `node bin/panel-kit-check.mjs --check`: the kit keeps its own house rules.
5. The fixture builds (`fixture/`, `pnpm run build`): a small Next app installs
   the kit the way an app does (`"@socialize/panel-kit": "link:.."`) and must
   compile it.
6. `pnpm run css-proof` in `fixture/`: reads the stylesheet Next wrote and looks
   for classes that exist only in the kit's source, plus the tokens, keyframes
   and calendar classes the two stylesheets bring. It also fails if a marker
   appears in the fixture's own pages, since that would prove nothing about
   `@source`. This is the step that catches a broken `@source` mechanism, which
   otherwise fails without a sound.

### What the tests hold

| Test file | What it holds |
|---|---|
| `package.test.ts` | Every file in `src/` is exported under its own name; every export points at a real file; no `build`, `prepare`, `prepack`, `postinstall`, `install` or `preinstall` script; the `files` list is exactly `src`, the two stylesheets, `bin`, `README.md` and `CHANGELOG.md`; `@socialize/team-kit` is a peer; imports are relative; every hook-using module says `"use client"`; no class string is exported from a client module and `classes.ts` is not a client module |
| `stays-in-the-panel.test.ts` | The strong `ease-out`, the shadow names and the dark values stay under `.kit` |
| `brand.test.ts` | The brand arithmetic, the dark brand rule, the house defaults and the 4.5:1 word contrast |
| `checker.test.ts` | One catch and one pass for every checker rule, and the config's refusals |
| The rest | The pure logic of the calendar (ICS, layout, repeat, time), the doors (`door-server`, `staff-door`, `two-step`), `date-field`, `time-field`, `number-stepper`, `other-select`, `reorder-list`, `due`, `hiring-words`, `phone-app`, `nav-and-paging`, `translator` and `action-result` |

Components that draw are not rendered by any test; the fixture's build proves
they compile, and a person looks at them in an app.

## Rules that never bend

- **No install-time scripts.** The kit has no `build`, `prepare`, `prepack`,
  `postinstall` or `install` script and gains none. npm prepares a git
  dependency that has one by installing the kit's dev tools inside every app's
  install, which breaks the app's CI. A test holds this line.
- **Source, not a build.** The app's Next compiles the kit; the kit imports no
  app module and no database.
- **Every new file is exported.** There is no index, on purpose: it would mix
  server and browser modules.
- **One home per piece.** Before adding a component or helper, check that no app
  already holds a copy; when one does, the kit takes the best of it and the app's
  copy goes. `SEED.md` records where each piece came from.
- **The kit keeps its own rules.** A new file passes `panel-kit-check` like any
  panel's does.

This handbook describes `main` and its tags only. Branches that are not on `main`
are listed in chapter 05.
