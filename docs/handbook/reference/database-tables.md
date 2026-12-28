# Database tables

The part of the system where a wrong assumption does lasting damage, because it changes
numbers a coach then trains people against.

**This page is the tables.** Every one is collapsed below, carrying its own schema and
the decisions attached to it — open the ones you need. The only thing kept out here is
the tuning file, because it is not a table.


::::::{dropdown} New here? The database in plain English

**What this is.** A friendly tour of every table in the Edge Athlete database and how
they fit together — written so you don't need to be an engineer to follow it. If you've
ever wondered "where does the app keep the athletes?" or "what actually happens when a
set finishes?", this is the map.

**The one sentence version.** Edge Athlete watches athletes lift a barbell, measures how
fast the bar moves, and saves every rep so coaches can see who's training well and who's
fatiguing. The database is where all of that is remembered.

> **How to read this doc.** A "table" is just a list — think of a spreadsheet with one
> tab per kind of thing (one tab for athletes, one for sets, and so on). Each row is one
> item; each column is one detail about it. When one table "points to" another, it just
> means a row remembers which row it belongs to — like a set remembering which athlete
> did it. That's all you need to know to follow everything below.

The source of truth is `django/event_handler/models.py` (in the private source repository),
which carries the full reasoning in comments. This is the readable version.

## The 30-second big picture

There are four worlds in this system, and the tables split along them:

1. **The equipment on the gym floor** — the sensors on the bars and the tablets at each rack.
2. **The people** — the athletes, the groups they train in, and the coaches who run them.
3. **The plan** — the reusable templates, the deployed instances, and the calendar.
4. **The training that actually happened** — sessions, sets, reps, and the frozen report.

Everything connects back to two anchors: an **athlete** (who) and an **exercise** (what
movement).

## The idea that explains the whole schema

**A plan never stores pounds. It stores a percent.**

A coach writes "Back Squat — 5×3 at 80%" *once*, for a whole group. Each athlete's actual
bar weight is worked out at the moment it's read: 80% × *that athlete's own current
benchmark*. Thirty athletes, one plan, thirty correct bars — and when someone gets
stronger their weights follow automatically, because the benchmark moved, not because
anyone edited the plan.

This is why you will not find a "target weight" column anywhere. If you go looking for one
and can't find it, that's the design working.

## World 1 — The equipment on the gym floor

### `Node` — the sensor on the barbell
The device (an ESP32 with a motion sensor) clamped to a bar. It's what actually measures
bar speed. Each node has a permanent name (`node_id`), and it's linked to a rack
(`rack_number`) by one rep: pick it on the rack's tablet or in Room Layout, then lift. It reports its own health every few seconds —
battery, signal, when it was last heard from. It can also carry a list of movements its
rack is *physically capable* of; that filters what the tablet offers, and never blocks a
set.

*Think of it as:* the fitness tracker on the bar.

### `RackScreen` — the tablet standing at a rack
The touchscreen at each rack showing the live workout. Like the node, it has its own
permanent id (`device_id`, created by the browser on first setup) and a `rack_number`,
which it gets when it makes its own rack.

> **The single most important "gotcha" in the whole system:** the sensor (`Node`) and the
> tablet (`RackScreen`) are **two completely separate things**. They are *not* linked in
> the database. The only thing that connects them is that both carry the **same rack
> number**. So "Rack 3" is really "whichever sensor is linked to rack 3" plus "whichever
> tablet made rack 3". Either can be swapped without the other.

### `MonitoringEvent` — "something changed, tell the wall display"
A durable note that the room state moved. It's written the instant something happens, and
a separate loop delivers it to the dashboard afterward and ticks it off. Built this way on
purpose: if the connection drops, the row simply stays undelivered until the next attempt,
instead of the update vanishing.

## World 2 — The people

### `Athlete` — a lifter
One person who trains: their name, an optional NFC tag id (tap-to-identify
at a rack), and the groups they currently train with.

An athlete can be in **several groups at once** — a football player might also sit in a
speed group, and each group runs its own plan. Which plan applies on a given day is
answered by the session itself. Membership is current-state only: adding or removing a
group never rewrites history, because past sessions and sets stay attached to whatever
they were created under.

Coaches' notes about them are rows of `AthleteNote` (spec 16 Phase 9), not a column here.

### `TrainingGroup` — a named subset of athletes who train together
"Varsity Football", "Freshman Speed".

> ⚠️ **This is not the list of everyone in the system.** Every person lives in `Athlete`;
> a group is a *slice* of them that a coach hangs a plan on. A gym runs many groups at
> once, and several groups can share one session.

It carries no dates and no workouts — it is "who trains together", not a schedule.

### `TrainingGroupCoach` — which staff run a group
Real weight rooms put several people on one group: a head coach plus assistants. This is
the table that says so, with a `role` on each row.

> ⚠️ **Being listed here is a statement, not a permission.** Nothing in the API asks this
> table whether a write is allowed: every coach can open and change every group. That is a
> deliberate choice ("filter, not fence"), so **don't read a row here as authorization**.

**"Assigned to me" is worked out from here, never stored (spec 17).** This table is the only place a
coach's work is written down. Everything else hangs off a group: a program belongs to one
group, a Calendar slot to one program, a Training Session to the programs on it (or, for a
Quick Training Session with no program, to the groups its athletes are in), an athlete to
the groups they're in. So a coach's groups, programs, Calendar slots, sessions and athletes
are followed along that chain each time they're asked for (`services/coach_scope.py`), and
the lists answer `?coach=me` with `assigned` and `coaches` on each item. A copy stored on each
program or session would drift the first time a group changed hands. Coaches hang off the
group, not the program: a new program for the same group needs nothing assigned. The one
stored copy is a finished day's report, which freezes the session's coach names when the
day ends, because a report keeps saying what was true that day.

### `Tag` — labels for grouping movements
Simple labels hung on exercises — "lower body", "push" — so movements can be filtered.

### `BlockCategory` — labels for finding templates
"Off-season", "Football", "Freshman". Deliberately a *different* table from `Tag`, even
though both are "a name you hang on something": `Tag` is a vocabulary of movement labels,
and mixing the two would make a word like "Upper" mean a body region or a grade level
depending on what it's attached to. A block can have several categories at once, because
a block honestly is both "Off-season" *and* "Football".

### `Exercise` — the official list of movements
The master catalog — "Back Squat", "Bench Press". This exists so a movement means *exactly
one thing* everywhere. Without it, one coach typing "Back Squat" and another typing "back
squat" would quietly split an athlete's history in half. Every plan, benchmark, and set
points at a catalog entry instead of spelling out the name.

*Think of it as:* the gym's official menu — everyone orders from the same menu.

## World 3 — The plan

This is the part with the most tables, and it's really one idea repeated twice: **a
timeless template, and a dated copy of it.**

### `TrainingBlock` — the reusable template
A plan a coach designs once and redeploys — tweak last year's block, run it again this
year. It has **no group and no dates**; those only appear when it's deployed. It also
carries how long it runs (`duration_weeks`) and which days of the week it trains
(`cadence_days_of_week`), which is what the calendar generator reads.

- `TrainingBlockWorkout` — one ordered day inside the template ("Day 1: Squat").
- `TrainingBlockExercise` — one prescription row inside a day: which movement, how many
  sets and reps, **what percent**, and the target bar-speed range.

### `TrainingProgram` — a group's own copy
The block, copied for a group, with a planned start. Creating the program **copies** every day
and every prescription row down into its own tables. Scheduling is a separate second step:
only then do its `ScheduledSession` rows reach the Calendar.

> **Why copy instead of point?** So the two are independent. Editing a program changes only
> that group's plan; editing the block changes only *future* programs. Neither can reach back
> and rewrite the other.

A program can also be built from scratch with no template behind it — the link to a block
is optional, and a standalone one-off is a first-class path, not a shortcut. Going the
other way (turning a good one-off *into* a reusable template) copies every day and row
**up** into a new block; just pointing the link would leave a block claiming to be the
source of a program while containing nothing.

- `TrainingProgramWorkout` — the editable copy of a day.
- `TrainingProgramExercise` — the editable copy of a prescription row.

### `AthleteWorkoutExerciseOverride` — the exception for one athlete
The rare case where a percent doesn't fit one specific person. It overrides the **percent**
(or the sets/reps), never a fixed weight — so the athlete's bar still moves with their
benchmark instead of being frozen at a number. Most athletes have none of these; it's a
thin escape hatch, not the common path.

### `ScheduledSession` — one planned slot on the calendar
"This program's Day 3, on Wednesday the 12th." Generated from the block's cadence and
duration.

> ⚠️ **The slot is a plan; the session is the real thing.** A slot starts with no session
> attached and stays that way until a coach actually creates that day. Deleting a session
> leaves its slot behind as an unrun plan, rather than erasing the fact that training was
> scheduled.

Slots are also **frozen once generated** — changing the block's cadence afterwards moves
nothing that already exists. A coach who wants a new cadence creates and schedules another program.

## World 4 — The training that actually happened

### `TrainingSession` — one training day
A window of time in the gym holding all the sets performed during it.

> ⚠️ **A session can exist before it runs.** Its start time is empty for a session that has
> been created but not started — Thursday's session, set up on Tuesday. It's filled in when
> a coach actually starts the day.
>
> So "the active session" means **started and not ended**, never merely existing. A future
> session that could quietly capture check-ins is exactly the bug this shape prevents.

A session is **shared**: several groups can be on the same one, each through its own
participation row.

A session has a **kind**. **Planned** sessions come from Calendar days, and each athlete
gets the plans of their own Groups. **Quick** sessions (spec 15 Phase 2) are opened from
SESSION with hand-picked athletes and nothing on the Calendar. A quick session's day is a
copy of a day already built, in a program with no block behind it. That day goes to
everyone on the roster, whatever their Groups. The copied day remembers the Block or
Program day it came from.

### `SessionParticipation` — which group is running which day
The join that lets many groups share one session, each pointing at its own program and the
day it's running. It stores no copy of the plan — what was performed already lives in
`Set`, and what was prescribed gets frozen by the daily report at end of day.

### `Set` — one set an athlete performed
The heart of the system. One athlete, one movement, a number of reps. The row is created
the moment the set *starts*, and its summary — reps completed, average and peak bar speed —
is filled in when it *finishes*. It can be flagged a "false set" if it was aborted.

> **A set is the only permanent record that an athlete actually did something.** Deleting a
> session that contains any lifting is refused outright, rather than silently taking every
> set and rep with it. Ending a day is a timestamp, not a delete.

One flag deserves a warning: `is_coach_adjustment` marks a row a **coach** wrote to change
an athlete's carried-forward working weight, not a real lift. It looks exactly like a
completed set, so every count, status, report, and chart has to consciously exclude it.

### `Rep` — one individual repetition
The finest detail: a single rep with its exact speed, how long it took, and its
green/yellow/red color. This is what the whole sensor system exists to capture.

> ⚠️ **The second big gotcha:** rep rows are **only** created all at once, when a set
> finishes — never one at a time as they happen. While the athlete is lifting, reps are
> held on the tablet, and the whole batch is saved in one go at the end. This keeps the
> workout safe if the gym's WiFi blips mid-set.

### `RackCheckIn` — who's at which rack, right now
A sign-in sheet: every time an athlete checks in at a rack, one row is added. Nobody ever
edits or deletes a row — the **newest** row says which rack they're at, so moving racks
just adds a newer row and they leave the old rack's list. A rack's "hot list" and the
room's live "who's lifting / resting / ready" view are both just *questions asked of this
sheet plus the set times* — nothing extra is stored.

### `AthleteReferenceMax` — an athlete's *current* benchmark strength
The anchor number every percent multiplies against. Two things make it unusual:

- **It is not a lifetime personal best.** It's what the athlete can do *now*, so it can go
  **down** as well as up. If someone comes back weaker, this drops, and their prescribed
  weights drop with it. Lifetime bests are a separate idea, worked out from set history.
- **It only ever adds, never edits.** Each new benchmark writes a brand-new row. The
  athlete's current benchmark is simply their **newest** row for that movement. You get the
  full history of how their strength changed, for free, and nothing is ever lost.

A benchmark can be typed in by a coach or estimated by the system from velocity data — a
`source` field tells them apart. `rep_basis` keeps the honest original fact (a 3-rep effort
is not a 1-rep effort).

*Think of it as:* a dated logbook — you always trust the most recent page, but every old
page is kept.

### `DailyReport` — the frozen record of a finished day
Written once when a session ends, never edited. It holds the **entire day as a snapshot**:
roster, every athlete's sets and reps, racks used, room totals.

> **This is the one deliberate exception to "work it out, don't store it".** A report has to
> keep saying what was true on the day it was made. If it were recalculated on demand, a
> coach editing next week's plan — or an athlete's benchmark drifting — would silently
> rewrite last month's history. Immutability *is* the feature.

**A daily report and a reference max are not the same thing**, and they're easy to confuse:
the report freezes *a day*, the reference max tracks *a person's strength over time*.
Ending a day writes a report **and** may add new reference-max rows — two separate outputs.

## How the connections read in plain English

- An **athlete** belongs to many **training groups**; a group has many athletes.
- A **training group** is run by one or more **coaches**, and trains one or more
  **programs** over time.
- A **block** is a template; creating a **program** copies its days and rows. Scheduling
  that program is a separate step. Neither can edit the other afterwards.
- A **program** has many days (**program workouts**), each with many prescription rows
  (**program exercises**) — and each row stores a **percent**, never pounds.
- A **program** can be laid onto a calendar as many **scheduled sessions**, each of which
  may or may not have become a real session yet.
- A **session** hosts many groups (via **participations**) and contains many **sets**; a
  **set** is made of many **reps**.
- An **exercise** ties the plan, the benchmarks, and the results together, so an athlete's
  plan, strength, and performance for a movement all line up on one identity.
- A **node** measured many **sets** — if a node is removed, its sets survive and simply
  forget which sensor took them.
- A **rack screen** connects to nothing directly; it finds its sensor only by sharing a
  rack number.

## Mini-glossary

| Term you'll see | What it means here |
|---|---|
| **Table** | A list of one kind of thing (athletes, sets, …). Like a spreadsheet tab. |
| **Row / record** | One item in that list — one athlete, one set. |
| **Field / column** | One detail about it — a name, a weight, a timestamp. |
| **Points to / belongs to** | A row remembering which other row it's tied to (a set → its athlete). |
| **Many-to-many** | A two-way "many" link (athletes ↔ groups; exercises ↔ tags). |
| **Velocity** | How fast the bar moved, in meters per second — the core measurement. |
| **Velocity zone** | The bar-speed range that counts as "on target" for a prescribed set. |
| **False set** | A botched or aborted set, recorded as such and counted as zero reps. |
| **Reference max** | An athlete's *current* working benchmark for a movement. Not a lifetime best. |
| **Target percent** | The percent of that benchmark a plan prescribes. Pounds are worked out from it. |
| **Block vs. program** | Block = reusable template, no dates. Program = a dated copy given to a group. |
| **Node** | The sensor on the bar. |
| **Rack screen** | The tablet at the rack. (Separate from the node!) |

## What used to be here

Two tables you may see referenced in older notes are **gone**, and knowing why saves
confusion:

| Old table | What happened |
|---|---|
| `Program` | The per-athlete plan, one typed weight per person per movement. Replaced by the block/program hierarchy: a plan now belongs to a **group** and stores a **percent**. Dropped in migration `0011`. |
| `Session` | Renamed `TrainingSession` in migration `0012`, so the name says which of the four "session-ish" ideas it is. |

*The tour covers the training tables. The rest (logins, sensors' codes, subscriptions, usage
and exports) are further down with their own notes: 48 tables in all. The source of truth is
`django/event_handler/models.py`; keep this overview in step with it.*

::::::

## How it all connects

The training tables below sit on this. For a plain-English tour of each one, open the
dropdown at the top of this page.

```{include} ../../_erd.md
:parser: myst
```

## Where the training numbers live

Every value a coach or sports scientist might argue with sits in **one file** —
`services/tuning.py` — beside the functions that use them: how generous the one-rep-max
estimate is, which rep counts are trusted, how the bar is rounded, how long "resting"
lasts.

Two deliberate exclusions, both documented in that file:

- **Operational limits stay next to the code they protect** (upload size caps, page
  limits). They guard one piece of code rather than expressing a view about training,
  and keeping the tuning file short is what keeps it findable.
- **The rep colour threshold cannot move.** The tablet computes each rep's colour and
  sends it; the server only stores what it was told. There is no second copy to change.
  Moving it means changing the rack screen *and* accepting that every colour
  already stored was computed under the old rule.

## Who computes what

Some fields in the {doc}`message-contract` are worked out, not sent raw by the hardware.

Getting this wrong is the most likely way two parts disagree.

| Field | Who computes it | How |
|---|---|---|
| `velocity_color` | **the rack tablet**, per rep | Compare the rep's speed (mean or peak, whichever its movement is judged by) to the movement's velocity zone (`velocity_zone_min/max`), which came with the athlete's day view. `green` = on target, `yellow` = dropping, `red` = fatigued. Included when the tablet sends the set-complete body. |
| `rep_number` (saved) | **the rack tablet** | Numbered `1..N` within the set. The tablet owns set boundaries, so it assigns the authoritative number; the node's `rep_number` is only advisory ordering. |
| `is_velocity_pr` | **Django**, at set-complete | `true` if this set is the athlete's fastest for that exercise, by the speed it's judged by (mean, or peak for the Olympic lifts). A set with no measured speed never is. |
| `is_weight_pr` | **Django**, at set-complete | `true` if this set's `weight_lbs` beats the athlete's previous heaviest for that exercise. |

## One session, several groups — and an athlete in two of them

**What forced it.** A weight room is rarely one group. Varsity football lifts as a
team, and the receivers also have position work, in the same room on the same day. A
receiver is in both. Somebody has to decide what that one athlete does today — and it
should not be the athlete at the rack, or a coach picking a plan for each person.

**What we chose.** Three small rules that add up:

- **An athlete can be in several training groups.**
- **A training program belongs to exactly one group.** A group can have several programs.
- **A training session can hold several programs at once**, one `SessionParticipation`
  row each, each saying which day that group is running.

Then, when an athlete checks in, the server works out their plan fresh
(`services/plan_resolution.py`):

1. Take the programs **in this session**, and keep the ones whose group **this athlete
   is in**. For a lineman that is one program; for a receiver it is two.
2. **Combine the lists**, the bigger group's work first, so the team lift comes before
   position work.
3. **One entry per movement.** If both plans prescribe the same movement, **the lighter
   percentage wins**, and it brings its own sets and reps with it.
4. Apply any exception a coach wrote for that athlete, then turn each percentage into
   pounds against the athlete's own current max.

A worked example, with a 200 lb max on everything:

| | Varsity Football | Receivers | What a receiver does |
|---|---|---|---|
| Back Squat | 5 × 3 at 80% | 3 × 5 at 70% | **3 × 5 at 70% — 140 lb** (the lighter plan, whole) |
| Bench Press | 3 × 5 at 75% | — | 3 × 5 at 75% |
| Power Clean | 4 × 2 at 70% | — | 4 × 2 at 70% |
| Deadlift | — | 3 × 1 at 60% | 3 × 1 at 60% |

Four movements, squat once. A lineman in the same session sees football's three and
nothing else. Nobody configured anything per athlete.

**What we rejected, and why.**

- **A program that belongs to several groups.** It reads like the obvious answer and
  it cannot express the case that matters: football and receivers need *different*
  programs. It would also have put the group on the wrong side of the join that
  everything above depends on.
- **A session that belongs to one group.** Then two groups in the room at once would be
  two sessions, each with its own racks to run.
- **Listing a shared movement twice.** Progress is counted per movement. A duplicate
  makes the same completed sets show up twice and corrupts the set counter the rack
  screen relies on.
- **The heavier plan winning, or averaging the two.** A coach lowers a group's number
  on purpose, to take load off. The lower number is the deliberate one.
- **Mixing one plan's load with the other's sets and reps.** That is a prescription
  nobody wrote. The winning row is taken whole.

**What it cost.**

- **An athlete's plan for the day is stored nowhere.** It is worked out each time it
  is asked for. "Why is his squat at 70%?" can only be answered by looking at both
  programs. What was actually prescribed is frozen into the daily report when the day ends.
- **It only happens if both programs are on the session.** Setting a day up from the Calendar
  asks which of the Groups training that day will be in the room together, and puts each one's
  program on the same session. Groups are never combined just for sharing a date.
- **"Bigger group first" is a rule of thumb.** It is right for a team lift followed by
  position work, and it is the first thing to revisit if a coach wants to set the order.

The rule has a test that uses exactly this example:
`test_two_groups_combine_and_the_lighter_prescription_wins`.

---

<!-- SCHEMA SECTION START — generated by docs/refresh-schema.py -->

<!-- Clusters below are ## so this document keeps a single H1. -->

Grouped by what they are for. Every table's schema comes straight from `models.py`, so
it cannot drift; the writing around it is ours.

:::{note}
`id` is not listed. Every table has one — an automatic whole number, assigned by the
database, unique forever. You never set it yourself.

The column tables are generated. Anything you write around them is preserved — see
`docs/refresh-schema.py`.
:::

## The room

The physical things in the gym, and the screens standing at them.

### `Node`

An ESP32 + sensor unit on a rack. Identified by node_id; one rep links it to a rack (rack_number). Its live fields are updated by frequent mqtt pulses. It may belong to an athlete (online) or to the school.

:::::{dropdown} Schema and decisions

<!-- schema:Node:start -->
| Column | Type | Notes |
|---|---|---|
| `node_id` | text | **unique**, max 255 |
| `name` | text | max 40 |
| `owner` | link → | → `Athlete`, on delete: `SET_NULL`, optional, reverse: `owned_nodes` |
| `rack_number` | whole number | optional |
| `mount_type` | text | max 10, choices: `MOUNT_CHOICES`, default `MOUNT_BAR` |
| `firmware_version` | text | optional, max 50 |
| `acquisition_kind` | text | max 16, choices: `ACQUISITION_CHOICES`, default `ACQUISITION_MQTT` |
| `battery_level` | whole number | optional |
| `signal_strength` | whole number | optional |
| `last_seen` | date + time | optional |
| `disconnected_at` | date + time | optional |
| `is_active` | true/false | default `True` |
| `is_simulated` | true/false | default `False` |
| `allowed_exercises` | many-to-many → | → `Exercise`, reverse: `allowed_on_nodes` |

**Table rules**

- `constraints = [models.CheckConstraint(condition=models.Q(rack_number__isnull=True) | models.Q(node_id__regex='^[A-Za-z0-9_-]{1,64}$'), name='assigned_node_id_is_mqtt_safe'), models.UniqueConstraint(fields=['rack_number'], condition=models.Q(rack_number__isnull=False), name='node_one_per_assigned_rack')]`
<!-- schema:Node:end -->


**Decisions.** `allowed_exercises` is a **hardware fact, not a schedule** — what this
sensor's rack is physically able to run. It **filters** what the tablet offers and is
never enforced by rejecting a set, so a mislabelled rack cannot block an athlete
mid-session. Empty means unrestricted, so it costs a normal rack
nothing.

Two constraints carry weight. `node_one_per_assigned_rack` is what makes
one-rack-one-sensor structural rather than a rule the API remembers to apply, and it is
scoped to non-null rack numbers so any number of nodes can sit unassigned on the shelf.
`assigned_node_id_is_mqtt_safe` only bites **once a node is assigned** — an id becomes
part of an MQTT topic at that point, so it has to be topic-safe, but an unassigned node
imported from anywhere is left alone.

`acquisition_kind` says how a sensor talks. Every sensor today uses MQTT over Wi-Fi. The other
value marks a retired WT901 Bluetooth sensor: its row is kept, switched off, because finished
sets remember the sensor that measured them.

:::::

### `RackScreen`

A tablet standing at a rack. Its device_id is generated in the browser on first setup; rack_number is null until the tablet makes its rack. Separate from Node: a screen and its sensor are swapped independently.

:::::{dropdown} Schema and decisions

<!-- schema:RackScreen:start -->
| Column | Type | Notes |
|---|---|---|
| `device_id` | text | **unique**, max 255 |
| `rack_number` | whole number | optional |
| `last_seen` | date + time | set on save |
| `name` | text | max 40 |
| `pairing_node` | link → | → `Node`, on delete: `SET_NULL`, optional, reverse: `+` |
| `pairing_until` | date + time | optional |

**Table rules**

- `constraints = [models.UniqueConstraint(fields=['rack_number'], condition=models.Q(rack_number__isnull=False), name='screen_one_per_assigned_rack')]`
<!-- schema:RackScreen:end -->


**Decisions.** The screen and its sensor are **not linked in the database**, and an FK
between them was rejected. The only thing tying them together is that both carry the same
`rack_number`.

This is the single most common source of confusion in the schema, so it is worth saying
plainly: "Rack 3" is *whichever sensor is linked to rack 3* plus *whichever tablet made
rack 3*. The reason to keep them apart is that they fail apart — a tablet
can be swapped without touching the sensor, and a dead sensor can be replaced without
re-provisioning the tablet.

`device_id` is generated **in the browser** on first setup rather than issued by the
server, so a screen has an identity before anyone has assigned it anything.

:::::

### `RackCheckIn`

A record that an athlete signed in ("checked in") at a rack during a session. ADD-ONLY, newest-wins — the same shape as AthleteReferenceMax. An athlete's CURRENT rack for a session is simply their newest row for that session. Because a newer check-in supersedes the older one, an athlete is only ever "owned" by one rack at a time: we assume they can't lift at two racks at once, so checking in somewhere new just moves them there. This is what a rack's HOT LIST (the fast re-pick shortcut on the check-in screen) reads from — the athletes whose newest check-in is that rack. Nothing here is meant to outlive the session.

:::::{dropdown} Schema and decisions

<!-- schema:RackCheckIn:start -->
| Column | Type | Notes |
|---|---|---|
| `session` | link → | → `TrainingSession`, on delete: `CASCADE`, reverse: `checkins` |
| `athlete` | link → | → `Athlete`, on delete: `CASCADE`, reverse: `checkins` |
| `rack_number` | whole number | — |
| `checked_in_at` | date + time | set on create |

**Table rules**

- `ordering = ['-checked_in_at']`
- `indexes = [models.Index(fields=['session', 'athlete', '-checked_in_at'], name='checkin_session_athlete_idx')]`
<!-- schema:RackCheckIn:end -->


**Decisions.** Add-only, newest-wins — the same shape as `AthleteReferenceMax`. A
"current rack" column that got updated in place was rejected: it would answer today's
question and destroy the history behind it.

Because a newer row supersedes the older one, an athlete is **only ever owned by one
rack**, and that falls out of the shape instead of being enforced. Moving racks is just
a newer row, and they leave the old rack's list automatically. The assumption underneath
is that nobody lifts at two racks at once.

A rack's **hot list** and the room's live "lifting / resting / ready" view are both just
questions asked of this sheet plus the set times — **nothing extra is stored** for
either. The index matches the only lookup that is ever done: this athlete's newest row
for this session.

:::::

### `RackRuntime`

The server-owned controller lease and transient presentation state for one rack. Completed training history remains in Set and Rep; no raw sensor data lives here.

:::::{dropdown} Schema and decisions

<!-- schema:RackRuntime:start -->
| Column | Type | Notes |
|---|---|---|
| `rack_number` | whole number | **unique** |
| `controller_screen` | link → | → `RackScreen`, on delete: `SET_NULL`, optional, reverse: `controlled_runtimes` |
| `client_instance_id` | text | max 255 |
| `controller_token_digest` | text | max 64 |
| `controller_epoch` | PositiveBigIntegerField | default `0` |
| `lease_expires_at` | date + time | optional |
| `state_version` | PositiveBigIntegerField | default `0` |
| `phase` | text | max 24, choices: `PHASE_CHOICES`, default `PHASE_IDLE` |
| `selected_athlete` | link → | → `Athlete`, on delete: `SET_NULL`, optional, reverse: `selected_at_runtimes` |
| `selected_exercise` | link → | → `Exercise`, on delete: `SET_NULL`, optional, reverse: `selected_at_runtimes` |
| `current_set` | link → | → `Set`, on delete: `SET_NULL`, optional, reverse: `runtime_states` |
| `rep_count` | whole number ≥ 0 | default `0` |
| `latest_mean_velocity` | decimal | optional |
| `latest_peak_velocity` | decimal | optional |
| `latest_color` | text | max 16 |
| `counted_rep_count` | whole number ≥ 0 | default `0` |
| `latest_counts` | true/false | optional |
| `latest_count_reason` | text | max 16 |
| `lifted_rep_count` | whole number ≥ 0 | default `0` |
| `phase_started_at` | date + time | optional |
| `updated_at` | date + time | set on save |
| `owner_athlete` | link → | → `Athlete`, on delete: `SET_NULL`, optional, reverse: `owned_racks` |
| `session` | link → | → `TrainingSession`, on delete: `SET_NULL`, optional, reverse: `virtual_racks` |
<!-- schema:RackRuntime:end -->


**Decisions.** The **server** owns the controller lease, not the tablet. One screen
holds `controller_screen` plus a token digest and an expiry, so a second tablet opening
the same rack cannot start issuing commands — and a tablet that dies simply lets its
lease lapse rather than locking the rack forever.

`state_version` and `controller_epoch` are monotonic counters so a client can tell a
stale message from a current one. Broadcasts carry the revision rather than the state
itself, which is what keeps this table off the live path.

Deliberately holds **transient presentation state only** — the current phase, what is
selected, the latest velocity read. Completed training stays in `Set` and `Rep`, and no
raw sensor data is written here at all. Losing this table would cost the room its
current screen, not its history.

:::::

### `RackCommandReceipt`

A durable accepted controller-command result, preventing retry duplication.

:::::{dropdown} Schema and decisions

<!-- schema:RackCommandReceipt:start -->
| Column | Type | Notes |
|---|---|---|
| `runtime` | link → | → `RackRuntime`, on delete: `CASCADE`, reverse: `command_receipts` |
| `command_id` | uuid | — |
| `controller_epoch` | PositiveBigIntegerField | — |
| `controller_device_id` | text | max 255 |
| `client_instance_id` | text | max 255 |
| `controller_token_digest` | text | max 64 |
| `response_status` | PositiveSmallIntegerField | — |
| `response_body` | JSON | — |
| `created_at` | date + time | set on create |

**Table rules**

- `indexes = [models.Index(fields=['runtime', 'created_at'], name='rack_receipt_runtime_time_idx')]`
- `constraints = [models.UniqueConstraint(fields=['runtime', 'command_id'], name='rack_command_once_per_runtime')]`
<!-- schema:RackCommandReceipt:end -->


**Decisions.** Exists solely so a **retried command cannot happen twice**. The unique
constraint on `(runtime, command_id)` is the whole mechanism: a repeat arrives, collides,
and the stored `response_status` and `response_body` are replayed instead of the command
running again.

Storing the full response rather than just a "seen it" marker is the point — a retry
after a dropped connection gets the *same answer as the original*, not a bare
acknowledgement it has to interpret.

This is the durable half of a pattern the rest of the system does in memory, and it is
durable here because a command that fires twice on a rack is visible to an athlete
mid-lift.

:::::

## People

Who lifts, who coaches, and who trains together.

### `Athlete`

A lifter. Optionally carries an NFC tag id for tap-to-identify at a rack.

:::::{dropdown} Schema and decisions

<!-- schema:Athlete:start -->
| Column | Type | Notes |
|---|---|---|
| `first_name` | text | max 255 |
| `last_name` | text | max 255 |
| `nickname` | text | max 255 |
| `nfc_tag_id` | text | **unique**, optional, max 255 |
| `created_at` | date + time | set on create |
| `email` | email | — |
| `is_simulated` | true/false | default `False` |
| `is_active` | true/false | default `True` |
| `deactivated_at` | date + time | optional |
| `deleted_at` | date + time | optional |
| `user` | one-to-one → | → `settings.AUTH_USER_MODEL`, on delete: `SET_NULL`, optional, reverse: `athlete` |
| `training_groups` | many-to-many → | → `TrainingGroup`, reverse: `athletes` |

**Table rules**

- `constraints = [models.CheckConstraint(condition=models.Q(deleted_at__isnull=True) | models.Q(is_active=False), name='deleted_athlete_is_not_active')]`
<!-- schema:Athlete:end -->


**Decisions.** Group membership is **many-to-many and current-state only**. A football
player can also sit in a speed group, each running its own program, and which one applies
on a given day is answered by the session — whichever of their groups is participating
in it.

Adding or removing a group **never rewrites history**, because past sessions and sets
stay attached to whatever they were created under. That is why membership can be edited
freely without a coach worrying about damaging last month's records.

`nfc_tag_id` is optional and unique. Tap-to-identify is a convenience at the rack, not
the identity itself — an athlete without a tag is a complete athlete.

:::::

### `TrainingGroup`

A NAMED SUBSET of athletes who train together on one program — e.g. "Varsity Football" or "Freshman Speed". ⚠️ This is NOT the list of everyone in the system. Every registered person lives in the Athlete table; a TrainingGroup is a slice of them that a coach hangs a TrainingProgram on. A gym runs many groups at once, each on its own program, and several groups can share one session (see SessionParticipation). Membership lives on Athlete.training_groups (M2M), not here — an athlete can be in several groups at once. Long-lived: a group outlives many blocks/programs. It carries no dates and no workouts itself — it's "who trains together," not a schedule. ⚠️ The staff who run a group live in TrainingGroupCoach, not in a field here. This used to be a single `coach` FK, which could not say what a real weight room does every day: "Sarah and Mike both run Varsity".

:::::{dropdown} Schema and decisions

<!-- schema:TrainingGroup:start -->
| Column | Type | Notes |
|---|---|---|
| `name` | text | max 255 |
| `created_at` | date + time | set on create |
<!-- schema:TrainingGroup:end -->

**Why it exists.** The unit a coach hangs a program on. A gym runs several at once, each on its own program.

#### Athletes belong to groups many-to-many, not one-to-one

An athlete can be in football *and* the speed squad at once, each with its own program;
the session decides which one applies.

Membership is **current state only** — adding or removing someone from a group never
rewrites past sessions or completed sets. History stays attached to what actually
happened at the time.

#### The name is inverted from gym usage

This is a **named subset** of athletes, **not the list of everyone**. Every registered
person lives in `Athlete`; a group is a slice of them. Reading it as "the roster" is the
most common first misunderstanding of this schema.


**Decisions.** Carries **no dates and no workouts**. It is "who trains together", not a
schedule — a group outlives many blocks and programs, and giving it a date range would
have forced a new group every season.

The staff who run it live in `TrainingGroupCoach`, not in a field here. This replaced a
single `coach` FK, which could not express what a real weight room does every day:
*Sarah and Mike both run Varsity.*

`head_coach` remains as a convenience property for display and for anything needing one
name. It is **not a permission check and not the only coach** — read `coaches` when the
question is "who may run this".

:::::

### `TrainingGroupCoach`

Which staff run a TrainingGroup, and in what capacity. A join table rather than a field on TrainingGroup because a real weight room puts several people on one group — a head coach plus assistants — and a single FK can only ever name one of them. That FK is what this replaced; its value was carried over as the head coach of each group it named. ⚠️ Being listed here is currently a STATEMENT, not a permission. Nothing in the API asks this table whether a write is allowed — every coach may change every group. The canon calls this filter-not-fence, and it is deliberate: recording who runs what is useful on its own, and a real boundary can be added on top later without undoing any of this. Do not read a row here as authorization until something actually enforces it.

:::::{dropdown} Schema and decisions

<!-- schema:TrainingGroupCoach:start -->
| Column | Type | Notes |
|---|---|---|
| `training_group` | link → | → `TrainingGroup`, on delete: `CASCADE`, reverse: `coach_links` |
| `coach` | link → | → `settings.AUTH_USER_MODEL`, on delete: `PROTECT`, reverse: `training_group_links` |
| `role` | text | max 20, choices: `ROLE_CHOICES`, default `ASSISTANT` |
| `created_at` | date + time | set on create |

**Table rules**

- `constraints = [models.UniqueConstraint(fields=['training_group', 'coach'], name='one_row_per_coach_per_group')]`
<!-- schema:TrainingGroupCoach:end -->


**Decisions.** A join table rather than a field, because a single FK can only ever name
one person and real groups have a head coach plus assistants. The old FK's value was
carried over as the head coach of each group it named, so nothing was lost in the
change.

⚠️ **Being listed here is a statement, not a permission.** Nothing in the API asks this
table whether a write is allowed: every coach may change every group. We
call this **filter-not-fence**, and it is deliberate: recording who runs what is useful
on its own, and a real boundary can be added on top later without undoing any of this.
Do not read a row here as authorization until something actually enforces it.

`PROTECT` on the coach FK matches what it replaced: deleting a user who still runs a
group fails loudly rather than quietly orphaning the group's staff. The unique
constraint stops the same coach being added twice and silently doubling every staff
list.

:::::

### `AthleteNote`

One note a coach left about an athlete: what they wrote, who, when, and from where. Coaches
only: no athlete or rack screen reads it (its routes are in `athlete_notes.py`). The text is
plain text, kept and shown as text, never HTML.

:::::{dropdown} Schema and decisions

<!-- schema:AthleteNote:start -->
| Column | Type | Notes |
|---|---|---|
| `athlete` | link → | → `Athlete`, on delete: `CASCADE`, reverse: `coach_notes` |
| `text` | long text | — |
| `author` | link → | → `settings.AUTH_USER_MODEL`, on delete: `SET_NULL`, optional, reverse: `+` |
| `source` | text | max 16, choices: `SOURCES`, default `WRITTEN` |
| `session` | link → | → `TrainingSession`, on delete: `SET_NULL`, optional, reverse: `+` |
| `created_at` | date + time | default `timezone.now` |
| `edited_at` | date + time | optional |

**Table rules**

- `indexes = [models.Index(fields=['athlete', '-created_at', '-id'], name='athlete_note_newest')]`
<!-- schema:AthleteNote:end -->

**Why it exists.** Each note is its own row so adding one never rewrites another, and
each says who wrote it, when, and whether it came from the Notes tab, a Quick Note in a
Training Session (with that Session), the roster import, or the old single text.

**Decisions.** (spec 16 Phase 9, Devin's walk 2026-12-11.)

- **The old `Athlete.notes` column is gone.** Migration 0062 copied each athlete's text
  into rows: every paragraph under a Quick Note stamp (`[Dec 10, 4:41 PM] …`) became its
  own `quick` row at that time in the school's time zone, and the rest one `earlier` row.
  When the stamps couldn't be read for sure, the whole text became one `earlier` row.
  Going back rebuilds the text, oldest first. Keeping the column would have left a stale
  second copy, sent with the roster list that a rack screen reads with no login on a gym box.
- **No author is guessed** for a copied note: `author` is empty and the screen says
  "Earlier note". A removed coach's notes stay, with no name.
- **Any coach may change or remove any note,** as anyone could edit the one text before.
  A deactivated athlete's notes are read-only.
- **The length limit (4,000 characters) is in the routes and the import,** not the column,
  so a longer note copied from the old text is kept whole.

:::::

## The movement catalog

The shared vocabulary every plan and every set points at.

### `Exercise`

The catalog entry for one movement — the single official identity that every training plan, set, and reference max points at, instead of each one hand-typing the name. This is what stops "Back Squat" and "back squat" from drifting into two different movements.

:::::{dropdown} Schema and decisions

<!-- schema:Exercise:start -->
| Column | Type | Notes |
|---|---|---|
| `name` | text | **unique**, max 255 |
| `tags` | many-to-many → | → `Tag`, reverse: `exercises` |
| `is_stub` | true/false | default `False` |
| `barbell` | true/false | default `False` |
| `velocity_metric` | text | max 4, choices: `VELOCITY_METRICS`, default `MEAN` |
| `created_at` | date + time | set on create |
<!-- schema:Exercise:end -->


**Decisions.** One official identity per movement, pointed at by every plan, benchmark
and set, instead of each one storing the name as text. Without it, one coach typing
"Back Squat" and another typing "back squat" would quietly split an athlete's history in
half — and the split would be invisible until someone noticed a chart was missing
months.

`name` is globally unique, which is what makes that guarantee hold.

`is_stub` was meant for movements an import didn't recognise. Nothing sets it: an import that
meets an unknown movement stops at that row and offers the closest matches, so a misspelling
never becomes a movement.

:::::

### `Tag`

A label for grouping movements (e.g. 'lower', 'push'). Just a name for now; a coach hangs these on Exercises so they can be filtered later.

:::::{dropdown} Schema and decisions

<!-- schema:Tag:start -->
| Column | Type | Notes |
|---|---|---|
| `name` | text | **unique**, max 100 |
<!-- schema:Tag:end -->


**Decisions.** Just a name, deliberately. There is no colour, no ordering and no
hierarchy, because none of that is needed to filter a movement list and each one would
have to be maintained forever.

Kept **separate from `BlockCategory`** even though both are "a name you hang on
something" — see that table for the reasoning. The short version: `Tag`'s vocabulary is
movement labels and its `name` is globally unique, so merging the two namespaces would
make a word like "Upper" ambiguous.

:::::

### `BlockCategory`

A label for finding things in the shared block catalog — "Off-season", "Football", "Freshman". ⚠️ This is deliberately NOT the existing `Tag` model, even though both are "a name you hang on something". `Tag`'s vocabulary is movement labels for Exercises ("lower", "push") and its `name` is globally unique, so reusing it would put two unrelated vocabularies in one namespace and make a word like "Upper" mean a body region or a grade level depending on what it hangs off. Two small tables are cheaper than one ambiguous one. A block has MANY of these, not one, because real categories sit on different axes: a block is honestly both "Off-season" AND "Football", and those are not competing answers to the same question. Forcing one would mean inventing combination rows ("Off-season Football"), which multiplies badly.

:::::{dropdown} Schema and decisions

<!-- schema:BlockCategory:start -->
| Column | Type | Notes |
|---|---|---|
| `name` | text | **unique**, max 60 |
| `created_at` | date + time | set on create |

**Table rules**

- `verbose_name_plural = 'block categories'`
<!-- schema:BlockCategory:end -->


**Decisions.** Deliberately **not** the existing `Tag` model. `Tag`'s vocabulary is
movement labels for exercises ("lower", "push") and its `name` is globally unique, so
reusing it would put two unrelated vocabularies in one namespace and make a word like
"Upper" mean a body region or a grade level depending on what it hangs off. **Two small
tables are cheaper than one ambiguous one.**

A block has **many** of these, not one, because real categories sit on different axes: a
block is honestly both "Off-season" *and* "Football", and those are not competing answers
to the same question. Forcing a single category would mean inventing combination rows
("Off-season Football"), which multiplies badly.

Filtering is any-of, so a block tagged both turns up under either.

:::::

## Templates — what a coach designs

Reusable training, written once and redeployed.

### `TrainingBlock`

A reusable, timeless TEMPLATE a coach designs once and redeploys (tweak last year's block, run it again next year). Deliberately has no group and no dates — those only exist once a TrainingProgram instantiates it. ⚠️ This name is intentionally the OPPOSITE of the old, retired meaning ("Block" used to be a dated phase owned by a group) — here it's purely the template. Carries how many weeks it runs and which weekdays it trains; scheduling a program reads both to work out the dates.

:::::{dropdown} Schema and decisions

<!-- schema:TrainingBlock:start -->
| Column | Type | Notes |
|---|---|---|
| `coach` | link → | → `settings.AUTH_USER_MODEL`, on delete: `PROTECT`, reverse: `training_blocks` |
| `name` | text | max 255 |
| `categories` | many-to-many → | → `BlockCategory`, reverse: `blocks` |
| `duration_weeks` | whole number | optional |
| `cadence_days_of_week` | text | max 100 |
| `created_at` | date + time | set on create |
| `updated_at` | date + time | set on save |
<!-- schema:TrainingBlock:end -->

**Why it exists.** The reusable template a coach designs once and redeploys, season after season.

#### The block is the template, not a dated phase

⚠️ **Inverted from common strength-and-conditioning usage on purpose.** In normal gym
speech a "block" is a dated phase of training. **Here the block is the reusable
template**, and `TrainingProgram` is the dated instance created from it.

Anyone arriving with coaching background reads this backwards at first. It is the
single most likely source of a misreading in the whole schema.

#### Reading the hierarchy

Four table names carry most of the confusion, because **they are inverted from common
gym usage on purpose**. Each one's dropdown explains itself; the shape is:

```
TrainingBlock   →   TrainingProgram   →   TrainingGroup   →   TrainingSession
  template            instance             squad              one shared timeslot
```

:::{warning}
**That arrow is "bigger idea → smaller idea." It is NOT the foreign-key direction.**
The actual keys point differently, and deliberately so. Reading one as the other
produces a confidently wrong mental model of the whole schema — the most likely way to
misread this database.
:::


**Decisions.** No group and no dates — those exist only once a `TrainingProgram`
instantiates it. That absence is the whole point of the table: it is what makes a block
redeployable next season instead of a record of one season.

⚠️ The name is intentionally the **opposite** of its old, retired meaning. "Block" used
to be a dated phase owned by a group; here it is purely the template. Older documents
using the old sense are wrong, not subtly different.

`duration_weeks` and `cadence_days_of_week` were written long before anything read them
— they existed to keep the door open for a calendar generator without inventing more
structure than the day needed. `ScheduledSession` is the feature that finally reads
them.

⚠️ `updated_at` is a trap worth knowing. `auto_now` only fires when **this** row is
saved, and most edits are to a day or a prescription row inside the block. Those are
still edits to the template, so every write touching a descendant has to call
`touch_block()` in `services/planning.py` — or the "recently edited" sort quietly
lies.

:::::

### `TrainingBlockWorkout`

One ordered workout inside a block's template (e.g. "Day 1: Squat").

:::::{dropdown} Schema and decisions

<!-- schema:TrainingBlockWorkout:start -->
| Column | Type | Notes |
|---|---|---|
| `training_block` | link → | → `TrainingBlock`, on delete: `CASCADE`, reverse: `workouts` |
| `name` | text | max 255 |
| `position` | whole number ≥ 0 | — |

**Table rules**

- `ordering = ['position']`
- `constraints = [models.UniqueConstraint(fields=['training_block', 'position'], name='block_workout_unique_position')]`
<!-- schema:TrainingBlockWorkout:end -->


**Decisions.** Ordering is an explicit `position` column with a unique constraint per
block, not an implicit sort by id or name. Days get reordered and inserted between
others, and an id order cannot express that without rewriting rows.

The unique constraint means two days cannot claim the same slot — which also makes
**swapping two days a two-step operation**, the same trade `ScheduledSession` makes for
dates.

:::::

### `TrainingBlockExercise`

One prescription row inside a block workout — the MASTER copy a program snapshot-copies from at instantiation. Always a percent of the athlete's reference max plus a velocity zone, never an absolute weight.

:::::{dropdown} Schema and decisions

<!-- schema:TrainingBlockExercise:start -->
| Column | Type | Notes |
|---|---|---|
| `sets` | whole number ≥ 0 | — |
| `reps` | whole number ≥ 0 | — |
| `target_percent` | decimal | — |
| `velocity_zone_min` | decimal | optional |
| `velocity_zone_max` | decimal | optional |
| `count_from` | whole number ≥ 0 | optional |
| `count_to` | whole number ≥ 0 | optional |
| `warmup_sets` | whole number ≥ 0 | optional |
| `warmup_reps` | whole number ≥ 0 | optional |
| `warmup_percent` | decimal | optional |
| `each_side` | true/false | default `False` |
| `training_block_workout` | link → | → `TrainingBlockWorkout`, on delete: `CASCADE`, reverse: `exercises` |
| `exercise` | link → | → `Exercise`, on delete: `PROTECT`, reverse: `training_block_exercises` |
| `position` | whole number ≥ 0 | — |

**Table rules**

- `ordering = ['position']`
- `constraints = [models.UniqueConstraint(fields=['training_block_workout', 'position'], name='block_exercise_unique_position')]`
<!-- schema:TrainingBlockExercise:end -->


**Decisions.** Always a **percent** of the athlete's reference max plus a velocity zone,
**never an absolute weight**. This is the rule the whole schema is built around: one
prescription serves thirty athletes, and each one's bar is resolved when the row is
read.

If you go looking for a target-weight column here and cannot find one, that is the design
working, not a gap.

This is the **master copy**. A program snapshot-copies from it at instantiation rather
than pointing at it — see `TrainingProgram` for why.

:::::

## Programs — a template placed in time

A Training Program belongs to one Training Group. Its planned start lets the coach
preview dates while editing the plan. Only confirming the schedule creates
`ScheduledSession` rows; their presence tells the app the Program is scheduled.

### `TrainingProgram`

A scheduled INSTANCE for a group, placed in time. Usually instantiated from a TrainingBlock (its prescription gets snapshot-copied down at creation time), but training_block is NULLABLE — a coach can also build a standalone one-off program with its own prescription and no template behind it. Both are permanent, first-class paths, not a migration shim. ⚠️ This docstring used to claim that promoting a one-off into a reusable template was "just adding a TrainingBlock row and pointing this FK at it". **That was false**, and it was repeated in several places before anyone checked. Setting `training_block` records where a program CAME FROM; it copies nothing. Pointing it at a fresh block would produce a block claiming to be the source of this program while containing zero days — and deploying that block would hand a group an empty plan. Promotion is `instantiate_block()` run backwards: create the block, copy every day and prescription row UP into it, and only then point the FK. That is `promote_program_to_block()` in services/planning.py (P15).

:::::{dropdown} Schema and decisions

<!-- schema:TrainingProgram:start -->
| Column | Type | Notes |
|---|---|---|
| `training_group` | link → | → `TrainingGroup`, on delete: `CASCADE`, reverse: `programs` |
| `training_block` | link → | → `TrainingBlock`, on delete: `PROTECT`, optional, reverse: `programs` |
| `name` | text | max 255 |
| `start_date` | date | — |
| `end_date` | date | optional |
| `created_at` | date + time | set on create |
<!-- schema:TrainingProgram:end -->

**Why it exists.** A block placed in time for a specific group. The dated thing.


**Decisions.** Deploying **copies** every day and prescription row down into the
program's own tables rather than pointing at the block's. That keeps the two independent:
editing a deployed program changes only that group's plan, and editing the template
changes only *future* deployments. Neither can reach back and rewrite the other — which
is what stops a coach tidying a template from silently altering a season already in
progress.

`training_block` is **nullable** on purpose. A standalone one-off program with its own
prescription and no template behind it is a first-class path, not a migration shim.

⚠️ **A correction worth reading, because the wrong version was repeated in several
places before anyone checked.** This docstring used to claim that promoting a one-off into
a reusable template was "just adding a `TrainingBlock` row and pointing this FK at it".
**That was false.** Setting `training_block` records where a program *came from*; it
copies nothing. Pointing it at a fresh block would produce a block claiming to be the
source of this program while containing zero days — and deploying that block would hand a
group an empty plan. Real promotion is `instantiate_block()` run backwards: create the
block, copy every day and row **up** into it, and only then point the FK. That is
`promote_program_to_block()` in `services/planning.py`.

:::::

### `TrainingProgramWorkout`

The editable copy of a TrainingBlockWorkout, living on this program instance. Editing this affects only this program; editing the block affects future instances instantiated from it later.

:::::{dropdown} Schema and decisions

<!-- schema:TrainingProgramWorkout:start -->
| Column | Type | Notes |
|---|---|---|
| `training_program` | link → | → `TrainingProgram`, on delete: `CASCADE`, reverse: `workouts` |
| `name` | text | max 255 |
| `position` | whole number ≥ 0 | — |
| `copied_from_block_workout` | link → | → `TrainingBlockWorkout`, on delete: `SET_NULL`, optional, reverse: `quick_copies` |
| `copied_from_program_workout` | link → | → `self`, on delete: `SET_NULL`, optional, reverse: `quick_copies` |

**Table rules**

- `ordering = ['position']`
- `constraints = [models.UniqueConstraint(fields=['training_program', 'position'], name='program_workout_unique_position')]`
<!-- schema:TrainingProgramWorkout:end -->


**Decisions.** The editable copy of a block day. Editing it affects **only this
program**; editing the block affects only instances deployed later.

Same explicit `position` and unique constraint as its template counterpart, for the same
reason — a copied plan has to survive being reordered.

:::::

### `TrainingProgramExercise`

The editable copy of a TrainingBlockExercise — the runtime prescription row. The absolute target is always DERIVED at read time (target_percent × the athlete's CURRENT AthleteReferenceMax, which itself keeps updating as new session data comes in) — never stored here as a fixed number.

:::::{dropdown} Schema and decisions

<!-- schema:TrainingProgramExercise:start -->
| Column | Type | Notes |
|---|---|---|
| `sets` | whole number ≥ 0 | — |
| `reps` | whole number ≥ 0 | — |
| `target_percent` | decimal | — |
| `velocity_zone_min` | decimal | optional |
| `velocity_zone_max` | decimal | optional |
| `count_from` | whole number ≥ 0 | optional |
| `count_to` | whole number ≥ 0 | optional |
| `warmup_sets` | whole number ≥ 0 | optional |
| `warmup_reps` | whole number ≥ 0 | optional |
| `warmup_percent` | decimal | optional |
| `each_side` | true/false | default `False` |
| `training_program_workout` | link → | → `TrainingProgramWorkout`, on delete: `CASCADE`, reverse: `exercises` |
| `exercise` | link → | → `Exercise`, on delete: `PROTECT`, reverse: `training_program_exercises` |
| `position` | whole number ≥ 0 | — |

**Table rules**

- `ordering = ['position']`
- `constraints = [models.UniqueConstraint(fields=['training_program_workout', 'position'], name='program_exercise_unique_position')]`
<!-- schema:TrainingProgramExercise:end -->

**Why it exists.** Where a prescription actually lives — the movement, the sets and reps, and **the percentage**. Note what is *not* here: any column holding a weight in pounds. Weight (b) in the three-weights table is derived from this row plus the athlete's reference max, and never stored.

#### A plan stores a percentage, never a weight

A coach prescribes "Back Squat 5×3 at 80%" once, for a whole group. There is no
target-weight column anywhere in the database. The actual number on the bar is worked
out *when the screen asks for it*, against that athlete's own current max.


**Decisions.** The absolute target is **derived at read time** — `target_percent` ×
the athlete's *current* reference max — and never stored here as a fixed number.

That matters more than it looks. The reference max keeps moving as new session data
arrives, so a stored target would be correct at the moment it was written and slowly
wrong afterwards, with nothing to indicate it had drifted. Deriving costs a lookup and
is always right.

It also means prescribed weights follow an athlete **down** as well as up, which is the
intended behaviour and the thing most people try to "fix" first.

:::::

### `AthleteWorkoutExerciseOverride`

A coach-set per-athlete EXCEPTION for one prescription row — for the rare outlier where a percent doesn't fit that specific athlete. Overrides the PERCENT, never a static weight — the derivation still multiplies whatever's overridden here against the athlete's current reference max, so it stays dynamic instead of freezing a number in time. Most athletes need no override at all; this is a thin escape hatch, not the common path.

:::::{dropdown} Schema and decisions

<!-- schema:AthleteWorkoutExerciseOverride:start -->
| Column | Type | Notes |
|---|---|---|
| `athlete` | link → | → `Athlete`, on delete: `CASCADE`, reverse: `workout_exercise_overrides` |
| `training_program_exercise` | link → | → `TrainingProgramExercise`, on delete: `CASCADE`, reverse: `athlete_overrides` |
| `target_percent` | decimal | optional |
| `sets` | whole number ≥ 0 | optional |
| `reps` | whole number ≥ 0 | optional |
| `updated_at` | date + time | set on save |

**Table rules**

- `constraints = [models.UniqueConstraint(fields=['athlete', 'training_program_exercise'], name='athlete_override_unique_per_exercise'), models.CheckConstraint(check=models.Q(target_percent__isnull=False) | models.Q(sets__isnull=False) | models.Q(reps__isnull=False), name='athlete_override_at_least_one_field')]`
<!-- schema:AthleteWorkoutExerciseOverride:end -->


**Decisions.** Overrides the **percent**, never a static weight. The derivation still
multiplies whatever is overridden here against the athlete's current reference max, so an
overridden athlete's bar stays dynamic instead of being frozen at a number — the one
property the whole percent-based design exists to protect.

A check constraint requires **at least one** of percent, sets or reps to be set, so an
override row cannot exist while overriding nothing. Unique per athlete per prescription
row, so there is never a question of which override wins.

Most athletes have none of these. It is a thin escape hatch, and it was kept thin on
purpose — a general per-athlete plan editor would have made the group prescription
meaningless.

:::::

### `ScheduledSession`

One planned training slot: this program's day N, on this date. WHAT THIS IS FOR, plainly: a coach deploys an 8-week block that trains Mon/Wed/Fri and wants to see it on a calendar. Before this, nothing turned `start_date` + cadence into actual dates — `cadence_days_of_week` and `duration_weeks` were written and never read by anything. ⚠️ THE SLOT IS A PLAN; THE SESSION IS THE REAL THING. `session` is nullable and stays null until a coach actually creates that day. This separation is why the change is small: no model is asked to mean two things, and a `TrainingSession` still only exists when someone means to run it. ⚠️ SLOTS ARE FROZEN ONCE GENERATED. Editing the block's cadence afterwards moves no existing slot — the same independence rule as a deployed program. Once a program is an instance it is its own thing; a coach who wants the new cadence deploys the block again. Moving a single slot is one `date` write and regenerates nothing.

:::::{dropdown} Schema and decisions

<!-- schema:ScheduledSession:start -->
| Column | Type | Notes |
|---|---|---|
| `training_program` | link → | → `TrainingProgram`, on delete: `CASCADE`, reverse: `scheduled_sessions` |
| `training_program_workout` | link → | → `TrainingProgramWorkout`, on delete: `CASCADE`, reverse: `scheduled_sessions` |
| `date` | date | — |
| `calendar_name` | text | max 255, default `''` |
| `session` | link → | → `TrainingSession`, on delete: `SET_NULL`, optional, reverse: `scheduled_slots` |
| `created_at` | date + time | set on create |

**Table rules**

- `ordering = ['date', 'id']`
- `constraints = [models.UniqueConstraint(fields=['training_program', 'date'], name='one_slot_per_program_per_day')]`
<!-- schema:ScheduledSession:end -->


**Decisions.** ⚠️ **The slot is a plan; the session is the real thing.** `session` is
nullable and stays null until a coach actually creates that day. This separation is why
the feature was small: no model is asked to mean two things, and a `TrainingSession`
still only exists when someone means to run it.

`SET_NULL` rather than `CASCADE` on that FK — deleting a session leaves its slot on the
calendar as an **unrun plan**, rather than erasing the fact that training was scheduled
at all.

**`CASCADE`, not `PROTECT`, on the program day, and the first instinct was wrong.**
`PROTECT` looked right — "don't let a day the calendar points at disappear" — but it
protected nothing and broke something: no route deletes a program day directly, while
`PROTECT` here made the whole **program** undeletable, because deleting it cascades to
its days and the slots then blocked their own parent's cleanup. A slot for a day that no
longer exists is meaningless, so it goes with it.

⚠️ **Slots are frozen once generated.** Editing the block's cadence afterwards moves
nothing that already exists — the same independence rule a deployed program follows. A
coach wanting a new cadence creates and schedules another program.

One slot per program per day stops a double-run of the generator quietly doubling a
calendar. ⚠️ It also means moving a slot **onto** an occupied date is refused rather than
stacking two days on one date — the intended answer, but it makes **swapping** two slots
a two-step operation.

:::::

## Running a training day

The live session, and which groups are on it.

### `TrainingSession`

One training session in the gym — a window of time containing many sets across the athletes who took part. A session is SHARED: several TrainingGroups can be on the same one, each via its own SessionParticipation row pointing at that group's program and the day they are running. The session itself belongs to nobody. ⚠️ `started_at` IS NULLABLE, and that is the whole of P14's schema change: **a session can exist before it runs.** Null means "created, not started yet" — Thursday's session, set up on Tuesday. It is set when a coach actually starts the day. Because of that, "the active session" means STARTED and not ended, never merely existing — see services/active_session.py. A future session that could capture check-ins is exactly the D18 failure, and nullable `started_at` is what makes it structurally impossible rather than merely guarded against. ⚠️ Never order sessions by `-started_at` without excluding nulls: Postgres sorts NULLs FIRST descending, so an unstarted future session would come back as the newest thing in the room.

:::::{dropdown} Schema and decisions

<!-- schema:TrainingSession:start -->
| Column | Type | Notes |
|---|---|---|
| `kind` | text | max 16, choices: `KINDS`, default `PLANNED` |
| `label` | text | max 255 |
| `started_at` | date + time | optional |
| `ended_at` | date + time | optional |
| `athletes` | many-to-many → | → `Athlete`, reverse: `sessions` |
| `notes` | long text | — |
| `is_simulated` | true/false | default `False` |
| `joined_to` | link → | → `self`, on delete: `RESTRICT`, optional, reverse: `joined_sessions` |
<!-- schema:TrainingSession:end -->

**Why it exists.** One shared timeslot when lifting happens.

#### Owned by nobody

This is a **root record**. It carries no group column, and that is deliberate: the link
to a group lives on `SessionParticipation`, which is what allows **several groups to
share one timeslot**.

Adding a group foreign key here would look like a tidy-up and would quietly break the
shared-session case.


**Decisions.** ⚠️ `started_at` is **nullable**, and that single change is what lets a
session exist before it runs — Thursday's session, set up on Tuesday. It is filled in
when a coach actually starts the day, which is why it is not `auto_now_add`.

Because of that, **"the active session" means started and not ended**, never merely
existing. A future session that could quietly capture check-ins is exactly the failure
this shape prevents — structurally, rather than by remembering to guard against it.

⚠️ **Never order sessions by `-started_at` without excluding nulls.** Postgres sorts
NULLs *first* descending, so an unstarted future session comes back as the newest thing
in the room.

The session belongs to **nobody**: several groups share one, each through its own
participation row.

:::::

### `SessionParticipation`

The join between a shared session and one group's program — this is what lets many groups be on the same session at once instead of a session belonging to just one group. Deliberately carries NO snapshot blob: what was actually performed already lives in Set/Rep, and what was prescribed gets frozen for the whole session by DailyReport at end-of-day. Storing a third copy here would be two write paths for one guarantee.

:::::{dropdown} Schema and decisions

<!-- schema:SessionParticipation:start -->
| Column | Type | Notes |
|---|---|---|
| `session` | link → | → `TrainingSession`, on delete: `CASCADE`, reverse: `participations` |
| `training_program` | link → | → `TrainingProgram`, on delete: `PROTECT`, reverse: `session_participations` |
| `training_program_workout` | link → | → `TrainingProgramWorkout`, on delete: `PROTECT`, optional, reverse: `session_participations` |
| `created_at` | date + time | set on create |

**Table rules**

- `constraints = [models.UniqueConstraint(fields=['session', 'training_program'], name='session_participation_unique')]`
<!-- schema:SessionParticipation:end -->

**Why it exists.** The join that lets several groups share one session — and the reason `TrainingSession` itself needs no group column.


**Decisions.** Deliberately carries **no snapshot blob**. What was actually performed
already lives in `Set` and `Rep`, and what was prescribed gets frozen for the whole
session by `DailyReport` at end of day. Storing a third copy here would be two write
paths for one guarantee — and two write paths eventually disagree.

`PROTECT` on the program, so a program that a session has actually run cannot be deleted
out from under it.

Unique per session per program, so a group cannot join the same session twice.

:::::

## What actually happened

Performed work, and the numbers derived from it.

### `Set`

One set an athlete performed. Created when the set starts; its summary fields (reps_completed, velocities, is_false_set) are filled in by the batch set-complete write when the set ends.

:::::{dropdown} Schema and decisions

<!-- schema:Set:start -->
| Column | Type | Notes |
|---|---|---|
| `session` | link → | → `TrainingSession`, on delete: `PROTECT`, reverse: `sets` |
| `counts_for` | link → | → `TrainingSession`, on delete: `PROTECT`, reverse: `counted_sets` |
| `athlete` | link → | → `Athlete`, on delete: `CASCADE`, reverse: `sets` |
| `node` | link → | → `Node`, on delete: `SET_NULL`, optional, reverse: `sets` |
| `exercise` | link → | → `Exercise`, on delete: `PROTECT`, reverse: `sets` |
| `set_number` | whole number | — |
| `weight_lbs` | decimal | optional |
| `started_at` | date + time | set on create |
| `ended_at` | date + time | optional |
| `reps_completed` | whole number | default `0` |
| `avg_velocity` | decimal | optional |
| `peak_velocity` | decimal | optional |
| `is_false_set` | true/false | default `False` |
| `is_coach_adjustment` | true/false | default `False` |
| `is_makeup` | true/false | default `False` |
| `is_simulated` | true/false | default `False` |
| `is_warmup` | true/false | default `False` |
| `first_side` | text | max 5, choices: `SIDE_CHOICES` |
| `adjusted` | true/false | default `False` |
| `rack_number` | whole number | optional |
| `rule_planned_reps` | whole number ≥ 0 | optional |
| `rule_count_from` | whole number ≥ 0 | optional |
| `rule_count_to` | whole number ≥ 0 | optional |
| `rule_each_side` | true/false | optional |

**Table rules**

- `ordering = ['set_number']`
- `indexes = [models.Index(fields=['athlete'], condition=models.Q(ended_at__isnull=True), name='set_open_by_athlete_idx'), models.Index(fields=['node'], condition=models.Q(ended_at__isnull=True), name='set_open_by_node_idx'), models.Index(fields=['started_at'], name='set_started_at_idx')]`
<!-- schema:Set:end -->

**Why it exists.** One performed set — this is weight **(c)**, the load that was actually on the bar. It is written once, when the rack tablet submits the finished set in a single batch.


**Decisions.** **`PROTECT` on the session, not `CASCADE`.** A set is the only permanent
record that an athlete actually did something, and deleting the session it happened in
used to take every set and rep inside it with no warning and no way back. The delete is
now refused while any lifting exists, which turns a silent, unrecoverable loss into an
error message. Ending a day is `ended_at`, not a delete.

`SET_NULL` on the node, going the other way: retiring a dead sensor should not take the
training it measured with it. Those sets survive and simply forget which sensor read
them.

⚠️ **`is_coach_adjustment` is the flag most likely to produce a wrong number.** It marks
a row a *coach* wrote to change an athlete's carried-forward working weight, not a real
lift. It has to be a completed set — `ended_at` and `weight_lbs` — to move that weight,
but that same shape would otherwise count as genuine work. So every read over `Set` rows
must consciously include or exclude it: these feed `last_weight_lbs` **only**, and are
excluded from set counts, "resting" status, analytics, `has_data`/`is_makeup`, and
reports. **Do not add a `Set` read without
deciding this.**

`weight_lbs` is stored here — unlike the plan, which stores only a percent — because this
is the load that was actually on the bar. It is a fact, not a prescription, and it is what
makes weight PRs and load-velocity analysis possible.

:::::

### `Rep`

One completed rep inside a set. Written only in bulk by the set-complete endpoint. velocity_color is the green/yellow/red zone read for the rep. Every rep the sensor sent is kept, but only some count: `counts` says which, and `count_reason` says why not.

:::::{dropdown} Schema and decisions

<!-- schema:Rep:start -->
| Column | Type | Notes |
|---|---|---|
| `set` | link → | → `Set`, on delete: `CASCADE`, reverse: `reps` |
| `rep_number` | whole number | — |
| `timestamp` | date + time | — |
| `mean_velocity` | decimal | — |
| `peak_velocity` | decimal | — |
| `duration_ms` | whole number | — |
| `velocity_color` | text | max 16 |
| `counts` | true/false | default `True` |
| `count_reason` | text | max 16, choices: `COUNT_REASON_CHOICES` |

**Table rules**

- `ordering = ['rep_number']`
<!-- schema:Rep:end -->


**Decisions.** Written **only in bulk**, by the set-complete endpoint, never one at a
time as reps happen.

This is the second big surprise in the system and it is deliberate. While an athlete is
lifting, reps are held on the tablet in browser storage; the whole batch is saved in one
request when the set ends. The database gets **one write per set**, not one per rep, and
a Wi-Fi drop mid-set loses nothing — the tablet still holds everything.

The cost accepted in exchange: a set that is never finished is never persisted at all.
See {doc}`../../journal/core/rack-screen` for the reasoning and the failure this design accepts on
purpose.

:::::

### `AthleteReferenceMax`

An athlete's CURRENT WORKING reference for one movement — the anchor number programs multiply against to build target weights. This is deliberately NOT a lifetime personal best: it tracks what the athlete can do about NOW, so it can go DOWN as well as up (a rough patch should pull prescribed weights back). Lifetime bests are a separate concept, already derivable from Set history and surfaced via the is_weight_pr / is_velocity_pr flags — do not conflate the two. ADD-ONLY history table: every recorded reference writes a NEW row, and an athlete's "current reference" for a movement is simply their newest row for it (a newer, lower number legitimately supersedes an older, higher one). We never edit or delete an old row. Progression over time is graphable for free, and a live session reads a stable snapshot (everyone's newest row) while a value entered mid-session just becomes that athlete's newest row and applies forward. A reference can be a coach-entered number OR one the system estimates from velocity data later — both live here, told apart by `source`, so you can graph how close the estimate lands to the manual value. `rep_basis` keeps the honest original fact (a 3-rep effort is not a 1-rep effort); targets convert to a common 1-rep basis when they're computed. `source_session` links an estimated row back to the session that produced it, so a later coach "publish"/re-publish (a future phase) can trace and supersede its own estimates without mutating history. Null for manual entries and for estimates not tied to a single session; SET_NULL so the reference survives if that session is ever deleted. `exercise` links to the Exercise catalog (same as Program and Set) so every reference points at one official movement identity, not a loose name string.

:::::{dropdown} Schema and decisions

<!-- schema:AthleteReferenceMax:start -->
| Column | Type | Notes |
|---|---|---|
| `athlete` | link → | → `Athlete`, on delete: `CASCADE`, reverse: `reference_maxes` |
| `exercise` | link → | → `Exercise`, on delete: `PROTECT`, reverse: `reference_maxes` |
| `reference_weight_lbs` | decimal | — |
| `rep_basis` | whole number | default `1` |
| `source` | text | max 16, choices: `SOURCE_CHOICES`, default `SOURCE_MANUAL` |
| `source_session` | link → | → `TrainingSession`, on delete: `SET_NULL`, optional, reverse: `produced_reference_maxes` |
| `recorded_at` | date + time | set on create |

**Table rules**

- `ordering = ['-recorded_at']`
- `indexes = [models.Index(fields=['athlete', 'exercise', '-recorded_at'], name='aref_athlete_exercise_idx')]`
<!-- schema:AthleteReferenceMax:end -->

**Why it exists.** The anchor. **Every prescribed weight in the entire system is a percentage of a row in this table.** Nothing else in the schema plays that role, which is why so much care is spent on it.

#### The three weights, and which lever moves which

Confusing any two of these is the most expensive mistake available on this project. It
derailed an earlier attempt at the system, which is why it is written down this plainly.

| | Weight | Where it lives | What moves it |
|---|---|---|---|
| **a** | **Reference max** — what the athlete can lift *now* | Stored in `AthleteReferenceMax`. Add-only, newest wins. | A coach entering a new one, or the recalculation when a session ends |
| **b** | **Prescribed target** — what the plan says to lift today | **Nowhere. Always derived** as a percentage of (a) | Move (a), or set a per-athlete override |
| **c** | **Actual load** — what is on the bar right now | Stored on `Set` | The athlete's number pad, or a coach adjusting today's load |

**The rule:** to change the *prescription*, move **(a)**. To change only what someone is
lifting *right now*, move **(c)**. **(b) is derived and never written.**

When a coach says "change their weight" they mean one of two different things, and the
system offers a separate lever for each. They do not compete: (a) rewrites future
targets, (c) nudges today without touching the plan.
#### It is allowed to go down

**What forced it.** This could have been a personal record — the best an athlete has
ever lifted.

**What we chose.** It is **what they can do now**, not a lifetime best. Add-only,
newest wins, and the newest value may be *lower* than the last. Prescribed weights
follow it down.

**What we rejected, and why.** Making it a high-water mark. That produces exactly the
wrong behaviour for the thing this product exists to detect: an athlete returning from
illness, or deep in a hard block, would be prescribed weights based on their best day
ever. The system is meant to notice fatigue and respond to it.

**What it cost.** It looks like a bug the first time you see it, and the tempting
"fix" — clamping it so it can only rise — breaks the core purpose.

#### How a target weight is worked out

Two of these steps are the ones people get wrong:

1. Find the athlete's **newest** reference max for that movement.
2. **Normalise it to a one-rep basis.** A max recorded as "225 for 3" is not a one-rep
   max; it is converted with a standard formula first.
3. Apply the prescribed percentage.
4. Apply a per-athlete override if one exists.
5. **Round to the nearest 5 lb**, because that is how plates load.
6. **If the athlete has no reference max, return nothing.**

**Step 6 is a decision, not an oversight.** No max means no target — do not guess, do
not substitute zero, do not error the request. An empty target is a legal value the
rack screen already handles, and the athlete can enter a load by hand. Failing soft
keeps one missing number from breaking a whole rack's session.

**Step 2 is the one people skip**, and skipping it silently inflates every prescribed
weight for any athlete whose max was recorded at more than one rep.


**Decisions.** **Add-only.** Every recorded reference writes a new row, and an athlete's
current reference for a movement is simply their **newest** row for it. Old rows are
never edited or deleted. Progression over time is graphable for free, a live session reads
a stable snapshot, and a value entered mid-session just becomes the newest row and applies
forward.

⚠️ **This is not a lifetime personal best, and a newer lower number legitimately
supersedes an older higher one.** It tracks what the athlete can do *now*, so a rough
patch should pull prescribed weights back — that is the feature. Lifetime bests are a
separate idea, already derivable from `Set` history via the `is_weight_pr` /
`is_velocity_pr` flags. **Do not conflate the two.**

`source` tells a coach-entered number from a system estimate, both living in the same
table so you can graph how close the estimate lands to the manual value. `rep_basis`
keeps the honest original fact — a 3-rep effort is not a 1-rep effort — and targets
convert to a common basis when computed.

`source_session` links an estimate back to the session that produced it, so a later
re-publish can trace and supersede its own estimates **without mutating history**.
`SET_NULL`, so the reference survives if that session is ever deleted.

:::::

### `DailyReport`

The permanent record of one finished training day — written once, never edited. WHY THIS IS STORED RATHER THAN DERIVED (the one deliberate exception to this codebase's derive-don't-store rule): a report has to keep saying what was true on the day it was generated. If we recomputed it on demand, a coach editing next week's program — or an athlete's max drifting — would silently rewrite last month's history. Immutability IS the feature here, so the whole day gets frozen into `snapshot` at the moment the session ends. `snapshot` holds the entire report as JSON (roster, each athlete's sets and reps, which racks they used, room totals) so reading a report never depends on the live tables it came from. `schema_version` lets an older stored snapshot still be read correctly after the shape evolves.

:::::{dropdown} Schema and decisions

<!-- schema:DailyReport:start -->
| Column | Type | Notes |
|---|---|---|
| `session` | one-to-one → | → `TrainingSession`, on delete: `PROTECT`, reverse: `daily_report` |
| `schema_version` | whole number ≥ 0 | default `1` |
| `generated_at` | date + time | set on create |
| `snapshot` | JSON | — |

**Table rules**

- `ordering = ['-generated_at', '-id']`
- `indexes = [models.Index(fields=['-generated_at', '-id'], name='daily_report_newest_idx'), GinIndex(models.Func(models.F('snapshot'), models.Value('$.athletes[*].athlete.id'), function='jsonb_path_query_array'), name='daily_report_athlete_ids_gin')]`
- `constraints = [models.CheckConstraint(check=models.Q(schema_version__gte=1), name='daily_report_positive_schema_version')]`
<!-- schema:DailyReport:end -->


**Decisions.** **Stored, not derived — the one deliberate exception to this codebase's
derive-don't-store rule.** A report has to keep saying what was true on the day it was
generated. Recomputed on demand, a coach editing next week's program — or an athlete's
max drifting — would silently rewrite last month's history. **Immutability is the
feature**, so the whole day is frozen into `snapshot` the moment the session ends.

`snapshot` holds the entire report as JSON — roster, each athlete's sets and reps, racks
used, room totals — so reading a report never depends on the live tables it came from.
`schema_version` lets an older stored snapshot still be read correctly after the shape
evolves.

⚠️ **A daily report and a reference max are not the same thing**, and they are easy to
confuse: the report freezes *a day*, the reference max tracks *a person's strength over
time*. Ending a day writes a report **and** may add new reference-max rows — two separate
outputs of one action.

The GIN index exists because "which reports mention this athlete?" is the main way
reports get browsed, and the answer lives inside the JSON rather than in a column. It is
**Postgres-only**, which is fine here — the base station always runs Postgres. The query
works without it, just slower.

:::::

## Logins and one-time codes

Who can sign in, and the links and codes that let them.

### `InstallationSetup`

Persistent, locked first-run marker; never inferred from a deleted account. Enrollment also needs a secret that only someone with access to the base station itself can obtain, otherwise whoever loads the website first claims the installation. `setup_code_hash` holds a one-way hash of a short, locally-issued code — never the code itself — so a database leak does not hand out the claim token. The code expires and is cleared on first success.

:::::{dropdown} Schema and decisions

<!-- schema:InstallationSetup:start -->
| Column | Type | Notes |
|---|---|---|
| `completed_at` | date + time | optional |
| `setup_code_hash` | text | max 255, default `''` |
| `setup_code_created_at` | date + time | optional |
| `setup_code_expires_at` | date + time | optional |
| `sync_id` | uuid | default `uuid.uuid4` |
| `founding_admin` | link → | → `settings.AUTH_USER_MODEL`, on delete: `PROTECT`, optional, reverse: `+` |
<!-- schema:InstallationSetup:end -->

**Why it exists.** One row says whether this install has been claimed, and holds the one-time
setup code while it's waiting. It also names the founding administrator, and gives the install an
id of its own (`sync_id`), which an export carries.

**Decisions.** Whether an install is claimed is never worked out from "are there any logins":
deleting one would open the setup screen to the next visitor. The code is kept only as a one-way
hash. The founding administrator is never sent to a browser.

:::::

### `CoachProfile`

The mark that a login is a coach's (roles.py), and since when it has been an administrator. It used to carry a "change your temporary password" flag; spec 17 Phase 4 replaced temporary passwords with one-time login links and codes (`CoachLoginCode`), so a login is never half finished and the flag went (migration 0064).

:::::{dropdown} Schema and decisions

<!-- schema:CoachProfile:start -->
| Column | Type | Notes |
|---|---|---|
| `user` | one-to-one → | → `auth.User`, on delete: `CASCADE`, reverse: `coach_profile` |
| `first_admin_at` | date + time | optional |
| `nickname` | text | max 60, default `''` |
<!-- schema:CoachProfile:end -->

**Why it exists.** Which logins are coaches, kept apart from which are athletes. Since spec 17.1
also the first time each one ever became an administrator, because nobody may change a login that
was one before them.

**Decisions.** The time is written once and never cleared, so demoting someone and making them
an administrator again can't move them down the order. It never goes to a browser. Rejected: only
marking one founding administrator as untouchable, which left every later one equal.

A nickname (spec 20.1) shows only on the lines that say who coaches a group, to coaches and to the
athletes in it; it has a default in the database itself, so the version before it can still add a
coach while a school updates.

:::::

### `CoachLoginCode`

A one-time login link (online) or typed code (on a gym box, so it can be read out with no internet) an administrator gives a coach (spec 17 Phase 4). Two kinds. A NEW-COACH code has no `user`: the login doesn't exist until the code is used, and the person then picks their own username and password. It carries the name the administrator typed (`label`, and its parts) and, online, the email it may be sent to. A RESET code is tied to an existing coach (`user`) and sets a new password on that same login, so their training groups and blocks still point at them. Treated like a password (see OneTimeSecret): it works once, for 24 hours. A newer reset code cancels the coach's older one. Checked and used in services/coach_login_codes.py; this table only records what happened.

:::::{dropdown} Schema and decisions

<!-- schema:CoachLoginCode:start -->
| Column | Type | Notes |
|---|---|---|
| `token_hash` | text | max 128 |
| `lookup` | text | **unique**, max 16 |
| `created_at` | date + time | — |
| `expires_at` | date + time | — |
| `used_at` | date + time | optional |
| `cancelled_at` | date + time | optional |
| `user` | link → | → `settings.AUTH_USER_MODEL`, on delete: `CASCADE`, optional, reverse: `login_codes` |
| `label` | text | max 301 |
| `first_name` | text | max 150 |
| `last_name` | text | max 150 |
| `email` | text | max 254 |
| `sent_to` | text | max 254 |
| `created_by` | link → | → `settings.AUTH_USER_MODEL`, on delete: `SET_NULL`, optional, reverse: `+` |
| `never_shown` | true/false | default `False` |
<!-- schema:CoachLoginCode:end -->

**Why it exists.** A coach used to get a password an administrator chose, which two people
knew and which never expired. A link or code works once, for 24 hours, and the coach chooses their own.

**Decisions.**
- **One table for both forms.** Online the row is a link (12-character `lookup`), on a local
  install a typed code (4 characters). It is still called `CoachLoginCode`: the rows, rules and
  routes that manage them are the same, and only the installation's own form is accepted.
- **Built on `OneTimeSecret`**, like login links and sensor codes: only a hash of the secret is
  stored, and its first part (`lookup`) finds the row; the spec's "check the code
  against every unused row" is done by that shared lookup instead.
- **One table for new coaches and resets**, told apart by `user`: a reset can't exist without a login, and
  a new coach has no login until the code is used, so they can't be put on a group before then.
- **A reset keeps the row it changes**: the code sets a password on the same `auth_user` row,
  so `TrainingGroupCoach` and `TrainingBlock.coach` still point at it.
- **At most 20 unused invitations**, and a coach's newer reset code cancels the older, so the
  set of live codes stays small. Giving an invitation's code again re-keys the same row; using
  a code re-checks the row's hash under its lock, so a code proven just before a re-key loses.
- **`email` on an invitation** moves to the login when the code is used.

:::::

### `OwnLoginCode`

The 6 digits emailed to a coach who is changing their own password or email (spec 20.3). Made, checked and limited in services/own_login.py. `lookup` is never handed out: the row is found by whose it is and what it is for.

:::::{dropdown} Schema and decisions

<!-- schema:OwnLoginCode:start -->
| Column | Type | Notes |
|---|---|---|
| `token_hash` | text | max 128 |
| `lookup` | text | **unique**, max 16 |
| `created_at` | date + time | — |
| `expires_at` | date + time | — |
| `used_at` | date + time | optional |
| `cancelled_at` | date + time | optional |
| `user` | link → | → `settings.AUTH_USER_MODEL`, on delete: `CASCADE`, reverse: `+` |
| `action` | text | max 8, choices: `[(PASSWORD, 'New password'), (EMAIL, 'New email')]` |
| `sent_to` | text | max 254 |
| `new_email` | text | max 254 |
| `wrong_tries` | PositiveSmallIntegerField | default `0` |
<!-- schema:OwnLoginCode:end -->

**Why it exists.** A coach's login changes only when two things agree: their password, and a code from the inbox they already use.

**Decisions.**
- **Tied to one login, one action and one address.** `sent_to` is the email on file then: if that has changed, the code is no use. `new_email` is the exact address asked for, so a code for one can't bring in another.
- **Wrong tries are counted here** (`wrong_tries`; the fifth stops the code), besides the shared limit on wrong passwords.
- **Rows are kept**: they are how the codes sent in a day are counted.

:::::

### `AthleteLoginLink`

A one-time link a coach sends an athlete: to make their login, to sign them in, or to choose a new password. Treated like a password: only a one-way hash of its secret part is stored. It works once; a newer one replaces it. What each kind does is in services/login_links.py; this table only records it.

:::::{dropdown} Schema and decisions

<!-- schema:AthleteLoginLink:start -->
| Column | Type | Notes |
|---|---|---|
| `token_hash` | text | max 128 |
| `lookup` | text | **unique**, max 16 |
| `created_at` | date + time | — |
| `expires_at` | date + time | — |
| `used_at` | date + time | optional |
| `cancelled_at` | date + time | optional |
| `athlete` | link → | → `Athlete`, on delete: `CASCADE`, reverse: `login_links` |
| `kind` | text | max 8, choices: `KINDS`, default `LOGIN` |
| `login` | link → | → `settings.AUTH_USER_MODEL`, on delete: `CASCADE`, optional, reverse: `+` |
| `sent_to` | email | default `''` |
| `created_by` | link → | → `settings.AUTH_USER_MODEL`, on delete: `SET_NULL`, optional, reverse: `+` |
<!-- schema:AthleteLoginLink:end -->

**Why it exists.** Athletes never create their own logins. A coach sends a personal
link, and using it makes the athlete's login. The same kind of link signs them back in later, and
a **reset link** lets them choose a new password. This table records each one.

**Decisions.**
- The link is `<lookup>.<secret>`. `lookup` finds the row directly; the secret is
  stored only as a hash, so a copy of the database can't be used to claim a login.
- Every failure (wrong, expired, used, cancelled, unknown) gives the same answer, so
  nobody can learn which.
- **Two kinds.** A login link lasts 3 days and leaves an existing password alone. A reset link lasts
  24 hours, sets a new password on the same login, and signs their other devices out.
- A link is only for the login the athlete had when it was made. A newer link, a new password, or
  deactivating them stops it.
- A deactivated athlete's link stops working, so a link can't switch a deactivated
  athlete's login back on.
- Rejected: storing the link itself.
- **Built on the shared one-time rows** (2026-10-19, spec 14). The first six columns
  come from `OneTimeSecret`, an abstract model with no table of its own; making,
  finding and using up the link follow `services/one_time_secrets.py`, which the
  first-run setup code and sensor claim codes use too. Nothing in this table changed.

:::::

### `PasswordSetAt`

When a login's password was last set (spec 18, Phase 0). A new password signs out every device signed in with the old one, for every kind of login: a sign-in made before this moment is refused, both when it is used and when it asks to be renewed (authentication.py). Written only by services/passwords.py, the one place a password is set. A login with no row here has never had its password changed since this was added, so nothing is refused.

:::::{dropdown} Schema and decisions

<!-- schema:PasswordSetAt:start -->
| Column | Type | Notes |
|---|---|---|
| `user` | one-to-one → | → `auth.User`, on delete: `CASCADE`, reverse: `password_set_at` |
| `at` | date + time | — |
<!-- schema:PasswordSetAt:end -->

**Why it exists.** A new password has to sign out every device signed in with the old one. A token
says when its sign-in was made, so one saved time per login is enough to refuse the older ones.

**Decisions.** A row only appears the first time a password is set through the app. No row means
nothing is refused, so nobody was signed out by the update that added this.

:::::

### `SignedOut`

A sign-in somebody ended by pressing Sign out (spec 18.2). Signing in starts a family of tokens: the first two, and every one a renewal makes from them, all carrying the same `family` mark. Signing out writes the mark here, and none of the family is accepted again (authentication.py), so a copy of the sign-in taken from the device earlier stops too. Kept until the last token the family could have has run out.

:::::{dropdown} Schema and decisions

<!-- schema:SignedOut:start -->
| Column | Type | Notes |
|---|---|---|
| `family` | text | **unique**, max 32 |
| `until` | date + time | — |
<!-- schema:SignedOut:end -->

**Why it exists.** Signing out used to end only on the device, so a copy of the sign-in taken from
it earlier kept working. Now the server refuses that whole sign-in.

**Decisions.** One row per sign-in ended, not per token, so an everyday token already handed out
stops too, not only the renewals. The person's other devices stay signed in. A row goes once the
last token it could stop has run out.

:::::

### `CommonLogin`

The school's common login: one username and password shared by every rack tablet and TV online (spec 18, Phase 0). Like every login here, its role comes from what it is attached to (roles.py): a login attached to this row is "common". One per school, so one row at most (`one` is always 1, and unique). An administrator makes it and changes its password; every coach may read it back with Show (a coach signs the tablets in), so it is also kept sealed (`password_sealed`, services/sealed.py), which a normal password never is. Online only: a gym box needs no login on its racks.

:::::{dropdown} Schema and decisions

<!-- schema:CommonLogin:start -->
| Column | Type | Notes |
|---|---|---|
| `one` | PositiveSmallIntegerField | **unique**, default `1` |
| `user` | one-to-one → | → `auth.User`, on delete: `CASCADE`, reverse: `common_login` |
| `password_sealed` | long text | — |
| `created_at` | date + time | set on create |

**Table rules**

- `constraints = [models.CheckConstraint(condition=models.Q(one=1), name='one_common_login')]`
<!-- schema:CommonLogin:end -->

**Why it exists.** Online, a rack tablet or TV has to sign in, and nobody should leave their own
login on it. One login for all of them can do only what a rack or the room display needs.

**Decisions.** The password is sealed, not only hashed, because every coach must be able to read it
back while setting up a tablet. One row at most.

:::::

### `CommonDevice`

One device signed in with the common login: a rack tablet or a TV (spec 18). Made at each sign-in; its id travels inside that sign-in's tokens, so signing one device out (`signed_out_at`) stops that device at once and leaves the others alone. A device signing in again gets a new row and its older open row is closed, so an old sign-in can never come back to life. Rows are kept after sign-out, for the record; the coach's list shows only the open ones.

:::::{dropdown} Schema and decisions

<!-- schema:CommonDevice:start -->
| Column | Type | Notes |
|---|---|---|
| `common_login` | link → | → `CommonLogin`, on delete: `CASCADE`, reverse: `devices` |
| `device_id` | text | max 64 |
| `label` | text | max 80 |
| `signed_in_at` | date + time | set on create |
| `last_seen_at` | date + time | optional |
| `signed_out_at` | date + time | optional |

**Table rules**

- `indexes = [models.Index(fields=['common_login', 'signed_out_at'])]`
<!-- schema:CommonDevice:end -->

**Why it exists.** Every shared tablet uses the same username and password, so a lost one couldn't
be told apart from the others. Each sign-in gets a row, and a coach signs one device out by it.

**Decisions.** The id travels inside that sign-in's tokens, so signing a device out takes effect on
its next request. Changing the common password signs them all out.

:::::

### `CoachLoginsReset`

One run of `reset_coach_logins`, the server command that switches every coach login off after a breach (spec 17.1): when, who ran it, why, and its counts. Kept for the record, and so a repeat has to wait. No route reads or writes it.

:::::{dropdown} Schema and decisions

<!-- schema:CoachLoginsReset:start -->
| Column | Type | Notes |
|---|---|---|
| `at` | date + time | — |
| `operator` | text | max 150 |
| `reason` | long text | — |
| `counts` | JSON | default `dict` |
<!-- schema:CoachLoginsReset:end -->

**Why it exists.** A breach has to leave a trace of who switched the logins off, when and why. The newest row also makes a second run wait an hour, so it can't stop the link the first one just sent, and tells `eactl restore` that a safety copy is older than the last reset.

:::::

## Usage and subscription

How much a school trains, what it pays for, and what it was told.

### `UsageWeek`

One school week (Monday to Sunday, in the school's time zone) as the usage page counts it (spec 13 Phase 1). Written once, the first time anything reads that week. WHY THIS IS STORED RATHER THAN DERIVED (the second deliberate exception to this codebase's derive-don't-store rule, after DailyReport): who belongs to which group is current-state only. Moving an athlete or archiving one rewrites nothing, so last month's roster can't be worked out later. This row keeps it. - `roster`: every athlete who wasn't archived and was in at least one group when the row was written (on the remote server that's Monday morning, by `record_usage`), each with their groups: [{"id", "name", "groups": [group ids]}]. An athlete added after the week began waits for their first full week. - `groups`: those groups' names as they were: [{"id", "name"}]. - `scheduled_group_ids`: the groups with a session on the calendar that week. A group scheduled later in the same week is added as the week runs, and the list is frozen with the result. - `result`: frozen once the week is over, never changed after: who logged a real set, and who logged one on their own login ({"logged": [ids], "own_login": [ids]}). Empty while the week is still running; the page works it out live until then. services/school_usage.py is the only reader and writer.

:::::{dropdown} Schema and decisions

<!-- schema:UsageWeek:start -->
| Column | Type | Notes |
|---|---|---|
| `week_start` | date | **unique** |
| `schema_version` | whole number ≥ 0 | default `1` |
| `roster` | JSON | — |
| `groups` | JSON | — |
| `scheduled_group_ids` | JSON | — |
| `recorded_at` | date + time | set on create |
| `result` | JSON | optional |
| `frozen_at` | date + time | optional |
| `peak_athlete_accounts` | whole number ≥ 0 | optional |
| `peak_coach_seats` | whole number ≥ 0 | optional |

**Table rules**

- `ordering = ['-week_start']`
<!-- schema:UsageWeek:end -->

**Why it exists.** A school's trial is judged on how many of its athletes lifted each week
(spec 13). That needs the week's roster, and group membership is current-state only: once
a coach moves or deactivates an athlete, last month's roster is gone. One row per week keeps it.

**Decisions.** **Stored, not derived: the second deliberate exception** to the
derive-don't-store rule, after `DailyReport`, for the same reason: history must keep saying
what was true then. The row is written the first time anything reads that week (no
scheduler exists on a local install); online, the daily `record_usage` job writes it by
Monday morning. Its result (who logged, who logged on their own login) is frozen onto the
same row once the week is over, as athlete ids rather than totals, so the % by group can
still be worked out from the frozen roster, along with the names and groups of anyone who
lifted but wasn't on the roster (real use always counts). Counting starts with the earliest
row; no row is ever written for a week before it, so no history is guessed. Which groups had something scheduled is kept
from the moment the row is written and grows if a coach schedules a group later that same
week (rejected: freezing it at the first read, which would have told a school that
schedules on Tuesday that its week had nothing scheduled). `services/school_usage.py` is
the only reader and writer.

:::::

### `UsageDay`

One finished school day, as five counts and nothing else (spec 21 Phase 0). WHY THIS EXISTS: Devin's server wants to know how much each school is used (to size the machine and the price) without ever reading a school's data. So each school writes down its own day as numbers, and the server's usage collector reads this ONE table through a login that is granted this table and nothing else in the database (the grant is in the migration; it does nothing where that login doesn't exist). Counts only: no names, no ids, nothing that points at a person or a session. - `athletes`: distinct athletes with a logged set that ended that day. - `sessions`: real (not simulated) training sessions that started that day. - `sets` and `reps`: logged sets that ended that day, and their reps added up. - `coaches`: active coach logins when the row was written. Only known for the day the job writes as "yesterday" on a normal run; empty on a back-filled day, since it can't be known later and is never guessed. Days are the school's own (its time zone). services/usage_days.py is the only reader and writer; `record_usage` writes the rows.

:::::{dropdown} Schema and decisions

<!-- schema:UsageDay:start -->
| Column | Type | Notes |
|---|---|---|
| `day` | date | **unique** |
| `athletes` | whole number ≥ 0 | — |
| `sessions` | whole number ≥ 0 | — |
| `sets` | whole number ≥ 0 | — |
| `reps` | whole number ≥ 0 | — |
| `coaches` | whole number ≥ 0 | optional |
| `recorded_at` | date + time | set on create |

**Table rules**

- `ordering = ['-day']`
<!-- schema:UsageDay:end -->

**Why it exists.** The server's operator needs to size machines and prices from real use,
without any way to read a school's athletes. A school writes five counts per day here; the
server's usage collector reads this one table and nothing else (spec 21).

**Decisions.** **Counts only, no ids.** The row is checked by a test to hold exactly these
columns. **Coaches is empty on a back-filled day** rather than guessed. A day is written
once and never rewritten. The export file includes it for the record but never imports it,
like the other usage tables.

:::::

### `MonthlyUsage`

One month of school usage, frozen once and never rewritten (spec 13 Phase 3). A week belongs to the month containing its Monday. `month_start` is that calendar month's first day and the unique identity; the snapshot records the actual Monday-to- Sunday range, which can cross the calendar month's end. Besides the screen's weekly, group, total, sensor and rack figures, private daily totals let year summaries split exactly at August 1 and January 1 without recomputing frozen history from live sets.

:::::{dropdown} Schema and decisions

<!-- schema:MonthlyUsage:start -->
| Column | Type | Notes |
|---|---|---|
| `month_start` | date | **unique** |
| `schema_version` | whole number ≥ 0 | default `1` |
| `snapshot` | JSON | — |
| `generated_at` | date + time | set on create |

**Table rules**

- `ordering = ['-month_start']`
- `constraints = [models.CheckConstraint(condition=models.Q(schema_version__gte=1), name='monthly_usage_positive_schema_version')]`
<!-- schema:MonthlyUsage:end -->

**Why it exists.** Later edits must not rewrite last month. The first read or daily job after
the month ends writes this row once; every later read returns the same JSON.

**Decisions.** A month contains the weeks whose Mondays fall in it, so its real range can cross
the calendar month's end. Weekly averages leave out "nothing scheduled" weeks; own-login share
is pooled across athlete-weeks. The private `_daily` slices are what let school and calendar
years split on exact dates while still using frozen months. Online and gym-rack counts require
`Set.rack_number`; a missing online tile is preferred to a misleading zero. Quiet sensors are
listed as of snapshot generation because `Node.last_seen` has no history.

:::::

### `TrialReport`

The permanent recap of one finished school trial (spec 13 Phase 3). Written on the first read or daily job after `trial_ends`, then never edited. The dates, rather than a subscription foreign key, identify it: subscription rows are add-only and a purchase must not detach or rewrite the school's past trial.

:::::{dropdown} Schema and decisions

<!-- schema:TrialReport:start -->
| Column | Type | Notes |
|---|---|---|
| `trial_starts` | date | — |
| `trial_ends` | date | — |
| `schema_version` | whole number ≥ 0 | default `1` |
| `snapshot` | JSON | — |
| `generated_at` | date + time | set on create |

**Table rules**

- `ordering = ['-trial_ends', '-id']`
- `constraints = [models.UniqueConstraint(fields=['trial_starts', 'trial_ends'], name='one_report_per_trial'), models.CheckConstraint(condition=models.Q(schema_version__gte=1), name='trial_report_positive_schema_version'), models.CheckConstraint(condition=models.Q(trial_ends__gte=models.F('trial_starts')), name='trial_report_dates_in_order')]`
<!-- schema:TrialReport:end -->

**Why it exists.** A purchase or a later roster edit must not rewrite what a school achieved
in its trial. The report freezes after the trial's last day and remains available through the
bonus, paid and coming-back stretches.

**Decisions.** Both targets are evaluated over the whole trial. Records are replayed in time
order; saved maxes compare on an Epley-normalized one-rep basis. Account peaks are captured
while each week runs, with an explicit fallback flag for older rows. Speed uses a supported
load–speed line where possible, a most-lifted shared-load fallback otherwise, and omits any
athlete who has neither rather than inventing a conversion.

:::::

### `SchoolSubscription`

What the school pays for, as Devin last recorded it (spec 13 Phase 2). ADD-ONLY: every change writes a new row and the old ones stay, which is the school's "subscription updates" history (the same pattern as saved maxes). The subscription in force is the newest row whose add-on hasn't ended. No row at all means no limits. Only Devin writes it, with `set_subscription`; services/subscription.py is the only reader and writer. - `tier`: Trial is its own unlimited tier; Starter, Program and Elite are paid. - `athlete_account_limit`: athletes with their own login. Rack-only athletes and shared rack logins never count. Empty on Trial, and on Elite until the limits agreed with that school are recorded. - `coach_seat_limit`: active coach logins, admins included. Empty when the other is. - `trial_starts` / `trial_ends`: the trial itself. Full access continues for 14 more bonus days; after that an unpaid school becomes history-and-export only. - `purchased_on`: when a paid subscription began. Empty only on an unpaid Trial row; this, not an invoice, is what proves a school bought. - `renews_on`: the paid renewal date, empty on Trial. - `add_on_ends_on`: the last day of an add-on. The day after, this row stops being in force and the school goes back to the row before it. - `grace_until`: Devin's later date for pausing a school that is over its limit. - `note`: Devin's own note about this change; the school never sees it.

:::::{dropdown} Schema and decisions

<!-- schema:SchoolSubscription:start -->
| Column | Type | Notes |
|---|---|---|
| `tier` | text | max 32 |
| `athlete_account_limit` | whole number ≥ 0 | optional |
| `coach_seat_limit` | whole number ≥ 0 | optional |
| `time_zone` | text | max 64, default `'America/Chicago'` |
| `renews_on` | date | optional |
| `trial_starts` | date | optional |
| `trial_ends` | date | optional |
| `purchased_on` | date | optional |
| `add_on_ends_on` | date | optional |
| `grace_until` | date | optional |
| `recorded_at` | date + time | set on create |
| `note` | long text | — |

**Table rules**

- `ordering = ['-recorded_at', '-id']`
<!-- schema:SchoolSubscription:end -->

**Why it exists.** What a school pays for decides how many athlete accounts and Coach Accounts it
can have, and its Subscription tab shows the history of that. (A school with no row has no limits.)

**Decisions.** Add-only: a change is a new row, so the history keeps itself. An add-on that ends
needs no job to remove it: its row simply stops being in force the day after. Trial is unlimited
through its 14-day bonus and then becomes history-and-export only; it never starts an over-limit
clock. A new paid row's `purchased_on` restores full access and starts its limits that day. Only a
command writes it; the app never handles money.

:::::

### `OverLimitSpell`

One stretch of a school being over its subscription's limit (spec 13 Phase 2). Why it is stored: the 28 days before anything pauses count from the day the school went over, which can't be worked out later. One row per spell and per kind; `ended_on` is empty while the school is still over. `days_carried` is the days used by an earlier spell this one resumed (over again within 30 days). Nothing about pausing is stored on a person: services/subscription_limits.py works it out.

:::::{dropdown} Schema and decisions

<!-- schema:OverLimitSpell:start -->
| Column | Type | Notes |
|---|---|---|
| `kind` | text | max 16, choices: `KINDS` |
| `started_on` | date | — |
| `ended_on` | date | optional |
| `days_carried` | whole number ≥ 0 | default `0` |

**Table rules**

- `ordering = ['-started_on', '-id']`
- `constraints = [models.UniqueConstraint(fields=['kind'], condition=models.Q(ended_on__isnull=True), name='one_open_over_limit_spell_per_kind')]`
<!-- schema:OverLimitSpell:end -->

**Why it exists.** A school over its limit gets 28 days before anything pauses, counted from the
day it went over. That day can't be worked out later.

**Decisions.** Nothing about pausing is stored on an athlete or a coach: who is paused is worked
out from the subscription, a count and this row, so getting back under needs nothing undone.

:::::

### `Invoice`

An invoice Devin sent the school, shown on the Subscription tab (spec 13 Phase 2). A record only: the app never handles money. Empty `paid_on` means unpaid.

:::::{dropdown} Schema and decisions

<!-- schema:Invoice:start -->
| Column | Type | Notes |
|---|---|---|
| `number` | text | **unique**, max 64 |
| `issued_on` | date | — |
| `amount` | decimal | — |
| `paid_on` | date | optional |

**Table rules**

- `ordering = ['-issued_on', '-id']`
<!-- schema:Invoice:end -->

**Why it exists.** The school's Subscription tab lists the invoices it was sent.

**Decisions.** A record typed in by whoever runs the service. No payment code.

:::::

### `SubscriptionRequest`

An admin coach asking Devin for something from the Subscription tab: a tier and its packs, a renewal (spec 13 Phase 2, 16d). Kept with the school's use at that moment.

:::::{dropdown} Schema and decisions

<!-- schema:SubscriptionRequest:start -->
| Column | Type | Notes |
|---|---|---|
| `asked_for` | text | max 200 |
| `athlete_accounts` | whole number ≥ 0 | — |
| `coach_seats` | whole number ≥ 0 | — |
| `requested_by` | link → | → `settings.AUTH_USER_MODEL`, on delete: `SET_NULL`, optional, reverse: `subscription_requests` |
| `note` | long text | — |
| `requested_at` | date + time | set on create |
| `resolved_at` | date + time | optional |

**Table rules**

- `ordering = ['-requested_at', '-id']`
<!-- schema:SubscriptionRequest:end -->

**Why it exists.** Every money button sends a request instead of taking money. The request is saved
here first, then a hosted school with email on emails it to whoever runs the service (spec 13b). The
row stays even if that email fails, and `eactl usage` lists it.

:::::

### `NoticeDismissal`

A notice one coach has closed (spec 13 Phase 2): a heads-up for a threshold, the over-limit banner for a day, or the renewal notice. `key` says which, so the next threshold, day or renewal shows again.

:::::{dropdown} Schema and decisions

<!-- schema:NoticeDismissal:start -->
| Column | Type | Notes |
|---|---|---|
| `user` | link → | → `settings.AUTH_USER_MODEL`, on delete: `CASCADE`, reverse: `notice_dismissals` |
| `key` | text | max 80 |
| `dismissed_at` | date + time | set on create |

**Table rules**

- `constraints = [models.UniqueConstraint(fields=['user', 'key'], name='one_dismissal_per_notice')]`
<!-- schema:NoticeDismissal:end -->

**Why it exists.** A closed notice has to stay closed on every device that coach signs in on.

:::::

### `SupportMessage`

What a coach sent Edge Athlete from the help buddy (spec 20.4): kept here first, then emailed (services/support.py). The names are as they were that day, so it still reads right after a coach is renamed or removed, and whoever collects these later needs nothing else beside the row.

:::::{dropdown} Schema and decisions

<!-- schema:SupportMessage:start -->
| Column | Type | Notes |
|---|---|---|
| `kind` | text | max 16, choices: `Kind.choices` |
| `text` | long text | — |
| `more` | long text | — |
| `sender` | link → | → `settings.AUTH_USER_MODEL`, on delete: `SET_NULL`, optional, reverse: `+` |
| `sender_name` | text | max 320 |
| `login` | text | max 150 |
| `school` | text | max 200 |
| `reply_to` | text | max 254 |
| `reply_on_file` | true/false | default `False` |
| `page` | text | max 80 |
| `device` | text | max 80 |
| `app_version` | text | max 60 |
| `send_key` | uuid | — |
| `created_at` | date + time | set on create |
| `emailed_at` | date + time | optional |
| `tries` | whole number ≥ 0 | default `0` |
| `next_try_at` | date + time | — |

**Table rules**

- `ordering = ['-id']`
- `constraints = [models.UniqueConstraint(fields=['sender', 'send_key'], name='one_support_message_per_press')]`
- `indexes = [models.Index(fields=['next_try_at'], condition=models.Q(emailed_at=None), name='support_message_unsent')]`
<!-- schema:SupportMessage:end -->

**Why it exists.** A coach's feature request or problem report is kept here before it is emailed, so a mail service that is down can't lose it.

**Decisions.** The names, the login and the school are written down as they were that day, by the server. `emailed_at` empty and `next_try_at` in the past means the email is due again. The same `send_key` can't make a second message. It isn't part of Export my data: it is between that coach and Edge Athlete.

:::::

### `SupportReplyAddress`

An address one coach added to get replies at (spec 20.4). Read only by services/support.py: it is not the login's email, and no reset link or code is ever sent to it.

:::::{dropdown} Schema and decisions

<!-- schema:SupportReplyAddress:start -->
| Column | Type | Notes |
|---|---|---|
| `user` | link → | → `settings.AUTH_USER_MODEL`, on delete: `CASCADE`, reverse: `+` |
| `email` | text | max 254 |
| `created_at` | date + time | set on create |
<!-- schema:SupportReplyAddress:end -->

**Why it exists.** A coach may want the answer somewhere other than the email on their login, or have none there.

**Decisions.** A table of its own, not a second email on the login, so nothing that signs people in or resets a password can ever read it.

:::::

### `SupportPicture`

The picture of the page that came with a problem report (spec 20.4): a JPEG the server made again from what was sent, with athletes' details already covered on the coach's own device. Only ever an attachment of the email, never served; deleted 30 days after the email went.

:::::{dropdown} Schema and decisions

<!-- schema:SupportPicture:start -->
| Column | Type | Notes |
|---|---|---|
| `message` | one-to-one → | → `SupportMessage`, on delete: `CASCADE`, reverse: `picture` |
| `jpeg` | BinaryField | — |
<!-- schema:SupportPicture:end -->

**Why it exists.** A picture says in one look what a coach would need many words for.

**Decisions.** A table of its own, so reading messages never loads one, and deleting it leaves the message. It isn't part of Export my data.

:::::

### `NewsRead`

How far one login has read the news, and which new things it has opened (spec 20.5, services/whats_new.py). Kept with the login, so both hold on every device. No row: a login from before this existed, which has read and opened nothing.

:::::{dropdown} Schema and decisions

<!-- schema:NewsRead:start -->
| Column | Type | Notes |
|---|---|---|
| `user` | one-to-one → | → `settings.AUTH_USER_MODEL`, on delete: `CASCADE`, reverse: `news_read` |
| `version` | text | max 20, default `''` |
| `since` | text | max 20, default `''` |
| `opened` | JSON | default `dict` |
| `read_at` | date + time | set on save |
<!-- schema:NewsRead:end -->

**Why it exists.** What's new opens by itself once after an update, and a white dot stays on a new thing until it is opened. Kept with the login and not on the device, both hold everywhere that person signs in.

**Decisions.** One row for a login, holding a version and not a list of what was seen: news is read in order. A new login starts with the newest version read. A login from before the table has no row and has read nothing; it is told from v0.20.1 on. `since` is the version a login was made on: nothing up to it gets a white dot. `opened` holds the things opened, a handful at most, each with the version it was then, so a later change to the same thing can have a dot again.

:::::

## System

Plumbing, not training data.

### `MonitoringEvent`

A durable record that "something changed" — written the instant it happens; a separate publisher loop delivers it to the dashboard afterward and marks it published. Adopted from Braydon's realtime/ layer: sturdier than a fire-and-forget MQTT publish, because a dropped connection just leaves the row unpublished for the next attempt instead of losing the update outright.

:::::{dropdown} Schema and decisions

<!-- schema:MonitoringEvent:start -->
| Column | Type | Notes |
|---|---|---|
| `event_id` | uuid | **unique**, default `uuid.uuid4` |
| `reason` | text | max 32 |
| `occurred_at` | date + time | set on create |
| `published_at` | date + time | optional |
| `publish_attempts` | whole number ≥ 0 | default `0` |
| `last_error` | text | max 255 |
| `is_simulated` | true/false | default `False` |

**Table rules**

- `indexes = [models.Index(fields=['id'], condition=models.Q(published_at=None), name='monitoring_unsent_id')]`
<!-- schema:MonitoringEvent:end -->


**Decisions.** A durable row written the instant something changes, with a separate
publisher loop delivering it afterward and marking it published — rather than publishing
to MQTT directly at the moment of the change.

A fire-and-forget publish was rejected because a dropped broker connection loses the
update outright and nothing notices. Here the row simply stays unpublished until the next
attempt, and `publish_attempts` and `last_error` say what went wrong.

Adopted from Braydon's `realtime/` layer. The broadcast carries a **revision number, not
the state itself** — clients refetch when they hear the number moved, which keeps
privacy-sensitive detail off the broker entirely. See {doc}`../../journal/core/real-time`.

⚠️ Its absence is a real failure mode, not a theoretical one: the wall display once sat
on stale numbers for an entire session because `session_start` never wrote one of
these.

:::::

### `SchoolExport`

One "Export my data" an administrator asked for (spec 19, 20.1). The press writes this row and nothing else. A process of its own makes the zip (services/export_jobs.py) once no Training Session is Live, and it is kept on the server's own disk for a day, for that school's administrators to download. The rows are the page's timeline: what was exported, by whom, when and how big. At most one is waiting or being made at a time.

:::::{dropdown} Schema and decisions

<!-- schema:SchoolExport:start -->
| Column | Type | Notes |
|---|---|---|
| `status` | text | max 16, choices: `STATUSES`, default `WAITING` |
| `kind` | text | max 16, choices: `KINDS`, default `COMPLETE` |
| `included` | JSON | default `list` |
| `by_operator` | true/false | default `False` |
| `requested_by` | link → | → `settings.AUTH_USER_MODEL`, on delete: `SET_NULL`, optional, reverse: `+` |
| `requested_at` | date + time | set on create |
| `started_at` | date + time | optional |
| `alive_at` | date + time | optional |
| `finished_at` | date + time | optional |
| `downloaded_at` | date + time | optional |
| `file_name` | text | max 200 |
| `size_bytes` | PositiveBigIntegerField | optional |
| `rows_done` | PositiveBigIntegerField | default `0` |
| `rows_expected` | PositiveBigIntegerField | optional |
| `rows` | PositiveBigIntegerField | optional |
| `problem` | text | max 200 |

**Table rules**

- `ordering = ['-requested_at', '-id']`
- `constraints = [models.UniqueConstraint(models.Value(1), condition=models.Q(status__in=['waiting', 'making']), name='one_school_export_under_way')]`
<!-- schema:SchoolExport:end -->

**Why it exists.** A big school's export reads every rep it ever recorded, which takes longer
than a page request may stay open, so the administrator's press only writes this row. It is how the
page follows the export, how any administrator can cancel it, and the school's own timeline of who
exported its data and when.

**Decisions.** The file is made by a process of its own (`manage.py make_export <id>`, at the lowest
priority), started by the web server when there is something to make: no memory is held the rest of
the time, and a gym box and an online school work alike. It waits while a Training Session is Live.
The file lives on the server's own disk for 24 hours, never in the database (it would double the
nightly copies) and never on a shared volume; a newer export replaces it. Rows done are saved every
two seconds; five quiet minutes (`alive_at`) means a restart killed it, and it is marked failed. The
newest 200 rows are kept, and none younger than two years is dropped. Exports are never part of an
export.


:::::

### `SensorClaimCode`

A one-time code given to a sensor, so the sensor can claim itself. An athlete gets one on their athlete page ("Add my sensor"), and the sensor becomes theirs. A coach can also make one for the school: the sensor then belongs to nobody, and any rack tablet can link it. Either way the sensor sends the code with its ID and gets its own sensor token back. Treated like a password. It works once, for 15 minutes; a newer code cancels the older one. Checked in services/sensor_claims.py; this table only records what happened.

:::::{dropdown} Schema and decisions

<!-- schema:SensorClaimCode:start -->
| Column | Type | Notes |
|---|---|---|
| `token_hash` | text | max 128 |
| `lookup` | text | **unique**, max 16 |
| `created_at` | date + time | — |
| `expires_at` | date + time | — |
| `used_at` | date + time | optional |
| `cancelled_at` | date + time | optional |
| `athlete` | link → | → `Athlete`, on delete: `CASCADE`, optional, reverse: `sensor_claim_codes` |
| `name` | text | max 40 |
| `sensor` | link → | → `Node`, on delete: `SET_NULL`, optional, reverse: `+` |
| `replaces` | link → | → `Node`, on delete: `SET_NULL`, optional, reverse: `+` |
<!-- schema:SensorClaimCode:end -->

**Why it exists.** Online, an athlete adds their own sensor without anyone's help. The
code is how the school knows the sensor that sends it belongs to that athlete (spec 14).

**Decisions.**
- A code, not the athlete's account password: the account password never passes
  through the sensor, and a code can only add a sensor, once.
- Built on the shared one-time rows (`OneTimeSecret`): only a hash is stored, every
  failure gives the same answer, and wrong codes are slowed down.
- 15 minutes: long enough to set a sensor up over USB, short enough that a code left
  on a screen is worthless.
- A sensor that already belongs to someone else is refused, and the code stays usable;
  a coach removes the sensor from its owner first.
- The sensor's token is not stored here or anywhere in the database. The broker keeps
  only a salted hash of it (its dynamic security file), and the claim reply is the only
  time the token itself exists outside the sensor.
- Rejected: the athlete's account password or its hash on the sensor; the coach
  typing sensor IDs on the roster (claiming does it).

:::::

### `RackWifi`

The rack Wi-Fi password the app last sent to be applied (spec 10 Phase 5). The base station hands the app its Wi-Fi password when it starts (AP_PASSWORD), but a change is applied by the host into its own config file, so the app's copy stays the old one until the next restart. So the app also keeps the password it last sent, sealed like the common login's (services/sealed.py), and Show and the "still the default" check read this first. Local only; one row at most.

:::::{dropdown} Schema and decisions

<!-- schema:RackWifi:start -->
| Column | Type | Notes |
|---|---|---|
| `one` | PositiveSmallIntegerField | **unique**, default `1` |
| `password_sealed` | long text | — |
| `changed_at` | date + time | set on save |

**Table rules**

- `constraints = [models.CheckConstraint(condition=models.Q(one=1), name='one_rack_wifi')]`
<!-- schema:RackWifi:end -->

**Why it exists.** Room Layout's Rack Wi-Fi card shows the password behind Show, and the
copy the base station passes in when it starts (`AP_PASSWORD`) is out of date after a change
until the next restart. This keeps the password the app last sent to be applied.

**Decisions.** Sealed, not hashed, because coaches must be able to read it back (the same
reason as the common login). One row at most. Rejected: reading the host's config file from
the container, which would mean giving the app access to the base station's network settings.

:::::

### `EmailCount`

How many emails were sent on one of the school's days (spec 13b): one row for the whole school (blank `address_hash`) and one per address. Kept here so every process shares the count and a restart doesn't reset it. An address is stored only as a one-way code, and its row is deleted by the first send of a later day. Used only by services/emails.py.

:::::{dropdown} Schema and decisions

<!-- schema:EmailCount:start -->
| Column | Type | Notes |
|---|---|---|
| `day` | date | — |
| `address_hash` | text | max 64 |
| `count` | whole number ≥ 0 | default `0` |

**Table rules**

- `constraints = [models.UniqueConstraint(fields=['day', 'address_hash'], name='one_email_count_per_day')]`
<!-- schema:EmailCount:end -->

**Why it exists.** A school may send 200 emails a day, and at most 5 to one address. The count
has to be shared by every web worker and survive a restart, so it can't live in memory.

**Decisions.** One row per day is locked and counted up before sending, so two sends at once can't
go over. A log of every email was rejected: it would keep who was emailed and when, which the
limits don't need. The day is the school's own day, from its subscription's time zone.

:::::

<!-- SCHEMA SECTION END -->

## The usage recorder (its own database)

**Not a school's tables.** These live in **`ea_usage`**, a database of its own in the shared Postgres, written only by the usage recorder (spec 21, `django/server_usage/models.py`) and read by `eactl load`, read-only. A school's app never loads them. Each school's own day counts come from `UsageDay` (above), the one table of a school the recorder may read. These tables are written by hand. A figure that couldn't be measured is empty (`NULL`), never a guess.

:::::{dropdown} The recorder's tables

| Table | One row is | The main things in it |
|---|---|---|
| `Sample` | One reading of one school, or of the whole server, every 5 minutes | When (rounded down to the minute), the school's short name (empty: the whole server), CPU in millicores, memory in bytes. One per time and school. **Thinned after 90 days** |
| `Daily` | One day for one school, or for the whole server. **Kept for good** | The day, the school's short name (empty: the server), how many samples it rests on (288 is a full day), CPU and memory busy hour (the highest average over any 60 minutes in a row; empty when no hour has at least 9 of its 12 samples) and average, database size, broker disk (**not measured: always empty**), the server's disk used and total, its cores and memory, the school's five counts for the day (athletes, sessions, sets, reps, coaches), whether those counts were read ("read", "not yet", "unreadable") and a note |

**Traffic and doors (spec 21 Phase 1).** All of these are empty when not measured.

- **A `Sample` also holds**, per school and for the whole server: the bytes the web side counted in and out since the last sample, and the same for the school's broker pod, plus the raw running totals those are worked out from (and the broker pod's id, so a restarted pod is told from a counter that merely went up). It also holds how many were connected at the programs, screens and sensors doors, and at all three together (`connections`): the highest in the 5 minutes since the last sample, from the door counter beside the broker. The web counters also keep Traefik's start time, so a restarted Traefik is told from a counter that merely went up (its bytes since the restart are counted; bytes before it that were never sampled are lost, not guessed). A school with more than one broker pod at that moment has empty broker figures. On the **server's** row the door figures add each school's busiest moment, so they are an **upper bound** (different schools' busiest moments may not coincide), `doors_answered` says how many schools gave a **complete** reading that sample (all three doors and "all" each a whole number). The server's **combined** peak (`connections`) adds **only complete readings**, so "N of M answered" describes exactly what was added; the per-door sums (screens, sensors, programs) add every valid door, partial readings too, so a per-door maximum can come from a different sample than the combined peak and the school count belongs to the combined peak and `doors_expected` how many schools were asked. The web side also keeps each Traefik series' own running totals (`web_series`: service, status code, method and protocol), and the bytes since the last sample are worked out series by series: a series that disappears counts nothing, a new one counts its whole value, so a vanishing series can't be mistaken for a counter that fell (an older row without series falls back to the sums).
- **A `Daily` also holds**: the day's web bytes in and out, the day's broker bytes in and out, how many samples that traffic rests on, the most connected at each door, and the most connected at all three doors together in one sample (the busiest moment), and on the server's row how many schools answered completely, of how many were asked, **at the sample where the day's peak happened** (`peak_doors_answered`, `peak_doors_expected`; tied samples take the one with the fewest answered). The month page picks the actual peak day first and takes that day's own coverage; a peak day recorded before coverage was kept shows "unknown", never another day's, plus the day's worst (`doors_answered_min`, `doors_expected_max`). The report says "the busiest moments of N of M schools that answered at that sample, added together (an upper bound for those schools)" and separately "on the day, at worst N of M answered".
- **Web and broker traffic are kept apart on purpose.** *Web* is pages and the API, counted by Traefik; Traefik counts **no** websocket bytes (measured: a websocket that echoed 1 MB showed 0), so live updates aren't in it. *Broker* is the broker pod's network, which does include live updates, but also the broker's traffic with the school's own programs inside the server. So the broker figure is an **upper bound** for live updates sent out. The report never adds the two into one figure without saying so.
- **The 15-minute rule.** Bytes since the last sample are counted only when the previous reading is within 15 minutes (15 minutes older counts). After a longer gap (the server or the recorder was off) those bytes are dropped, not put on the day the recorder came back, because they would land on the wrong day. A day's row says how many samples its traffic rests on.
- **Postgres connections are an approximate count, which may run high.** The recorder counts `pg_stat_activity` rows that have both a database (`datid`) and a login (`usesysid`): sessions of a login in a database. Postgres's own background processes (the checkpointer, the autovacuum launcher and so on) have neither and don't use `max_connections`, so counting them would overstate how close the server is to its limit. `backend_type = 'client backend'` can't be used: from Postgres 15 a login that isn't a superuser sees `backend_type` (and nearly every other column) as empty for *other* roles' sessions, so it would count only the recorder's own.
- **The connection count may include background workers.** The recorder's login can't tell a parallel query worker (or another background worker connected to a database) from a client session (for other logins only the process id, login, database and application name are visible). So a single reading can be high, and because how many of those run can change from month to month, a trend's date can move either way; the recorder does not correct the count. It also reads the server's `max_parallel_workers` setting beside it (`db_parallel_max` on the server's `Sample` and, as the day's latest reading, its `Daily` row), reported as the recorder's session reads it. It is a setting, not a bound on the workers in the count. The month page and the forecast say so in words.
- **Peaks are per door.** The day's peak for each door is the highest of that day's samples; the busiest moment is the highest combined reading the door counter reports for a sample (the three doors counted at the same moment), not the sum of three separate peaks.
- **Which day owns the bytes.** An interval's bytes belong to the day of the sample that *ends* it: a burst just before midnight, counted by the 00:00 sample, goes to the new day.
- **Which Traefik series belong to a school.** Only a series named `<namespace>-<service>-<port>@kubernetes`, where the namespace is exactly a school's and the service is one of the school's own (django, react, mosquitto); anything else counts only toward the server's total. A stalled door counter can't cost a sample: CPU, memory and traffic are saved first, and the doors are asked afterwards within one 60-second budget for all schools together. Each door read is a plain socket read that stops at its deadline whatever the other end does (at most 4096 bytes accepted, at most 8 readers at once, run as daemon threads so a stuck one can't hold the command open). Traefik's metrics text is read up to 50 MB; a longer one is refused (the web columns stay empty that run) rather than read cut off.

**Two kinds of day.** A `Daily` row's day is a day in the server's time zone (Chicago); the counts copied into it are from the school's own `UsageDay`, whose day is the school's own time zone. For a school in another US zone the two are a few hours apart: the counts and the CPU figures of a row cover nearly, not exactly, the same hours.

**Why it exists.** The busiest hour decides what size of server the schools need, and history can't be collected afterwards. Nothing in it holds a name or a person: a school is its short name and its counts are five numbers a day.

**Decisions.** The school writes its own counts and the recorder may read only that table, so nothing else of a school is readable or countable by it (record 023 #1).

:::::
