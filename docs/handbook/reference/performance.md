<!--
this page — what one school's server can carry, the query budgets the tests pin, the
design rules that keep busy routes flat, and how to measure. Written for spec 15b
Phase 6.

Sources: specs/later/15b-backend-scale-and-security/01-baseline.md (before),
06-baseline-after.md (after), 06-results.md and 07-results.md (the class load tests),
02-scale-findings.md,
the Phase 4 lane reports, loadtest/README.md, and the query-count tests themselves.
-->

# Performance at scale

What one school's server can carry, what keeps the busy routes cheap, the query budgets the tests pin, and how to measure. The numbers come from spec 15b (v0.15.1 to v0.15.4).

## What one school's server is

On a remote server each school gets its own set of small programs (pods), and every school shares one Postgres.

| Part | What it does | How many |
|---|---|---|
| **django** web container | Answers every API request. Gunicorn with **3 workers of 4 threads each**: up to 12 requests at once, the rest wait in line. One database query may run for 30 s at most, and wait 10 s for a lock | 1 per school |
| **readiness** container | In the same pod. Tells Kubernetes the school is up by checking the web port accepts connections and Postgres answers. It runs outside the web workers, so a busy school isn't taken out of service by its own health check. 12 misses in a row (about 3 minutes) before the pod leaves service | 1 per school |
| **listener** | Hears each sensor's heartbeat on the broker and keeps what's known about it up to date. Reps go straight from the broker to the rack's screen, which saves them | 1 per school |
| **publisher** | Sends "the room changed" to screens, and runs the daily clean-up | 1 per school |
| **broker** | Mosquitto: the screens door, the sensors door, the programs door. A small **door counter** runs inside its container (spec 21): connection counts only, for the usage recorder | 1 per school |
| **Postgres** | One database and login per school, in one shared server | 1 for the whole server |

**What that means in plain words:** a school works on up to 12 requests at a time, and they share three workers. So a slow route doesn't just make its own screen wait: it slows everyone beside it. That is why the budgets below care about the routes every screen calls every few seconds, and why the screens must never pile on when the server is slow.

Memory limits: the web container 768 Mi, the readiness container 96 Mi. There are no CPU limits per school, on purpose.

## The design rules that keep it flat

None of the busy routes may grow with the class. These are the rules that keep it that way.

| Rule | What it means | Where |
|---|---|---|
| **Plans in one batch** | The room's plans are worked out with about 8 queries for the whole room, then each athlete's in memory. Never a query per athlete | `services/plan_resolution.py` (`plans_by_athlete`) |
| **The rep rule is stored at Start Set** | Start Set works out how reps are counted and stores it on the set. Every rep and End Set read that instead of the plan. Start Set costs a few more queries; each rep and End Set about 14 fewer | `services/rep_counting.py` |
| **The room is built once and remembered ~5 s** | Each worker reuses the built feed for up to 5 seconds while the session, room revision and unpublished-event count match. For the wall (spec 15b step 7.3), each worker also reuses its latest copy for the same session for up to 1 second even if the revision or unpublished-event count changes. Threads wait for an ongoing build of the same copy and recheck freshness afterward. Wall requests share one build at a time per session even when the count changes; the coach has a separate copy and always checks both the revision and count. Permission is checked before cache lookup (a cache hit takes 4–5 queries, about 1 ms) | `views.py` (`ROOM_STATE_CACHE_SECONDS`, `WALL_VIEW_MAX_AGE_SECONDS`) |
| **At most one room-change message a second** | The publisher sends one message carrying the newest change, then waits a second, however many changes arrive | `publish_monitoring_events.py`, `realtime/broadcast/publisher.py` |
| **Screens never stack a fetch** | A screen has at most one room request in flight, starts at most one a second on the coach's screen (one every 2.5 s on the wall and the phones watching it, spec 15b step 7.3), skips older changes, and fetches nothing while hidden. It catches up once when shown again | `react/src/live/useLiveRoomState.ts` |
| **The rack controller backs off** | Heartbeats never overlap. An idle watcher or a screen trying to take a rack back waits 2, 4, then 8 s (with some randomness). Only a screen watching a live set polls every 750 ms | `react/src/live/useRackController.ts` |
| **Lease 45 s** | A rack tablet checks in every 10 s and holds its rack for 45 s each time, so a short slowdown doesn't make racks go read-only | `views.py` (`CONTROLLER_LEASE`) |
| **The check-in poll is light** | Rack tablets poll a names-and-status list (`/api/sessions/active/check-in-list/`) and the running session's id, not the full active-session reply with plans and maxes | `views.py` |
| **The sign-in check is remembered 60 s** | Each worker remembers the school's subscription row and paused accounts for up to 60 s. Roles, passwords and device sign-outs are always checked | `authentication.py`, `services/subscription_limits.py` |

## The budgets per route

Each of these tests counts the queries a route makes and fails if it grows. "Flat" means the test builds the page small, grows it, and checks the count is the same. The numbers are the test's own small rooms, so they don't match the measured numbers further down exactly. All tests are in `django/event_handler/`.

| Route | Pinned | Test |
|---|---|---|
| Room feed, coach copy, fresh build | ≤ 50, same at 4, 40 and 100 athletes | `test_plan_batch.py` (`test_the_room_feed_and_active_session_cost_the_same_at_4_40_and_100`) |
| Room feed, wall copy, fresh build | ≤ 50, same at 4, 40 and 100 | `test_plan_batch.py` (same test) |
| `GET /api/sessions/active/` | ≤ 25, same at 4, 40 and 100 | `test_plan_batch.py` (same test) |
| The room feed's latest set per athlete | 1 query | `test_room_state_latest_sets.py` |
| The room feed's memory | rebuilt on a new revision (the wall may reuse a copy up to 1 s old), gone after 5 s, one build per copy at a time, the wall never gets the coach's copy | `test_room_state_cache.py` |
| `GET /api/sessions/active/check-in-list/` | exactly 10, still 10 after 50 more sets | `test_check_in_reads.py` |
| `GET /api/sessions/active/id/` | exactly 2 | `test_check_in_reads.py` |
| One rep (rack state update) | ≤ 17, and none of the plan's tables | `test_stored_count_rule.py` (`test_a_rep_update_reads_the_rule_not_the_plan`) |
| Any signed-in request's sign-in check (`/api/auth/me/`) | 2 while warm (4 cold) | `test_sign_in_cache.py` |
| Athlete Home | ≤ 13, the same with one or five past sessions | `test_home_plans.py` |
| Usage totals for a period | exactly 6, the same after 50 more sets | `test_usage_query_budget.py` |
| Group History | 3 data queries for the whole group | `test_group_history_and_pdf.py` |
| Report list | 2 report reads (count and page), without the report bodies | `test_report_projection.py` |
| Athlete PDF days | 1 query | `test_report_projection.py` |
| Calendar, block catalog, block day editor, program day editor, athlete Plan, Home "coming up", My Recent Progress | flat | `test_planning_page_costs.py` |
| Rack lease (screens check in every 10 s) | 45 s | `test_controller_lease.py` |

Front-end rules have their own tests: `react/tests/live/useLiveRoomState.test.jsx` (one fetch in flight, a second apart for the coach and 2.5 s for the wall, nothing while hidden) and `react/tests/live/useRackControllerBehavior.test.jsx` (no overlapping heartbeats, the 2/4/8 s back-off).

If a change makes one of these fail, find the query that repeats per row and fold it into one, rather than raising the number.

## How to measure

Two tools, for two questions.

### The cost of one request: `measure_scale_baseline`

A Django command that seeds a room and times each busy route: the median of 10 calls after two warm-ups, one request at a time on an idle server. It tells you a route's queries and milliseconds, not how the server behaves under load. Rooms: `gym-12`, `online-30`, `online-40`, `online-100`, or `all`.

```sh
docker build -t ea-django:15b ./django
docker run --rm --network edge-athlete-remote_default --env-file .env \
  -v "$PWD:/workspace" ea-django:15b \
  python manage.py measure_scale_baseline --room all --calls 10 \
  --deep-rows 200000 --history-sets 2000 --machine 'Apple M4, 16 GB, arm64' \
  --output /workspace/<where to write it>.md
```

- It seeds its own rooms, so it needs `DEBUG` on or a database whose name contains `benchmark`. Use a throwaway school, never one with a real Training Session running: the seeder refuses that.
- Its writes are rolled back after each call.
- To run the query-count tests as CI does, with a real Postgres and broker in throwaway containers: `scripts/ci-stack.sh <prefix> local` and `scripts/ci-stack.sh <prefix> remote`, optionally with test labels. `scripts/ci-stack.sh <prefix> down` removes them.

### Behaviour under load: the Locust load test

`loadtest/` plays a whole class against a **test school**, over HTTPS the way the internet reaches it: athletes signing in and lifting, gym tablets, the coach, phones and the wall watching, sensors sending pulses, reps and motion. Half an online class signs in at minutes 2–4 to copy a class-start rush. Full details are in `loadtest/README.md`.

```bash
LOCUST=~/.venvs/ea-loadtest/bin/locust PYTHON=~/.venvs/ea-loadtest/bin/python \
  loadtest/run.sh online-100 60 https://<test school address>
```

On the Dell, just before each run, `loadtest/dell-top.sh <room>` samples CPU and memory every 15 s for the school's parts, the shared Postgres and the whole machine, then writes each part's average and peak. The load test can't see these from the Mac.

**Safety rules:**

- It builds its own room through the public API with one coach login, and takes it down at the end. Nothing is seeded on the server and nothing needs SSH.
- The coach login is given for that run only. It is never written to disk.
- It checks the school is the one named (`BENCH_SCHOOL`), that the subscription has room, and that **no Training Session is running at all**. It never ends a session it didn't make.
- Everything it makes is named "Load test &lt;run id&gt;". An interrupted run is cleaned up with `python loadtest/room.py --cleanup <run id> <address>`.
- The Training Group, Program and the session's history stay, because the public API can't delete them. Each run adds one class's history to the test school.
- Like the screens, it retries a busy server every 15 s on a 5xx, a 429 or no answer, so it measures the people it says it does.
- Run it against a test school only, never a real one.

Results land in `loadtest/results/<room>-<time>/`: each route's median and slowest 5%, failures by reason, an HTML report, and one extra row, **End Set → coach screen**.

## Measured results

The same Mac, the same Dell and the same load test, one hour each, v0.15.0 (before) and v0.15.1 (after). Full tables: `specs/later/15b-backend-scale-and-security/06-results.md`.

| Measure | online-30 before | online-30 after | online-100 before | online-100 after |
|---|---|---|---|---|
| Requests that failed | 11 of 61,790 | 3 of 80,423 | 28,957 of 56,608 (51%) | 10 of 266,486 |
| Whole-site outages | none | none | every minute or two | none |
| Sets finished in the hour | 1,385 | 1,692 | 17 | 5,683 |
| End Set → coach screen (median) | 2.3 s | 0.68 s | not measurable | 1.2 s |
| Class-start password sign-in (median) | 1.2 s | 0.56 s | 8.5 s, 8 of 50 refused | 0.68 s, none refused |
| Room feed, phones and wall (median) | 1,300 ms | 130 ms | 53% failed | 340 ms |
| One rep (median) | 770 ms | 51 ms | 7.3 s, 97% failed | 130 ms |
| Django CPU, average | 1.96 cores | 0.54 | 2.06 | 1.63 |
| Postgres CPU, average | 0.97 cores | 0.22 | 1.23 | 0.74 |

The remaining failures are 409s: a rack changed, a phase moved on, or a rack release needing recovery. None is a server error.

One request, measured locally, online-100 room: the room feed's fresh build went from 1,836 to 49 queries (446 → 19 ms), and its remembered copy is 5. The check-in poll went from 1,806 to 16. A rep went from 39 to 25. Start Set went from 21 to 30, by design (the stored rep rule).

### Since then: v0.15.4

The same 100-athlete class, 12 minutes, one school. The changes in between: threads, a slower refresh on the wall and phones, a 10-second check-in on racks, and leaner sign-in and rack reads.

| Measure | v0.15.1 | v0.15.4 |
|---|---|---|
| Every request (median) | 130 ms | 61 ms |
| Every request (slowest 5%) | 580 ms | 310 ms |
| End Set → coach screen (median) | 1.1 s | 0.80 s |

Full tables: `specs/later/15b-backend-scale-and-security/07-results.md`.

### Two busy schools on one server

Two test schools of 100 athletes on one Mac, sharing a Postgres, each with the memory a real school gets: one alone, then both at once (`loadtest/two-schools.sh`, December 26, 2026).

| Measure, for one school | Alone | Both busy |
|---|---|---|
| Every request (median) | 23 ms | 22 ms |
| Every request (slowest 1%) | 160 ms | 250 ms |
| One request (slowest of all) | 320 ms | 660 ms |
| Rep → screen (slowest 1%) | 42 ms | 34 ms |
| Django CPU, average | 0.38 cores | 0.34 |
| Django memory, most | 252 MB | 276 MB |

The other school's numbers were the same within a few percent. Neither slows the other in a way a coach would notice. It says how two schools share a server, not how fast a real one is: the Mac also played all the people, and its processor is quicker.

## First visits: the app's files are compressed

Since v0.19.0 the app's own files go out compressed. A first visit to the sign-in page downloads 425 KB instead of 1,362. On a shared 20 Mbit/s connection, 30 phones opening the app for the first time together were all ready in 5.9 s instead of 17.9. Phones that have already opened this version don't download it again.

### Since v0.20.3: the app comes in parts

The app used to be one file, so every release made every phone download all of it again. Now each kind of screen has its own part, and the libraries keep their file from release to release. At the athletes' sign-in page:

| | One file | In parts |
|---|---|---|
| First visit | 433 KB | 183 KB |
| First visit after a release | 386 KB | 77 KB |
| 30 phones at once after a release, 20 Mbit/s | 4.4 s | 1.4 s |
| 100 phones at once after a release, slow Wi-Fi | 49.6 s | 7.0 s |

More files mean more trips on slow Wi-Fi: a first visit there got slower for Room Layout (4.2 s to 6.8), Session (4.5 to 6.5) and Usage (5.2 to 6.2). A release comes often and a first visit once, so I kept it.

The speed checks are kept in `e2e/speed/`, with their results in `e2e/speed-baseline.md`.
