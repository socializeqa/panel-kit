# @socialize/panel-kit

The shared admin panel pieces every Socialize panel uses. This file holds the rules Codex follows when it reviews a pull request.

## Code Review Rules

Every panel pins this kit, so a bug here reaches all of them. Flag only what would break a panel or leak data.

- This repo is public. A real person's or company's name, phone, email, key or password anywhere (code, tests, comments, changelog) is P0.
- A new file under `src/` that is not in `package.json` `exports` is P1 (apps cannot import it).
- A removed prop, export or token, or a changed prop's meaning, without a version bump is P1.
- Motion moves only `transform` and `opacity`, stays under 300ms, never uses `ease-in` or `scale(0)`, and respects reduced motion; a break is P1.
- A control that cannot be reached or used with the keyboard is P1.
