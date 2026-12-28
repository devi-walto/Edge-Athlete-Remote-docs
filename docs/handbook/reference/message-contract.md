# Message contract

:::{note}
The authority on what every message looks like. For *why* the system is shaped this way (why the server ignores rep messages, why topics are keyed to the sensor and not the rack), see {doc}`../../journal/core/real-time`. For every route's permission, see {doc}`api`.
:::

What every REST route takes and returns: the bodies the screens send and get back. If you're building a screen or an endpoint, build to the shapes here. **Live messages are on their own page:** {doc}`mqtt-topics`, with what starts each one and who hears it.

**Everything is collapsed.** Find the route you need and open it.

**Who may call a route** isn't on this page: it's in {doc}`api`, which is generated from the code, so it can't drift.

## Rules for every body

- **Everything is JSON.**
- **All topics live under `edgeathlete/`.** Never `rack/{n}/...`.
- **Timestamps are ISO 8601 in UTC**, e.g. `"2026-07-07T07:23:55Z"`. Django and
  JavaScript both parse this natively — don't send epoch numbers.
- **An athlete is always an object: `{ "id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "" }`** — never a
  bare id or a bare name. You get the stable id (to relate to the database) and
  the display name (to render immediately) in one shot.

---

## 1. The rack screen and running a day

Not MQTT, but the same data contract, so they live here too.

:::::{dropdown} `GET /api/sessions/active/` — the rack tablet's one startup fetch
```json5
{
  "session_id": 1,
  "label": "Lower + Push",
  "group_names": ["Varsity Football"],   // the groups in the room, and the session's day:
  "date": "2026-12-10",                  // each on its own, never inside the name
  "roster": [
    { "athlete_id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "", "has_data": true,
      "maxes":   { "1": 315.0 },    // { exercise_id: current reference max (lbs) }
      "targets": { "1": 225.0 } }   // { exercise_id: resolved target weight (lbs) }
  ],
  "session_exercises": [
    { "exercise_id": 1, "name": "Back Squat", "target_sets": 5, "target_reps": 3,
      "velocity_zone_min": 0.5, "velocity_zone_max": 0.8 }
  ]
}
```
- **Fetched ONCE** when the rack screen takes control of its rack, never polled — it drives the whole session.
  What the rack *does* poll is lighter: while the check-in screen shows names, it asks
  `GET /api/sessions/active/check-in-list/` (names, status, rack, `has_data`; no plans,
  maxes or targets) and its hot list every 5 s. An athlete's own rack online asks
  `GET /api/sessions/active/id/` every 10 s to notice the session ended. (Until spec
  15b the check-in screen polled this whole route every 5 s.)
- `exercise_id` is the **Exercise catalog id** (Program, Set, and reference maxes all
  link to that catalog); `maxes` and `targets` are keyed by it.
- **`targets` are pounds, worked out by the server.** A plan stores a percent; the server
  multiplies it by the athlete's reference max (`services/plan_resolution.py`). The tablet
  only reads the answer.
- `has_data` = the athlete has ≥1 completed `Set` in THIS session (drives `is_makeup`).
- An exercise the athlete has no reference max for simply has **no key** in `maxes` —
  that's the "no max on file" case, and there's no target for it either.
- **No active session →** `{ "session_id": null, "label": null, "roster": [], "session_exercises": [] }`.

:::::

:::::{dropdown} `GET /api/sessions/active/athlete/{athlete_id}/progress/` — the rack's athlete day-view
```json5
{
  "session_id": 1,
  "athlete": { "id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "" },
  "current_exercise_id": 1,          // SUGGESTED current = first movement not yet complete
  "movements": [
    { "exercise_id": 1, "name": "Back Squat",
      "barbell": true,               // lifted on a barbell (Exercise.barbell, kept by us): the plate loader shows only for these
      "planned_sets": 5, "target_reps": 3,
      "target_weight_lbs": 225.0,    // the PRESCRIPTION: the plan's percent of their max (never changes here)
      "last_weight_lbs": 230.0,      // actual load of the newest non-false set THIS session (null if none) — the next-set default
      "velocity_zone_min": 0.5, "velocity_zone_max": 0.8,
      "completed_sets": 2, "false_sets": 0,
      "next_set_number": 3,          // completed (non-false) sets + 1 — authoritative set_number at set-create
      "status": "in_progress",       // not_started | in_progress | complete
      "count_from": null, "count_to": null,   // spec 14 Phase 8: the first and last rep that count, by the plan's numbers (null = all)
      "each_side": false,            // spec 11 Phase 10: done one side at a time inside one set; target_reps are per side (2 x target_reps a set)
      "warmup_sets": 2, "warmup_reps": 5, "warmup_percent": 50.0,   // the movement's warm-up (null = none)
      "warmup_weight_lbs": 115.0,    // warmup_percent of this athlete's max, like target_weight_lbs
      "completed_warmup_sets": 2,
      "next_is_warmup": false }      // true: the set to start is a warm-up (next_set_number = its own number)
  ]
}
```
- Fetched when an athlete **checks in** at a rack and again after each of their sets completes. **Worked out per request** from the plan their Training Group is on + their completed `Set` rows this session.
- **`target_weight_lbs` vs `last_weight_lbs` (the weight seam):** `target_weight_lbs` is the coach's prescription, untouched by the tablet. `last_weight_lbs` is what the athlete ACTUALLY last lifted this session (newest non-false `Set.weight_lbs`, `null` before their first set). The tablet defaults the next set's load to `last_weight_lbs ?? target_weight_lbs`, so an on-the-fly weight change carries forward across sets, reloads, and rack moves **within the session** — while the prescription stays clean. **TrainingSession-scoped:** a prior session's loads are never read, so each session starts at target. (A local, unsaved numpad edit takes precedence over both until the set is created.)
- **`movements` order** is the order the coach put them in on that day of the plan. The tablet may float an *in-progress* movement to the top of its own list only.
- **`next_set_number` is the source of truth for `set_number`** on `POST /api/sets/` — NOT a client counter, so numbering stays correct across rack moves + supersets.
- **`completed_sets`** counts non-false `Set` rows for that athlete/exercise this session; **`false_sets`** counts false ones. `status` = `complete` once `completed_sets >= planned_sets`.
- **`current_exercise_id`** is a suggestion only; the athlete may pick any movement.
- **Warm-ups (spec 14 Phase 8).** While a movement's warm-ups aren't done and no working set is,
  `next_is_warmup` is true, `next_set_number` is the warm-up's own number (1, 2…), and the rack starts the
  set with `"is_warmup": true` at `warmup_weight_lbs`. Warm-ups never count in `completed_sets` and never
  move `last_weight_lbs`; the first working set after them is set 1. Added fields, nothing renamed.
- **No active session →** `{ "session_id": null, "athlete": {…}, "current_exercise_id": null, "movements": [] }`. **Athlete not in the session roster →** `404`.

:::::

:::::{dropdown} `GET /api/sessions/active/status/` — room state: every athlete's live status
Each session athlete's current status + when it started, so the rack's rest/check-in cards can show a ticking timer + status label, and a coach tablet can reuse the same data. **Derived** from `Set` + `RackCheckIn`; no new tables.
```json5
{
  "session_id": 1,
  "athletes": [
    { "athlete_id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "", "status": "lifting",
      "since": "2026-07-07T07:35:00Z", "rack_number": 1 }
    // status ∈ lifting | resting | ready | not_started
  ]
}
```
- **`status`** (first match wins): `lifting` = a set is in progress → `since` = when it started; `resting` = their most recent set ended **within the last ~20 min** (actively between sets) → `since` = when it ended; `ready` = checked in, no set (or rested past the window) → `since` = check-in time; `not_started` = no activity → `since` = `null`.
- **The tablet turns `since` into a live timer** (ticks locally every second; the endpoint is polled, not the clock).
- `rack_number` = the athlete's newest check-in rack (or `null`). No active session → `{ "session_id": null, "athletes": [] }`.

:::::

:::::{dropdown} Racks that make themselves: `racks/mine/`, `racks/{rack_number}/name|clear|remove|sensor/`
:name: mc-rack-remove

A rack is made by its own tablet, not handed out by a coach (spec 10). Both versions use the
same routes. At a gym the tablet says which device it is in the `X-Rack-Device-ID` header;
online it is signed in with the school's common login and its device comes from that.

- **`GET /api/racks/mine/`**: this device's rack, or none yet with the name it would be given.
- **`POST /api/racks/mine/`** `{ "name" }`: make this device's rack (the next free number, that
  name or the suggested one). A device that already has a rack gets it back unchanged.
- **`DELETE /api/racks/mine/`**: this device gives its rack up (the gym's *This is a Coach
  Tablet*). Refused while a set is open there.
- **`PATCH /api/racks/{n}/name/`** `{ "name" }`: rename (a coach, or the rack's own tablet).
  `1` to `40` characters; `404` if no tablet made that rack.
- **`GET /api/racks/`** (a coach): Room Layout's cards: tablet online, sensor, who is there,
  status, and the device to sign out.
- **`POST /api/racks/{n}/clear/`** (a coach): a stuck rack keeps its name, tablet and sensor and
  goes back to ready; a set in progress ends as a **false set**. Returns
  `{ "rack_number": 1, "cleared": true }`.
- **`POST /api/racks/{n}/remove/`** (a coach): the tablet is gone. The rack leaves the list, its
  sensor is freed and a set in progress ends as a false set. Returns
  `{ "rack_number": 1, "removed": true }`.
- **`DELETE /api/racks/{n}/sensor/`** (a coach): take the sensor off the rack. Refused with
  `409 set_in_progress` while a set is open there.

:::::

:::::{dropdown} `POST /api/racks/{rack_number}/checkin/` — record an athlete signing in at a rack
Body: `{ "athlete": 4 }`. Writes an append-only `RackCheckIn`, making THIS rack the athlete's current one for the session (newest-wins). Returns `201`:
```json5
{ "session_id": 1, "athlete": { "id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "" }, "rack_number": 3 }
```
- No active session → `400`. Unknown athlete, or athlete not on the session roster → `404`.
- Called when an athlete taps in on the rack's check-in screen or their wristband is recognised. This is the ONE thing that "moves" an athlete to a rack.

:::::

:::::{dropdown} `GET /api/racks/{rack_number}/checkins/` — the rack's hot list
The athletes this rack currently "owns" — those whose NEWEST `RackCheckIn` this session is this rack. Surfaced first on the check-in screen for fast re-pick; the full roster (from `/api/sessions/active/`) stays reachable below it.
```json5
{ "session_id": 1, "rack_number": 3, "athletes": [ { "athlete_id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "" } ] }
```
- **Derived** from `RackCheckIn` (newest-wins per athlete); session-scoped; nothing new stored. Polled (~5s) alongside the roster while the check-in screen is up.
- No active session → `{ "session_id": null, "rack_number": 3, "athletes": [] }`.

:::::

:::::{dropdown} `POST /api/racks/{rack_number}/nfc-tap/` — consume a wristband tap

The controlling rack browser polls with the four controller headers while its
check-in list is visible. Two body shapes:

- `{}` — the rack's reader agent is attached to the same host as Django; Django
  consumes from the private Unix-socket NFC Agent.
- `{ "tag_id": "044DF23A1F1D91" }` — the rack screen read the tap from ITS OWN
  local reader (loopback HTTP on the laptop, see below) and forwarded the raw
  tag for server-side resolution. This is the per-rack-laptop deployment.

Responses contain no tag ID except where the client supplied it in the request:

```json5
{ "status": "none" }
{ "status": "recognized", "athlete": { "athlete_id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "" } }
{ "status": "unknown" }
{ "status": "unavailable" }
```

- Django validates the rack controller before consuming from the private host NFC
  Agent, then resolves the tag against the active session roster.
- Unknown and off-roster tags are intentionally indistinguishable.
- The browser passes a recognized athlete into the existing fenced check-in call;
  this endpoint does not create a `RackCheckIn` itself.
- Raw tag IDs never enter browser responses, URLs, MQTT, or normal logs.

**Per-rack-laptop NFC reader:** in the per-laptop deployment the reader agent
(`ccid_rack_agent.py`) also serves a loopback HTTP endpoint
`GET http://localhost:8766/v1/taps/consume` (CORS-gated to `basestation` /
`192.168.4.1` / localhost origins). The rack screen polls it and forwards the
`tag_id` in the body above. The Unix socket remains for a reader attached to the
base station.

:::::

:::::{dropdown} `POST /api/sets/` — start a set (create)
:name: mc-set-create
Called when a set STARTS. The server returns the created `Set` incl. its `id`, kept for the complete POST at set end.
```json5
{
  "session": 1,          // session_id from GET /api/sessions/active/
  "athlete": 4,          // the checked-in lifter's athlete_id
  "exercise": 1,         // catalog exercise id (the selected movement)
  "set_number": 3,       // = next_set_number from the athlete's progress — NOT a client counter
  "weight_lbs": 230.0,   // the ACTUAL load (last_weight_lbs / target, or a numpad edit) — NOT the prescription
  "is_makeup": true,     // = the athlete's has_data (already has a set this session)
  "node": 2,             // OPTIONAL: the Node's INTEGER pk (not node_id) — links the set to its sensor
  "rack_number": 3       // REQUIRED when node is present; rejects stale assignment
}
```
- `weight_lbs` and `is_makeup` are set HERE (at create), not at complete.
- `node` may be left out: the rack has no sensor, and the reps are typed in by hand at the end.
- A sensor-backed start with no `rack_number` returns `400`; a node no longer
  assigned to that rack returns `409 node_assignment_changed` and creates no set.

:::::

:::::{dropdown} Linking a sensor to a rack: `racks/{rack_number}/sensors|pairing/`
A sensor is linked by **one rep**, not by typing its ID (the old `node-assignment` route is
gone). Either the rack's own tablet (*Set up this rack*) or a coach (Room Layout) can do it.

- **`GET /api/racks/{n}/sensors/`**: the sensors this rack may take (its own, free ones, and a
  quiet tablet's with no set open), and the pairing in progress, if any.
- **`POST /api/racks/{n}/pairing/`** `{ "node_id" }`: start the 60-second wait for one rep from
  that sensor (`201`, with the pairing). **`DELETE`** cancels it (`204`, nothing linked).
- **`POST /api/racks/{n}/pairing/confirm/`** `{ "node_id" }`: the rep came; links the sensor to
  the rack if that pairing is still running.

Refusals are `{ "code", "detail" }` with a stable code. On a **local** install the first
pulse from a sensor the base station does not know makes its row (no owner, no rack, named
by its ID until a coach names it); online a sensor exists only by claiming itself.

:::::

:::::{dropdown} Rack controller capability and mirrored state
:name: mc-rack-controller

The browser generates `controller_token` as exactly 32 random bytes encoded as
canonical unpadded base64url (43 characters). Django stores only its SHA-256
digest. A claim is an exact body with no extra fields:

```json5
// POST /api/racks/3/controller/acquire/
{ "device_id": "rack-screen-id", "client_instance_id": "tab-scoped-id",
  "controller_token": "43-character-canonical-base64url-token" }
```

Two optional booleans may be added, both a deliberate tap and never automatic:
`"recover": true` (take back a rack whose set was left open, ending that set as a false set)
and `"take_over": true` (Use this tab, spec 11 Phase 7: the rack's own device takes its rack
from another of its tabs that still holds the lease; an open set carries on).

The claiming screen must be the one that set rack 3 up (its device) and rack 3 must have
an active, non-simulated node. The 45-second lease is measured against `server_time`; a controlling screen checks in every 10 s.
The same holder and token may retry idempotently. Another holder receives
`409 rack_controller_busy`; when that holder is another tab of the claiming device, the
conflict adds `"held_by_this_device": true`, and a claim with `"take_over": true` then
succeeds with the next `controller_epoch`. A fenced-out tab's `rack_controller_stale`
carries the same field while a tab of its device holds the rack. After expiry, a quiet rack advances to the next
`controller_epoch`; an open set can only be reclaimed by the same screen,
instance, and token and otherwise returns `409 rack_recovery_required`.

All later controller calls send these headers:

```text
X-Rack-Device-ID: rack-screen-id
X-Client-Instance-ID: tab-scoped-id
X-Controller-Token: 43-character-canonical-base64url-token
X-Controller-Epoch: 7
```

`POST .../controller/heartbeat/` has an empty JSON body and extends the lease;
it creates no `MonitoringEvent`. `POST .../controller/release/` takes exactly
`{ "expected_state_version": 12, "command_id": "uuid" }` and refuses release
during an open set. Accepted release retries return the original response.

`GET /api/racks/{rack_number}/state/` is open for observer reconciliation.
Its snapshot contains rack number, controller-active flag, epoch, lease expiry,
state version, phase and phase start, selected athlete/exercise, the owner athlete
(on an online athlete's own rack, spec 04; null on a gym rack), current set id,
rep count, latest mean/peak/color, update time, and server time. It also carries
`counted_rep_count` (how many of the set's reps count so far; `rep_count` stays how many were heard),
`latest_counts` (whether the newest rep counts; null before the first rep) and
`latest_count_reason` (`past_plan` or `too_slow` when it doesn't, else null); added, nothing renamed.
Spec 14 Phase 8 adds `lifted_rep_count`, the rack's big number: reps that took a place in the plan so far,
counted or not (`before_counted`, `after_counted`, `warmup`), never a too-slow one or one past the plan;
equal to `counted_rep_count` when every rep counts. `latest_count_reason` may also be `before_counted`,
`after_counted` or `warmup`. It never contains
the token, digest, screen identity, or client instance identity.

`PATCH` on the same URL requires the four headers plus `command_id` and
`expected_state_version`. It accepts a validated subset of `phase`,
`selected_athlete`, `selected_exercise`, `rep_count`, `latest_mean_velocity`,
`latest_peak_velocity`, and `latest_color`. Phases are `idle`, `countdown`,
`active`, `summary`, `rest`, and `recovery_required`; invalid transitions are
rejected. Accepted commands increment `state_version` and are durably idempotent.
Commands that normalize to the current snapshot return `409 rack_state_unchanged`
without changing the version or creating an event or receipt.
Only privacy-safe room invalidations cross MQTT; observers refetch this snapshot.

Stable conflicts include `rack_controller_busy`, `rack_controller_required`,
`rack_controller_stale`, `rack_state_changed`, `duplicate_checkin`,
`open_set_exists`, and `rack_recovery_required`. A conflict that depends on current
state returns its latest `state_version` and snapshot without the controller token.

Controller-fenced check-in, sensor-backed set start, and controlled set completion
also require the four headers plus UUID `command_id` and integer
`expected_state_version` in their existing bodies. Their successful response shapes
do not change. A repeated semantic check-in returns `duplicate_checkin`; a second
open set for either the rack or athlete returns `open_set_exists`. Node-less sets,
including coach adjustment rows, keep their prior behavior.

Accepted receipt-backed commands are limited to 10 per rack in a rolling second;
the next new command returns `429 rack_command_rate_limited` with
`retry_after_seconds: 1`. Retrying an existing `command_id` is checked before the
limit and returns its stored result. Receipts remain retryable for one hour and
older rows are pruned opportunistically when a new command arrives. The same
`command_id` after one hour is expired before lookup and cannot return its old result.

:::::

:::::{dropdown} `POST /api/sets/{id}/complete/` — the batch set-complete body
:name: mc-set-complete
```json5
// POST /api/sets/{id}/complete/
{
  "reps_completed": 5,
  "avg_velocity": 0.70,
  "peak_velocity": 0.91,
  "is_false_set": false,
  "reps": [
    { "rep_number": 1, "mean_velocity": 0.70, "peak_velocity": 0.88,
      "duration_ms": 640, "timestamp": "2026-07-07T07:23:55Z", "velocity_color": "green" }
    // ... one object per rep
  ]
}
```
- **Weight is not normally in this body.** The load (`weight_lbs`) is set when the set is
  *created* (`POST /api/sets/`), not when it completes. The one exception is a set saved by hand
  (below), which may send `weight_lbs` (a number ≥ 0 or null) as typed on the form.
- This is the **only** way `Rep` rows are ever created.
- **Which reps count (spec 11).** Every rep sent is saved, each with `counts` (boolean) and
  `count_reason` (`too_slow`, `past_plan`, or from spec 14 Phase 8 `before_counted`, `after_counted`
  and `warmup`, and from spec 11 Phase 11 `removed`; empty when it counts). `reps_completed`, `avg_velocity`
  and `peak_velocity` on the saved set come from the counted reps, not from the body. A body with no
  `reps` keeps its own numbers. The response carries `reps`: `[{ rep_number, mean_velocity,
  velocity_color, counts, count_reason }]` (`count_reason` null when it counts).
- **Each side (spec 11 Phase 10).** On a movement done each side the body may carry
  `first_side` (`right` or `left`): which side the athlete lifted first, flipped on the rack until End
  Set. Saved as sent (`right` when left out); saved empty on any other movement. The set's 2 × reps
  places run: the reps before the counted ones, the counted ones (first half one side), then the ones
  after. The response's set carries `first_side`.
- **Adjusted before End Set (spec 11 Phase 11).** The body may carry `frame_from`, `frame_to`
  (the counting frame's first and last rep number) and `removed_rep` (one rep number, or null). The
  frame counts the plan's number of reps and never more; reps outside it are `before_counted` /
  `after_counted` (`past_plan` past the plan), the removed one `removed`. A frame that can't be is
  `400 {"code": "invalid_adjustment"}` and nothing is saved. The response's set carries `adjusted`
  (true when the frame differs from the plan's own).
- **Saved by hand (spec 11 Phase 8).** When nothing was measured, the rack sends the typed
  `reps_completed` (and `weight_lbs`) with no `reps` and no speeds. The set saves with no velocities;
  it counts in sets and reps done and is never a record. `POST /api/sets/` from a rack with no sensor
  is allowed for the same reason; a rack whose linked sensor can't be used is still refused.
- **`is_makeup` isn't in this body either.** Like `weight_lbs`, it's set at set
  *creation* (`POST /api/sets/`) based on whether the selected
  athlete already has data for the session — it just rides along on the `Set`
  row from that point on. Nothing about the batch-complete shape above changes
  for a makeup set.

:::::

:::::{dropdown} `GET /api/room-state/` — the live room picture (`?details=true` adds the coach's detail)
:name: mc-room-state

The coach dashboard and the gym wall screen both read this. **One route serves
both**, switched by a query flag — they were two routes on the branch this merged
from, backed by the same function one boolean apart:

| Call | Who | Gets |
|---|---|---|
| `GET /api/room-state/` | the wall display (open — nobody logs into a wall screen); online also an athlete on the running session, on their phone (spec 11 Phase 6; read only, never another athlete) | names + numbers only |
| `GET /api/room-state/?details=true` | the coach tablet (**401 without a coach login**) | adds database ids, the participant roster, and node health |

Everything here is **derived per request** — there is no room-state table. Rack
occupancy comes from the newest `RackCheckIn` per athlete; status/colour/leaderboard
come from that athlete's `Set`/`Rep` rows. Nobody assigns an athlete to a rack in
advance, so there is nothing to store.

```json5
{
  "schema_version": 1,
  "revision": 12,                    // newest MonitoringEvent id — compare against
                                     // the MQTT invalidation to know if you're stale
  "generated_at": "2026-07-25T06:10:53Z",
  "session": { "id": 3, "label": "Lower + Push", "started_at": "…",
               "coaches": [{ "id": 7, "name": "Maria Reyes", "role": "head" }] },
                                     // `id` and `coaches` only with ?details=true; null if no live session.
                                     // `coaches` (spec 17): who runs the room, from the groups of the root's
                                     // and every joined session's programs (or their athletes' groups),
                                     // head first, each coach once; [] when none of them has a coach
  "summary": {
    "participant_count": 4,
    "athletes_with_sets": 2,
    "completed_sets": 2,
    "completed_reps": 4,
    "room_avg_velocity": 0.68,
    "active_racks": 1                // racks with somebody checked in right now
  },
  "racks": [{
    "rack_number": 1,
    "status": "complete",            // idle | active | complete | false set
                                     //   ^ set LIFECYCLE, not a velocity judgement
    "status_color": "green",         // green | yellow | red | neutral
                                     //   ^ velocity zone of the LAST rep (different concept)
    "athlete": { "id": 1, "first_name": "Jordan", "last_name": "Lee", "nickname": "" },   // null when nobody is checked in
    "latest_set": {                                  // null when they haven't lifted yet
      "id": 11, "exercise": "Back Squat", "set_number": 1, "weight_lbs": 205.0,
      "reps_completed": 2, "avg_velocity": 0.68, "peak_velocity": 0.82,
      "is_false_set": false,
      "target_zone": { "velocity_min": 0.5, "velocity_max": 0.8 },
      "reps": [{ "rep_number": 1, "mean_velocity": 0.7, "peak_velocity": 0.9,
                 "velocity_color": "green",
                 "counts": true, "count_reason": null }]   // every rep; a rep that doesn't count says
                                                           // "past_plan" or "too_slow" (spec 11)
    },
    "node": { "node_id": "rack_1", "battery_level": null,
              "signal_strength": null, "is_stale": true }   // ?details=true only
  }],
  "movement": {                      // what the room as a whole is working on:
    "id": 1,                         // the most common current movement. null if
    "name": "Back Squat",            // nobody is lifting. `id` = details only.
    "velocity_min": 0.5, "velocity_max": 0.8,
    "participant_count": 1
  },
  "leaderboard": [{ "rank": 1, "athlete": { "id": 1, "first_name": "Jordan", "last_name": "Lee", "nickname": "" },
                    "best_avg_velocity": 0.68 }],   // fastest on `movement`, capped at 20
  "insights": [{ "type": "fastest_set_average", "label": "Fastest set average",
                 "athlete_name": "Jordan Lee", "value": 0.68, "unit": "m/s" }],
                                     // also: highest_peak_velocity, heaviest_weight (unit "lb"),
                                     // most_completed_reps; the last two carry "typed": true when a
                                     // set typed in by hand made the number
  "truncated": { "racks": false, "leaderboard": false },   // hit a display cap
  "participants": [{ "id": 3, "name": "Alex Kim" }]        // ?details=true only
}
```

`live.rep_count` is the reps that count so far (`counted_rep_count`), not every rep heard. A set saved
by hand has no `avg_velocity`: it is left out of `leaderboard` and the speed insights, but it counts for
`heaviest_weight` and `most_completed_reps`, which then say `typed: true` (`services/measured_sets.py`).

**No live session is not an error.** `session` is `null`, counts are `0`, lists are
empty, HTTP is still 200 — the wall has to render something before the day starts.

:::::

:::::{dropdown} `PATCH /api/sessions/{id}/` — end a training day

**There is no `sessions/{id}/end/` route.** Ending a session IS this PATCH — it
already meant "set the end time", so a second route would be two ways to do one
thing. Sending `{}` (no `ended_at`) is the shorthand for "end it now".

Ending a day atomically: freezes an immutable `DailyReport`, recalculates every
athlete's reference max from what they actually lifted, and announces the change.
**Idempotent** — ending an already-ended day returns the existing report rather
than writing a second one.

```json5
// PATCH /api/sessions/3/   body: {}
{
  "id": 3, "label": "Lower + Push",
  "ended_at": "2026-07-25T06:24:28Z",
  "daily_report": { "id": 1, "generated_at": "2026-07-25T06:24:28Z" },
  "ended": {
    "id": 3, "label": "Lower + Push",
    "ended_at": "2026-07-25T06:24:28Z",
    "report_generated": true,
    "still_open": null        // or { id, label } if another session is still open
  }
}
```

`ended` exists so the UI can confirm **in words** which session ended. The panel once
redrew looking identical, so the button appeared to do nothing while working every time.

:::::

:::::{dropdown} `POST /api/training-programs/{id}/promote/` — turn a program into a block

For a plan a coach tuned until it beat the template it came from, or wrote from
scratch for one group and now wants to run again. Returns the new `TrainingBlock`
(`201`).

Body: `{ "name": "Fall Strength v2" }` — optional, defaults to the program's name.

> ⚠️ **This COPIES the days and prescription rows up into the new block.** It is
> not a matter of pointing `training_block` at a fresh row — that records
> provenance and copies nothing, so the block would come out with **zero days**
> and deploying it would hand a group an empty plan. That false description lived
> in this codebase for weeks; the tests now fail if anyone reimplements it.

- The source program is unchanged, except `training_block` now names the block it
  is a deployment of.
- `cadence_days_of_week` and `duration_weeks` are carried over from the program's
  original block when it had one, so the promoted block still **schedules**.
  Categories are not copied — filing is a decision about the new block.
- A program with **no days** is a `400`, not an empty block.
- Promoting twice makes two independent blocks; each is a snapshot of the program
  at that moment.

**Accepted loss:** if the program came from another block, that link is
overwritten. The FK's job is to answer "what is this a copy of", and after
promotion the honest answer is the new block.

:::::

:::::{dropdown} `GET /api/scheduled-sessions/` — the calendar

A **slot** is a plan: "this program's Day 2, on the 14th". Slots are made when a coach
schedules a Training Program: the training weekdays and the number of weeks decide the dates.
After that they only move when a coach moves one.

```json5
{ "id": 25, "date": "2026-08-05",
  "training_program": 3, "program_name": "Varsity — Base Strength",
  "training_group": 2, "group_name": "Varsity",
  "training_program_workout": 7, "workout_name": "Day 1 — Lower + Push",
  "workout_position": 1,
  "session": null,              // null = planned, nobody has created this day
  "session_label": null,        // the name: typed on the Calendar entry, or the session's own
  "session_started_at": null, "session_ended_at": null,
  "report": null,               // the finished session's report id
  "group_names": ["Varsity"],   // every group on that session, or the slot's own
  "created_at": "..." }
```

`session` is the field a screen reads to tell a Planned day from one that is set up.

| Param | Effect |
|---|---|
| `?training_program={id}` | one program's calendar |
| `?training_group={id}` | one group's |
| `?from=YYYY-MM-DD&to=YYYY-MM-DD` | a date window — a month view should not pull every slot ever deployed |
| `?unrun=true` | only slots with no session yet |
| `?coach=me` / `?coach={id}` | only slots of that coach's groups' programs (the coach lens, §2) |
| `?set_up=true` | only slots set up and not started, whatever their date: what SESSION offers to start |

> **No POST.** Slots come from scheduling a program. A calendar you can hand-append
> to drifts from the plan that produced it, and "where did this extra Tuesday
> come from" is not a question worth creating.

:::::

:::::{dropdown} `GET|PATCH /api/scheduled-sessions/{id}/` — move or rename a day

Two fields can change: `date` and `label` (the entry's name). Moving a slot is one date
write and regenerates nothing. Slots set up together for one session move together. Which day
runs in a slot is decided when the schedule is generated.

Moving onto a date that program already trains on is a **409** naming the clash —
one slot per program per day is a database constraint, so it would otherwise
surface as a 500.

A slot whose session already exists can still be moved. The coach is correcting
the calendar; the session keeps its own real start time. The plan and the record
are separate things.

:::::

:::::{dropdown} `POST|DELETE /api/scheduled-sessions/{id}/session/` — set a planned day up, or undo it

Creates the session, sets its roster from the group's current members, and writes
the `SessionParticipation` row that points the group at the day this slot runs.
Both fields are optional:

- `{"groups": [2, 5]}`: the groups that will be in the room together. Each one's program day on
  that date joins the same session. Left out, the session is for this slot's group alone.
- `{"label": "..."}`: its name. Left out, it's named after the workout: no date, day number
  or groups in it.

`DELETE` undoes a setup that hasn't started, and the day goes back to Planned.

> ⚠️ **CREATE IS NOT START.** The session comes back with `started_at: null`. It
> holds no racks and captures no check-ins until someone starts it — that is the
> whole point: a coach can set Thursday up on Tuesday. Several future days can be
> prepared at once and none of them conflict.

Idempotent — a slot that already has a session returns it (`200`) rather than
making a second one. Two taps on a calendar must not produce two Thursdays.

:::::

:::::{dropdown} `POST /api/sessions/{id}/start/` — start a prepared day

> **Why a route and not a PATCH:** `PATCH /api/sessions/{id}/` with an empty body
> already means "END the day now". Start and end are opposites, and one call's
> meaning should not rest on subtle differences in the body. Ending stays the
> PATCH; starting is this.

- Refuses (**409**) while another session is running, naming it, unless the coach chose to join it:
  `{"join": 12}`, the running session's id. Then this one starts too, on the same racks and live
  room, and keeps its own plan, roster and report.
- Already started → **200**, unchanged. The caller wanted it running.
- Already ended → **409**. Its report is frozen; reopening would make that a lie.

:::::

:::::{dropdown} `GET /api/sessions/` — every Training Session, with its state

Coaches only. Live first, then Ready, then finished (newest first), 30 a page (`?page=`).
`?state=ready|live|complete` and `?coach=me|{id}` narrow it (anything else is a `400`).

```json5
{ "count": 41, "next": "…?page=2", "previous": null,
  "results": [ { "id": 12, "label": "Morning Lift", "kind": "planned", "state": "ready",
                 "date": "2026-12-27",       // its Calendar day; null for a Quick Training Session
                 "started_at": null, "ended_at": null, "joined_to": null,
                 "assigned": true, "coaches": [] } ] }         // the coach lens, below
```

A finished session's numbers are on `GET /api/reports/`.

:::::

:::::{dropdown} `POST /api/sessions/` — start a training day

Body: `{ "label": "Monday — Upper", "athletes": [4, 7, 9] }`. **`athletes` is
required and must not be empty** — a training day with nobody in it is refused.

> ⚠️ **ONE ROOM AT A TIME.** Starting one this way while another is open is a **409** naming
> the one already open, so the caller can offer "end that one first":
>
> ```json5
> { "error": "a training day is already open",
>   "open_session": { "id": 3, "label": "Monday", "started_at": "..." },
>   "detail": "End 'Monday' before starting another day." }
> ```
>
> There is **no `force` override**, because the racks follow the running session. A session
> planned on the Calendar can overlap the running one by joining it (`…/start/`, above).

**Still open by design:** what should happen to a day left open overnight.
Auto-closing writes an immutable `DailyReport` with nobody watching, so it is not
obviously safer than requiring a human to end it.

:::::

:::::{dropdown} `GET /api/analytics/athlete/{id}/` — one athlete's performance context

Answers both of a coach's questions about a person in one call: **how are they
doing** (`summary`, `exercise_summaries`) and **what did they actually do**
(`sets`, each with its reps). One request rather than three, because the athlete
and history tabs sit side by side and a coach flips between them.

`404` for an unknown athlete id.

```json5
{
  "athlete_id": 4,                    // kept for older callers; prefer `athlete`
  "athlete": { "id": 4, "first_name": "Jordan", "last_name": "Lee", "nickname": "", "created_at": "..." },

  // Aggregated across ALL history — see the truncation note below.
  "summary": {
    "completed_sets": 128, "completed_reps": 384,
    "best_average": 0.82,             // null until they have lifted, never 0.0
    "highest_peak": 1.04,
    "heaviest_weight": 315.0,
    "heaviest_weight_typed": false    // true when a set typed in by hand is the heaviest
  },

  // Most-trained movement first; name breaks ties so the order is stable.
  "exercise_summaries": [
    { "exercise": "Back Squat", "completed_sets": 64, "completed_reps": 192,
      "best_average": 0.78, "heaviest_weight": 315.0, "heaviest_weight_typed": false }
  ],

  "sets": [                           // newest first, 50 most recent
    { "id": 901, "set_number": 3, "exercise": "Back Squat",
      "weight_lbs": 255.0, "reps_completed": 3,
      "avg_velocity": 0.71, "peak_velocity": 0.88,
      "ended_at": "...",
      "rack_number": 2,               // from the set's NODE — `Set` has no rack
      "session": { "id": 12, "label": "Lower + Push" },
      "reps": [ { "rep_number": 1, "mean_velocity": 0.75,
                  "peak_velocity": 0.9, "duration_ms": 700 } ],
      "reps_truncated": false,        // true past 100 reps in one set
      "measured": { "first_to_last_change_percent": -8.3 } }
  ],
  "truncated": true                   // older sets exist beyond the 50 returned
}
```

**What counts as work** (canon §6.5): false sets and coach weight adjustments are
excluded — a false set is a mis-record, and an adjustment moves the working load
without anyone lifting. Unfinished sets are excluded too: they have no `ended_at`,
and the history view groups by day, so one would render as an "Invalid Date" day.

> ⚠️ **The summary covers all history; only `sets` is truncated.** The UI tells the
> coach exactly that ("summaries include all history"), so computing totals from
> the returned list would make the screen quietly lie. Totals are aggregated in
> the database.

> ⚠️ **`measured` is always present, even with no reps** — with `null` inside it.
> The coach UI reads `measured.first_to_last_change_percent` without optional
> chaining, so omitting the block is a thrown TypeError, and React unmounts the
> whole coach view on an uncaught render error. A black screen, not a blank field.

`first_to_last_change_percent` is **signed**: negative means they slowed across
the set (ordinary fatigue), positive means they finished faster. Kept as a change
rather than a "loss" so speeding up isn't a negative loss. Needs two reps and a
non-zero first rep, else `null`.

**An athlete who has never lifted** returns `200` with zeroed counts, `null`
bests, and empty lists — a new signing is an ordinary state, not an error.

:::::

:::::{dropdown} `GET /api/reports/` — finished training days

One family of routes. "This athlete's reports" is the same list **filtered**, not
a parallel set of endpoints:

| Call | Returns |
|---|---|
| `GET /api/reports/` | every finished day, newest first |
| `GET /api/reports/?athlete={id}` | only days that athlete took part in |
| `GET /api/reports/?coach=me` | only sessions that are the caller's (the coach lens, §2); every row also carries `assigned` and `coaches`, who runs its groups **now** |
| `GET /api/reports/{id}/` | one day in full |
| `GET /api/reports/{id}/?athlete={id}` | that day through one athlete's lens |
| `GET /api/reports/{id}/pdf/` | the same day as a printable PDF (`?athlete=` also works) |

Reports read from a **frozen snapshot**, never from live tables — so a report
says what was true on the day it was generated even after programs or maxes
change later. The PDF renders from that same snapshot, so print and screen can
never disagree.

`session.coaches` (spec 17) is who ran the day, `[{id, name, role}]`, frozen when it
ended: later changes to the group's coaches or their names don't touch it. A report
frozen before then has `[]`.

:::::

:::::{dropdown} `POST /api/reference-maxes/` — record what athletes can lift

**The prescription lever.** Every target weight is a percentage of these numbers.
Takes a list so a whole TrainingGroup's testing day goes in with one call.

```json5
{ "exercise": 1, "rep_basis": 1,
  "entries": [ { "athlete": 3, "reference_weight_lbs": 315 },
               { "athlete": 4, "reference_weight_lbs": 275 } ] }
```

Every entry writes a **new row**; nothing is overwritten. An athlete's current
reference is their newest row, so re-entering supersedes the old value while the
history stays intact. **Applies forward only** — targets already trained against
are never rewritten.

> Distinct from adjusting the load on a bar today: that rides on the set itself
> and changes nothing about the plan. See {doc}`database-tables`.

:::::


## 2. Planning

The hierarchy these serve: a **TrainingGroup** (`TrainingGroup`) trains a **plan**
(`TrainingProgram`), which is usually a copy of a reusable **template**
(`TrainingBlock`). Plans store a **percent**, never pounds — the weight is worked
out per athlete from their reference max at read time ({doc}`database-tables`).

> `training-blocks/` is the template and `workouts/` is a day inside one.

:::::{dropdown} The coach lens: `?coach=me` and `assigned` / `coaches` on every list (spec 17)

Five lists take the lens the training blocks already had: `GET /api/training-groups/`,
`/api/training-programs/`, `/api/scheduled-sessions/`, `/api/reports/` (the finished
training sessions) and a coach's `/api/athletes/`.

| Param | Effect |
|---|---|
| *(none)* | everything, as before |
| `?coach=me` | only the caller's: groups they're on, those groups' programs and Calendar days, sessions running those programs, athletes in those groups |
| `?coach={id}` | the same for another coach (an unknown id: an empty list) |
| anything else | `400 {"error": "coach must be a coach id or 'me'"}` |

Every item on those lists also carries two fields, worked out each time (never stored):

```json5
{ "...": "the item as before",
  "assigned": true,                   // to the caller, with or without ?coach
  "coaches": [ { "id": 2, "name": "Maria Reyes", "nickname": "Coach Rey", "role": "head" },
               { "id": 5, "name": "Ann Adams", "role": "assistant" } ] }
```

- `nickname` is sent only for a coach who has given one (spec 20.1).
- `coaches`: head first, then assistants, each by name; each person once (as head if they
  head any of the groups). An athlete's are the coaches of every group they're in; a
  program's and a Calendar slot's, its group's; a session's, the groups of its own programs
  (a joined session's own, never the one it joined), or for a session with no program, the
  groups its athletes are in.
- **Groups** already had `coaches` (rows with `coach`, `coach_name`, `role`); they gain only
  `assigned`, and the rows now come head first, then by name.
- `assigned` was called `mine` before v0.20.1. Both are sent for one release, so a screen opened
  before a school's update keeps working; then `mine` goes.
- **A lens, never a fence.** Nothing is refused because of whose it is; every item opens for
  every coach. Each list costs the same number of queries however long it is.

:::::

:::::{dropdown} `GET|POST /api/training-groups/` — TrainingGroups

A TrainingGroup is a *subset* of the gym that trains together, not everyone on file.

```json5
{ "id": 4, "name": "Varsity Football", "athlete_count": 12,
  "coaches": [
    { "id": 1, "coach": 2, "coach_name": "Sarah Cole", "role": "head" },
    { "id": 2, "coach": 5, "coach_name": "mike",  "role": "assistant" }
  ],
  "head_coach": { "id": 2, "name": "Sarah Cole" } }
```

A coach is named by `display_name` (`services/coach_names.py`, spec 17): "First Last" when
either is set, else the username, as `mike` above. `coach_name`, `head_coach.name`, a
training block's `coach_name`, the Coaches page and the coach directory all use it.

> There is no single `coach` field: a real weight room puts several staff on one group.
> Read `coaches` for the list, or `head_coach` when a screen needs one name —
> `head_coach` is **nullable**, so don't assume it's there.

Whoever creates a group becomes its head coach; a group with no staff at all is
never what someone meant to make.

:::::

:::::{dropdown} `GET|POST|PATCH|DELETE /api/training-groups/{id}/coaches/` — who runs the group

| Method | Body | Effect |
|---|---|---|
| `GET` | — | The staff list |
| `POST` | `{"coach": 4, "role": "assistant"}` | Add someone. `role` defaults to `assistant`. Adding a coach already listed changes their role instead of erroring. |
| `PATCH` | `{"coach": 4, "role": "head"}` | Change a role. A coach not already listed is a `404`, not a silent add, and the head stays where it was. |
| `DELETE` | `{"coach": 4}` | Remove someone. Removing the last one is allowed — the group reports `head_coach: null`. |

**Only an active coach can be added or given a role** (spec 17): an athlete's login, a
deactivated coach, a login attached to nothing or an unknown id is `400`, and nothing
changes. `DELETE` takes any login, so a row that should never have been made can come off.

**One head at a time.** Naming a new head demotes the incumbent to assistant, on
both the add and the role-change path, so "make Mike the head" is a single call
and can never leave two heads behind.

> ⚠️ **This list is a statement, not a permission.** Nothing consults it when
> deciding whether a write is allowed: any coach can open and change any group. Recording who
> runs what is useful on its own, and enforcement can be layered on later without
> undoing any of this. A test asserts the current non-enforcement on purpose, so
> that adding a boundary is a deliberate change rather than a broken build.

:::::

:::::{dropdown} `POST /api/training-groups/{id}/athletes/` — set a TrainingGroup's members

```json5
{ "athletes": [3, 4, 7] }        // → the TrainingGroup's full member list
```

Membership is **current-state only**. Adding or removing never rewrites history:
past sessions and sets stay attached to whatever they ran under.

:::::

:::::{dropdown} `GET|POST /api/training-blocks/` — reusable templates

```json5
{ "id": 1, "name": "Fall Strength", "duration_weeks": 8,
  "cadence_days_of_week": "Mon,Wed,Fri",
  "coach": 2, "coach_name": "Sarah Cole", "created_at": "...", "updated_at": "..." }
```

`coach` is who made it (the `?coach=` lens filters on it); `coach_name` is their name,
or username when they haven't given one (spec 17).

`updated_at` moves whenever a coach edits a day or a row **inside the block**. It
does **not** move when someone edits a program deployed from it — a program is a
snapshot and has no link back.

**Query parameters (GET):**

| Param | Effect |
|---|---|
| *(none)* | Every block in the department. This is the default on purpose. |
| `?coach=me` | Only the caller's blocks |
| `?coach={id}` | Only that coach's blocks. A non-numeric value that isn't `me` is a `400`, not a silent full list. |
| `?category={id}` | Only blocks carrying that label. Repeatable. |
| `?category=2&category=5` | **Any-of**, not all-of — the labels sit on different axes, so requiring both would usually match nothing. A block carrying both is still listed once. |
| `?sort=recent` | Most recently edited first. Default order is alphabetical by name. |

Filters combine: `?coach=me&category=2` is "my off-season blocks".

:::::

:::::{dropdown} `GET|PATCH /api/training-blocks/{id}/` — one block's own fields

PATCH accepts `name`, `categories`, `duration_weeks`, `cadence_days_of_week`.
The days and rows *inside* the block have their own routes (below).

> ⚠️ **No DELETE, on purpose.** Nothing in the product deletes a whole block, and
> the filter-not-fence reasoning above partly rests on that. Adding one is a real
> decision, not a convenience.

:::::

:::::{dropdown} `GET|POST /api/block-categories/` — the catalog's label vocabulary

```json5
{ "id": 1, "name": "Off-season", "block_count": 4 }
```

Department-wide and shared: labels only help if everyone files things under the
same words. `name` is unique, so a duplicate is a `400` rather than a quiet
near-copy. `block_count` rides along so the filter bar can show how much sits
behind a label before you click it.

**Not `Tag`.** `Tag` is movement labels on `Exercise` ("lower", "push") with a
globally-unique name. Sharing one table would make a word like "Upper" mean a
body region or a grade level depending on what it hangs off.

> ⚠️ **`?coach=` is a lens, not a fence.** Blocks are global so a good one gets
> reused; the filter exists so nobody scrolls a department-sized catalog to find
> their own work. It grants nothing and forbids nothing — any authenticated coach
> can still read and edit any block. If a real permission boundary is ever wanted,
> it is additive on top of this and the filter does not have to be undone first.

:::::

:::::{dropdown} `GET|POST /api/training-blocks/{id}/workouts/` — one day inside a template

```json5
{ "name": "Day 1 — Lower", "position": 1,
  "exercises": [
    { "exercise": 1, "sets": 5, "reps": 3, "target_percent": 80,
      "velocity_zone_min": 0.5, "velocity_zone_max": 0.8 },
    { "exercise": 2, "sets": 3, "reps": 5, "target_percent": 75 } ] }
```

The block is in the URL, not the body — a day cannot exist without one.
`position` orders the day and must run 1, 2, 3… with no gaps; omit it to append.

:::::

:::::{dropdown} Editing a template

| Route | Does |
|---|---|
| `PATCH /api/training-blocks/{id}/workouts/{id}/` | Rename a day — `{"name": "Day 1 — Lower"}` |
| `DELETE` same | Remove a day and its prescription rows |
| `PUT /api/training-blocks/{id}/workout-order/` | `{"workout_ids": [12, 9, 14]}` → positions 1, 2, 3 |
| `PATCH /api/training-blocks/{id}/workouts/{id}/exercises/{id}/` | Change `sets`, `reps`, `target_percent`, `velocity_zone_min/max`, or `exercise` |
| `DELETE` same | Remove one prescribed movement |
| `PUT /api/training-blocks/{id}/workouts/{id}/exercise-order/` | `{"exercise_ids": [7, 3]}` → positions 1, 2 |

**Reordering takes the WHOLE list, never one item.** Both `position` columns
carry a `UniqueConstraint(parent, position)` that Postgres checks after every
statement, so `PATCH {"position": 2}` collides with whichever row is still on 2.
The server renumbers in two passes inside one transaction (shift everything to
`position + 10000`, then write the finals), so no two rows ever share a number
mid-flight. It is also idempotent and cannot leave a gap or a duplicate.

- **`position` is rejected by the row `PATCH`** (`400 nothing_to_change` if it is
  the only field sent) — ordering has exactly one route.
- **A partial id list is refused** (`400 invalid_order`) rather than half-applied;
  naming a subset would silently drop the rest out of the order.
- **The parent is checked**: `/training-blocks/1/workouts/99/` is a `404` when day
  99 belongs to another block.
- **Editing a template never touches a deployed program.** `TrainingProgramWorkout`
  and `TrainingProgramExercise` hold no foreign key back to the block rows — they
  were copied at deploy time — so deleting a day from a template cannot remove it
  from a group currently training it.
- **Every edit here moves the block's `updated_at`**, because changing a day *is*
  changing the template. Editing a deployed program moves nothing on the block.

:::::

:::::{dropdown} `GET|POST /api/training-programs/` — deploy a template for a TrainingGroup

```json5
{ "training_group": 4, "training_block": 1,
  "name": "Fall Strength — Varsity", "start_date": "2026-08-01" }
```

Deploying **copies** the template's rows down rather than pointing at them, so
editing the template next season cannot rewrite what this TrainingGroup already trained.
`training_block` may be **null** — a one-off plan is a permanent first-class path,
not a workaround. Creating a program puts nothing on the Calendar: a coach previews the
dates (`…/schedule-preview/`) and then schedules it (`…/schedule/`).

A program's own days and movements are edited the way a block's are, on the same routes under
`/api/training-programs/{id}/`. It changes that program only, never the block.

:::::

:::::{dropdown} `POST /api/sessions/{id}/participation/` — which TrainingGroups train today

```json5
{ "training_group": 4, "training_program": 3 }
```

This is what lets one session hold several TrainingGroups on different plans.

:::::

:::::{dropdown} `GET|PUT|DELETE /api/athletes/{id}/program/` — one athlete's plan

**Reads as "this athlete's program"; underneath it is TrainingGroup membership**, because
a plan belongs to a TrainingGroup. `PUT { "workout_program_id": 3 }` puts them
in that program's TrainingGroup; `DELETE` takes them out of the TrainingGroups currently
prescribing to them, leaving plan-less TrainingGroups alone.

```json5
{ "athlete": { "id": 1, "first_name": "Jordan", "last_name": "Lee", "nickname": "" },
  "assignment": [
    { "training_program": { "id": 3, "name": "Fall Strength — Varsity",
                            "start_date": "2026-08-01", "end_date": null },
      "training_group":   { "id": 4, "name": "Varsity Football" },
      "from_template":    { "id": 1, "name": "Fall Strength" },
      "workouts": [
        { "id": 9, "name": "Day 1 — Lower", "position": 1,
          "exercises": [
            { "id": 21, "exercise": { "id": 1, "name": "Back Squat" },
              "position": 1, "sets": 5, "reps": 3,
              "target_percent": 80,
              "target_weight_lbs": 250.0,      // resolved for THIS athlete; null with no max
              "velocity_zone_min": 0.5, "velocity_zone_max": 0.8 } ] } ] } ],
  "groups_changed": [ { "id": 4, "name": "Varsity Football", "action": "added" } ] }
```

`groups_changed` appears on writes only, and says what actually moved — a write
here has a **wider effect than the route name suggests**.

:::::

:::::{dropdown} `GET|PUT|DELETE /api/athletes/{id}/program-exercises/{id}/override/` — one athlete's exception

Rare by design: everyone in a TrainingGroup trains the TrainingGroup's plan unless a row like
this says otherwise.

```json5
{ "target_percent": 70, "sets": 3, "reps": 5 }   // any subset; omitted = inherit
```

:::::


## 3. Spreadsheet import

:::::{dropdown} `POST /api/imports/preview/` · `POST /api/imports/`

`multipart/form-data`. **Preview writes nothing**; import re-checks and then saves
all-or-nothing. Which of three sheets was uploaded is detected from the **column
names** — the client never declares it.

| Sheet | Detected by | Required columns |
|---|---|---|
| `roster` | `first_name` or `athlete_name`, no `exercise` | one of the two (`last_name`, `nickname`, `nfc_tag_id`, `notes` and `training_group` are optional) |
| `reference_max` | `athlete_name` + `exercise` | + `max_lbs` **or** `weight_lbs` |
| `plan` | `workout_name` | `workout_name`, `exercise`, `position`, `sets`, `reps`, `target_percent` |

**Form fields:** `file` (required); `training_block` **or** `training_program`
(**required for a plan** — nowhere else to put workouts); `training_group`
(optional on roster/max sheets, and the thing that tells two same-named athletes
apart); `corrections` (optional — see below).

**There is no absolute-weight column on a plan.** `target_percent` (1–150)
replaces the old `default_weight_lbs`; a pounds column would bypass the
reference-max machinery every prescribed weight depends on.

```json5
{ "sheet_type": "reference_max",
  "rows": [ { "row": 2, "athlete_id": 1, "athlete_name": "Jordan Lee",
              "exercise_id": 1, "exercise": "Back Squat",
              "reference_weight_lbs": 360.0, "rep_basis": 4 } ],
  "errors": [ { "row": 3, "field": "athlete_name", "code": "unknown_athlete",
                "detail": "No athlete named 'Jordn Lee'.",
                "value": "Jordn Lee", "suggestions": ["Jordan Lee"] } ],
  "skipped": [ { "row": 4, "athlete_name": "Sam Rivera", "exercise": "Back Squat",
                 "code": "weight_meaning_unknown", "detail": "Skipped: …" } ],
  "counts": { "ready": 1, "errors": 1, "skipped": 1 },
  "created": 1 }                                  // import only, and only when clean
```

**`rows` is present even when `errors` is non-empty** — that is what lets the
coach screen show the sheet back with the bad cells marked instead of refusing the
file. Status is `400` whenever `errors` is non-empty, `200` otherwise.

**`skipped` is not an error.** A weight whose meaning the sheet never states is
left out and reported rather than guessed: a fabricated max is newest-wins, so it
would outrank the athlete's real tested number and drag every other target down
with it. Ambiguous names (`ambiguous_athlete`) carry `candidates` instead of
`suggestions`.

#### `corrections` — answering "who did you mean?"

A JSON string sent alongside the **same file**, so a misspelling is fixed on
screen rather than by editing the spreadsheet and uploading again:

```json5
{ "athlete":        { "Jordn Lee": 42 },      // the raw text -> the record id
  "exercise":       { "Bakc Squat": 7 },
  "training_group": { "Varsty": 3 } }
```

- **Grouped by kind on purpose.** An answer about an athlete must never satisfy a
  movement lookup, even when the misspelling is identical.
- **Matched the same way names are** (case- and spacing-insensitive), so one
  answer repairs *every* row spelled that way — a name mistyped forty times is one
  fix, not forty.
- **An id that doesn't exist is ignored**, not trusted: the row falls back to
  normal matching and re-reports its error. A stale or hand-edited correction can
  never write to whatever row that number happens to be.
- **Malformed JSON is a `400` `invalid_corrections`**, never silently dropped —
  ignoring it would re-raise the errors the coach just fixed and look like their
  fix didn't take.

Corrections are needed because **both endpoints re-read the file from scratch and
never trust a previous preview** (the gym changes between the two calls — someone
gets renamed, another coach imports first). Without them the app would forget the
answer it just asked for.

:::::

## 4. Sign-in and accounts

Every reply here is marked `Cache-Control: no-store` where it carries a secret. Wrong tries are slowed down on the remote server: past a limit the answer is `429` `{"code": "too_many_attempts"}`, for a password with a small sum to work out first, and after 300 wrong passwords in a day `429` `{"code": "too_many_today"}`. The numbers are in {doc}`security`.

School-access refusals keep the server's plain `detail` sentence and a machine-readable `code`:
`401 account_paused` when a paid school's over-limit clock has paused that login, and `401
school_inactive` when an unpaid trial's 14-day bonus has ended for an athlete or shared rack
login. `401 account_archived` is sign-in only: a coach deactivated the athlete
and the password was right (a wrong one gets the same answer as any wrong sign-in). Coaches can still sign in, refresh and read while their school is inactive. A coach's
blocked write returns `409` with the same `school_inactive` code, so the coach is not signed out;
`POST /api/usage/requests/`, notice dismissal and their own password change stay available.

:::::{dropdown} `POST /api/auth/login/` — sign in, coach or athlete
```json5
// request
{ "username": "jlee", "password": "…" }

// 200
{ "access": "<jwt>", "refresh": "<jwt>",
  "role": "athlete",            // "administrator", "coach" or "athlete"
  "athlete_id": 4, "athlete_name": "Jordan Lee" }   // athletes only
```
- A login attached to neither a coach profile nor an athlete is refused here with `401`, code `no_role`, instead of getting a token every route would refuse.
- An athlete's renewal token lasts **30 days**, a coach's 7. The access token lasts 8 hours.
- A coach whose temporary password was switched off when login links and codes came in (spec 17 Phase 4) gets the same `401` as a wrong password: no password works until an administrator gives them a reset link or code.

:::::

:::::{dropdown} `POST /api/auth/refresh/` — renew a sign-in
```json5
// request
{ "refresh": "<jwt>" }

// 200: a new pair (the renewal token rotates)
{ "access": "<jwt>", "refresh": "<jwt>" }
```
- Refused (`401`, code `user_inactive`) for a login that was switched off or lost its coach or athlete record, even while its renewal token is still genuine.

:::::

:::::{dropdown} `GET /api/auth/me/` — who am I
```json5
{ "id": 12, "username": "jlee", "first_name": "", "last_name": "", "name": "jlee",
  "is_staff": false,
  "role": "athlete", "athlete_id": 4, "athlete_name": "Jordan Lee" }
```
- `id` is the login's own id (spec 17 Phase 3): the coach's screens mark that coach "(you)" in a coaches line.
- `first_name`, `last_name`, `name` are the login's own (spec 17); `name` is "First Last", or the username when both are empty. An athlete's name is `athlete_name`, from their athlete record.
- `email` is there only for an online school's coach or administrator (spec 20.3): their own, or `""`.
- `PATCH {"first_name": "Maria", "last_name": "Reyes", "nickname": "Coach Rey"}` sets a coach's own name and returns "who am I", which carries a coach's `nickname` too (spec 20.1: at most 60 characters, shown only where a group's coaches are named). Any may be left out or empty; spaces around them are dropped; at most 150 characters each (`400` with the field). Coaches only (`403` for an athlete or the common login); it changes the signed-in login and nobody else's.

:::::

:::::{dropdown} `POST /api/auth/password/` — change my own password
```json5
{ "current_password": "…", "new_password": "…" }
```
- `200` with a fresh `{access, refresh}`: the new password signs out every other sign-in, this one's included (spec 18). From the account menu only; there is no forced change any more (spec 17 Phase 4).
- `400` with `current_password` (wrong) or `new_password` (the same as the old one, or too weak) as the field.
- **A coach or administrator of an online school with an email on file** also needs a code (spec 20.3). The first ask, with `"code_step": true` (without it: `409` code `reload`, for a page from before this), changes nothing and emails 6 digits to that address: `202 { "needs_code": true, "sent_to": "m•••@example.com", "just_sent": false }`. Ask again with the same body and `"emailed_code": "123456"`. `just_sent: true`: one sent less than a minute ago still works, so no other was sent. The address is told once it is changed.
- `400` code `wrong_code` (wrong, used, run out, or for something else) · `409` code `too_many_codes` (one a minute, 5 a day for one login and action; past that one an hour for a new password) · `503` code `email_not_sent` (nothing changed).

:::::

:::::{dropdown} `POST /api/auth/email/` — add, change or take off my own email
```json5
{ "current_password": "…", "email": "new@example.com" }   // "" takes it off
```
- `200 { "email": "new@example.com" }`. A first email takes only the password. With one already on file, the same code step as a new password: the code goes to the **old** address, is good only for that exact new one, and the old address is told afterwards.
- Coaches and administrators of an online school, and only their own (`404` on a gym box, `403` for anybody else). `409` code `same_email` when it is already that. Any reset link still in the old inbox stops working.

:::::

:::::{dropdown} `/api/support/…` — the help buddy: what a coach sends us, and where a reply goes
```json5
// GET /api/support/ : the addresses a reply can go to
{ "on_file": "maria@example.com",                         // the login's own email, "" for none
  "added": [{ "id": 4, "email": "home@example.com" }],    // this coach's own, newest first
  "picked": "home@example.com" }                          // shown first: the last one used
// POST /api/support/messages/
{ "kind": "problem",               // or "feature"
  "text": "…", "more": "…",        // 2,000 characters each; more may be ""
  "reply_to": "home@example.com",  // on_file, an added one, "" for none; null: the server's `picked`
  "page": "Planning, Roster", "device": "iPhone, Safari",   // where they pressed the button
  "picture": "<base64 JPEG>",      // optional, only kept for a problem: the page, details covered
  "send_key": "<uuid>" }           // one for each press of Send
```
- Online only (`404` on a gym box); a coach or administrator, and only their own (`401`, `403`).
- `POST messages/`: `201 { "id": 12, "picture": true }` once it is saved (`picture`: whether one was kept; one that can't be used, over 1.5 MB or 3.2 million dots, is left out and the words are kept); the email follows, now or when it can. The same `send_key` again is the same message. The name, login, school and version are the server's own; anything a page says about them is ignored. `400` with `detail` and `code` naming the field (`kind`, `text`, `more`, `reply_to`, `send_key`); `429` code `too_many_today`.
- `POST addresses/ { "email": "…" }`: `201` with the list, `picked` being the one just added. `400` code `email`: not one address, or already 5. `DELETE addresses/<id>/`: the list without it. An added address is only for replies: it is never the login's email and nothing is sent to it.
- Open to a school whose plan has ended.

:::::

:::::{dropdown} `/api/whats-new/…` — what an update changed, for the person signed in
```json5
// GET /api/whats-new/
{ "login": 12,                     // whose news this is
  "version": "v0.20.5",            // the newest version with an entry: send it back with "read"
  "unread": true,                  // a white dot on Dot
  "opens": true,                   // show it by itself now; false once read, or while this person's session is live
  "missed": 3,                     // how many of "updates", from the top, are new to them
  "dots": ["roster/athlete-menu"], // new things on their screens they haven't opened yet: at most two on one screen
  "updates": [{ "version": "v0.20.5", "date": "2026-12-28",  // newest first
    "lines": [{ "title": "…", "text": "…", "administrators": false }] }] }
// POST /api/whats-new/read/ : 204
{ "login": 12, "version": "v0.20.5" }          // whose news the page was showing, and up to where
// POST /api/whats-new/opened/ : 204
{ "login": 12, "dot": "roster/athlete-menu" }  // its white dot goes, on every device
```
- Any coach, administrator or athlete, about their own login only (`401` signed out, `403` for a common login). Online and on a gym box.
- Only lines written for this person's role and this kind of installation are sent; a version with none is left out. `administrators` marks one that only administrators get.
- While a session is live, a coach gets `opens: false`, `unread: true` and no `dots`. An athlete who is in that session gets `unread: false` too.
- `opened` says nothing about reading, and reading doesn't take a dot away. `400`: a name this server doesn't have.
- `400` too when `login` isn't the one signed in: another tab may have signed somebody else in.
- `read` is kept with the login, so it holds on every device, and never moves back. `400`: a version this server doesn't have.
- Open to a school whose plan has ended.

:::::

:::::{dropdown} `GET|POST /api/auth/setup/` — claim a new installation
```json5
// GET
{ "setup_required": true, "setup_code_pending": true }

// POST: the first administrator (first_name and last_name optional, spec 17)
{ "username": "coach", "password": "…", "setup_code": "K7MQ-2XPR",
  "first_name": "Maria", "last_name": "Reyes" }

// 201: signed straight in
{ "access": "<jwt>", "refresh": "<jwt>" }
```
- `setup_code_pending` is true only while a code exists and hasn't expired (`eactl setup-code` online, `python manage.py setup_code` locally).
- `409` once setup is complete. `400` with `setup_code` as the field for a code that's wrong or expired.

:::::

:::::{dropdown} `GET /api/coaches/` — the coach logins, and who is invited
```json5
{ "coaches": [
    { "id": 7, "username": "asst", "first_name": "Jordan", "last_name": "Lee", "name": "Jordan Lee",
      "is_active": true, "is_staff": false, "email": "jordan@school.example",
      "reset_way": "hand_over",                     // how their password is reset
      "is_paused": false,                           // true while the school is over its Coach Accounts and this one can't sign in
      "needs_reset": false,                         // no password works: give them a reset
      "reset_code": { "id": 31, "expires_at": "2026-10-09T23:10:00Z" } } ],   // or null; never the code
  "invited": [                                       // new-coach codes nobody has used yet
    { "id": 30, "label": "Maria Reyes", "first_name": "Maria", "last_name": "Reyes",
      "email": "", "expires_at": "2026-10-09T23:10:00Z" } ] }
```
- Lists only logins with a coach profile, so athletes never show up here. Coaches are no longer made here (`POST` is `405`): they are invited with a login link or code (spec 17 Phase 4).
- The same for every administrator who asks. Nothing in it says who was an administrator first (spec 17.1).
- `reset_way`: `hand_over` (a coach: a link or code to pass on), `by_email` (an administrator, online: only to their own email), `no_email` (they keep none), `on_server` (an administrator on a local install) or `null` (deactivated).
- `needs_reset`: an active coach login with no usable password, which is what a temporary password became when login links and codes shipped (migration 0064).

:::::

:::::{dropdown} `POST /api/coaches/invite/` — a login link or code for a new coach (spec 17)
```json5
// request: the name (either part may be empty, not both); email optional, online
{ "first_name": "Maria", "last_name": "Reyes", "email": "maria@school.example" }

// 201: the secret, this once. Never kept by the browser (Cache-Control: no-store).
// Online it is "link"; on a local install "code" instead, and never "sent"
{ "id": 30, "link": "https://<school>/coach/login-link#<lookup>.<secret>", "expires_at": "2026-10-09T23:10:00Z",
  "sent": true }                 // only when an email was asked for; false + "detail" if it didn't go
{ "id": 30, "code": "K7QM-4TXP", "expires_at": "2026-10-09T23:10:00Z" }
```
- `<school>` is the address in the school's settings, whatever address the request came to.
- It works once, for 24 hours. Whoever uses it chooses a username and password and becomes a coach, never an administrator.
- `400` without a name, or (with `email`) code `bad_address` / `email_not_sent` before anything is made. `409` code `subscription_limit` past the Coach Accounts; `409` code `too_many_invitations` when 20 are unused already.

:::::

:::::{dropdown} `POST|PATCH|DELETE /api/coaches/codes/{id}/` — one invitation or reset (spec 17)
```json5
// POST (an invitation): its link again. The one on screen is sent back as it is if it still
// works; otherwise a fresh one (same id) and the old one stops. Emailed when "email" is given.
{ "link": "https://…#…", "email": "maria@school.example" }     // both optional; "code" on a local install
// 201: as invite

// PATCH (an invitation): keep, change or clear ("") its email, sending nothing
{ "email": "maria@school.example" }   // 200 { "email": "…" }

// DELETE (an invitation or a reset)
{ "cancelled": true }                 // false: it had been used, cancelled or had run out
```
- `404` for an invitation that was used or cancelled.
- A reset for someone who was an administrator before you: `403` `not_yours_to_change`, as below. An administrator's reset that was sent by someone who was one before you: `403` `sent_by_another`. One that is already over is `{ "cancelled": false }`.

:::::

:::::{dropdown} `GET /api/coaches/directory/` — who can be picked (spec 17)
```json5
[ { "id": 3, "name": "Ada Admin" }, { "id": 7, "name": "Jordan Lee" }, { "id": 9, "name": "sam" } ]
```
- Any coach or administrator; `401` signed out, `403` for an athlete or a login attached to nothing.
- Active coach logins only, sorted by name. An id and a name and nothing else: no username beyond the fallback, no status, no administrator flag.

:::::

:::::{dropdown} `PATCH /api/coaches/{id}/` — switch a coach off, make them an administrator, keep their email
```json5
{ "is_active": false }      // and/or "is_staff": true, and/or "email": "…" ("" clears it)
```
- Returns the coach, as above. `400` for switching off or demoting yourself.
- `403` with a `code` when it isn't yours to change, and nothing changes (spec 17.1): `not_yours_to_change` (it was an administrator before you were, whether or not it is now: "You can't change this login. Your account hasn't been an administrator as long as theirs."; the same sentence for every such refusal, here and on a reset), `own_email_only` (another administrator's email), `on_your_account` (your own, on an online school: `POST /api/auth/email/`, with your password). A field sent with the value it already has isn't a change.
- The founding administrator is emailed when who is an administrator changes (online).
- Switching off a coach who is **head** of any group is `409`, code `heads_groups`, with every group's name in `groups` and in the sentence: "Maria Reyes is head coach of Receivers and Varsity Football. Hand those groups to another coach first." Nothing changes. Otherwise they come off every group they assisted and any unused reset of theirs is cancelled, in the same transaction; switching them back on puts them on no group and brings no old one back (spec 17).

:::::

:::::{dropdown} `POST /api/coaches/{id}/reset/` — a reset link or code for that coach (spec 17)
```json5
// request: both optional. "link" ("code" on a local install) is the one on screen, sent as it is if it still works
{ "email": "jordan@school.example", "link": "https://…#…" }

// 201: as invite
{ "id": 31, "link": "https://…#…", "expires_at": "2026-10-09T23:10:00Z" }
```
- Their older reset stops. Their password is untouched until the new one is used, so a reset pressed on the wrong row locks nobody out. An address given is kept on their login once the email goes.
- `409` for a deactivated coach ("Reactivate them first"). `400` for your own login.
- **Another administrator's** is only ever emailed to the address they keep: `201` is `{ "id", "expires_at", "sent": true }`, never the link. `403`: `reset_on_server` (a local install), `no_email_on_file`, `own_email_only` (a different address was sent), `not_yours_to_change`. `409` `sent_by_another`: a link from an administrator before you still works. `400` `email_not_sent`: nothing is left waiting.

:::::

:::::{dropdown} `POST /api/auth/coach-link/lookup/` and `…/redeem/` — a coach opens their login link (spec 17, remote only)
```json5
// lookup: what is it for? Nothing is spent. The page sends only what follows the # in the address
{ "link": "<lookup>.<secret>" }
// 200
{ "kind": "new", "first_name": "Maria", "last_name": "Reyes" }    // or
{ "kind": "reset", "username": "jlee" }

// redeem: use it
{ "link": "<lookup>.<secret>", "password": "…",
  "username": "mreyes", "first_name": "Maria", "last_name": "Reyes" }   // username and name: new only
// 201: what signing in gives
{ "access": "<jwt>", "refresh": "<jwt>", "role": "coach" }
```
- Open (no sign-in) and never kept by the browser. Counted with the athletes' links: 10 wrong a minute from one address, and 10 wrong a minute at one link from anywhere, then `429`.
- **Every link that doesn't work** (wrong, expired, used, cancelled, never made, an athlete's, a reset for a coach since switched off) gets the same `404` from both: code `link_does_not_work`.
- Which kind it is comes from the server's own row. Nothing sent with it can turn a reset into an invitation or name another login.
- A taken username or a weak password: `400` with `fields`, and the link still works. "Taken" ignores capitals, accents and full-width letters, and a username may only use the letters A to Z (accents allowed), so one that only looks like another coach's is refused. The athletes' login link has the same rule.
- A paused coach's reset is used (the password is set), and the sign-in after it is refused `403` code `account_paused`. Past the Coach Accounts: `409` `subscription_limit`, link unused. An inactive school: `409` `school_inactive`.
- A new coach is never an administrator, whatever is sent. A reset sets that coach's password and signs out their other sign-ins; their id, username, groups and blocks are unchanged.

:::::

:::::{dropdown} `POST /api/auth/code/check/` and `POST /api/auth/code/` — a coach types their login code (spec 17, local only)
The same two steps with `"code": "k7qm 4txp"` in place of `link` (case, spaces and dashes don't matter), and the same rules, except:
- a code that doesn't work gets `400` code `code_does_not_work`: "That code doesn't work. Check it, or ask an administrator for a new one.";
- guessing is slowed by the web server's sign-in limit.

:::::

## 5. Remote: athletes and sensors

The join and sensor routes are **remote only**: a local install answers `404`. So are the routes that make and use a login link; removing a login (`DELETE …/login/`) works on both.

:::::{dropdown} `GET|POST|DELETE /api/athletes/{id}/login-link/` — make or cancel an athlete's login link
```json5
// POST. 201 (the coach's Copy). Every field may be left out:
{ "kind": "reset",      // "login" (the default) or "reset"
  "stop_old": true,     // reset only: switch the old password off now and sign their devices out
  "link": "https://…" } // the one already on screen: handed back as it is if it still works and is this kind

{ "link": "https://<school>/login-link#<lookup>.<secret>", "expires_at": "2026-10-23T14:02:11Z",
  "kind": "reset", "does": "password", "password_stopped": true }

// GET. 200: why a new link can't be made right now, in words for this coach, or null
{ "refusal": null }
```
- What opening it does (`does`): `create` a login (a login link for someone with none), `sign_in` and leave the password alone (a login link for someone with one; 3 days), or choose a new `password` for the same login (a reset link; 24 hours; also a login link once the password was stopped).
- **One link waits at a time**: a newer one, of either kind, replaces it. A link is only for the login the athlete had when it was made: a new password, another login, deactivating or removing the login stops it.
- `stop_old` acts when the link is copied or sent, not when it is used. Neither cancelling the link nor reactivating brings that password back. `password_stopped` is false if the link was used first.
- The secret is after the `#`, so a browser never sends it to the server. `409` for a deactivated athlete.
- `409` with code `subscription_limit` when the subscription has no room for one more athlete login. Someone who already has a login can always be given a new link.
- `DELETE` cancels all their unused links, never their login. The send row's **Cancel unused links** (spec 13b). It works with email off and past any limit. `200`:
  ```json5
  { "cancelled": true }
  ```
  `true` only if this request cancelled a link that could still have been used. `false` when there was none: never made, already used, run out or cancelled (or the athlete is deactivated). It is decided by one database update, so a link being used at the same moment is never reported cancelled. Check `login_status` to see whether someone now has the login.
- `DELETE /api/athletes/{id}/login/` removes the athlete's login itself. Their sets, reps and reports stay.
- A coach's `GET /api/athletes/` also carries each athlete's `login_status`, `login_username`, `password_stopped` (only a link lets them back in), the waiting link's `link_kind`, `link_sent_to` (`""` if it was copied) and `link_expires_at`, and `email` (`""` if none). With `?include_archived=true`, also `deactivated_at` and `group_ids`. Online, each of `sensors` has `node_id`, `name`, `last_seen`, `is_stale`, `battery` and `disconnected`. Nobody else is ever sent the email.

:::::

:::::{dropdown} `POST /api/athletes/{id}/login-link/send/` — make a login link and email it
```json5
// request
{ "email": "jordan.lee@school.example", "kind": "login", "stop_old": false, "link": "…" }   // all but email optional, as above

// 201: a link was made, exactly as above. sent says whether the email service took it
{ "link": "https://<school>/login-link#<lookup>.<secret>", "expires_at": "2026-10-23T14:02:11Z",
  "sent": true }

// 201, not sent (or we can't tell): detail says why; the link is the coach's to copy
{ "link": "…", "expires_at": "…", "sent": false,
  "detail": "Couldn't send: the email service didn't answer. Try Send again, or use Copy; the link works the same either way." }
```
- Checked first, and then **nothing is made**, so an earlier link still works: `400` with code `bad_address`; `400` with code `email_not_sent` when email is off (always, on a local install) or a daily limit is used up; `409` as above.
- Once a link is made the earlier one is cancelled, whether or not the email goes.
- A held `link` already emailed to a different address isn't sent again: a new one replaces it.
- The old password is stopped only when `sent` is true.
- The email is saved on the athlete only when `sent` is true. Signing in never asks for it.
- Daily limits: 200 emails per school and 5 per address.

:::::

:::::{dropdown} `DELETE /api/athletes/{id}/`, `POST …/reactivate/`, `DELETE …/for-good/` — deactivate, bring back, delete for good (both installs)
- **Deactivate** (`DELETE /api/athletes/{id}/`): `204`. Off the roster, every group's list and count, and sessions not started. Their groups and wristband are kept, their login is switched off and a waiting link is cancelled. `409` while they are in a running Training Session.
- **Reactivate**: `200` with the athlete. Their groups and login come back with the same password, and they rejoin sessions waiting to start for their groups. `409` code `subscription_limit` at the athlete limit, if a login would come back.
- **Delete for good**: `204`, and it can't be undone. The name, email, login, links, groups, wristband and notes go; the sensors are let go. Sets, maxes and check-ins stay under "Deleted athlete", and finished reports never change. `409` while they are in a running session; `503` if a sensor can't be shut off, and then nothing is deleted. Every route answers `404` for them afterwards.

:::::

:::::{dropdown} `POST /api/athletes/{id}/sensors/{sensor id}/disconnect/` and `…/reconnect/` — stop a sensor, and let it back in
```json5
// 200
{ "node_id": "ea-3f9c", "disconnected": true }
```
- Coaches only, remote only. The sensor keeps its owner and its token, so reconnecting needs no new code. Disconnected, it holds no rack; another of the athlete's sensors may take over.
- `503` code `sensors_door_unavailable`: nothing changed. `409` code `sensor_needs_setup`: the broker no longer knows it.

:::::

:::::{dropdown} `PUT /api/athletes/{id}/email/` — keep, change or clear an athlete's email
```json5
// request. "" clears it
{ "email": "jordan.lee@school.example" }

// 200: what is now saved
{ "email": "jordan.lee@school.example" }
```
- Sends nothing, and makes and cancels no link, so it works with email off and past any limit.
- `400` with code `bad_address` for anything that isn't one address (or no `email` at all); the saved one is unchanged.
- Coaches only, **remote only** (`404` on a local install).

:::::

:::::{dropdown} `POST /api/auth/login-link/lookup/` — who is this link for?
```json5
// request
{ "link": "<lookup>.<secret>" }
// 200: the page says "Hi Jordan"
{ "athlete_name": "Jordan Lee", "athlete_first_name": "Jordan", "athlete_last_name": "Lee", "athlete_nickname": "",
  "does": "sign_in", "username": "jlee" }   // username: null when they have no login yet
```
- Looking never uses the link up.
- Every way a link can fail (wrong, used, expired, cancelled) is the same `404`, and counts as a wrong try.

:::::

:::::{dropdown} `POST /api/auth/login-link/redeem/` — use the link, and be signed in
```json5
// request
{ "link": "<lookup>.<secret>", "username": "jlee", "password": "…" }   // create: both. password: only it. sign_in: neither

// 201: signed straight in, same shape as sign-in
{ "access": "<jwt>", "refresh": "<jwt>", "role": "athlete",
  "athlete_id": 4, "athlete_name": "Jordan Lee" }
```
- `400` with `fields` (`username` or `password`) for a username that's taken or a password that's too weak. `404` for a link that doesn't work.
- `409` with code `school_inactive` after an unpaid trial's bonus. The previous login and the unused link are left untouched.

:::::

:::::{dropdown} `POST /api/sessions/{id}/join/` — join a session from home
:name: mc-session-join
No body.
```json5
// 200: your own rack, checked in, with your sensor on it
{ "rack_number": 10003, "sensor": { "id": 2, "node_id": "ea-169a84", "last_seen": "2026-11-05T19:02:11Z" } }
// "sensor": null if you don't have one. You can still lift
```

| Refused | Status | `code` |
|---|---|---|
| no such session | `404` | `not_found` |
| you're not on its roster or in one of its groups | `403` | `not_in_session` |
| your coach hasn't started it | `409` | `not_started` (with `session: {id, label}`) |
| it's over | `409` | `ended` (with `session: {id, label}`) |

Joining again returns the same rack. See {doc}`../../journal/core/remote/virtual-racks`.

:::::

:::::{dropdown} `GET /api/sessions/{id}/link/` · `GET /api/sessions/{id}/link/tablet/` — a session link opened by a coach or a rack tablet
:name: mc-session-link
Spec 16c. The link page asks one of these instead of joining when a coach, an administrator or the school's shared login is signed in.
```json5
// /link/: coaches and administrators, both installs
{ "id": 7, "label": "Varsity Lift", "state": "complete",   // ready | live | complete: the session's own
  "date": "2026-12-10", "started_at": "…", "ended_at": "…",
  "joined_to": null,                                       // the running session it joined, if it did
  "report": { "id": 55, "summary": { "athlete_count": 12, "completed_sets": 118,
                                      "completed_reps": 524, "average_velocity": 0.64 } } }
// "report": null until it has ended (or if it froze none); "summary": null for a report too old to read

// /link/tablet/: the shared login on a signed-in rack tablet, online only
{ "label": "Varsity Lift", "date": "2026-12-10", "ended": true }
```
- `/link/`: an athlete or the shared login `403`, no login `401`. `/link/tablet/`: anyone but the shared login is refused; a gym box answers `404`. No such session: `404` on both.

:::::

:::::{dropdown} `GET|POST /api/athlete/sensor-code/` — the code for "Add my sensor"
```json5
// POST, no body (Add new sensor), or { "replaces": "ea-169a84" } (Swap, spec 12).
// 201 (shown once; works once, for 15 minutes)
{ "code": "K7MQ-2XPR", "expires_at": "2026-11-05T19:17:11Z" }

// GET: how the newest code is doing
{ "status": "waiting", "expires_at": "…", "sensor": null,   // waiting | used | expired | none
  "replaces": null }                                         // Swap: the sensor it takes the place of
```
- The athlete's page asks `GET` every few seconds, and flips to "linked" once `status` is `used`, with the sensor's ID in `sensor`.
- **Swap** (spec 12): `replaces` names one of the athlete's own sensors. When a sensor claims with that code, the claim and the old sensor's removal happen in one step: if the claim fails, the old sensor stays; its sets stay either way. Setting up the very sensor the code replaces is just a re-setup (nothing removed). No change to the sensor's own claim.
- `400` `not_your_sensor` if `replaces` isn't one of the athlete's sensors (someone else's, or no such sensor: the same answer). No code is made.

:::::

:::::{dropdown} `GET /api/athlete/sensors/` · `DELETE /api/athlete/sensors/{node_id}/` — my sensors
```json5
{ "sensors": [   // seen most recently first; never seen last
  { "node_id": "ea-169a84", "last_seen": "2026-11-05T19:02:11Z", "is_active": true, "state": "live" },
  { "node_id": "ea-3f9c01", "last_seen": "2026-11-02T08:40:00Z", "is_active": true, "state": "standby" }
] }
```
- `state` (spec 12): exactly one sensor is `live` (it follows the athlete onto their rack and its reps count); the rest are `standby` (on no rack, so ignored like any unlinked sensor). Live is the sensor seen most recently, but it only passes to another sensor after the live one has sent no pulse for 30 seconds, and never while a set is open. "Seen" means its last pulse. With no sensor switched on, every row is `standby`.
- `DELETE` removes one of mine: `204`. Its sets stay, and its login on the broker is deleted.
- A coach removes an athlete's lost sensor with `DELETE /api/athletes/{id}/sensors/{node_id}/`, same answers.
- `503` `sensors_door_unavailable` if the broker can't be reached to delete the sensor's login. Try again in a few minutes.

:::::

:::::{dropdown} `POST /api/sensors/claim/` — a sensor claims itself (called by the sensor, not a person)
:name: mc-sensor-claim
```json5
// request, from the sensor's setup page
{ "code": "K7MQ-2XPR", "node_id": "ea-169a84", "take_over": false }

// 201: the sensor's own login for the broker, kept in its flash
{ "username": "ea-169a84", "token": "<long random secret>", "path": "/sensors" }
```
The sensor then connects to `wss://<school>/sensors` with that username and token, and may publish only `edgeathlete/node/ea-169a84/pulse` and `…/rep`.

| Refused | Status | `code` |
|---|---|---|
| any code that doesn't work (wrong, used, expired) | `400` | `code_does_not_work` |
| a sensor ID that isn't valid, or a name the broker keeps for itself (`django`, `admin`, any capitals) | `400` | `bad_sensor_id` |
| the sensor belongs to another athlete | `409` | `owned_by_someone_else` |
| the broker can't add the login right now | `503` | `sensors_door_unavailable` |

- **`take_over: true`** makes a sensor that belongs to someone else yours, after the setup page has warned the athlete. The old owner's history stays theirs, and the sensor comes off their rack.
- Open to anyone (a sensor has no login yet). A wrong code counts as a wrong try.

:::::
