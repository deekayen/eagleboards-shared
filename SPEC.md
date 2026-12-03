# Eagle Boards: shared specification

What every version of Eagle Boards must agree on, what each may do its own
way, and what is still undecided. There are three versions:

| Version | Repository | Operator screen | Check-in server |
|---|---|---|---|
| Java | [`eagleboards-java`](https://github.com/deekayen/eagleboards-java) | Browser pages served by the jar | Jetty |
| Windows | [`eagleboards-windows`](https://github.com/deekayen/eagleboards-windows) | WPF app (Fluent) | Kestrel |
| Mac | [`eagleboards-macos`](https://github.com/deekayen/eagleboards-macos) | SwiftUI app | Hummingbird |

All three serve the same check-in website to the tablets at the door, and all
three read and write the same data files, so an event can move from one to
another mid-event.

## How to change this

1. **Change this file first.** If a version needs to behave differently from
   what is written here, open an issue in this repository, settle it, and
   update the spec. Then implement it in each version.
2. **One parent issue here, one sub-issue per version** that has to do work.
   The parent closes when every sub-issue has.
3. **Platform repos do not decide shared behavior on their own.** An agent
   working in one version reads this file before changing the operator
   screen, the check-in pages, the board rules, or the data files.

Numbered items (`D-`, `P-`, `O-`) are stable, so issues and commits can cite
them.

---

## Decided: every version does this

### Data and rules (the contract)

- **D-1 Data files.** The CSV and `config.properties` formats are the contract
  between versions: no quoting, `,` stored as `~` and a newline as `+` in
  values, `yyyy-MM-dd_HH:mm±hhmm` times, column orders as the Java records
  define them. Every version shows values unescaped (`~` back to `,`).
  A format change needs a parent issue here.
- **D-2 Endpoints.** The Java server's endpoints and wire formats are frozen;
  the check-in pages and `test-board-event.sh` depend on them. A new
  endpoint gets a case in the event test, and that case is copied into
  every version's test suite.
- **D-3 Board lifecycle.** Registered → Seated → InProgress → Completed, or
  Registered → Postponed. Seat convenes the board (the youth waits outside);
  Start Review brings the youth in; only then may it be completed. Results
  are Approved, Adjourned, NotApproved. Postponed is a status, never a result.
- **D-4 Composition.** Board of review 3–6 (4–6 confirms), project review
  2–6; the chair is qualified as Chair for that board type and sits on the
  board; no adult on two boards, gone home (`Room = N/A`), or Unavailable for
  that type; same-unit adults warn with an override down to the national
  floor of one member from outside the unit. Every absolute rule is refused
  by the server, not only by the screen.
- **D-5 Auto-select.** The proposed board weighs the whole waiting line, with
  the tie-breaks in the order the Java `proposeBoard` documents. Same
  algorithm, same test cases in all three: the cases for the D-4 rules,
  auto-select, and fill the rest (D-12) are data in [`cases/`](cases/), and
  every version runs every one of them through its own code, from a copy
  pinned by `test-cases.lock` (see [`cases/README.md`](cases/README.md)). A
  case is added there, never only in one version.
- **D-6 Branding** is district-neutral. No district or council name anywhere.
- **D-7 No birthdate.** Nothing uses a youth's date of birth, so no version
  asks for it, stores it, shows it, pre-fills it, or exports it. The `DOB`
  column stays in the youth CSV so files still move between versions and
  older builds (D-1), but it is written empty. `/register-youth` still
  accepts a `DOB` field from an older cached page and discards it (D-2).
- **D-8 No youth phone number.** Nothing uses a youth's phone number either:
  no rule, screen, or step reads it; it is only asked for, imported from a
  pre-registration, pre-filled, shown, and exported. So no version asks for
  it, imports it, pre-fills it, shows it, or exports it. The `Phone` column
  stays in the youth CSV (D-1), written empty for a new youth.
  `/register-youth` still accepts a `Phone` field from an older cached page
  and discards it (D-2). A number already on file is left alone, as O-5 left
  birthdates: never blanked or purged, carried through a rewrite and a
  repeat sign-in unchanged, and never shown, pre-filled, or exported.
  Adults' phone numbers are not affected.
- **D-9 A new install starts an empty adult history.** A new install has no
  `Master_AdultHistory.csv`, and no release ships one (it would hold
  participant data). When the adult history a version is told to use (its
  default, or the file named with `-a`) does not exist, the version creates
  it, holding only the header row, and says so, naming the full path, instead
  of refusing to start. Where the operator types or picks that path
  (Windows' startup window), the version may ask first, so a mistyped path is
  not taken for a new history. The event's files in the dated folder are
  created as before. A start from the command line that fails for any
  reason ends with a non-zero exit code, and leaves no window up that
  suggests the server is running.
- **D-19 No color settings.** The twelve status-color keys
  (`RegisteredColor` through `PostponedHiColor`) are retired from
  `config.properties`. No version lists them as columns, defaults them,
  writes them, or offers them as a setting; the D-13 palette is the only
  status coloring. A file that still has them loads, because every version
  reads only the keys it knows, and the next save leaves them out. An older
  build that still colors rows by them draws those rows uncolored. The Java
  parity check still hands the original 2019 binary a config with the color
  columns, because that binary needs them.
- **D-25 An imported phone number is written one way.** Written 2026-11-05,
  after Java and Windows were found to garble a number typed with a country
  code or with seven digits; the Mac already wrote it this way. A phone number
  imported from a pre-registration (the SignUpGenius sign-up in all three
  versions, and the district website's sheet in Java and Windows) is read as
  the digits 0 to 9 in what was typed, and nothing else decides the shape:
  - Ten digits are written `555-123-4567`.
  - Eleven digits starting with 1 lose the 1, a country code, and are then
    written as ten: `+1 (555) 222-0007` is `555-222-0007`.
  - Seven digits are a local number, written `222-0005`.
  - Any other count is kept as typed, with the blanks around it removed. That
    covers a number with an extension (`555-123-4567 x12`), one with too few
    digits, and text such as "ask my mom". A guess at where its dashes go only
    garbles it.
  - Only an import does this. The sign-in form and the tables keep what the
    person types. A youth's number is not imported at all (D-8).
  - Each version tests the same shapes: Java's `scripts/test-data-quirks.java`
    and section 30 of its event test, Windows' `BoardServiceTests`, and the
    Mac's `phonesAreFormattedFromTheirDigits`.

### Operator screen

- **D-10 Layout.** The selected youth's board is built in a details pane
  (inspector) beside the queue: the room, the members with the chair marked,
  the rules checked as members are added, and the free adults to add from.
  The operator is never asked to tick adults in a separate grid.
- **D-11 One status-driven primary action.** The details pane's primary
  action follows the youth's status: Seat board, then Start review, then
  Complete. The label names the step; the keyboard shortcut is the same for
  all three steps (see P-3).
- **D-12 Pick by hand, or let the app fill in.** The operator can remove and
  add members freely, then have the app complete the board around the
  people they chose. *Amended 2026-09-30 by the owner:* a board the app
  proposed, and the operator hasn't changed, follows the event. It is
  proposed again whenever what it is made from changes: an adult signs in,
  goes home or comes back, or leaves a board; a room is added or freed; a
  youth signs in, is seated, or finishes. Opening another youth proposes for
  that youth. Once the operator removes, adds, fills, or changes the chair,
  the board is theirs, kept until Start over or Seat board. *Amended
  2026-11-08 by the owner:* the board the operator changed belongs to its
  youth. Opening another youth shows that youth's own board, proposed
  afresh unless the operator changed that one too, with nothing the operator
  changed on the first youth's board applied to it. Coming back to the first
  youth shows the board as the operator left it. An adult on one youth's kept
  board can still be proposed for another youth, as on the Mac. Either way an
  adult who signs in is among the free adults at once (D-15). At the
  2026-09-30 event a board proposed before the adults arrived stayed a board
  of one, with Seat blocked, until Start over.
- **D-13 Status is text plus an icon, in one palette.** Every status pill and
  room timer shows a word or a number with an icon, so color is never the
  only cue. All three versions color them alike, from the
  [status palette](#status-palette-d-13) below, in light and dark. The
  palette is measured by `scripts/check-palette.js`: every text pair meets
  WCAG 2.2 AA, and the pills and timers that sit side by side stay apart for
  red-green and blue-yellow color blindness. Platform status colors can't
  promise that: Windows' own caution and critical colors turn the same olive
  for deuteranopia, the most common kind. In a high-contrast mode (a Windows
  contrast theme, CSS `forced-colors`) the pills and timers take the system's
  colors with a border, and Overdue the system highlight; the Mac's Increase
  Contrast keeps the palette and adds the border. Nothing about status color
  is configurable (D-19).
- **D-14 No self-dismissing messages.** A problem stays on screen until it is
  fixed or dismissed, next to what it is about. Success needs no message when
  the screen already shows the result.
- **D-15 Nothing polls.** A change at the door appears at once; timers tick on
  the minute. Room timers run on minutes since the last status change, so the
  convening and the interview are timed separately.
- **D-16 Follows the system appearance**: light/dark, accent color, and the
  system font. Three things keep fixed colors instead of the accent: the
  check-in pages (D-18), the status palette (D-13), and the Wood Badge mark
  (D-20).
- **D-17 A Donate link in the main window.** One Donate link, with a heart,
  sits in the main window's frame, outside the working area: in the menu
  bar's Help menu on Windows and the Mac (Help › Donate…), and in the app bar
  of every Java operator page. It opens the list of ways to support the
  project (the links in `.github/FUNDING.yml`): the Support card in Settings
  on Windows and Java, a Donate window of its own on the Mac. It never goes
  on the check-in pages or inside the queue, the rooms, or the details pane,
  and it never becomes a prompt, badge, or reminder that interrupts the
  operator. The list shows a QR code for
  Venmo, so a phone can pay straight from the screen:
  `https://venmo.com/u/drdnorman?txn=pay&note=Eagle%20Boards` (Pay, with the
  note filled in), dark on white in both appearances.
- **D-20 Marks beside an adult's name.** Wherever the operator screen lists
  adults by name (the details pane's members and free adults, seating a
  board, changing a seated board's members, and the Adults page on Windows
  and the Mac), up to two marks follow the name. Each is an icon, with its
  meaning in a tooltip and said to a screen reader:
  - **Wood Badge**, for an adult counting today toward a Wood Badge ticket
    item (`WoodBadge` is `Y`): the pentagon in
    [`artwork/wood-badge.svg`](artwork/wood-badge.svg), the Mac's drawing,
    at text size and in its fixed colors in both appearances. Tooltip:
    *Counting today toward a Wood Badge ticket item*; a screen reader says
    *Wood Badge*. It replaces the words "Wood Badge" in Java's adult lines
    and the ✓ in Windows' Wood Badge column (the column stays, holding the
    mark, so Adults still sorts on it).
  - **Same unit**, for an adult in the selected youth's unit (the D-4
    warning): the platform's warning triangle in its caution color. Tooltip:
    *Same unit as* the youth's name; a screen reader says *Same unit*. A
    version that also says "same unit" in the adult's line may keep the
    words.

  Where Wood Badge is edited in a table (Adults on Windows and the Mac,
  Java's admin page), it is a Yes/No choice while the cell is being changed;
  a table the operator reads shows the mark.
- **D-21 Find a person's room.** Decided 2026-09-27 by the owner. The
  question the find answers is "which room is this person in?", for a youth
  or an adult alike, so it belongs to the rooms, not the youth list. Typing
  part of a name narrows the room cards to the rooms holding a match (the
  youth, or a member of the board), and to a room by that name. Anyone it
  matches who is in no room is said in words beside it: *is waiting*,
  *isn't on a board*, *has gone home*, *has finished*, *was postponed*; and
  if it matches no one, *No one by that name has signed in.* Clearing it
  shows every room again. The youth list has no find of its own (O-3): it is
  stacked by group and short enough to read.
  - Windows and Java: a *Find a person* box under the Rooms heading. Enter
    opens the first room found (or the youth found, if in no room); Esc
    clears; Ctrl+F goes to it.
  - Mac: the toolbar's search field, which already narrows the rooms by a
    youth's or a member's name, says where a match in no room is.
- **D-22 Approved proposals from earlier events.** Asked for by the owner
  2026-09-27. A youth sometimes comes to a board of review without the
  signed page of their project proposal, so the operator can look up whose
  proposal was approved at any earlier event, when, and by whom.
  - What it reads: every dated folder (`YYYY-MM-DD`) beside the event's own
    in the data folder that is dated before the event's date, however long
    ago: a project can take more than a year between its proposal and the
    board of review. The event's date is its folder's name, or today if the
    folder isn't named by a date. From each, the `scouts.csv` rows whose
    `BoardType` is `Project` and `Result` is `Approved`. They are read each
    time the page is shown; nothing polls (D-15), since an earlier event
    doesn't change during this one. Nothing in an earlier folder is written.
  - What it shows: one row per approval, with the youth's name, their unit,
    the date of the event that approved it, the chair, the other members,
    and the notes, sorted by last name, with Find over the name and unit.
    Nothing else from the row, so never a birthdate, phone number, or email
    (D-7, D-8). A line above the list says how many earlier events were
    read, and from which date to which; with none, it says *No earlier
    events in this data folder.* A folder that can't be
    read is named there and stays (D-14), and the others are still listed.
  - Read only: no cell is edited, and there is no Export or Delete. A
    mistake is corrected in the earlier event itself.
  - Windows and the Mac: a page on the View menu, after Rooms: *Approved
    proposals* (the Mac's *Approved Proposals*, P-2), Ctrl+8 and ⌘8 (P-6).
  - Java: an *Approved proposals* tab on the admin page, filled from a new
    endpoint, `/approved-proposals-cells`, which answers as `/youth-cells`
    does with only the columns above, the event's date as `Event`: Event,
    Last, First, UnitType, Unit, BoardChair, BoardMembers, and Notes, as the
    file holds them (the page leaves the chair out of the other members).
    Its `<rows>` element also carries `read` (how many earlier events were
    read), `from` and `to` (their first and last dates, when any), and
    `unreadable` (the folders that couldn't be read, `|`-separated), which
    the tab's line above the list is made from. A dated folder with no
    `scouts.csv` held no event and isn't counted. Windows serves the same
    endpoint, so the event test's section 28 runs on both. A new
    section of the event test covers it, copied to Windows and mirrored in
    the Mac's `BoardEventTests` (D-2).
- **D-23 The adult who introduces the youth.** Decided 2026-09-30 by the
  owner. At a board of review an adult who knows the youth introduces them
  to the board: usually their Scoutmaster, or another leader standing in
  when the Scoutmaster can't come. That is the adult linked to a youth,
  whether they checked the youth at sign-in or the operator linked them
  from the details pane. The data is unchanged: the adult's `Supporting`
  column (D-1) and form field (D-2).
  - Wording: the link means *introduces them*, not anyone who came with
    the youth. The adult form (D-18) asks only the adult who will introduce
    a youth to check them, and asks parents to leave it blank unless they
    are also the youth's Scoutmaster: a parent who links themselves is
    fetched for nothing, and auto-select keeps them off other boards (D-5).
    The operator's screens say *introduces them* wherever the link is shown
    or made. *Amended 2026-10-24 by the owner:* the adult form's list is
    headed *Introducing a youth*, and its hint begins by saying it is
    optional: with "(optional)" in the heading it wrapped onto a second line
    at the 1180 px tablet width and broke the box's border. Not "here to
    support" or "came to support", which read as anyone who came with them.
    *Amended 2026-10-25 by the owner:* only a youth here for an Eagle board
    of review is offered. A project proposal has no introduction (below),
    and the form's list included its youth. `/api/scout-choices` leaves out
    every youth whose board type is Project, whether they signed in or only
    RSVP'd (the sign-in's record still wins over the RSVP with the same ID,
    so a youth who signs in for a different review than they were sent is
    listed by the one they chose). The form's hint says the list is for an
    Eagle board of review.
  - Start review on a board of review (`Final`) reminds the operator,
    before the youth is brought in, to fetch the adult who introduces them,
    and says where each is: the main room, the board in room *n*, or gone
    home. With no one linked, it says so and names the youth's leader if
    they have signed in (as the details pane finds them), never a parent.
    The review starts from the reminder, or the operator goes back. A
    project review has no introduction, so its Start review names no one to
    fetch. Windows had this reminder and lost it in its Fluent redesign; the
    2026-09-30 event went without it.
- **D-24 A proposed board only takes a room of its own type.** Decided
  2026-11-02 by the owner, after the 2026-10-27 event, where a youth here
  for a project proposal was proposed a room set up for final boards.
  Auto-select (D-5, D-12) proposes only a free room whose board type is the
  youth's: a project review is never proposed a final board's room, nor the
  reverse.
  - With no such room free, no room is proposed. Seat is blocked (*No
    room*, *Choose a free room*) until the operator makes one: they switch
    a room's type (*Switch room type*, which leaves a board already in it
    alone) or choose another room by hand. A room the operator chooses is
    theirs: it is kept while it is free, and a room of the other type still
    only warns (*Room type*), with *Seat anyway*, as before.
  - A room the app proposed, not the operator, follows the event as the
    proposed board does (D-12): switching it to the other type, or seating
    another youth in it, withdraws it, and the proposal is made again, so a
    room switched to the youth's type is proposed at once.
  - The rooms are not part of the shared cases in [`cases/`](cases/) (their
    README says why), so this is a rule of each version's operator screen,
    and is tested there: Windows' `EagleBoards.UiTests`, Java's
    `scripts/test-board-builder.js`, and the Mac's tests of `BoardDrafts`.

#### Status palette (D-13)

The hues are Monokai Pro's: its yellow, cyan, purple, orange, and pink-red,
deepened for light mode until the text on each tint passes AA. Green is left
out on purpose. For red-green color blindness it is the color that yellow and
orange also become, so a green Completed pill looked like the yellow Seated
one. Completed is purple instead, the way GitHub marks merged work done, and
it keeps its check mark.

A status pill is its `-fg` color (the word and the icon) on its `-bg` tint.

| Status (stored) | Pill says | Colors |
|---|---|---|
| Registered, Verified | Waiting | `neutral` |
| Seated | Seated | `seated` |
| InProgress | In review | `review` |
| Completed | Completed | `completed` |
| Postponed | Postponed | `neutral` |

Each status keeps its own icon shape (the platform's own icon set, one
distinct shape per status); only the colors are shared.

A room timer is the minutes since the board's last step, with a clock that
changes with its state. The three clocks differ in outline, so the state
reads without color. The tooltip and the screen reader say *running long* or
*overdue* in words.

| Timer state | When | Clock | Colors |
|---|---|---|---|
| On time | Before the yellow time; convening, before `ConveneRedMins` | ⏱ stopwatch | The platform's secondary text, no fill |
| Running long | In review, past the yellow time | ⏲ timer clock | `long` tint |
| Overdue | Past the red time; convening, past `ConveneRedMins` | ⏰ alarm clock | `overdue`, a solid fill |

The clocks are each platform's own drawing of those three: SF Symbols
`stopwatch`, `timer`, and `alarm` on the Mac; the monochrome Segoe UI Symbol
glyphs U+23F1, U+23F2, and U+23F0 on Windows (present on Windows 10 and 11;
Segoe Fluent Icons has no timer or alarm clock); matching inline SVGs in the
Java pages. Never the color emoji, which would ignore the palette.

`scripts/check-palette.js` reads this table; `scripts/check-drift.sh` checks
that each version's palette file still holds every value.

| Token | Used for | Light | Dark |
|---|---|---|---|
| `neutral-bg` | Waiting and Postponed pill | `#dddddd` | `#565457` |
| `neutral-fg` | Its word and icon | `#5b5a5b` | `#d4d3d3` |
| `seated-bg` | Seated pill (yellow) | `#f3dfc4` | `#685b3e` |
| `seated-fg` | Its word and icon | `#875107` | `#ffdd78` |
| `review-bg` | In review pill (cyan) | `#c9e3ea` | `#425c62` |
| `review-fg` | Its word and icon | `#146377` | `#9ae5ee` |
| `completed-bg` | Completed pill (purple) | `#ddd7ef` | `#504a65` |
| `completed-fg` | Its word and icon | `#5e4aa0` | `#cbc2f7` |
| `long-bg` | Running long timer (orange) | `#f8d9ce` | `#67493e` |
| `long-fg` | Its minutes and clock | `#994122` | `#fdbe9f` |
| `overdue-bg` | Overdue timer, a solid fill (pink-red) | `#c23d65` | `#ff6188` |
| `overdue-fg` | Its minutes and clock | `#ffffff` | `#221f22` |

### Check-in pages

- **D-18 One set of check-in pages.** The pages the tablets load (welcome,
  youth sign-in, adult sign-in, `checkin.css`, `checkin.js`) live in
  [`checkin/`](checkin/) here. Every version serves byte-identical copies,
  pinned by a `checkin-pages.lock` holding this repository's commit, and its
  CI fails if a copy differs. They speak one API, the Mac version's
  (`/api/checked-in`, `/api/scout-choices`, `/api/youth-lookup`,
  `/api/adult-lookup`, `/register-youth`, `/register-adult`; see
  [`checkin/README.md`](checkin/README.md)), which answers with only what each
  page shows. They meet **WCAG 2.2 AA**: fixed colors measured by
  `scripts/check-contrast.js` instead of the system accent (the one exception
  to D-16: a tablet's accent could be yellow on white), light or dark
  following the device, and an axe-core scan of every page, fresh and with
  errors, in both appearances before a change lands. Many people sign in on
  a shared laptop and can't scroll with a trackpad, so each form fits a
  laptop window without scrolling (columns on a wide screen) and Sign in is
  pinned to the bottom of the window. *Amended 2026-09-30 by the owner:* the
  welcome page's two ways in (*I am a youth*, *I am 21 or older*) are drawn
  alike, since a filled youth tile looked already chosen and the adult one
  as if it wouldn't select; and a sign-in that goes through returns straight
  to the welcome page, whose list shows the new name first, with no
  confirmation page to click past. The adult form's list of youth is for the
  adult who will introduce one (D-23). *Amended 2026-12-03 by the owner:*
  stations may be laptops without a touch screen, as at the owner's events,
  where people tapped the screen, which does nothing, and walked away
  believing they had signed in. So the welcome page draws its two ways in for
  the device: big tiles where any pointer is coarse (a tablet, a phone, a
  touch screen), and ordinary buttons with only a mouse or touchpad. No page
  names the device or what it can't do. A sign-in with no answer in 15
  seconds says the scheduler didn't answer and keeps the form. A sign-in that goes
  through still returns straight to the welcome page with no message.

### Resolved open questions

Decided 2026-09-26 by the owner; kept as `O-` so issues and commits can still
cite them.

- **O-1 Wording: youth / event.** All three say *youth* and *event*, on
  screen and in the check-in pages ("boards happen in the daytime too").
  Data files and code names do not change either way.
- **O-2 Undo everywhere.** Confirm only what Undo cannot take back (Reset,
  Postpone). Every board step, room change, Disable/Enable, and Link/Unlink
  gets Undo. Java and Windows both answer `/restore-board` (event test
  section 20). Mac already had this. *Amended 2026-10-24 by the owner:*
  Remove room asks first in all three, naming the room, as Java's does
  ("It comes off the list for the rest of this event. You can add it
  again."), whether or not Undo can also take it back.
- **O-3 One live-operations view.** Windows' Event page (queue, room cards,
  and details pane always visible together) is the reference layout for all
  three, so a room's timer is never out of sight while working the queue.
  *Amended 2026-09-27:* the queue is one column holding every youth, in
  three stacked groups: Waiting (in sign-in order), On a board (by room), and
  Finished (the most recent first), each headed with its count. Nothing is
  picked to see a group: no Show menu, and no sidebar entry or tab per group.
  This replaces "Mac's Waiting / On Boards / Finished lists become filters
  within that one view", which let the Mac keep a sidebar list per group
  that had to be picked before a youth could be found, and let Java and
  Windows hide Finished behind a Show menu that Find could not see past.
  What sits beside the Event page is P-6. *Amended again the same day:* the
  list has no find of its own, where it said "Find searches every youth";
  D-21's find, over the rooms, finds anyone, youth or adult, and says which
  room they're in.
- **O-4 No "Next step" label.** The primary action always names the
  concrete step (Seat board, Start review, Complete), never a generic
  label. Confirms D-11; Mac's menu command drops "Next Step" as its wording.
- **O-5 Birthdates already on file are left alone.** D-7 stops new ones;
  no version blanks or purges the `DOB` values already in earlier events'
  folders or the returning-youth history, and a rewrite carries them through
  unchanged. They are still never shown, pre-filled, or exported (D-7).

---

## Platform-specific by design

These differ on purpose. Each follows its platform's own guidelines, so
the same app feels native on each system, not identical everywhere.

- **P-1 Where commands live.**
  - Mac: the menu bar (Board, Adult, Room menus), context menus, and the
    inspector. No sidebar. *Amended 2026-09-27 by the owner*, as on Windows:
    the View menu chooses the page (P-6), Room › Add Room… adds a room, and
    Help › Donate… is the Donate link (D-17).
  - Windows: a menu bar across the top of the main window (File, Edit, View,
    Help), command buttons in the page and details pane, and context menus.
    No sidebar. *Amended 2026-09-27 by the owner:* this replaces "No menu bar
    (Fluent guidance)" and the NavigationView sidebar that went with it;
    Settings, Help, and the pages belong in a native menu bar, as on the Mac.
    File: Save report, the check-in QR code, Settings (a window of its
    own), Exit. Edit: Undo, naming the step. View: Event, Results, Adults,
    then Youth, Pre-registered, Adult history CSV, and Rooms, then Approved
    proposals (Ctrl+1 to 8; P-6, D-22). Help: Help (F1), Donate (D-17).
    *Amended 2026-10-24 by the owner:* a Board menu between View and Help,
    as the Mac has Board, Adult, and Room menus, so every step and its
    shortcut is in a menu: the open youth's next step (Seat board, Start
    review, or Complete, named for the step, Ctrl+Enter), Postpone...,
    Reset..., Link an adult..., and Unlink...; then the selected room's Add
    room..., Move or swap board..., Rename room... (F2), Switch room type,
    and Remove room... . Each item is enabled when its button would be.
  - Java (browser): buttons in the page and details pane, and context menus
    built on the Popover API. No imitation of a menu bar.
- **P-2 Capitalization.** Mac: Title Case for buttons and menus (Apple HIG).
  Windows and Java: sentence case (Microsoft guidance).
- **P-3 Shortcuts.** Same keys, platform modifier: primary action is
  ⌘↩ on the Mac and Ctrl+Enter elsewhere; Undo is ⌘Z / Ctrl+Z.
- **P-4 Dialogs.** Mac sheets; Windows `ContentDialog`-style; Java native
  `<dialog>` with `showModal()`. Buttons are verbs that answer the title.
- **P-5 Background attention.** Mac: Dock badge and a notification when a
  room passes its red time. Windows: taskbar equivalents are allowed but not
  required. Java: none. *Amended 2026-10-25 by the owner:* the Mac posts that
  notification whether or not it is the front app. In front it is brief, taken
  down after about ten seconds so it does not stay on screen or in
  Notification Center (the owner allowed that one exception to D-14). Behind
  another app it stays
  or goes as Notifications is set for the app in System Settings, which an app
  cannot set for itself, so Settings › Timers says which style is in force and
  opens that pane.
- **P-6 Pages beside the Event page.** Decided 2026-09-27.
  - Windows and Mac: an Event page, and a page for each table the event
    keeps: Results, Adults, Youth, Pre-registered, Adult history CSV, and
    Rooms. *Amended 2026-09-27 by the owner:* the adults page lists only
    adults, so it is Adults, not People, in all three; the adult history is
    shown as it is kept, read-only, as the Adult history CSV.
    *Amended 2026-09-27 by the owner:* every table is corrected where it is
    shown, so there is no separate admin tables window (Windows' Admin
    tables, the Mac's Records). Results is the boards table: every board and
    its result, where a result or its notes is corrected, with Find, Save
    report, and a way to open a board on the Event page. Adults is the adults
    table: roles, unit, contact, and Wood Badge are changed there, beside Mark
    gone home, Mark back, and the D-20 marks. *Amended 2026-10-24 by the
    owner:* all three name them Mark gone home and Mark back (Title Case on
    the Mac, P-2), wherever they appear. They were Gone home and Back on
    Windows, Disable (gone home) and Enable (back) in Java, and Disable for
    Today and Enable for Today on the Mac; a command names what it does, and
    "Back" read as going back. The other pages have Find, Export, and
    Delete (Rooms: Add and Remove room; the Adult history CSV only Find and
    Export). A changed cell is saved as it is
    left (a choice as soon as it is picked; leaving the page saves a cell
    still open), and stays off the Undo stack. An adult's name, unit, contact,
    and roles are one set of facts in the event's adults and the adult
    history, as a sign-in carries them between the two: a change on Adults is
    made in the history too, so someone promoted to chair today is a chair
    the next time they sign in. The Adult history CSV itself is read-only: a
    sign-in writes it. Wood Badge and whom they came to support belong to this
    event alone. Who sits on a board, and which room a youth or an adult is in,
    are never typed into a table: they change through the Event page's
    steps, under the D-4 rules. *Amended 2026-09-27 by the owner:* nor is a
    youth's status: Status is read-only in every table (Results, Youth). It
    changes only through the Event page's steps (Seat, Start review,
    Complete, Postpone, Reset, and Undo), which take and free a room and its
    members as they go; a status typed into a table left a finished youth
    holding their room. This replaces a Status cell that offered Waiting,
    Completed, and Postponed. *Amended 2026-10-24 by the owner:* nor does a
    table delete someone a board holds: a youth whose board is seated or in
    review, or an adult sitting on a board, is refused with the reason
    (reset or complete the board first), by the server too (`/youth-update`,
    `/adult-update`; event test section 29), as the Mac already did. A
    deleted youth had left a room held, and a deleted member a board short.
    Neither version has
    a sidebar: both choose the page from the View menu (P-1), Ctrl+1 to 8 on
    Windows and ⌘1 to 8 on the Mac, with a check on the page shown, so the
    Event page has the window's whole width. *Amended 2026-10-25 by the
    owner:* the Mac's keys were ⌥⌘1 to 8; they are the same digits as
    Windows' now (P-3), and ⌥⌘8 is the system's shortcut for turning Zoom on
    and off, which took the Approved proposals key from anyone using it. *Amended
    2026-10-25 by the owner:* the details pane (the Mac's inspector) and the
    commands that act on what it shows work only on a page that shows what they
    act on. On the Event page they all work. A table page has no details pane;
    its own commands are the ones for its rows, and Show on Event Page (a
    double-click on Results, Youth, and Rooms) takes a youth or a room to where
    its board is. The Mac's inspector had followed the selected youth onto every
    page, so its Room menu renamed a room from the Approved proposals page.
    Windows already worked this way. On the Mac the inspector and the Board
    menu's steps belong to the Event page, and the Room menu to the Event and
    Rooms pages. The Adult menu keeps Add Adult…, Sign In for Today, Mark Gone
    Home, and Mark Back. Putting an adult on a board, making them chair, and
    linking them as an introducer are the inspector's alone, since no page has
    both a table of adults and a board in view. A menu keeps every item,
    dimmed where it does not apply. Undo brings what it changed into view: the
    Event page for a board, the Event or Rooms page for a room, and Adults for
    an adult. *Amended 2026-09-27 by the
    owner:* an eighth page, Approved proposals (D-22), follows Rooms. It
    reads earlier events, not a table this one keeps, and is read only.
  - Java: no Results or Adults page. The top bar has Event, Admin tables,
    Settings, and Help; Admin tables is the admin page, whose Boards tab
    corrects a result, whose Adults tab changes roles (reaching the read-only
    Adult history CSV tab, as above), and whose Approved proposals tab lists
    D-22's approvals. Status is read-only there too, for the same reason.
    Results are read from the Finished group, and an adult is marked gone home from the
    details pane's context menu. Two links to the one admin page (the old
    Results and People) do not come back.

---

## Open questions

Each gets a parent issue here. Until one is decided, versions keep what they
have and do not change it further.

None open right now. O-1 through O-5 were decided 2026-09-26; see "Resolved
open questions" under Decided, above.

---

## Parity

Where the versions stand. ✅ has it, ➖ does not, ◐ partly.

| Feature | Java | Windows | Mac | Notes |
|---|---|---|---|---|
| Details pane builds the board (D-10) | ✅ | ✅ | ✅ | |
| No self-dismissing messages (D-14) | ✅ | ✅ | ✅ | |
| Status as text plus icon (D-13) | ✅ | ✅ | ✅ | |
| Status palette, light and dark (D-13) | ✅ | ✅ | ✅ | Java 6c8ab6c, Windows 38c268e, Mac b45cedd. The table under D-13, measured by `check-palette.js`; `check-drift.sh` finds each version's copy the same |
| Timer clocks ⏱ ⏲ ⏰ (D-13) | ✅ | ✅ | ✅ | Running long and overdue used to share one warning icon in all three. Java: inline SVGs; Windows: Segoe UI Symbol glyphs; Mac: SF Symbols. The state is also said in words to a screen reader |
| No color keys in `config.properties` (D-19) | ✅ | ✅ | ✅ | An older file loads and the next save drops them; the Windows–Java hand-off test passes both ways |
| Follows system dark mode (D-16) | ✅ | ✅ | ✅ | Java: system accent where the browser exposes it (Safari, Firefox); Chrome falls back to blue |
| An operator's board stays with its youth (D-12, amended 2026-11-08) | ✅ | ✅ | ✅ | #22. Decided by the owner 2026-11-08, after an audit found three behaviors. Mac: `BoardDrafts` keeps one draft per youth, tested by `anotherYouthGetsTheirOwn`. Java 1c4fe50 (#24): `selectYouth` keeps a changed board in `boardBuilder.kept` by youth and takes it back on return. `boardBuilder.changed` keeps it the operator's. `keepBoard`, `takeBoard`, `pruneBoards`, and `revivedBoard` in `process_seat.js` are tested by `test-board-builder.js`. It used to call `boardBuilder.reset()`, which lost the board. Windows adcec8f: `BoardDrafts` in Core keeps one `BoardDraft` per waiting youth, and `MainWindow` records whose picks are on screen in `_boardOwnerId`. Opening another youth sets the operator's board aside (`SetAsideBoardOf`) and `RestoreDraft` takes it back on return, even one the operator emptied; the room is kept only while it is still free. Start over, Seat board, and a youth seated from another computer end it (`Forget`, `ForgetAllExcept`). `BoardDraftsTests` and, over the open window, `ABoardTheOperatorChangedStaysWithItsYouth`, `StartOverEndsTheOperatorsBoardForThatYouth`, and `AnOperatorsBoardIsDroppedWhenItsYouthIsSeatedElsewhere` in `EagleBoards.UiTests` cover it. It used to keep one set of picks, which `ProposeBoard` kept for whichever youth was opened next, so one youth's board appeared on another's |
| Fill the rest / Suggest a board (D-12) | ✅ | ✅ | ✅ | *Fill the rest* keeps the operator's picks and adds a chair and members around them: Java `fillBoard`, Windows `FillBoard`, Mac `BoardSuggestion.fill` (6480c4d, *Fill the Rest* in the inspector and the Board menu; until then the Mac's *Suggest a Board* only replaced the whole board, which the shared `fill` cases found) |
| A proposed board follows the event until changed (D-12, amended) | ✅ | ✅ | ✅ | #20. The Mac already did: `refreshProposals` makes again the drafts the operator hasn't edited when a room, an adult, or a youth changes. Java 06483c6: `boardBuilder.untouched()` (`proposalUntouched` in `process_seat.js`, `scripts/test-board-builder.js`), and `render()` proposes again. Windows ef24fb1: `ProposedBoard.IsUntouched`, proposed again in `RefreshAll` and afresh for another youth opened, where it used to keep the last one; `EagleBoards.UiTests` signs adults in over HTTP beside the open window |
| No birthdate collected (D-7) | ✅ | ✅ | ✅ | Not asked, kept, pre-filled, shown, or exported; one already on file is left alone (O-5) and blanked wherever it would be served |
| No youth phone number (D-8) | ✅ | ✅ | ✅ | Java d355a10, Windows f0e582a, Mac 55ba04b. Not asked, imported, pre-filled, shown, or exported; a number on file is left alone and withheld wherever a youth table is served (`/youth-autofill` included) or saved (the Mac's Export List), and a `-cells` filter on it matches nothing (Java, Windows; the Mac has no such endpoint). The event test's section 24 covers it: Java's script, copied byte for byte to Windows, mirrored in Mac's `BoardEventTests` |
| An imported phone number is written one way (D-25) | ✅ | ✅ | ✅ | Java 6b7ee8c: `PreRegFieldConverters.formatPhone`, with checks in `scripts/test-data-quirks.java` and section 30 of the event test. Windows a159788: `FieldConverters.FormatPhone`, with `BoardServiceTests`; the event test gains section 30's simultaneous sign-ins, not its sheet half. The Mac has done it since a078e3b (`NameCleanup.phone`); 23a8318 added the plus-sign, extension, and eleven-digit shapes above to its test. Java and Windows had formatted ten digits but dashed a country code (`155-522-20007`) and seven digits (`222-000-5`) wrong, and kept any 12-character value as typed, so `555.123.4567` kept its dots; that is now dashed |
| New install: empty adult history (D-9) | ✅ | ✅ | ✅ | Java 1a35a9e, Windows fdfb449; the Mac already did. A missing history is started with its header row and its full path said (Java's console; Windows' log, or the console for `EagleBoards.Server`; Windows' startup window asks first). A failed command-line start exits 1, and Java's URL window goes with it. Java's `scripts/test-first-run.sh` covers it |
| Shared check-in pages (D-18) | ✅ | ✅ | ✅ | All three serve `checkin/` at 09612d1, the 2026-12-03 amendment in the next row (Java 16f8d8d, Windows 50ca1d4, Mac 54cf019; at 7316c1f before, the serial comma in three labels: Java 8dedc01, Windows 82d680a, Mac 33f57f9; at 5873365 before that: Java ded3688, Windows 000fd06, Mac 76f458a; at ed1033c before that: Java ab2bef3, Windows a4097c7, Mac cc163b3), checked in CI; all three serve the `/api/*` calls. #18: alike sign-in tiles, straight back to the welcome page with no confirmation page, and the adult form's list for the adult who introduces a youth (D-23) |
| Buttons with a mouse or touchpad, tiles with touch; no answer in 15 seconds says so (D-18, amended 2026-12-03) | ✅ | ✅ | ✅ | Decided by the owner 2026-12-03, after people at laptop stations without touch screens tapped the welcome page's tiles and walked away believing they had signed in. `checkin.css` alone decides it (`any-pointer: coarse`), so no version has code of its own; each serves the pages at 09612d1: Java 16f8d8d, Windows 50ca1d4, Mac 54cf019. The page asks the person to send a sign-in again, which updates the same record: the Mac's `aSignInSentAgainUpdatesTheSameRecord` posts a walk-in youth and an adult twice and finds one of each, the youth still W1 |
| Shared rule and auto-select cases (D-5) | ✅ | ✅ | ✅ | The 70 cases in `cases/`, pinned at da809cc and checked byte for byte in CI. Java b4d2705: `scripts/test-cases.js` through `process_seat.js`; `test-seat-conflicts.js` kept only D-21's find, as `test-find-people.js`. Windows d0c59b5: `SharedCaseTests`, one xUnit test each, through `BoardRules` and `SchedulerLogic`; `BoardRulesTests` is gone and `SchedulerLogicTests` keeps only what Windows alone has (the room choice, locate, statuses, timers, sort orders, find). Mac 6480c4d: `SharedCaseTests`, one Swift Testing case each; `BoardRulesTests` keeps only what the Mac alone has |
| A proposed board only takes a room of its own type (D-24) | ✅ | ✅ | ✅ | Decided by the owner 2026-11-02, after the 2026-10-27 event. Windows 2430b7b, 07674e2: `MainWindow.ProposeBoard` and `KeepOrChooseRoom`, with window tests in `EagleBoards.UiTests`; the room it proposed used to fall back to any free room. Java fde35bd: `proposeRoom` and `keepsRoom` in `process_seat.js` (pure, so `scripts/test-board-builder.js` tests them), used by `settleRoom` in `scheduler_event.js`; `proposeRoom` used to fall back to the first free room of any type, and the room kept was not checked against the youth's type. Mac 9a09223: the first proposal already required the type (`BoardDrafts`); `refresh` now keeps a free room only when the operator chose it (`BoardDraft.roomChosenByOperator`) or its type is still the youth's, so a proposed room switched to the other type is withdrawn and proposed again; tested in `BoardDraftTests` |
| Wording: youth / event (O-1) | ✅ | ✅ | ✅ | |
| Undo (O-2) | ✅ | ✅ | ✅ | Java and Windows: `/restore-board` takes back the last action once, refused if anything changed it since; Windows and Mac keep a deeper stack in the app |
| Nothing polls (D-15) | ✅ | ✅ | ✅ | Java: `/events` stream. The check-in pages don't refresh on their own either: their lists load when the welcome page opens |
| Queue, rooms, and details pane on one page (O-3) | ✅ | ✅ | ✅ | |
| One stacked youth column (O-3, amended) | ✅ | ✅ | ✅ | Java cdf13f5, Windows f28f8b6 (groups that stay, headed at a count of none; `SchedulerLogic.QueueSortKey` orders them, with a unit test), Mac b99be53 (a list with sections; its rows drag onto a room through the list's item provider) |
| Pages beside the Event page (P-6) | ✅ | ✅ | ✅ | Java cdf13f5: one Admin tables link in every page's top bar, where Results and People both opened the admin page; 38feaf9, 3f4240e: the Adults tab shares an adult's facts with the read-only Adult history CSV tab (`shareAdultFacts`; `/adult-history-update` refuses edits), Status read-only. Windows f28f8b6, 7f20371: every table a page in the View menu (Ctrl+1 to 7), edited in place (`TablePage`); no sidebar and no Admin tables window; fc598d7: People and Adult history share an adult's facts (`BoardService.SaveAdultEdit`), a pick saves at once; 0d659e4: Status read-only; e7a69bf: Adults, and the Adult history CSV read-only with a Last event column (`BoardService.SaveRow` makes an edit to an adult's facts in the history too, off the Undo stack, and refuses any edit to the history). Mac ef4b34d, b7cb31b, 88e0894: every table a page in the View menu (⌥⌘1 to 7), edited in place (`EditableText`, `EditableChoice`), the inspector beside each (on the Event page only from 2026-10-25, as Windows' details pane is); no sidebar and no Records window. Chair, members, and rooms read-only; cells off the Undo stack; File › Export List. b396ad8: a cell still open saves when the page is left. 4a6df34: Adults, and the Adult History CSV read-only (`BoardEvent.updateAdult` edits the event's adults and copies their facts to the history). d2507c0: Status read-only |
| A table never seats, starts, or ends a board (P-6) | ✅ | ✅ | ✅ | Asked for by the owner 2026-09-27; Status is now read-only in every table besides. The server backstop, event test section 25: Java 38feaf9, `ScoutUpdateHandler.refusal` makes `/youth-update` refuse Seated, InProgress, and a sitting board's status, and still take Registered, Completed, or Postponed for section 18's correction. Mac 2f17665, `BoardEvent.updateYouth` the same (`BoardEventTests.aTableCannotSeatStartOrEndABoard`). Windows 0d659e4 shows Status read-only; e7a69bf, `BoardService.SaveRow` (`Refusal`) the same, the reason as the action's text as in Java, and the event test's sections 25 to 27 copied |
| Mark gone home and Mark back on the Adults page (P-6, amended 2026-10-24) | ✅ | ✅ | ✅ | Decided by the owner 2026-10-24, one name in all three: Windows' Adults commands (were Gone home and Back), Java's adult shortcut menu (were Disable (gone home) and Enable (back)), the Mac's Adult menu, Title Case (were Disable for Today and Enable for Today). Windows c0b18db, Java ab2bef3, Mac e5b0fb5 |
| A table never deletes someone a board holds (P-6, amended 2026-10-24) | ✅ | ✅ | ✅ | Decided by the owner 2026-10-24; event test section 29 in Java and Windows, mirrored in the Mac's `BoardEventTests`. Java: `ScoutUpdateHandler.refusal` and `AdultUpdateHandler.refusal`, the admin page keeping the row. Windows: `BoardService.Refusal` (and `DeleteRefusal`, asked before the table page's Delete). Mac: `BoardEvent.deleteYouth` and `deleteAdult`, already refusing. All three: "Reset or complete that board first". Java ab2bef3, Windows a4097c7, Mac cc163b3 |
| Remove room asks first (O-2, amended 2026-10-24) | ✅ | ✅ | ✅ | Decided by the owner 2026-10-24, with Java's words: "It comes off the list for the rest of this event. You can add it again." Java: the Event page and the Admin Rooms tab. Windows: every path through `MainWindow.RemoveRoom` (the Rooms buttons, the room's shortcut menu, Board > Remove room..., the Rooms page). Mac: `AppModel.removeSelectedRoom`, and Undo still takes it back. Java ab2bef3 (the Admin Rooms tab in the same words), Windows a4097c7, Mac cc163b3 |
| Board menu in the menu bar (P-1, amended 2026-10-24) | ➖ | ✅ | ✅ | Windows by P-1 (Java has no menu bar): `BoardCommands`, each step a RoutedUICommand with its gesture, enabled as its button is; the first item named for the step. The Mac's Board, Adult, and Room menus already held the steps. Windows a4097c7 |
| Keeps the computer awake while serving | ➖ | ✅ | ✅ | Mac `AppModel`; Windows `App`'s `KeepAwake` (decided by the owner 2026-10-24), from the start until the main window closes, so a sleeping laptop doesn't take the check-in site down. Java to decide. Windows a4097c7 |
| The View menu's pages on one digit each, 1 to 8 (P-3, P-6, amended 2026-10-25) | ➖ | ✅ | ✅ | Decided by the owner 2026-10-25, the same digits on both menu bars: Ctrl+1 to 8 on Windows, ⌘1 to 8 on the Mac (were ⌥⌘1 to 8; ⌥⌘8 is the system's Zoom shortcut). The Mac's Window menu gave up ⌘1 and ⌘3, since View › Event brings the scheduler back. Mac 89b5e91 |
| The details pane and its commands on the Event page only (P-6, amended 2026-10-25) | ➖ | ✅ | ✅ | Decided by the owner 2026-10-25 after a Mac screenshot: the inspector showed a youth's board on Approved Proposals, and Room › Rename… worked there. Windows' details pane, Board menu and room commands were the Event page's already (`OnEventPage`). Mac 2f67eab (the inspector, the Board menu, the Room menu on the Event and Rooms pages, `SchedulerPage` in the core), 2d24ee5 (Undo shows the page that has the change; the Adult menu loses the four board items no page could enable), 2f0bf19 (a dimmed stand-in for a submenu with nothing to offer; the inspector's button leaves other pages). Java has no details pane: its tables are a web page of their own |
| Overdue notification while the app is in front (P-5, amended 2026-10-25) | ➖ | ➖ | ✅ | Decided by the owner 2026-10-25, Mac only (P-5): posted in front too, taken down after about ten seconds; behind another app the person's Notifications style decides, and Settings › Timers shows it and opens System Settings. Mac f087e0a, `Attention` and `OverdueNotification` |
| The operator chooses the network the sign-in station serves | ◐ | ✅ | ✅ | Decided by the owner 2026-10-25 for the Mac: when there is more than one network, a choice in Settings, saved by interface name, defaulting to the Wi-Fi interface, and every network as the last choice; 127.0.0.1 also answers, so this computer's browser still reaches it. Windows: the start-up window's Check-in network, which defaults to the recommended adapter. Java: `-bind <ip-prefix>`, no chooser. Mac 029e452 |
| Sign an adult in by hand, filled in from the adult history | ✅ | ✅ | ✅ | Asked for by the owner 2026-09-27 for an adult who won't use the tablet. Each goes through the tablet's own sign-in (`/register-adult`, `registerAdult`) and, filled in from the history, carries the record's ID as the tablet's email lookup does; event test section 27. Java 38feaf9: Add adult… on the Adults tab, with a search of the adult history; Sign in for today on the Adult history CSV tab, whose Last event column shows it. Mac b7cb31b, 88e0894, 4a6df34: Adult › Add Adult…, Add Adult at the foot of Adults, or a double-click below its last row; the search is `BoardEvent.historyMatches`, and a role left at As Last Time keeps the history's. The Adult History CSV ticks those signed in today, and a double-click or Sign In for Today signs someone in. Windows e7a69bf: Add adult… on the Adults page (`AddAdultDialog`), with a search of the adult history; Sign in for today on the Adult history CSV page, whose Last event column says Today once it has |
| Marks beside an adult's name (D-20) | ✅ | ✅ | ✅ | Java cdf13f5: inline SVGs after the name, in place of the words. Windows f28f8b6: the pentagon as a `DrawingImage` and Segoe Fluent Icons' warning glyph (`AdultMarks`), in place of the words and People's ✓; Replace, Add member, and Change chair show them in their choices too. The Mac draws the pentagon and a warning triangle (`AdultMarks`), which `artwork/wood-badge.svg` copies |
| Find a person's room (D-21) | ✅ | ✅ | ✅ | Windows 87fba78: *Find a person* under the Rooms heading, `SchedulerLogic.FindPeople` with a unit test. Java edade33: *Find a person* under the Rooms heading, the Youth list's *Find a youth* gone; `findPeople`, `roomsFound`, `personFindNote` in `process_seat.js`, with Windows' test cases in `test-find-people.js` (b4d2705; `test-seat-conflicts.js` before). Mac e82da7e: the toolbar search on the Event page, which no longer filters the youth list; `PersonFind` with Windows' test cases (`PersonFindTests`); Return opens the first room found or the youth |
| Approved proposals from earlier events (D-22) | ✅ | ✅ | ✅ | Asked for by the owner 2026-09-27, for a youth who comes without the signed proposal page. Read only. Windows ca23ae3: View › Approved proposals (Ctrl+8), `EarlierEvents.ReadApprovedProposals` with unit tests, and `/approved-proposals-cells`; a126b96: its `<rows>` carries `read`, `from`, `to`, and `unreadable`, the rows are by last name with Java's row IDs, and event test section 28 is Java's but its last check (the View menu's page for admin.html). Java edade33, 23e89a9: the admin page's Approved proposals tab and `/approved-proposals-cells`, event test section 28. Mac e82da7e, 08937c2: View › Approved Proposals (⌥⌘8 then, ⌘8 since 89b5e91), `DataFolder.approvedProposals(before:)`, mirrored in `BoardEventTests.approvedProposalsFromEarlierEvents`; an AppKit table, as the Adult History CSV is, so a long list doesn't freeze the app on leaving it |
| Change members of a seated board | ✅ | ✅ | ✅ | Java: `/change-board-members` (Windows serves it too); timer keeps running in all three |
| Rename room | ✅ | ✅ | ✅ | The board in it moves with it; N/A and commas refused in all three |
| Switch a room between final and project | ✅ | ✅ | ✅ | A board already in it is not disturbed |
| Move or swap a board between rooms | ✅ | ✅ | ✅ | |
| Sign-in QR code window | ✅ | ✅ | ✅ | |
| Drag a youth onto a room to seat | ➖ | ➖ | ✅ | Mac only is fine (pointer-heavy) |
| Link the adult who introduces a youth, at or after sign-in (D-23) | ✅ | ✅ | ✅ | #19. The link reads as *Introduces them* (it read *came to support*): Java 06483c6 (Locate, the details pane, the Link dialog), Windows ef24fb1 (Leaders and parents, the Link dialog, the Adults page's *Introduces* column), Mac 2c20c08 (the relation, the Adults page's *Introduces* column). The adult form asks the same of the adult (#18) |
| The adult form's list headed *Introducing a youth* (D-23, amended 2026-10-24) | ✅ | ✅ | ✅ | Decided by the owner 2026-10-24: "(optional)" moved from the heading into its hint (ed1033c), so it fits the tablet's width. All three serve the pages at ed1033c: Java ab2bef3, Windows a4097c7, Mac cc163b3 |
| The adult form's list leaves out a youth here for a project proposal (D-23, amended 2026-10-25) | ✅ | ✅ | ✅ | Decided by the owner 2026-10-25: an adult introduces a youth to their board of review, and the list offered proposal youth too. `/api/scout-choices` drops every Project youth, RSVP'd or signed in. All three serve the pages at 5873365: Java ded3688 (`CheckInApi.scoutChoices`, event test section 24), Windows 000fd06 (`BoardService.ScoutChoiceRecords`, a unit test and section 24), Mac 76f458a (`BoardEvent.scoutChoices`, `BoardEventTests` and `CheckInServerTests`). The page's hint and its empty message say *Eagle board of review* |
| Reminder at Start review to fetch the introducer, boards of review only (D-23) | ✅ | ✅ | ✅ | #19. The linked adults, or with none the youth's leader if signed in, never a parent; nobody at a project review. Java 06483c6: `introductionFor` (`process_seat.js`, `scripts/test-board-builder.js`), where it named the linked adults at project reviews too. Windows ef24fb1: `SchedulerLogic.IntroductionFor`, `MainWindow.StartReviewReminder`, a dialog a project review skips; the reminder it lost in 02bf094. Mac 2c20c08: `AdultLocator.introduction`, where it named every leader and parent, at project reviews too. The same cases in all three. All three list each adult as `Name (where they are)`: Windows ce45fb9 (2026-11-12), `MainWindow.IntroductionReminder`, where it had written *Name, where they are* or a sentence about them, tested by `TheStartReviewReminderSaysWhomToFetchAndWhere`. The words around the list and the place names still differ a little: the Mac and Java open with *First fetch whoever introduces them to the board:*, and Windows names the youth, writes a sentence for one adult, and says where each is with `SchedulerLogic.Whereabouts` |
| Wood Badge and "No thanks" at sign-in | ✅ | ✅ | ✅ | |
| Ways to support the project (donate links) | ✅ | ✅ | ✅ | Same six links as `.github/FUNDING.yml`. Java: Settings and Help pages; Windows: Settings; Mac: Help › Donate… (a Donate window) and About. Never on the check-in pages |
| Donate link in the main window (D-17) | ✅ | ✅ | ✅ | Java: app bar, to Settings' Support section; Windows: Help › Donate in the menu bar (f28f8b6), to the Settings window's Support card; Mac: Help › Donate… in the menu bar (ef4b34d), a window with the links |
| Venmo QR code on the list (D-17) | ✅ | ✅ | ✅ | Java: a static `images/venmo-qr.svg` in Settings' Support section; Windows: drawn with QRCoder in Settings' Support card; Mac: drawn with Core Image in the Donate window |

### Shared files

The check-in pages are in [`checkin/`](checkin/) (D-18); each version pins
them with `checkin-pages.lock` and its CI compares its copies byte for byte.
`scripts/check-drift.sh` compares all three local clones against them, and
checks each version's copy of the status palette (D-13) against the table
here. The icon is in [`artwork/`](artwork/), with the Wood Badge mark
(D-20).

The rule and auto-select test cases are in [`cases/`](cases/) (D-5), one JSON
file per operation, transcribed from Java's `test-seat-conflicts.js` with
five more from Windows' and the Mac's tests (#9). Each version pins them with
`test-cases.lock`, its CI compares its copies byte for byte, and it runs them
all, as all three now do.
`scripts/check-drift.sh` compares each clone's copy.
