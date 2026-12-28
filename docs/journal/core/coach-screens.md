<!--
this page — everything a coach touches: signing in, wiring the room together,
planning, running a session and reading what happened.

The coach UI went from eight flat tabs, to eight grouped tabs, to three states.
Each step is kept here so nobody walks back into the one before it. The
spreadsheet importer's "skip it and say so" rule is the one to read before
touching imports.
-->

# Coach screens

Everything a coach touches: signing in, wiring the room together, planning training, running a session, and reading what happened.

:::{admonition} Who built this
:class: note
**The room-layout controls** (assigning screens and sensors to rack slots, releasing a screen, unlinking a sensor, releasing every screen at once): **Carl and Devin**. They sit on the rack-assignment API Carl built in Phase 4, extended with the release and unlink routes.

**Force-clearing a wedged rack** (the escape hatch for an open set nobody can finish): **Braydon**.

**Coach accounts, server side and first screens:** **Braydon**, rebuilt by Devin to fit the three-state workspace.

**Everything else on this page** (sign-in, planning, the spreadsheet import, reports, the scheduling workspace, the three-state redesign): **Devin**, delivered through the merge (P0–P15) rather than as the Phase 14 originally written.
:::

## Tool changes at a glance

| Job | First | Now | Where it lives |
|---|---|---|---|
| The console's shape | eight flat tabs, then the same eight grouped | **three states: Planning, Session, Analytics** (merged Sep 17, `a50e3f7`) | `app/CoachWorkspace.tsx`, `lib/coachState.ts` |
| Which state you're in | component state | **the URL**: `/coach/planning`, `/coach/session`, `/coach/analytics` | `lib/coachState.ts` |
| Coach API calls | a fetch wrapper per screen | **one helper**, and every call to the server lives in one folder | `api/` |
| Signing in | two forms, one with the demo login typed in | **one empty form**, with a link to the athlete sign-in | `coach/accounts/SignIn.tsx` |
| A coach's own account | two more tabs | **the menu in the top-left corner** | `ui/AccountMenu.tsx` |
| Athlete logins (online) | — | **a login link**, sent from the athlete's Roster row | `coach/planning/RosterRow.tsx`, `ui/SendLoginRow.tsx` |

**Where the code lives:** the shell that shows the three states is `react/src/app/CoachWorkspace.tsx`. The screens are in `react/src/coach/`, one folder per part: `planning/` (Design, groups, roster, calendar), `session/` (the live room, the session strip, quick notes), `analytics/` (history, reports, Behind), `room-layout/` and `accounts/`. Until Nov 2026 most of this sat in one 1,000-line `Dashboard.jsx` and a few other big files; the story is on {doc}`../stack/react`.

## The problem

A coach uses completely different parts of the app depending on **when** it is: planning next week, running today's session, or reading what happened afterwards. All of it has to live in one workspace, on a tablet, often in the middle of a session with a room full of athletes.

## Try 1: eight flat tabs

Room, workouts, schedule, reports, athlete, history, programs, notes, side by side.

**Why I moved on:** they weren't peers. Room-level views sat next to per-athlete ones, and a per-athlete view means nothing until a coach picks an athlete. A flat row gave everything equal weight and made the common path slow.

## Try 2: the same eight, grouped

Two groups, **Room** and **Athlete**, with a divider. Per-athlete tabs were dimmed until an athlete was picked ("Select an athlete to open their view").

**What worked:** it was the low-risk increment under a deadline. It answered "per-athlete views are mixed in with room-level ones" without touching routes or data, while the bigger redesign was still unproven on a branch.

**Why I moved on:** it was still one row of everything. The grouping was a hint, not a structure. It's gone now, along with the file that held it (`coachTabs.js`).

## Where I landed: three states

Grouped by **when**, not by feature:

| State | The coach is… | Its tabs |
|---|---|---|
| **Planning** | setting up training ahead of time | Design, Groups, Roster, Calendar |
| **Session** | running the room right now | Room |
| **Analytics** | reading what happened | Athlete, History (reports live here since Dec 12), Notes |

- **The state lives in the URL**, so a reload keeps its place, Back works, and a view can be linked.
- **The rule that held the redesign together: no backend routes change.** It was re-shelving things that already worked, not a rewrite. Only group history (below) was allowed to break that.
- **One surface changing mode, not three pages.** The navbar stays put and animates between states. Rebuilding each state as its own page would have thrown away the live room and refetched everything, turning a mode change into a page load.

:::{admonition} A real bug this caused
:class: note
The first version reset the whole coach app on every state change, because React was told to treat each state as a brand-new component. It looked cosmetic (the sliding indicator jumped instead of animating), but underneath, the room, the athlete list and the movement catalog were refetched every time. The fix was to compare instead of replace. The reasoning is a comment in the code, because the "obvious" version is the broken one.
:::

**How the merge was settled.** The branch forked on Aug 5 and the trunk kept moving, so `App.jsx` and `Dashboard.jsx` (the files of the time) conflicted. The rule: **the redesign wins on shape, the trunk wins on behaviour the redesign never touched**, decided per hunk by asking which side actually *changed* a thing since the fork, not which was newer. So the states, the navbar, the session widget, groups, quick notes and the empty-room panels' removal came from the redesign; live velocity on the session hero and coach-side sensor linking came from the trunk.

## SESSION is always reachable (spec 15, Dec 2026)

**The problem:** the three-state design dimmed SESSION in the navbar until a day was set ("dim, do not hide": the dimmed step taught the order). In practice it taught a dead end. A coach who walked into the gym with nobody planned had nowhere to go, and starting an unplanned session lived in Planning, the state for *ahead of time*.

**Where I landed:** SESSION can always be opened, with a small dot on it while a day is running. With nothing running it shows two ways in: the next planned day, or a **Quick Training Session** (athletes, workouts, start, in three steps). Unplanned sessions are no longer started from Planning.

**Why the dim rule was dropped:** the empty state does the teaching now. It says what to do next instead of hiding the door, and the dot answers the only question the dim ever answered ("is something live?").

**The live room, in the same spec:**

- **One card per rack.** The read-only observation panel is gone; the picked rack's card always shows, in one of four states (nobody checked in, checked in with no set yet, lifting or resting, false set), each with its badge. "Set 2 of 4" and the first movement come from the athlete's own plan for the day.
- **The sensor is a badge on the card**, quiet while healthy and amber with words when not, opening a small panel to swap or unlink. Every rack in the list has a sensor dot, so a dead sensor shows on a rack the coach isn't looking at.
- **The rack list is a shared side panel**: a column that folds on a tablet, a slide-in drawer from a » tab on a phone.
- **Online**, the strip copies the session link, athletes who joined from home show as racks named after them, the drawer's header counts "N of M joined", and "Not joined yet" (folded at first) offers each missing athlete's login link. The coach never links an online athlete's sensor: the athlete claims it with a code; the roster only shows and removes.

The full record of every call, and who made it, is decision record 006 in `specs/decisions/`.

## Rack assignment is a screen, not configuration

A sensor and a tablet are separate identities. They're both "Rack 3" only because someone linked them there. So pairing happens on a setup screen, not in a config file or by guessing. *Since Nov 16* the tablet makes its own rack, and **one rep with the bar** links the sensor ({doc}`rack-screen`).

**That's why a rack showing no data is usually an assignment problem, not a hardware one.** That one sentence saves more debugging than anything else on this page.

There are two places to do it, on purpose: **Room Layout** for setting the room up, and the **rack card in Session** for fixing a rack while you're looking at it. Both go through the same server rules ({doc}`../../handbook/reference/message-contract`).

## One sign-in path for every coach request

Coach actions are the privileged ones: creating athletes, changing plans, assigning racks. Scattering token handling across screens is how one ends up quietly unauthenticated. **Every call to the server lives in `react/src/api/`** (it was `coach/api.js` then). Adding a coach screen? Import from there; don't write another fetch wrapper.

The token is kept in browser storage on purpose, so a refresh doesn't sign a coach out mid-session. During a live demo in front of a room, that matters more than it sounds.

## A coach's own account lives in the corner

Coach accounts arrived in October. The first screens were written as two more tabs in the old row of eight, and that row no longer existed. And a coach's login isn't training: it isn't planning, a session or analytics.

- **The top-left corner is the account menu.** It says who's signed in and whether they're an administrator, and holds Your account, Roster, Coaches and Export my data (administrators only), Usage and subscription (online) and Sign out.
- **Coaches and Your account are their own small pages** (`/coach/account/…`) inside the same top bar and navbar, so one press takes you back.
- **One sign-in form, and it starts empty.** It replaced two, one of which came with the demo username and password already typed in.
- **Until an installation is claimed, every device sees first-run setup**, rack tablets included. A tablet that has seen a claimed installation remembers that, so it can reopen its screen while the server is unreachable. That memory decides what's drawn and grants nothing.
- **A new coach chooses their own password from the start.** Temporary passwords came first, with a "Choose your own password" screen. Since Dec 24 (spec 17) an administrator sends a one-time login link, or reads out a typed code on a gym box, and nobody ever picks a password for someone else.
- **An athlete who leaves is deactivated.** They leave the roster and every picker, their login stops, and Reactivate brings all of it back with their groups. Delete for good removes the person and their login, and keeps what they lifted as "Deleted athlete". The server refuses while they're in a running session.
- **A coach's own password or email takes a second step** (spec 20.3). Online, with an email on file, the app sends a 6-digit code to that address and asks for it before anything changes. Your account is where a coach adds or changes the email.
- **Everything about one athlete is behind one ⋮ menu** on their row: login, sensors, the group being looked at, their account. The row itself only calls for attention when they can't sign in: Send link, with the warning that the link is personal and the session link is the one that's safe to share ({doc}`remote/access`).
- **Coaches got the same menu** (spec 20.3). Their rows had a line of icons to learn; now each action is a word in the ⋮, and every administrator sees the same one on everybody else's row. Reactivate stays a button, under Deactivated at the end of the list.
- **A small face, Dot, is there to help** (spec 20.4). Online, it sits at the right of the bottom bar and opens two choices: Request a feature and Report a problem. It never covers the page: it shares the bar's line, gets small as you scroll down, and in a live session the room ends above it. A message is kept in the school's database before it is emailed, so a bad connection can't lose it. A coach picks where the reply goes. With it go the school, the coach's name, the page they were on, the app's version and the device. No athlete data is attached.
- **A problem report can carry a picture of the page** (spec 20.4), only if the coach ticks the box, and they see it first. It is drawn on their own device from the app's own words and nothing else: names, numbers and whatever a school typed become plain bars before anything is drawn, so they never leave the device. The list of the app's words is read from its source when it is built, so a new page is covered without anyone thinking of it.
- **After an update, people are told what changed, once** (spec 20.5). What's new opens by itself, with a card for each version they haven't seen and only what is theirs, and Got it closes it on every device. It waits while a session is live: a coach sees a small white dot, and an athlete who is lifting sees nothing. The first version was a short pop-up that led to a list. Devin asked why it didn't go straight to the notes, and there was no good reason. A version can't be released without its news.
- **Dot shows where the news lives** (spec 20.5). It starts in the middle, glides to the corner of the notes, and at Got it to its own place in the bar. Athletes and gym boxes have it in the top bar, for the news only: many athletes are minors, so they are not offered to write to us. The same white dot sits on a new thing itself, until that person has opened it.
- **One dim behind every pop-up, and no blur** (spec 20.5). The bottom bar was frosted glass. A blur is worked out again at every scroll, which costs a phone's battery and speed, so the bar is solid now.
- **Small buttons are easy to hit.** Some look smaller than a thumb on purpose. The area that can be pressed is 44px tall anyway, and a browser test measures it on every screen.

## Planning: template, program, then sessions

Planning separates the three things a coach used to create in one step. **Design** builds a
Training Block (the reusable plan), copies it into a Training Program for one group, and only
then schedules that program. **Groups** owns membership; **Roster** owns athlete creation and
login links. Nothing reaches the Calendar before the scheduling step.

**Calendar** focuses on the live Training Session when there is one, otherwise the next
incomplete Calendar slot, with Coming up and Earlier
in List or the same days in Month. Setting one up asks which same-date groups will share it,
creates its roster, and deliberately does not start it. Starting stays in Session. A session's
name, groups and date come from separate server fields, so a moved day or a group added later
cannot leave a typed label describing the wrong session.

The pencil can correct a name or date in any state, or undo setup while a Session is
Ready. Slots deliberately sharing one Session move together. Sessions that join at Start
keep separate Calendar entries and reports. **Open report** on a Complete entry opens
that Session’s frozen report in Analytics, even after a Calendar correction.

## Spreadsheet upload

**The problem:** coaches already keep everything in spreadsheets. Making them retype a season into a new app is how a new app gets abandoned.

**Where I landed:** take the file they already have. Three kinds are supported: a **roster** (people), a **max sheet** (what each person can lift) and a **plan** (the workouts as percentages).

**The rule for the whole importer: when a number's meaning is unclear, skip it and say so.** "225" could be a one-rep max, a set of five, or 80% of something. A wrong guess doesn't stay in one cell: an athlete's max is whatever was recorded most recently, so a bad import quietly becomes their official number and drags down every weight prescribed after it. Leaving it out is safe *and* visible: the coach is told exactly who's missing what.

- **A typo doesn't throw away the other 199 rows.** A name that matches nothing is reported with the closest matches, and everything parsed comes back so the coach can fix it on screen. **Nothing is written until they do.**
- **Nothing is created behind the coach's back.** A misspelling turned into a new athlete would shadow the real person forever. Creating records is either the point of the sheet (a roster) or an explicit choice.

**Still awkward:** the importer *guesses* which kind a file is from its column names (`detect_sheet_type`). When the guess fails, the error has to describe all three formats. Letting the coach pick the type up front is still to do.

## Mine first (spec 17, Dec 2026)

*Dec 24, 2026.*

**The problem:** every coach saw every group, session and athlete, so in a school with several coaches each one scrolled past everyone else's work to reach their own.

**Where I landed:** each coach's own groups and athletes come first, with a switch between **My groups** and **All groups**. "Mine" is worked out from who coaches each group, never stored. Every group shows who's in charge. It's a filter, not a fence: every coach can still open and change every group.

## Group history: the one new feature in the redesign

Everything else was rearrangement. This answers the question a coach actually asks, **"who's falling behind?"**, by scoping history to a whole group instead of one athlete. It was built in the browser, on data the server already had. *Since Dec 12 (spec 16)* the server works out who is Behind, so every screen gives the same answer.

Filtering by group through the URL was deliberately left unbuilt. It's there if the feature grows; adding it early would have locked in a shape nobody had tested.

## Things I passed on

- **Eight flat tabs, and eight grouped ones.** Tries 1 and 2.
- **Each state as its own page.** It would refetch everything on every switch.
- **Laying out the first account screens as they were.** They belonged to a page that's gone. Their logic was kept (the calls, the guards, the error messages); their layout wasn't.
- **A separate roster page for archiving.** The workspace already had a roster.
- **Hiding Coaches as the only protection.** A regular coach doesn't see the entry, and the server refuses them anyway. The hidden button is a courtesy.
- **Guessing what a spreadsheet number means.**

## What it cost

- **The importer guesses the sheet type.**
