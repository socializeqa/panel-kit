# 02 · The modules

Every entry in `package.json` `exports`: 138 source modules and 2 stylesheets.
Import a module by its own name: `import { Drawer } from "@socialize/panel-kit/drawer"`.
There is no index. A test keeps this list equal to the files in `src/`.

Marks: **client** means the module starts with `"use client"` and is used from
a client component; **server-safe** means a server component may import it. The
recipes (the provider, doors, hiring, phone, calendar) are in the root
[README](../../README.md); the version each piece arrived in is in
[CHANGELOG.md](../../CHANGELOG.md).

## Stylesheets

- `kit.css`: the tokens, the strong motion curves, dark and right-to-left
  values, the door styles, base rules. Imported once after Tailwind. Chapter 03.
- `calendar.css`: the calendar's look, in Tailwind's `components` layer so a
  utility on the same element wins. Import it only in an app with a calendar.

## The shell and the provider

- `panel-provider` (client): `PanelProvider` is the one place an app hands in
  everything the kit used to import from an app: `nav`, `host`, `lists`,
  `create`, `can`, `t`, `logo`, `logoAlign`, `barLogo`, `railTop`, `user`,
  `signOut`, `tools`, `help`, `credit`, `countries`, `defaultCountry`, `flag`,
  `lights`, `paging`, `tabs`, `quick`, `install`, `timeZone`, `weekStartsOn`,
  `statuses`. Also `usePanel`, `usePanelT`, and `translator`.
- `shell` (client): the rail, the one top bar, the phone's overlay rail.
- `nav` (server-safe): `NavItem`, `NavGroup`, `isItemActive`, `roomFor` (the
  longest room that owns a path wins), `foldPath`.
- `nav-memory` (client): remembers the previous in-panel address so Back returns
  to the page as it was left. `back-door`: a Back link built on it.
- `use-panel-pathname` (client): the page the panel is on, in its short form
  when a panel moved from `/admin/...` to a host of its own.
- `page-header-context` (client): a page publishes its title, description and
  count into the top bar (`PageMeta`).
- `header-control`, `header-fold`, `collapse-button`, `new-record-button`,
  `lights-toggle`: the top bar's seats: the common control look, the `⋯` that
  unfolds into a control, the drawer's close on a full page, the + for the
  list on screen, the light/dark switch at the rail's foot.
- `number-wheel-guard`, `refresh-if-stale`: the wheel never changes a number;
  a cached page refreshes when it comes back stale.
- `notification-bell` (client): the top bar's bell: a count, the newest lines,
  Mark all as read. What is new and how it arrives is the app's. Goes in
  `PanelProvider` `tools`.
- `socialize-mark` (server-safe): the Socialize wordmark in the colour around it,
  for the "Powered by" line.
- `grain`: fine film grain for a dark door's ground.

## Doors: signing in

- `door-page`: `DoorPage`, the whole-screen sign-in with the form on glass.
- `door-forms` (client): `SignInForm`, `ForgotForm`, `MagicLinkForm`,
  `DoorSignIn`, `NewPasswordForm`, `TwoStepForm`, `TwoStepSetup`, `TwoStepOff`,
  `SignInSettings` (a person's own password, two-step and language rows),
  `LanguageChoice`.
- `door-server` (server): `door(deps)` is the server half: `signIn`,
  `forgot`, `magicLink`, `land`, `linkUrl`. The app hands in its database,
  sign-in server and mail, and wraps the actions in its own `"use server"`
  file. A wrong login and a wrong password answer the same.
- `staff-door` (server-safe): the rules for what was typed: `readLogin` (email,
  mobile, optionally username), `staffPhone`, `phoneLoginEmail`,
  `isPhoneLoginEmail`, `passwordProblem` and `PASSWORD_RULE`, `PASSWORD_DOOR`,
  `waitWords`, `loginWords`. Forms and server read the same rules.
- `two-step` (server-safe): two-step sign-in with an authenticator app:
  `twoStepOf`, `verifiedFactor`, `readCode`, `twoStepDoor`. It takes any client
  with Supabase Auth's `mfa` calls, so the kit needs no Supabase package.
- `password-input` (client): a password box with its own show/hide eye.

## Lists

- `data-table` (server-safe): `DataTable`, the one list; a server page hands it
  rows and column renderers.
- `list-config` (server-safe): what a list filters and sorts by
  (`ListConfig`), `resolveSort`, `resolvePage`, `PAGE_SIZE` (20),
  `pageHrefBuilder`.
- `list-controls` (client): the top bar's search, filter and sort, and the
  chips. `list-options-context`: filter values that live in the data.
  `filter-drawer`: the filter sheet.
- `stage-tabs` (client): one tab per stage with its count. `stage-walk`: where
  one record stands on its path, as points on a line.
- `page-size`, `page-size-server`, `rows-calibrator`: per-device rows per page.
  `RowsCalibrator` measures how many rows fit; `resolvePageFromCookie` (server),
  `resolvePageAdaptive` and `useAdaptiveRows` (browser) read it, depending on
  `PanelProvider` `paging`.
- `link-row`: the clickable record row (`RowList`, `LinkRow`). `click-row`: a
  table row that opens its record anywhere you press it.
- `row-actions`, `row-menu`, `decision-bar`, `seat-strip`: a row's View, Edit,
  Delete; the `⋯` menu; a menu row that closes the popover itself; the fused
  strip of action seats.
- `check-list`: a list to tick for an act on many records at once.
- `reorder-list`: set an order by hand: a row drags by its grip, and every row
  also has up, down and to-the-top seats for a keyboard and a phone; Save the
  order and Put it back appear once it differs. `moveItem` is the pure move.
- `photo-list`: a record's photos in site order, the first the cover, uploaded
  one by one and saved with the record.
- `empty-state`, `load-error`, `panel-loader`: no rows, a failed load with a
  retry, the one loading state.

## Records

- `drawer` (client): `Drawer` and its hooks (`useMarkDrawerDirty`,
  `useMarkDrawerClean`, `useDrawerActions`, `useDrawerDirty`, `DirtyExempt`).
  Every drawer closes with a swipe on a touch screen.
- `drawer-header`, `drawer-tabs`: the one header every record opens with; the
  record's rooms as a fused tab bar.
- `record`, `record-fields`, `record-form`, `record-editing`, `record-route`: the
  record page's furniture; titled cards (`Section`); the one save model
  (`RecordForm`); read-only until the pencil is pressed; a record as a drawer
  over its list.
- `save-button`, `delete-button`, `use-action-success`, `unsaved-guard`: Save for
  a hand-rolled form; the destructive action (`DeleteButton` sends an `after`
  field that `afterDeleteHref` reads); what a form does once a save answers ok;
  the one guard on unsaved work.
- `foot-log`, `event-trail`, `pdf-link`: the drawer foot's log grammar; a
  record's story as lines; a link to a paper that always fetches it fresh.
- `action-result` (server-safe): `ActionResult`, `afterDeleteHref(form)`,
  `insidePath(raw)` (a path inside the panel, or `null`).

## Fields and forms

- `fields` (server-safe): `Field`, `FieldGroup`, `Lbl`, `Optional`, `Input`,
  `Textarea`, `Select`, `SelectBox`, `Button`, `PillButton`, `FormError`,
  `FormSuccess`.
- `select-menu`, `other-select`, `choice-pills`, `segmented`, `switch`,
  `number-stepper`: a select that tolerates an empty value; a select with "none
  of these, I'll type it"; a short set of answers as one fused pill bar; a
  two- or three-way switch; the one on/off switch; a stepper that takes a minus
  where the figure may go below zero.
- `date-field`, `time-field`, `phone-field`: dates as ISO days; a time typed
  any way a person might (`9`, `930`, `9:30`, `1430`); the phone field and the
  country pickers (`parseDialNumber`, `PhoneValue`, `Flag`).
- `note-box`, `joined-row`, `star-rating`: a writing box with a caption; two or
  three boxes fused into one control; five stars, read-only or a radio group.
- `media-drop-zone`, `photo-field`, `file-button`: the one place photos and
  videos are added; one photo on a record; a real button for the hidden file
  box (`camera` opens the phone's camera).
- `caret-safe`, `grab-resize`: a controlled input whose caret is not yanked to
  the end; one remembered height per field.
- `hint`: the one way a form speaks to the person filling it.

## Dialogs and feedback

- `modal` (client): built on Radix Dialog: `ConfirmDialog`, `PromptDialog`,
  `PickDialog`, `Sheet`, `ConsequenceList`. A dialog built on Radix by hand
  elsewhere trips the checker.
- `toast` (client): `ToastProvider`, `useToast`.
- `help-guide` (client): `HelpGuide` is the panel's own "how to use", a section per
  room, each person seeing only what their role can do. `helpAnchor`,
  `HelpPrintSeat`. With `PanelProvider` `help` set, every room's top bar gets a
  "?" that opens its part.

## Figures

- `stat-tile`, `stat-strip`, `figure`, `meter`, `status-badge`, `icon-tile`,
  `icon-btn`: the labelled figure tile and the strip of figures; the inline
  label-over-value figure; the thin share-of-a-whole bar; the chip every badge
  builds on; the glyph square; the quiet icon-only action.

## Phone

- `phone-bar`: the phone's bottom bar (`tabs`, the + sheet, More). `install-tip`:
  the one-time "keep it on your home screen" tip. `pill-tabs`: a room's views as
  words on a soft track with a sliding pill.
- `use-drag`, `use-swipe-turn`, `gesture`, `device`: one thumb drag; swipe to turn
  a day or month; swipe arithmetic (axis lock, flick, rubber band); what kind
  of phone the panel is open on.
- `contact`, `contact-doors`, `brand-glyphs`, `initials`: a call, WhatsApp and
  email link for a person (`contactLinks`, with an optional message); the
  buttons that open them; the official brand glyphs; "Sara Haddad" to "SH".
- `reply-writer` (client): a reply to someone who wrote in, ready before it is
  sent: pick one of the panel's ready replies, change it, open WhatsApp or the
  email app with it typed, or copy it. Nothing is sent from the panel.

## Calendar

One calendar for every panel; the kit imports no database. See the README's
calendar section.
- `calendar`: `Calendar`, the room (toolbar, side, views) and its types
  (`CalendarItem`, `CalendarMove`, `CalendarPerson`, `CalendarSlot`).
- `calendar-grid`, `calendar-month`, `calendar-list`, `calendar-side`,
  `calendar-context`: the day and week time grid; the month, the year, the week
  strip and the phone month; the list view and its warning cards; search, people
  and kind toggles; what the pieces share.
- `meeting-drawer`: the form to book a meeting once or repeating, with clash
  checks; it saves through the app's `adapter`.
- `phone-feed`: a person's calendar on their phone as a private link
  (`usePhoneFeed`, `PhoneFeedButton`, `PhoneFeedDrawer`).
- Pure helpers, server-safe: `calendar-time` (the office clock, Doha's by
  default), `calendar-layout` (`placeDay`, `placeAllDay`, `warnings`, `dropAt`,
  `moveOf`), `calendar-repeat`, `calendar-views` (`readCalendarAddress`,
  `viewWindow`, `calendarHref`), `calendar-words` (the English words, routed
  through `t`), `calendar-ics` (an iCalendar file; `calendarFile`), `due` (the
  task list's groups: late, today, tomorrow, this week, later, no date).

## Hiring

The kit knows no stage, letter or score of its own: the app hands in one
`HiringWords` object. Every write is a callback. The words for the same stages
and letters live in `@socialize/team-kit/hiring`.
- `hiring-words`: the `HiringWords` type and the contract.
- `stage-chip`, `fit-chip`, `opening-chip`: the chips, server-safe, the same in a
  row and in a drawer.
- `stage-mover`: where a candidate stands and the way on (next, back, skip a
  trial, hire, let go, reopen); a hire, a let-go and a reopen ask first.
- `candidate-file`, `interview-card`: one calm column for the candidate; an
  interview booked, as the file shows it.
- `letter-composer`, `sent-letters`: write, preview and send a letter behind a
  question, with the draft kept in the tab; a sent letter with what became of it.
- `hiring-tools`: the spreadsheet seat and the bulk let-go.
- `opening-form`: an opening in a drawer, in English and Arabic and any extra
  locales.
- `candidate-columns`, `opening-columns`, `interview-columns`: a list's common
  columns for `DataTable`, server-safe.

## Helpers

- `classes` (server-safe, no `"use client"`): `fieldBox`, `buttonClass`,
  `PANEL_SHELL`, `POPOVER_SHELL`, `ROOM_COLUMN`, `CTRL_BTN`, `iconBtnClass`,
  `TAP`, `MENU_PANEL`, `MENU_ITEM`, and the rest. Every shared class string lives
  here.
- `cn` (server-safe): `cn()`, a `tailwind-merge` taught the kit's own class names.
- `brand` (server-safe): `brandVars(hex)` and the colour maths behind it
  (`parseHex`, `contrast`, `brandInk`, `brandDeep`, `brandBright`,
  `HOUSE_BRAND`).
- `translate` (server-safe): `fill`, `translator`, `Translate`, `Vars`, so a page
  rendered on the server can say the panel's words. `tx` (server-safe):
  `tx(node)` turns a string into the provider's `<Tx>` so server-rendered
  pieces translate; anything else passes through.
- `use-dismiss` (client): close a popover on an outside click or Escape.
- `format` (server-safe): `todayIso`, `formatTime`.
