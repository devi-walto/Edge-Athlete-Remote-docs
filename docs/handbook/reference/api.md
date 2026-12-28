# API

How everything talks to the server. Every route is listed below, grouped by what it
touches — the summary is visible, the detail is one click away.

The few things at the top cut across all of them.

## What the routes act on

Most endpoints below are a verb on one of these. Worth a glance before reading the
tables — half the route names only make sense once you can see what owns what.

```{include} ../../_erd.md
:parser: myst
```

Every table, and the reasoning behind it, is in {doc}`database-tables`.

## The permission rule

**Anything a rack tablet must do is open. Anything that changes the plan or the room
needs a coach login.** That's the local install. Online, almost nothing is open; each table's Access column says who may call a route on each.

Of the **144 routes** (counted Dec 26, 2026, at v0.20.1, from the tables below, which `docs/refresh-routes.py` builds from each view's permissions):

- **36 are open on a local install.** 28 of them are what a rack tablet or the room display needs; online they take a login (a coach, the rack's own athlete, or the common login), and one, the wristband tap, is refused. 6 are open everywhere: sign-in, renewal, sign-out, first-run setup, health and system info. The other 2 take a coach's typed login code, and exist only on a local install.
- **79 need a coach's login,** 12 of them an administrator's. 3 of the 79 are the base station's own Wi-Fi routes, local only.
- **2 take any signed-in login:** "who am I" and changing your own password.
- **27 exist only online:** 9 for athletes, 12 for coaches (2 of them administrators), and 6 open: the four that open a login link (an athlete's, a coach's), a session link's tablet page, and a sensor claiming itself with its code.

Until October 7, 2026, the Room Layout routes needed an administrator. They now take any coach, because a coach has to be able to help set a room up. The administrator flag guards managing coach logins, the common login's password, the Wi-Fi password, the school's subscription and usage requests, and exporting the school's data, nothing else.

**What forced it.** A rack tablet is a kiosk. It boots unattended into full-screen
mode, nobody signs in to it, and there is no keyboard in front of a squat rack. But it
still has to make its rack, read a plan, and submit a set.

**What we rejected, and why.** Giving each tablet its own credential — provisioning,
storing and rotating a secret on a device that lives in a public room and gets
periodically wiped, for a network that is already private, offline, and has no route
to the internet.

**What it cost.** On a local install the Wi-Fi password is the lock, so treat it like one. Online
the network isn't private, so almost every route takes a login: see
{doc}`../../journal/core/remote/access`.

## A login's role comes from what it is attached to

Until October 2026 this section was titled *"Coach" means "logged in", and nothing
more*. The check was one line: is this request authenticated? That was a recorded,
accepted trade for a gym with two staff logins.

**What forced the change.** Athletes get logins on the hosted service
({doc}`../../journal/core/remote/access`). Under the old check, an athlete's login could edit the
roster, end a session and delete a plan. The check had to be right before the first
athlete login could exist.

**What we chose.** Nothing stores a role. One function, `role_of` in
`django/event_handler/roles.py`, works it out from what the login is attached to:

| Role | How the server knows |
|---|---|
| Administrator | active, has a coach profile, and Django's staff flag is on |
| Coach | active and has a coach profile |
| Athlete | active and attached to an athlete record (`Athlete.user`) |
| Common | active and attached to the school's common login (`CommonLogin.user`): the one login every rack tablet and TV online shares (spec 18). On top of each route's online rule, a second rule says what it may do: the rack and set routes only for racks its own device made, and read-only the running session, statuses, an athlete's day (someone in the session) and the room display. Refused everywhere else |
| None | anything else: **refused everywhere, including at sign-in** |

Every permission class asks that one function. `IsCoach` kept its name on purpose: its
meaning became the one the name always claimed. Sign-in
and "who am I" report the role, so a screen knows who it is talking to before it asks
for anything.

- **Refused by default.** A login attached to nothing, or to more than one of a coach
  profile, an athlete record and the common login, gets nothing. That is the safe answer to a half-made account, and
  to any new kind of login nobody has planned for yet.
- **Deactivating an athlete switches their login off**, and Reactivate switches it
  on. The rule lives on the athlete record's own save step, not in the route, so
  no route can deactivate an athlete and forget the login. It acts only when
  active-or-not actually changes.
- **Renewing a sign-in asks the same question.** The stock renewal route only checked
  that the renewal token was genuine, and so kept issuing tokens to a switched-off login
  for up to a week. Each was refused when used; the renewal now refuses too.

**What we rejected, and why.**

- *Django's built-in groups as role labels.* A label and the athlete link could
  disagree, and then one of them is lying.
- *A `role` column on the user table.* It means swapping the user model in a project
  that already has data.
- *Head-coach and assistant powers.* The label on a training group stays a display
  label and is never checked. One coach role; the administrator flag adds the few things
  listed above.

**What it cost.**

- A coach who also lifts cannot use one login for both. They get a separate athlete
  record, like any other athlete.
- Coach routes are found by a test that reads the URL configuration, so a route added
  later is covered without anyone remembering. The price is that the test sends
  stand-in requests to every coach route, and a view that fails on a stand-in address
  has to be told apart from a view that refused the caller.

## Signing in, and coach logins

These routes live in the project's own `urls.py` (`django/basestation_config/urls.py`)
beside sign-in, not in the app's. The generated table under "Signing in and accounts"
further down lists them too, with the athletes' login-link and common-login routes. The
first of them came with the coach-accounts work, written by Braydon and brought into this
repository in October 2026.

| Route | Methods | Access | What it does |
|---|---|---|---|
| `/api/auth/login/` | `POST` | open | Username and password in; tokens out, and who signed in (role) |
| `/api/auth/coach-link/lookup/` | `POST` | remote only · open, **needs a login link** | What a coach's login link is for: `{kind: "new", first_name, last_name}` or `{kind: "reset", username}`. One `404` for every link that doesn't work (spec 17) |
| `/api/auth/coach-link/redeem/` | `POST` | remote only · open, **needs a login link** | Use it: a new coach's login (username and password they choose, never an administrator) or a coach's new password; the link is spent and the reply is what signing in gives |
| `/api/auth/code/check/` | `POST` | local only · open, **needs a login code** | The same question about a typed code. One `400` for every code that doesn't work |
| `/api/auth/code/` | `POST` | local only · open, **needs a login code** | Use a typed code, the same way |
| `/api/auth/refresh/` | `POST` | open | A fresh access token from a refresh token |
| `/api/auth/setup/` | `GET` | open | Whether this installation still needs claiming, and whether a setup code is waiting |
| `/api/auth/setup/` | `POST` | open, **needs the setup code** | Creates the first administrator. Refused for good once anyone exists |
| `/api/auth/me/` | `GET` | 🔒 any login | Who is signed in: login id, username, name, administrator or not |
| `/api/auth/me/` | `PATCH` | 🔒 coach | Set your own first and last name (spec 17) and nickname (spec 20.1). Nobody else's: there is no id to aim at |
| `/api/auth/password/` | `POST` | 🔒 any login | Change your own password. Online, a coach with an email on file also types a code sent there (spec 20.3) |
| `/api/auth/email/` | `POST` | remote only · 🔒 coach | Add, change or take off your own email, with your password and a code sent to the one on file |
| `/api/coaches/` | `GET` | 🔒 administrator | The coaches (with "needs a reset", and any waiting reset), and the unused invitations |
| `/api/coaches/invite/` | `POST` | 🔒 administrator | A login link for a new coach, by name, given once and emailed if asked; on a local install a typed code |
| `/api/coaches/codes/{id}/` | `POST` `PATCH` `DELETE` | 🔒 administrator | An invitation's link or code again (the old one stops), its kept email; cancel any unused one |
| `/api/coaches/directory/` | `GET` | 🔒 coach | Every active coach as `{id, name}`, sorted by name: who can be picked for a group (spec 17) |
| `/api/coaches/{id}/` | `PATCH` | 🔒 administrator | Deactivate, reactivate, make or remove an administrator, keep their email. Refused for a login that was an administrator before you. A head coach can't be deactivated (`409`) |
| `/api/coaches/{id}/reset/` | `POST` | 🔒 administrator | A reset link or code for that coach (their older one stops); their password keeps working until it is used. An administrator's is only emailed to them. Refused for a login that was an administrator before you |

`POST` to sign-in, setup, password and the two login-code routes is limited by the web
server to ten attempts a minute from one address. That's the local install's nginx. Online
there is no nginx in front, so Django counts **wrong** attempts itself
(`attempt_limits.py`): past a limit a password needs a small sum first, and 300 wrong
passwords in a day close one login's password to devices it wasn't used on before. The
counts live in Postgres, so all of a school's web workers share them. Every number is in
{doc}`security`.

**What forced it.** There was one login, `coach` / `coachpass`, typed into the form
for you. On a gym's closed Wi-Fi that was an accepted shortcut. On a server on the
internet it is an open door.

**What we chose.**

- **A new installation is claimed with a one-time code that only the machine prints.**
  Reaching the website is not enough to own it.
- **One coach role, and one administrator flag.** Every coach can do everything in the
  workspace. The flag did exactly one thing: it let a coach manage coach logins. (Online
  it has since gained a few more; see "The permission rule" above.)
- **A coach gets in with a one-time login link or code, never a password someone else chose** (spec 17
  Phase 4, which replaced spec 01's temporary passwords). An administrator invites a coach
  by name, or resets one, and hands over a secret that works once for 24 hours: online a link,
  like the athletes' (Devin, 2026-12-23), on a local install an 8-character code that can be
  read out with no internet. The one local/remote setting decides, and the other kind's
  routes answer `404`;
  the coach picks their own username and password with it. A reset keeps the same login,
  so groups and blocks still point at it, and the old password works until it is
  used. A link points at the school's own address from its settings (`SITE_ADDRESS`), never at
  the address a request claims to have come to. There is no half-finished login any more, so the old `password_change_required`
  lock went with it. Logins still on a temporary password when the change shipped had it
  switched off (migration 0064) and show **Needs a reset** on Coaches.
- **Nobody changes a login that was an administrator before theirs** (spec 17.1). Every administrator
  used to be equal, so one stolen login could lock out whoever set the school up. The first time a
  login ever became an administrator decides, whoever claimed the install comes first, an
  administrator's reset goes only to their own email, and changing the order takes the server. No
  reply says who came first. See {doc}`security`.
- **The coaches list is the logins that have a coach profile**, not every login. They
  aren't the same thing: athletes and the shared rack tablets have logins too.
- **What the website cannot do takes the machine.** `setup_code`, `make_admin`, `founding_admin`,
  `reset_coach_logins` and Django's own `changepassword` are commands, not routes. A sole administrator who forgets
  their own password is the one case: `docker compose exec django python manage.py
  changepassword <username>` on the box (see the local install guide).

**What we rejected, and why.**

- **A head coach who outranks assistant coaches.** One kind of coach is enough, and a
  hierarchy nobody exercises is wrong the first time someone needs it. "Head coach"
  stays what it was: a label on a training group that no route checks.
- **Letting any coach create logins.** Then a single leaked coach password becomes as
  many logins as the finder likes.
- **Letting the first visitor become the administrator.** That is a race a student
  can win.
- **Email password recovery for coaches.** It means collecting email addresses and
  sending mail from a box that is often offline. There is no "forgot my password" button: an
  administrator gives a coach a login code to read out, or online a login link to copy or
  email. Athletes came
  later and work much the same: a coach gives each one a **login link** (used once, good
  for 3 days; a password reset, 24 hours), copied or emailed from the Roster (see "Signing in and
  accounts" below and {doc}`../../journal/core/remote/access`).

**What it cost.**

- **A box whose only administrator forgets their password needs someone at the
  machine.** There is no way round that from the website, and there is not meant to be.
- **An administrator has to be there.** A coach who forgot their password waits for an
  administrator to give them a code; nothing on the sign-in screen sends one by itself.
- **Room Layout needed an administrator at first.** Assigning tablets to racks and
  linking sensors were locked to the old staff flag before any of this existed. With
  more than one coach that was wrong, so on October 7, 2026 it was opened to every
  coach (see "The permission rule" above).

## One path through authentication

Every authenticated request from the front end goes through a single helper. Adding a
coach screen? Import that, rather than writing another fetch wrapper.

Scattered token handling is how one screen quietly ends up unauthenticated, or how a
token refresh fixes three screens and misses the fourth. The token lives in browser
storage on purpose, so a page refresh does not sign a coach out mid-session.

## Fixed words before ids

A few addresses take either a fixed word or an id in the same place: `racks/mine/` and
`racks/3/name/`, or `school-sensors/code/` and `school-sensors/<sensor id>/`. A sensor's id is
text, so it would match the word too. **The fixed one is registered first.** Get it the wrong
way round and you see a confusing 404 on an address you can see in the file.

<!-- ROUTES SECTION START — generated by docs/refresh-routes.py -->

<!-- Groups below are ## so this document keeps a single H1. -->

Every route the server has, grouped by what it touches. The summary is visible; the
detail is one click away. Generated from `urls.py` and the permission decorators, so
it matches what is actually wired up.

## System

Health, and the settings an operator changes before a real gym uses the box.

:::::{dropdown} 6 routes

<!-- routes:system:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/health/` | `GET` | open | 200 when the app can serve and the database answers, 503 when it cannot | `health` |
| `/api/system/info/` | `GET` | open | Which kind of installation this is, and which build | `system_info` |
| `/api/system/status/` | `GET` | 🔒 coach | Coach-only | `system_status` |
| `/api/system/wifi-password/` | `POST` | local only · 🔒 administrator | Queue a Wi-Fi password change for the host agent to apply | `ChangeWifiPasswordView` |
| `/api/system/wifi/` | `GET` | local only · 🔒 coach | Room Layout's Rack Wi-Fi card: the network's name and whether its password is still the default (None when this machine can't tell) | `rack_wifi_info` |
| `/api/system/wifi/password/` | `GET` | local only · 🔒 coach | Show: the Wi-Fi password, for a coach joining a new device | `rack_wifi_show` |
<!-- routes:system:end -->

:::::

### Why `/api/health/` is first and open

It answers one question: can this container serve a request and reach the database?

Registered first and deliberately unauthenticated, because **nothing else should have
to be working for it to answer**. It is what the container healthcheck uses, and a
health check that needs a login or a working session is one that lies during exactly
the outage you built it for.

## The room

Rack screens, and the sensors on them.

:::::{dropdown} 17 routes

<!-- routes:the-room:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/racks/` | `GET` | local: open · online: coach | Room Layout's rack cards: every rack a tablet made, with its name, whether its tablet is live (and when it was last heard), its sensor, who is checked in there, a pairing in progress, and online the device signed in on it (for Sign out) | `rack_list` |
| `/api/racks/mine/` | `GET,POST,DELETE` | local: open · online: refused; tablets: its own rack setup | GET: this device's rack, or none yet with the name it would be given | `my_rack` |
| `/api/racks/<int:rack_number>/name/` | `PATCH` | local: open · online: coach; tablets: own racks | Rename a rack { name }: a coach from Room Layout, or the rack's own tablet | `rack_name` |
| `/api/racks/<int:rack_number>/clear/` | `POST` | 🔒 coach | Clear a stuck rack: it keeps its name, tablet and sensor; a set in progress ends as a false set | `rack_clear` |
| `/api/racks/<int:rack_number>/remove/` | `POST` | 🔒 coach | Remove a rack whose tablet is gone: it leaves the list and its sensor is freed; a set in progress ends as a false set | `rack_remove_for_good` |
| `/api/racks/<int:rack_number>/sensor/` | `DELETE` | 🔒 coach | Room Layout's Unlink (the school sensors list): take the sensor off this rack, which then needs one; the sensor can be linked anywhere with one rep | `rack_sensor_unlink` |
| `/api/racks/<int:rack_number>/sensors/` | `GET` | local: open · online: coach; tablets: own racks | The sensors this rack may take (its own, free ones, a quiet tablet's with no set open), and the pairing in progress if there is one | `rack_sensors` |
| `/api/racks/<int:rack_number>/pairing/` | `POST,DELETE` | local: open · online: coach; tablets: own racks | POST {node_id}: start the 60-second wait for one rep from that sensor | `rack_pairing` |
| `/api/racks/<int:rack_number>/pairing/confirm/` | `POST` | local: open · online: coach; tablets: own racks | {node_id}: the rep came | `rack_pairing_confirm` |
| `/api/racks/<int:rack_number>/state/` | `GET,PATCH` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Read the authoritative rack mirror or apply one fenced state transition | `rack_state` |
| `/api/racks/<int:rack_number>/controller/acquire/` | `POST` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Claim or renew ownership after validating the physical rack identity | `rack_controller_acquire` |
| `/api/racks/<int:rack_number>/controller/heartbeat/` | `POST` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Extend the current lease using server time; heartbeats are not visible events | `rack_controller_heartbeat` |
| `/api/racks/<int:rack_number>/controller/release/` | `POST` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Release a quiet rack without allowing an open set to lose its owner | `rack_controller_release` |
| `/api/racks/<int:rack_number>/checkin/` | `POST` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Record that an athlete signed in at this rack (Phase 11 Step 2) | `rack_checkin` |
| `/api/racks/<int:rack_number>/checkins/` | `GET` | local: open · online: coach, or the rack's own athlete; tablets: own racks | The rack's HOT LIST: athletes this rack currently 'owns' — those whose NEWEST check-in this session is this rack | `rack_checkins` |
| `/api/racks/<int:rack_number>/nfc-tap/` | `POST` | local: open · online: refused | Consume one NFC tap and resolve it to an athlete in the active session | `rack_nfc_tap` |
| `/api/nodes/` | `GET` | local: open · online: coach | Open: list every sensor node and its latest status | `nodes_list` |
<!-- routes:the-room:end -->

:::::

## People

Athletes, the groups they train in, and the staff who run those groups.

:::::{dropdown} 18 routes

<!-- routes:people:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/athletes/` | `GET,POST` | local: open · online: coach | GET: list lifters (open) | `athletes_view` |
| `/api/athletes/<int:athlete_id>/` | `GET,PATCH,DELETE` | 🔒 coach | Coach-only: read or update one lifter | `athlete_detail` |
| `/api/athletes/<int:athlete_id>/notes/` | `GET,POST` | 🔒 coach | Coach-only: an athlete's notes (GET), or a new one (POST) | `athlete_notes` |
| `/api/athletes/<int:athlete_id>/notes/<int:note_id>/` | `PATCH,DELETE` | 🔒 coach | Coach-only: change one note's text (PATCH), or remove it (DELETE) | `athlete_note` |
| `/api/athletes/<int:athlete_id>/login-link/` | `GET,POST,DELETE` | remote only · 🔒 coach | GET: why a new link can't be made, so the row can say it before anyone presses | `athlete_login_link` |
| `/api/athletes/<int:athlete_id>/login-link/send/` | `POST` | remote only · 🔒 coach | Email a link to the address typed | `athlete_login_link_send` |
| `/api/athletes/<int:athlete_id>/login/` | `DELETE` | 🔒 coach | Remove this athlete's login | `athlete_login` |
| `/api/athletes/<int:athlete_id>/reactivate/` | `POST` | 🔒 coach | Coach-only: bring a deactivated athlete back, with their groups, wristband and login (services/athlete_accounts.py) | `athlete_reactivate` |
| `/api/athletes/<int:athlete_id>/for-good/` | `DELETE` | 🔒 coach | Coach-only: delete an athlete's account for good | `athlete_delete_for_good` |
| `/api/athletes/<int:athlete_id>/email/` | `PUT` | remote only · 🔒 coach | Keep, change or clear an athlete's email, sending nothing (spec 13b, Devin 2026-11-29) | `athlete_email` |
| `/api/athletes/<int:athlete_id>/sensors/<str:node_id>/` | `DELETE` | remote only · 🔒 coach | Remove an athlete's sensor (lost, stolen, or passed on) | `athlete_sensor` |
| `/api/athletes/<int:athlete_id>/sensors/<str:node_id>/disconnect/` | `POST` | remote only · 🔒 coach | Stop an athlete's sensor | `athlete_sensor_disconnect` |
| `/api/athletes/<int:athlete_id>/sensors/<str:node_id>/reconnect/` | `POST` | remote only · 🔒 coach | Let a disconnected sensor back in, with the token it already has | `athlete_sensor_reconnect` |
| `/api/training-groups/` | `GET,POST` | 🔒 coach | Coach-only: list or create TrainingGroups | `training_groups_view` |
| `/api/training-groups/<int:group_id>/athletes/` | `GET,POST,DELETE` | 🔒 coach | Coach-only: who is in this TrainingGroup | `training_group_athletes_view` |
| `/api/training-groups/<int:group_id>/coaches/` | `GET,POST,PATCH,DELETE` | 🔒 coach | Coach-only: who runs this TrainingGroup | `training_group_coaches_view` |
| `/api/athletes/<int:athlete_id>/program/` | `GET,PUT,DELETE` | 🔒 coach | What this athlete is training, and which TrainingGroup decides it | `athlete_program_view` |
| `/api/athletes/<int:athlete_id>/program-exercises/<int:exercise_id>/override/` | `GET,PUT,DELETE` | 🔒 coach | Coach-only: an exception for one athlete on one prescribed movement | `athlete_exercise_override_view` |
<!-- routes:people:end -->

:::::

## The movement catalog

The shared vocabulary plans are written in.

:::::{dropdown} 2 routes

<!-- routes:the-movement-catalog:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/exercises/` | `GET` | local: open · online: anyone signed in | Open: list the movement catalog — the official set of exercises the rack and coach pickers choose from, so nobody hand-types a name into drift | `exercises_list` |
| `/api/block-categories/` | `GET,POST` | 🔒 coach | Coach-only: the catalog's label vocabulary — "Off-season", "Football" | `block_categories_view` |
<!-- routes:the-movement-catalog:end -->

:::::

## Templates

Reusable training a coach designs once.

:::::{dropdown} 8 routes

<!-- routes:templates:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/training-blocks/` | `GET,POST` | 🔒 coach | Coach-only: the reusable TEMPLATES a coach designs once and redeploys | `training_blocks_view` |
| `/api/training-blocks/<int:block_id>/` | `GET,PATCH` | 🔒 coach | Coach-only: read or amend one block's own fields | `training_block_detail` |
| `/api/training-blocks/<int:block_id>/workouts/` | `GET,POST` | 🔒 coach | Coach-only: the individual days inside a template, and their movements | `training_block_workouts_view` |
| `/api/training-blocks/<int:block_id>/workout-order/` | `PUT` | 🔒 coach | Coach-only: set the order of the days in a template | `training_block_workout_order` |
| `/api/training-blocks/<int:block_id>/workouts/<int:workout_id>/` | `PATCH,DELETE` | 🔒 coach | Coach-only: rename or remove one day in a template | `training_block_workout_detail` |
| `/api/training-blocks/<int:block_id>/workouts/<int:workout_id>/exercise-order/` | `PUT` | 🔒 coach | Coach-only: set the order of the movements inside one template day | `training_block_exercise_order` |
| `/api/training-blocks/<int:block_id>/workouts/<int:workout_id>/exercises/` | `POST` | 🔒 coach | Coach-only: add one movement to the end of a template day | `training_block_exercises_view` |
| `/api/training-blocks/<int:block_id>/workouts/<int:workout_id>/exercises/<int:exercise_id>/` | `PATCH,DELETE` | 🔒 coach | Coach-only: change or remove one prescribed movement in a template day | `training_block_exercise_detail` |
<!-- routes:templates:end -->

:::::

## Programs and the calendar

Creating a Training Program makes an editable plan for one Training Group. Previewing its
schedule writes nothing. Confirming the schedule creates Calendar slots; setting up a slot
creates its Training Session and roster. Starting that Session is a separate request.

:::::{dropdown} 14 routes

<!-- routes:programs-and-the-calendar:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/training-programs/` | `GET,POST` | 🔒 coach | Coach-only: a template DEPLOYED for a TrainingGroup, starting on a date | `training_programs_view` |
| `/api/training-programs/<int:program_id>/` | `GET,PATCH` | 🔒 coach | Coach-only: read one program, or change its name, group, planned start or end date | `training_program_detail` |
| `/api/training-programs/<int:program_id>/schedule/` | `POST` | 🔒 coach | Coach-only: put a program's days on the calendar (spec 14 Phase 2) | `training_program_schedule` |
| `/api/training-programs/<int:program_id>/schedule-preview/` | `GET` | 🔒 coach | Coach-only, changes nothing: the dates scheduling would give this program, and for each date another program already holds, who (spec 14 Phase 3) | `training_program_schedule_preview` |
| `/api/training-programs/<int:program_id>/workouts/` | `GET,POST` | 🔒 coach | Coach-only: a program's days; POST adds one, with its movements, in one call | `training_program_workouts_view` |
| `/api/training-programs/<int:program_id>/workout-order/` | `PUT` | 🔒 coach | Coach-only: set the order of a program's days (the whole list) | `training_program_workout_order` |
| `/api/training-programs/<int:program_id>/workouts/<int:workout_id>/` | `PATCH,DELETE` | 🔒 coach | Coach-only: rename or remove one day of a program | `training_program_workout_detail` |
| `/api/training-programs/<int:program_id>/workouts/<int:workout_id>/exercise-order/` | `PUT` | 🔒 coach | Coach-only: set the order of the movements inside one program day | `training_program_exercise_order` |
| `/api/training-programs/<int:program_id>/workouts/<int:workout_id>/exercises/` | `POST` | 🔒 coach | Coach-only: add one movement to the end of a program day | `training_program_exercises_view` |
| `/api/training-programs/<int:program_id>/workouts/<int:workout_id>/exercises/<int:exercise_id>/` | `PATCH,DELETE` | 🔒 coach | Coach-only: change or remove one movement in a program day | `training_program_exercise_detail` |
| `/api/training-programs/<int:program_id>/promote/` | `POST` | 🔒 coach | Coach-only: turn this program into a new reusable TrainingBlock | `training_program_promote` |
| `/api/scheduled-sessions/` | `GET` | 🔒 coach | Coach-only: the calendar — planned training slots | `scheduled_sessions_view` |
| `/api/scheduled-sessions/<int:slot_id>/` | `GET,PATCH` | 🔒 coach | Coach-only: read a Calendar entry or correct its name and scheduled date | `scheduled_session_detail` |
| `/api/scheduled-sessions/<int:slot_id>/session/` | `POST,DELETE` | 🔒 coach | Coach-only: set up a planned slot, or undo an unstarted setup | `scheduled_session_create_session` |
<!-- routes:programs-and-the-calendar:end -->

:::::

## Running a training day

The live session, and the room's current picture.

:::::{dropdown} 14 routes

<!-- routes:running-a-training-day:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/room-state/` | `GET` | local: open · online: coach, or an athlete on the running session (read only); tablets: read | The live picture of the room, for the wall display and the coach tablet | `room_state` |
| `/api/sessions/` | `GET,POST` | 🔒 coach | Coach-only | `sessions_view` |
| `/api/sessions/active/` | `GET` | local: open · online: anyone signed in; tablets: read | The rack tablet's ONE startup fetch (open, no login) | `sessions_active` |
| `/api/sessions/active/athlete/<int:athlete_id>/progress/` | `GET` | local: open · online: coach, or the athlete asked about; tablets: read | The rack's athlete DAY-VIEW (open, no login) | `athlete_progress` |
| `/api/sessions/active/status/` | `GET` | local: open · online: anyone signed in; tablets: read | Room state for the active session: each athlete's live status + since-when | `session_status` |
| `/api/sessions/active/check-in-list/` | `GET` | local: open · online: anyone signed in; tablets: read | The rack's check-in list, without plans, exercises or reference weights | `session_check_in_list` |
| `/api/sessions/active/id/` | `GET` | local: open · online: anyone signed in; tablets: read | The running room's session id, or null, for the online rack's ended check | `active_session_id` |
| `/api/sessions/<int:session_id>/` | `PATCH` | 🔒 coach | Coach-only: update a session | `session_detail` |
| `/api/sessions/<int:session_id>/name/` | `PATCH` | 🔒 coach | Rename a staged or running session without going through the end-day action | `session_name` |
| `/api/sessions/<int:session_id>/join/` | `POST` | remote only · athlete | Join a session online: get your own rack, checked in, with your own sensor on it | `session_join` |
| `/api/sessions/<int:session_id>/link/` | `GET` | 🔒 coach | A coach's view of a session link: its state, and once ended its report's four numbers | `session_link` |
| `/api/sessions/<int:session_id>/link/tablet/` | `GET` | remote only · open | The rack tablet's view of a session link: the name, the day, and whether it has ended | `session_link_tablet` |
| `/api/sessions/<int:session_id>/participation/` | `GET,POST,DELETE` | 🔒 coach | Coach-only: which TrainingGroups are training in this session, and what they're doing | `session_participation_view` |
| `/api/sessions/<int:session_id>/start/` | `POST` | 🔒 coach | Coach-only: start a session that was created ahead of time | `session_start` |
<!-- routes:running-a-training-day:end -->

:::::

## Performed work

Sets, reps, prescriptions, maxes, and everything derived from them.

:::::{dropdown} 13 routes

<!-- routes:performed-work:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/prescriptions/` | `GET,POST` | local: open · online: coach, or the athlete asked about | GET: an athlete's training plan for today, ?athlete={id} to filter (open) | `prescriptions_view` |
| `/api/reports/` | `GET` | 🔒 coach | Coach-only: browse finished training days, newest first | `reports_view` |
| `/api/reports/<int:report_id>/` | `GET` | 🔒 coach | Coach-only: one finished day in full | `report_detail_view` |
| `/api/reports/<int:report_id>/pdf/` | `GET` | 🔒 coach | Coach-only: the same finished day, as a printable PDF | `report_pdf_view` |
| `/api/reference-maxes/` | `POST` | 🔒 coach | Coach-only: record what athletes can currently lift | `reference_maxes_view` |
| `/api/sets/` | `POST` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Start a set: create the empty set record when an athlete begins, so the finish endpoint has something to fill in | `set_create` |
| `/api/sets/<int:set_id>/complete/` | `POST` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Save a finished set | `set_complete` |
| `/api/sets/<int:set_id>/reopen/` | `POST` | local: open · online: coach, or the rack's own athlete; tablets: own racks | Back to set (spec 11 Phase 12): put a set just ended back to lifting, exactly as it was, so an athlete who pressed End Set by accident can keep lifting, adjust it, call it a false set or swap the side, then End Set again | `set_reopen` |
| `/api/analytics/session/<int:session_id>/` | `GET` | 🔒 coach | Coach-only: a quick summary of one session — how many sets and reps total, and each athlete's average velocity | `analytics_session` |
| `/api/analytics/athlete/<int:athlete_id>/` | `GET` | 🔒 coach | Coach-only: everything the athlete and history tabs need (P13) | `analytics_athlete` |
| `/api/analytics/athlete/<int:athlete_id>/progress/` | `GET` | 🔒 coach | Coach-only: any athlete's recent progress over ?from= to ?to= (whole school days; the last 30 without them) | `analytics_athlete_progress` |
| `/api/analytics/history/` | `GET` | 🔒 coach | Coach-only: the current Training Group roster and its recent set history | `analytics_group_history` |
| `/api/analytics/trends/` | `GET` | 🔒 coach | Coach-only: which athletes are Behind, and which way each is going (spec 16 Phase 1) | `analytics_trends` |
<!-- routes:performed-work:end -->

:::::

### Behind, worked out on the server (spec 16 Phase 1)

An athlete is **Behind** when they were slower than the training day before on at least 3 of
their last 5 training days. It's judged on their whole history, never the date range, and an
athlete with too few days is simply not Behind. The rule is in `services/trends.py`.

`GET /api/analytics/trends/`, coach only, in both modes:

- `?group=<id>`: one Training Group's members. Without it, the active roster.
- `?from=YYYY-MM-DD&to=YYYY-MM-DD` (both optional, school days, both included): narrows
  `sets`, `avg_velocity`, `trend` and `change`. It never changes `behind`, `down_count`,
  `judged_over` or `last_trained`.
- The answer: `{group, from, to, rule: {down_days: 3, of_last: 5}, athletes: [...]}`. The
  athletes come Behind first, then the most down days, then whoever has been away longest.
  Each row has:
  - `athlete_id`
  - `last_trained`: ISO time of their newest counted set, or null
  - `trend`: `up`, `down`, `flat` or `none`, for the newest training day in the range
    against the one before it
  - `change`: m/s, or null
  - `behind`, `down_count`, `judged_over`: `judged_over` is how many of the last 5 days
    exist, and 0 means no history
  - `sets`: counted sets in the range
  - `avg_velocity`: the average of each set's speed in the range, or null
- It makes the same number of queries for 5 athletes or 50.

`GET /api/athletes/` adds `behind`, `down_count` and `judged_over` to each row **for a
coach only** (no extra query per athlete). The open gym-box list (no login) doesn't carry
them. Online, the route is coach-only, so an athlete never receives them about anyone.

Only counted work counts: finished sets, no false sets, coach adjustments or warm-ups
(`athlete_analytics.ANALYTICS_SETS`), and a set's speeds come from its counted reps. A
**training day** is a calendar day in the school's time zone.

### Mean or peak: the velocity each movement is judged by (spec 16)

`Exercise.velocity_metric` is `mean` (the default) or `peak`. Hang Clean, Power Clean and
Push Press in the built-in catalog are `peak` (migrations 0059 and 0060). Anything a coach or an import creates
starts as `mean`. Coaches can't change it: it's read-only on `GET /api/exercises/`, and it
appears in each movement of the rack's plan data next to `barbell`.

Every set keeps both `avg_velocity` and `peak_velocity`, so changing a movement's metric
rewrites nothing. Behind compares each set by its movement's metric
(`services/velocity_metric.JUDGED_SPEED`), and so do the rack screen, zones, records and
the coach's analytics. The screens use the same rule in `lib/judgedSpeed.ts`.

When a session ends, each frozen set keeps its movement's metric, so a report says what
was true that day. The report reader sends it as each set's `velocity_metric`; a report
frozen before then reads as `mean`.

**Judged values.** These fields keep their names but hold each movement's judged speed: the
peak for a peak movement, the mean for everything else. For a mean movement nothing changed.
- `GET /api/analytics/athlete/{id}/`: `summary.best_average`,
  `exercise_summaries[].best_average`, and each set's
  `measured.first_to_last_change_percent` (worked out from each rep's judged speed). Each
  set and each `exercise_summaries` row also carries `velocity_metric`.
- The room feed (`GET /api/room-state/`, the coach's and the wall's): each rack's `latest_set` and
  `live` carry `velocity_metric` beside the two raw speeds. The leaderboard's
  `best_avg_velocity` is the judged best (the leaderboard is one movement, so it compares
  like with like).
- `POST /api/sets/{id}/complete/`: each rep in the answer now has `peak_velocity` too.
- The athlete's pages. In `GET /api/athlete/sessions/{id}/`, each movement has
  `velocity_metric`, and each set's `avg_velocity` and `reps_detail` are judged, as is
  `totals.avg_velocity`. In My Recent Progress, each movement has `velocity_metric`, and
  `top_set_avg_velocity` and `best_rep_velocity` are judged.

- Speed records (`services/records.py`): End Set's `is_velocity_pr` and the usage page's
  "fastest" record counts compare each movement by its own speed (before, every movement
  was compared by peak). Only sets with a measured speed count. Finished months on the usage
  page were frozen when they ended and keep their old counts; the current month and any
  period worked out live recount by the new rule.

**Still by mean** for every movement:
- Which reps count: a rep "too slow" (below 0.12 m/s) is measured by its mean. That cut-off
  was set on mean speeds.
- The wall's "Fastest set average" insight.

### What History reads about plans and reports (spec 16 Phase 3)

- **`GET /api/reports/{id}/`** (and `?athlete=`): each athlete carries `plan`, the plan
  the session froze. It's a list of `{exercise_id, name, planned_sets, target_reps,
  velocity_zone_min, velocity_zone_max}`, with no weights. It's `[]` for a report frozen
  before plans were (version 2 and older version 1 reports kept theirs as `prescriptions`
  or `prescription`). Each set also carries `exercise_id` (null in older reports, which
  saved only the name) and `velocity_metric`.
- **`GET /api/analytics/athlete/{id}/`** adds:
  - `open_plan: {session_id, plan} | null`: the plan for the Training Session the athlete
    is in that is still running (started, not ended), in the same shape as `plan` above.
    It's null when they're in none.
  - `report_id` on each set's `session` block: that session's frozen report, or null
    while it has none. One query for all the sets.

### A coach opens an athlete's progress (spec 16 Phase 8)

- **`GET /api/analytics/athlete/{id}/progress/?from=&to=`**: coach only, on a gym box and
  online, for any athlete, deactivated ones included (their history is kept). The answer is
  exactly what that athlete's own My Recent Progress gets (`athlete_progress.progress_for`),
  without `pdf_max_days` (a coach's PDFs are in History). An unknown athlete gets 404
  `{"error": "athlete not found"}`, and a bad range gets 400 `{"range": …}`, like the other
  analytics routes. It costs the same number of queries however many sessions and lifts.
- The athlete's own route (`/api/athlete/progress/`) stays theirs: it never takes an id.
- **Lifts are matched by id:** each progress movement carries `exercise_id`, and so do
  each `exercise_summaries` row and each set in `GET /api/analytics/athlete/{id}/`.
- **Days are the school's** (`school_usage.school_time_zone`), for My Recent Progress, the
  coach's copy, the athlete's PDF download and the trends route:
  - a range without dates ends on the school's today;
  - a session counts on the day, week, month or quarter it started on in the school's zone,
    not UTC's.
  - Before this, an evening session in the US counted on the next day.

### Coaches' notes on an athlete (spec 16 Phase 9)

Each note is its own row (`AthleteNote`). Coach only, on a gym box and online; an athlete,
the common login and no login get 401 or 403 on every one of these.

- **`GET /api/athletes/{id}/notes/`**: the athlete's notes, newest first, deactivated athletes'
  included. Each is `{id, text, author_name, source, session, created_at, edited_at}`:
  - `author_name` is the coach's name, or null when nobody is known: a note copied from
    the old single text, or one whose login was deleted from the database (the app only
    switches a coach off, which keeps their name). The screen says "Earlier note".
  - `source` is `written` (the Notes tab), `quick` (SESSION's Quick Note), `earlier`
    (copied from the old text) or `imported` (the roster sheet's `notes` column).
  - `session` is `{id, label}` for a quick note written while a Training Session ran, else null.
  - The same number of queries however many notes.
- **`POST /api/athletes/{id}/notes/`** `{"text"}` adds one by the signed-in coach (201, the
  note). With `"quick": true` it is a quick note, filed under the Training Session that
  athlete follows now (their own when sessions joined), or none when nothing runs.
- **`PATCH /api/athletes/{id}/notes/{note_id}/`** `{"text"}` changes its words and sets
  `edited_at` (the same words are not an edit). **`DELETE`** removes it (204). Any coach may
  change any note. A note of another athlete is 404 at this address.
- **Text:** trimmed, then kept and returned as typed, plain text (never HTML). Empty, over
  4,000 characters, not text, or holding a NUL character: 400 `{"text": […]}`. A longer note
  copied from the old text can be edited as long as it doesn't grow.
- **A deactivated athlete:** adding, changing or removing is 409
  `{"code": "athlete_archived", …}`.
- **`notes` is no longer on the athlete record** (`/api/athletes/` and `/api/athletes/{id}/`);
  migration 0062 copied each athlete's text into rows and 0063 dropped the column.

### The report PDF (spec 16 Phase 6)

`GET /api/reports/{id}/pdf/` and the athlete's own download draw the board `F_ReportPdf`:

- **Page 1:** a header band, the session's name with its date and time as chips, four
  numbers (athletes lifted, sets done against the plan, reps counted, the first planned
  movement's room average), the plan, and every athlete with a completion bar, those short
  of plan first.
- **Then one block per athlete:** each set as a card with its velocity and one bar per
  counted rep. The bar is green in the planned zone, amber outside it, and grey with no
  zone. Each planned set never done is a dashed "Not done" card.
- **Every page** has a footer with the report number and "Page n of N".

The blocks start right under the table when page 1 has room, and are packed onto the pages
after it, each block kept whole (Devin's walk, W8). A one-athlete copy is the same block
without page 1; when it fits on one page, the page is cut to its content instead of a
mostly empty letter page. The PDF reads only the frozen report
through the same reader as the screens. Its totals are the screens' totals
(`reports.report_summary`), and the plan comes from `reports.planned_movements`. The times
print in the school's time zone. The page and size limits are unchanged; a report over
them gets 413.

### `sets/<id>/complete/` is the only way rep data reaches the database

It takes a **whole set at once** — the summary plus every rep — written in a single
transaction. There is no endpoint that accepts an individual rep, and no streaming
path; the server's message subscriber ignores rep topics entirely (see
{doc}`../../journal/core/real-time`).

**Why that matters as a rule:** the database can never hold a half-written set. Either
the whole set landed or none of it did. Anything adding a per-rep write path is
fighting the design in {doc}`../../journal/core/rack-screen`, not extending it.

### Which reps count, and a set with no sensor (spec 11)

Every rep the sensor sent is saved. The server marks each one `counts` (true or false) and, when false, a
`count_reason`: `too_slow` (mean speed under 0.12 m/s, so picking the board up never counts and never uses
up a planned rep) or `past_plan` (past the reps planned for that athlete and movement). The set's
`reps_completed`, `avg_velocity` and `peak_velocity` are worked out from the counted reps, not taken from
the body. With no planned reps (a Quick Training Session) nothing is capped. The rule is
`services/rep_counting.py`; `rack_state` answers it live for each rep as the tablet reports it.

`POST /api/sets/` started from a rack (`rack_number`) never depends on the sensor: none, switched off
or live, the set starts and the rack listens (the rack's controller pass is still required). When nothing was measured the rack sends `sets/<id>/complete/` with the
typed `reps_completed`, an optional `weight_lbs` and no `reps` list: the set saves with no velocities. It
counts in sets and reps done, never as a personal record, a best to beat, or the room's fastest
(`services/measured_sets.py`: a set was measured when it has an average speed). `set_complete` finds a
sensorless set's rack as the one it is the current set of.

`GET /api/room-state/` is also readable, online, by an athlete on the running session (the room display on
their phone); never by another athlete, never with `?details=true`, and never to write.

### The same tablet in two tabs: Use this tab (spec 11 Phase 7)

`POST /api/racks/{n}/controller/acquire/` takes one more optional field, `take_over` (true or false,
default false), beside `recover`. A rack's own tablet with the rack open in a second tab is refused
`409 rack_controller_busy` as before, and the answer now says `"held_by_this_device": true`. With
`"take_over": true` that tablet takes the rack: a new `controller_epoch`, an open set carries on in this
tab untouched, and the old tab's next heartbeat or command is refused `409 rack_controller_stale`, also
with `"held_by_this_device": true` while the new tab holds the rack. Any other device is refused as before
(`409 rack_screen_not_assigned` on a local install, `403` for another tablet's common-login sign-in). The
field is left out, never false, when it doesn't apply. An online athlete's own rack ignores `take_over`:
their newest tab always takes it.

### Which reps count, set by the coach, and warm-up sets (spec 14 Phase 8)

A block's movement and a program's movement carry five more fields (and `each_side`, below), all empty by default (every rep
counts, no warm-up):

| Field | What it is |
|---|---|
| `count_from`, `count_to` | The first and last rep that count, by the plan's rep numbers: `4`, `6` on 8 reps means reps 4–6. Both empty (every rep counts) or 1 ≤ from ≤ to ≤ `reps`. A range over every rep is stored empty. Replaced `count_last` (migration 0038 turned "the last N of R" into R−N+1 … R) |
| `warmup_sets`, `warmup_reps`, `warmup_percent` | The movement's own warm-up, lifted first and never counted. All three or none |

They come back on every movement row: `GET /api/training-blocks/` and `GET /api/training-blocks/{id}/`
(each day's `exercises`), `GET /api/training-blocks/{id}/workouts/`, `GET /api/training-programs/`, and
`GET /api/athletes/{id}/program/`. They are written through the block routes: in each row of
`POST /api/training-blocks/{id}/workouts/`, and by `PATCH .../workouts/{day}/exercises/{row}/` (send
`null` to clear). A rule that can't be is refused with `400 {"code": "invalid_count_rule", "detail": …}`:
one end of the range without the other, a range outside 1 to `reps` or with its first rep after its last,
or a warm-up missing one of its three. Sending one end moves it and keeps the other. Sending 1 to `reps`
saves both empty. A PATCH that lowers `reps` keeps the range's rep numbers: it clips the end (4–6 at 5 reps
is 4–5), or clears the range when the reps end before it starts (every rep counts); the response carries
the result. A program's rows
take the same fields on the same routes under `/api/training-programs/{id}/`. They get the rule when a
block is copied into a program, and `POST /api/training-programs/{id}/promote/` copies it back up. The columns are listed once,
`models.PRESCRIPTION_FIELDS`, so a copy carries them all.

`count_reason` gains three answers: `before_counted` (a place before the range), `after_counted` (a place
after it, still inside the plan) and `warmup` (every real rep of a warm-up set). Places are the plan's:
too-slow reps take none. An athlete with their own reps keeps the same rep numbers: with 4–6 counting of 8,
6 reps count 4–6, 5 reps count 4–5, and 3 (fewer than the first counted rep) count every rep
(`models.fit_count_range`, the same rule as lowering the plan's reps). Rep 9 of 8 is still `past_plan`.

A warm-up set is a `Set` with `is_warmup` (sent on `POST /api/sets/`). It is left out of every count of
work, as coach adjustments are: reps, averages, sets done, has-data and makeups, analytics, reports, the
room's totals, records and bests. The one rule is `services/work_sets.WORK`; `services/measured_sets` builds
on it. The rack's day view offers the warm-ups first (`next_is_warmup`, `warmup_weight_lbs`), numbered
1, 2…; the first working set after them is set 1.

### Movements done each side (spec 11 Phase 10)

A block's and a program's movement also carry `each_side` (true or false, default false): the movement is
lifted one side at a time inside one set (Bulgarian split squat, single-arm row). Its `reps` are per side,
so 3 × 4 each side is 8 reps a set at the rack; `sets` don't double. It is copied, written (`POST` a day,
`PATCH` a row; anything but true or false is `invalid_count_rule`) and returned wherever `count_from` /
`count_to` are, and the rack's day view carries it on each movement. A set of such a movement has 2 × `reps`
places, never with a grey rep between the sides: the 2 × (`count_from` − 1) reps before the range come first
(`before_counted`), then the 2 × (`count_to` − `count_from` + 1) counted reps (the first half one side, the
second half the other), then the 2 × (`reps` − `count_to`) after it (`after_counted`), then anything past
2 × `reps` (`past_plan`); too-slow reps take no place. 3 a side counting 2–3 is before, before, counted ×4.
An athlete with their own reps keeps the same rep numbers, with `reps` = theirs.

`sets/<id>/complete/` takes `first_side` (`right` or `left`): which side came first, chosen on the rack
until End Set. On an each-side movement it is saved as sent, `right` when left out; on any other movement it
is saved empty. A set returns it (`POST /api/sets/`, `sets/<id>/complete/`), and so do the room's latest set,
the coach's analytics sets and the daily report's sets. Which side each counted rep was on is not stored: the
rack works it out from the plan and `first_side` with `lib/repCounting.ts` (`setParts`, `repSetParts`), the
twin of the server's rule, both tested against `django/event_handler/test_data/each_side_cases.json`.

### Adjusting a set before End Set (spec 11 Phase 11)

Before End Set the athlete can fix a slip. `sets/<id>/complete/` may carry three rep numbers:
`frame_from` and `frame_to` (the counting frame's first and last rep) and `removed_rep` (one rep taken out
of it, or null). The frame counts exactly as many reps as the plan (both sides on an each-side set), not
counting too-slow reps or the removed one; it may come up short only where the set did (ending on the last
rep lifted, no further right than the plan put it). Anything else (a frame that would count more, ends that
aren't reps lifted or are too slow, a removed rep outside the frame, a list of removed reps, half a frame, or
a set with no plan) is refused with `400 {"code": "invalid_adjustment", "detail": …}` before anything is
saved; the set stays open. From the frame: reps before it are `before_counted`, reps after it
`after_counted` (or `past_plan` past the plan's places), the removed one `removed` (a new `count_reason`),
too-slow reps stay `too_slow`; every rep is kept. The set's `adjusted` is true when that differs from what
the plan alone marks (sending the plan's own frame isn't an adjustment). `adjusted` comes back on the set
(`POST /api/sets/`, `sets/<id>/complete/`), the room's latest set, the coach's analytics sets, the daily
report's sets and the athlete's own past sessions. No frame sent means the plan decides, as before. The
rack's twin is `lib/repCounting.ts` (`defaultFrame`, `slideFrame`, `frameStartingAt`, `adjustSet`), tested
with the server's rule against `django/event_handler/test_data/adjust_cases.json`.

### Back to set: reopening a set from its summary (spec 11 Phase 12)

`POST /api/sets/<id>/reopen/` takes a just-ended set back to lifting, so an athlete who pressed End Set by
accident can keep lifting, adjust it, call it a false set or swap the side, then End Set again. Same
permission and controller command as `complete/`: the rack's controller headers and a body of only
`command_id` and `expected_state_version`; a retry with the same `command_id` gets the same answer and
reopens once. A coach elsewhere has no controller pass and is refused (`409 rack_controller_required`).

A set is sealed once the athlete leaves its summary (Start Rest, the next set, another athlete or set at
that rack, or the session ending), not at End Set. So it reopens only while its rack is still on its
summary: phase `summary`, nothing open, this athlete and movement chosen, and the summary started at the
very moment the set ended (End Set stamps both with one clock reading). A set with a sensor looks at its
sensor's rack; one without looks for the rack whose summary that is. It must also be the athlete's newest
set, not a false set, in a running session. Otherwise `409 {"code": "set_sealed", "detail": …}` in plain
words, or `409 set_already_open` when it is already open again.

In one locked step it removes the set's reps; clears `ended_at`, the totals, `first_side`, `adjusted` and
`is_false_set` (`weight_lbs` stays; a hand-save form sends its load again); and puts the rack back to
`active` on that set with the readout it had (reps heard, counted and lifted, the newest rep's speed and
colour; all empty for a set saved by hand), bumping `state_version`. It answers `200` with the rack state
(as `GET racks/<n>/state/`) plus `set_id`, publishes `{"type": "set_reopened", "set_id", "athlete",
"rack_number"}` to the rack, and writes a `set_reopened` room event, so the room display and leaderboard
read the set as lifting again until End Set saves it. Nothing else needs undoing: "best ever" is worked out
at End Set and never stored, and saved maxes only change when the session ends.

## Spreadsheet import

Two routes for all three kinds of sheet.

:::::{dropdown} 2 routes

<!-- routes:spreadsheet-import:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/imports/preview/` | `POST` | 🔒 coach | Check an uploaded spreadsheet and write NOTHING | `import_preview` |
| `/api/imports/` | `POST` | 🔒 coach | Re-check an uploaded spreadsheet and, if it is clean, save it in one step | `import_commit` |
<!-- routes:spreadsheet-import:end -->

:::::


## Signing in and accounts

Sign-in, first-run setup, coach accounts, and athletes using a login link.

:::::{dropdown} 24 routes

<!-- routes:signing-in-and-accounts:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/common-login/` | `GET` | remote only · 🔒 coach | The card: set up or not, its username, and the devices signed in with it | `common_login` |
| `/api/common-login/set-up/` | `POST` | remote only · 🔒 administrator | Make the common login: a username and a password, typed by an administrator | `common_login_set_up` |
| `/api/common-login/password/` | `POST` | remote only · 🔒 administrator | A new password, typed by an administrator | `CommonLoginPasswordView` |
| `/api/common-login/show/` | `POST` | remote only · 🔒 coach | Show: the password, for a coach about to sign a tablet in | `common_login_show` |
| `/api/common-login/devices/<int:device_pk>/sign-out/` | `POST` | remote only · 🔒 coach | Sign one device out (a lost or stuck tablet) | `common_device_sign_out` |
| `/api/auth/setup/` | `GET,POST` | open | First-run enrollment | `SetupView` |
| `/api/auth/me/` | `GET,PATCH` | signed in | "Who am I": any signed-in login may ask, whatever its role | `CoachSessionView` |
| `/api/auth/password/` | `POST` | signed in | Let a signed-in coach replace their own password | `PasswordChangeView` |
| `/api/auth/email/` | `POST` | 🔒 coach | A coach adds, changes or takes away the email on their own login (spec 20.3) | `OwnEmailView` |
| `/api/auth/login-link/lookup/` | `POST` | remote only · open | "Who is this link for, and what does it do?" Only that athlete's name (the page says "Hi <name>"), `does` (create, sign_in or password) and, when they have one, their username | `LoginLinkLookupView` |
| `/api/auth/login-link/redeem/` | `POST` | remote only · open | Use the link: make the athlete's login or set its new password if that is what the link does, and sign them straight in | `LoginLinkRedeemView` |
| `/api/auth/coach-link/lookup/` | `POST` | remote only · open | "Who is this coach's link for?" A new coach's name, or the username whose password it resets | `CoachLinkLookupView` |
| `/api/auth/coach-link/redeem/` | `POST` | remote only · open | Use a coach's link: a new coach's login, or a coach's new password; then sign them in | `CoachLinkRedeemView` |
| `/api/auth/code/check/` | `POST` | local only · open | "What is this code for?" A new coach (with the name they were invited by), or the username whose password it resets | `LoginCodeCheckView` |
| `/api/auth/code/` | `POST` | local only · open | Use the code: a new coach's login, or a coach's new password; then sign them in, with the same reply signing in gives | `LoginCodeUseView` |
| `/api/coaches/` | `GET` | 🔒 administrator | Every coach login, and the invitations nobody has used yet (administrators) | `CoachListView` |
| `/api/coaches/invite/` | `POST` | 🔒 administrator | A login link (or code) for a new coach: they choose their own username and password with it | `CoachInviteView` |
| `/api/coaches/codes/<int:code_id>/` | `POST,PATCH,DELETE` | 🔒 administrator | One login code: an invitation's code again, its kept email, or cancel any code | `CoachCodeView` |
| `/api/coaches/directory/` | `GET` | 🔒 coach | Who can be picked for a group (spec 17): every active coach, by name | `CoachDirectoryView` |
| `/api/coaches/<int:user_id>/` | `PATCH` | 🔒 administrator | Change one coach login: switch it off or on, make it an administrator, or keep its email | `CoachDetailView` |
| `/api/coaches/<int:user_id>/reset/` | `POST` | 🔒 administrator | A reset link (or code) for one coach: they choose a new password with it, on the same login | `CoachResetPasswordView` |
| `/api/auth/login/` | `POST` | open | Sign in with a username and password, coach or athlete; wrong tries are slowed down | `CoachTokenObtainPairView` |
| `/api/auth/refresh/` | `POST` | open | Renew a sign-in, refused for a login that was switched off or lost its role | `CheckedTokenRefreshView` |
| `/api/auth/sign-out/` | `POST` | open | Sign out: end this sign-in on the server too, with every renewal of it, so a copy taken from the device stops as well (spec 18.2) | `SignOutView` |
<!-- routes:signing-in-and-accounts:end -->

:::::

## Sensors online

An athlete's own sensor: a one-time code to add it, the sensor claiming itself with it, and removing it. Remote only. The school's own sensors are here too, and a gym box has those.

:::::{dropdown} 7 routes

<!-- routes:sensors-online:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/athlete/sensor-code/` | `GET,POST` | remote only · athlete | POST: a one-time code to give a new sensor (shown once; works once, for 15 minutes) | `sensor_code` |
| `/api/athlete/sensors/` | `GET` | remote only · athlete | The sensors that belong to the signed-in athlete, seen most recently first, each live (holds their rack, its reps count) or standby (spec 12) | `my_sensors` |
| `/api/athlete/sensors/<str:node_id>/` | `DELETE` | remote only · athlete | Remove one of my sensors | `my_sensor` |
| `/api/sensors/claim/` | `POST` | remote only · open | A sensor claims itself with an athlete's code and gets its own login | `SensorClaimView` |
| `/api/school-sensors/` | `GET` | local: open · online: coach | Every school sensor: name, battery, last seen, and the rack it's on (Room Layout) | `school_sensor_list` |
| `/api/school-sensors/code/` | `GET,POST` | remote only · 🔒 coach | POST {name}: a one-time code for a new school sensor called that (shown once; works once, for 15 minutes) | `school_sensor_code` |
| `/api/school-sensors/<str:node_id>/` | `PATCH` | local: open · online: coach | Rename a school sensor {name}, to match its sticker | `school_sensor_name` |
<!-- routes:sensors-online:end -->

:::::


## The athlete's pages

An online athlete's own pages: Home, their past sessions, their progress (spec 10). Remote only; an athlete sees only their own numbers.

:::::{dropdown} 5 routes

<!-- routes:the-athlete-s-pages:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/athlete/home/` | `GET` | remote only · athlete | Home for the signed-in athlete: what's coming up, what's live, their last five sessions | `home` |
| `/api/athlete/sessions/` | `GET` | remote only · athlete | The signed-in athlete's ended sessions, newest first, 20 at a time (?before= for the next page) | `athlete_sessions` |
| `/api/athlete/progress/` | `GET` | remote only · athlete | My Recent Progress for the signed-in athlete: their own trends over ?from= to ?to= (whole days) | `my_progress` |
| `/api/athlete/progress/report/` | `GET` | remote only · athlete | The signed-in athlete's own sets from ?from= to ?to= as a PDF, in the daily report's layout | `my_progress_report` |
| `/api/athlete/sessions/<int:session_id>/` | `GET` | remote only · athlete | One session of the signed-in athlete's: their own sets by movement, with totals; or, for an ended session they were on but didn't lift in, its banner and `lifted: false` (spec 16c) | `athlete_session` |
<!-- routes:the-athlete-s-pages:end -->

:::::


## School usage

How many of the school's athletes lifted each week, for the usage screens (spec 13).

:::::{dropdown} 11 routes

<!-- routes:school-usage:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/usage/weeks/` | `GET` | 🔒 coach | GET ?last=6: the last 6 finished weeks and this week so far, oldest first, each with its % logged, its own-login share and its % by group; plus this week's "Who hasn't logged", by group, the trial's goals, and the Monday counting started | `usage_weeks` |
| `/api/usage/months/` | `GET` | 🔒 coach | Every counted month, newest first, with its period and totals; plus the paid school's season average since purchase | `usage_months` |
| `/api/usage/months/<str:month>/` | `GET` | 🔒 coach | One month as yyyy-mm: its Monday-assigned weeks, own-login shares, groups, totals, sensor and rack use | `usage_month` |
| `/api/usage/trial/` | `GET` | 🔒 coach | The school's trial, live while it runs and frozen after it ends: both targets, weeks, totals, groups, account peaks, hybrid speed changes and the Trial Summary | `usage_trial` |
| `/api/usage/trials/` | `GET` | 🔒 coach | "Past trials": every trial that has begun, newest first, each with its dates (first:last, the key to read it by), `is_newest`, weeks, both targets' averages and whether it met them, from its own report | `usage_trials` |
| `/api/usage/trials/<str:dates>/` | `GET` | 🔒 coach | One trial by its dates as first:last (2027-01-11:2027-02-07), in the same shape as usage/trial/ | `usage_trial_by_dates` |
| `/api/usage/year/<str:year>/` | `GET` | 🔒 coach | The yyyy-yy August–July Summary, for every coach only during the current paid subscription's renewal window | `usage_year` |
| `/api/usage/limits/` | `GET` | 🔒 coach | For every coach, on every page: the school's `stretch` (none / during / end_of_trial / paying / renewal_window / renewal_overdue / coming_back, the one rule every usage screen follows), athlete accounts and Coach Accounts used, the limit, the cushion and the count bar's state (none on Elite until its limits are recorded), where each plan would end when nothing is limited (a trial, its 2 weeks after, that Elite), any heads-up (admin coaches), the over-limit clock, and only when they show: the renewal or overdue notice, what the welcome-back card needs, and for a regular coach the admin coaches' names to ask | `usage_limits` |
| `/api/usage/notices/dismiss/` | `POST` | 🔒 coach | This coach closed a notice, so it stays closed: a heads-up ("near", "nearer", "limit") until the next threshold, the "over_limit" banner for the rest of the day (both with "kind": "athletes" or "coaches"), the "renewal" notice until the next renewal date, or the "renewal_overdue" notice for the rest of the day | `usage_dismiss_notice` |
| `/api/usage/subscription/` | `GET` | 🔒 administrator | The Subscription tab: the subscription in force, the picker (every tier and add-on pack on offer, the school's own plan, the packs a box opens with, what every subscription includes; amounts are null until prices are shown), used against its limits, the renewal date and window, a running add-on's end date, the subscription updates (each trial one row with its result) and invoices (newest first), "Request sent on …" until the record next changes, the operator's name and how to reach them, the billing link (null until there is one), who will be or is paused (newest first), the trial bonuses (null unless the school can still earn or claim them), and who a request is from | `UsageSubscriptionView` |
| `/api/usage/requests/` | `POST` | 🔒 administrator | The picker's request: record the `tier` an admin coach asks for, with its `packs` ({"team": 1}; a pack always needs a tier, Starter at minimum) and an optional `note`, beside the school's use at that moment, and email it | `UsageRequestView` |
<!-- routes:school-usage:end -->

:::::

**Phase 3 response rules.** A month contains weeks whose Mondays fall in it; its
`period_start`/`period_end` can therefore cross the calendar month. Past months and finished
trials are frozen once. The month list also returns `season`, the average weekly participation
since the current paid purchase. `totals.lifted_online` is absent when there are no such sets.
`totals.records` contains `total`, `max_highs`, `heaviest` and `fastest`.

Trial `stretch` is `during`, `end_of_trial`, `paying`, `renewal_window` or `coming_back`.
While a trial runs, `weekly_average` counts its finished weeks only; once it is over every week
of it counts, a last week cut short included. `what_fits` includes observed account peaks, the
closest fit (`services/plans.py`, the one home of tiers, packs and prices; for a school with a plan
running, never a smaller one than it has), and whether older rows
needed a current-count fallback. `bonuses` (here and on `usage/subscription/`) is null unless a
trial is running (`earned` false: a yearly request sent before it ends includes them) or ended with
both goals met no more than 14 days ago (`earned` true): `trial_ends`, `claim_by`,
`days_left`, the tier that `fits`, and each tier's `link` words and `items` (`note`: a small line;
`value` in dollars is null for a coach who isn't an administrator and while prices are off). Only
sensors are named; any other bonus is sent as a surprise. A tier priced by quote has no `items` but
`mystery`: how many blurred `rows` to draw, and whether they are `priced`.
Each tier and pack in the picker has `yearly`, `monthly` and `yearly_by_month`: the yearly price over
12 months, rounded up to the next dollar. That one is only to show; every total uses `yearly`.
A yearly request sent then lists them in its email to support; a monthly one carries none. Speed results have `method: normalized` or `same_load`;
`left_out_count` reports real lifters without enough matching sensor data. Year routes return
404 outside the current renewal window or for a different school-year label.


## Export my data

What a school has recorded, in a zip an administrator downloads, in every plan (spec 19): the spreadsheets they tick, or a complete copy (spec 20.1). A press only asks; a process of its own makes the file, never while a session is Live.

:::::{dropdown} 4 routes

<!-- routes:export-my-data:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/school/export/` | `GET,POST` | 🔒 administrator | The timeline of exports, newest first, and what can be ticked (GET), or ask for one to be made in the background (POST {kind, included}: 202, or 200 with the one already under way), even for a lapsed school | `SchoolExportView` |
| `/api/school/export/estimate/` | `GET` | 🔒 administrator | How many rows each spreadsheet and the complete copy would hold, and how many rows a second this school's exports go at, slowest and fastest, for the page's estimate | `SchoolExportEstimate` |
| `/api/school/export/<int:pk>/cancel/` | `POST` | 🔒 administrator | Stop an export that is waiting or being made; the half-written file goes | `SchoolExportCancel` |
| `/api/school/export/<int:pk>/download/` | `GET` | 🔒 administrator | The export's zip, while it is kept (a day), noting when it was downloaded; 410 once it isn't, or before it is made; 404 for no such export | `SchoolExportDownload` |
<!-- routes:export-my-data:end -->

:::::

## The help buddy

What a coach sends Edge Athlete from the app, and the addresses they get replies at (spec 20.4). Online only.

:::::{dropdown} 4 routes

<!-- routes:the-help-buddy:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/support/` | `GET` | remote only · 🔒 coach | The addresses a reply can go to, and which one to pick first | `SupportView` |
| `/api/support/messages/` | `POST` | remote only · 🔒 coach | Send one message | `SupportMessagesView` |
| `/api/support/addresses/` | `POST` | remote only · 🔒 coach | Keep one more address of your own for replies | `SupportAddressesView` |
| `/api/support/addresses/<int:pk>/` | `DELETE` | remote only · 🔒 coach | Take one of your added addresses off the list | `SupportAddressView` |
<!-- routes:the-help-buddy:end -->

:::::

## What's new

What an update changed, for the person signed in (spec 20.5).

:::::{dropdown} 3 routes

<!-- routes:what-s-new:start -->
| Route | Methods | Access | What it does | Handler |
|---|---|---|---|---|
| `/api/whats-new/` | `GET` | coach or athlete | This login's news, how much of it is new to them, and which new things still have a white dot | `WhatsNewView` |
| `/api/whats-new/read/` | `POST` | coach or athlete | Got it: this login has read everything up to the version its page showed | `WhatsNewReadView` |
| `/api/whats-new/opened/` | `POST` | coach or athlete | A new thing was opened: its white dot goes, on every device of this login | `WhatsNewOpenedView` |
<!-- routes:what-s-new:end -->

:::::
<!-- ROUTES SECTION END -->
