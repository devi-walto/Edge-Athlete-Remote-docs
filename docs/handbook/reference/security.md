<!--
this page — who may reach what, how stored text is kept safe, and the guards that keep
it that way. Written for spec 15b Phase 6, after the Phase 5 security fixes.

Sources: specs/later/15b-backend-scale-and-security/03-security-findings.md (the audit),
05-report.md and 05-review.md (the fixes), decision records 011 and 012. Every number
here was checked against the code; if the code changes, change this page with it.
-->

# Security

Who may reach what, how stored text is kept safe, and the tests that fail if a risky pattern comes back. For each route's own permission, see {doc}`api`. For what travels on the broker, see {doc}`mqtt-topics`.

## Two kinds of install

| | Local install (a gym box) | Remote server (a school online) |
|---|---|---|
| Who can reach it | Only devices on the box's own Wi-Fi | Anyone on the internet, over HTTPS |
| What locks the door | The network | A sign-in on every route that isn't public |
| Rack tablet and wall screen | No sign-in needed | Sign in with the school's **common login** |
| Django admin (`/admin/`) | There, for debugging | **Not there at all** (`basestation_config/urls.py`) |
| Wrong-attempt limits | nginx, per address | Django, shared in Postgres (below) |

A remote server refuses to start with `DEBUG` on or without its addresses set (`basestation_config/deployment_mode.py`). Its cookies only travel over HTTPS, and no other website may call its API from a browser unless it is named on purpose. The screens sign in with a bearer token, not a cookie.

Each school has its own database and its own database login in the shared Postgres. One school's rows are never in another school's tables.

## Who may reach what

How a login's role is worked out is in `event_handler/roles.py`; what each role may do is in `event_handler/permissions.py`.

| Role | Who it is | May reach |
|---|---|---|
| **Administrator** | A coach with the administrator flag | Everything a coach can, plus managing logins: coach logins and the school's common login |
| **Coach** | A login attached to a coach profile | The coach workspace. Refused everywhere until a temporary password is replaced |
| **Athlete** | A login attached to an athlete (remote only) | Their own pages. On the rack routes, only their own rack and their own sets. The room feed only while they are in the running Training Session, and then only the wall's copy |
| **Common login** | The school's shared login for rack tablets and the TV (remote only) | Read-only room and roster reads; rack routes only for racks its own device made. A coach can sign one device out and the next request from it is refused |
| **Nobody signed in** | | The public routes below, and on a local install the routes marked open on local |

### Routes open on a local install

Some routes need no sign-in on a gym box, because the Wi-Fi is the lock: the rack tablet, the wall and the room feed. Each of these is built with `open_on_local(online_rule, common=…)`, which carries the rule that applies on a remote server instead. The online rules are: coach only; any role; coach or the same athlete; coach or the rack's owner; coach or an athlete in the running session (read only); refused online.

`test_open_on_local.py` lists every one of these routes by name and checks each has a known online rule. Adding one means changing that list on purpose.

### Public routes

Open to anyone, on purpose. `test_open_on_local.py` (`test_nothing_else_is_fully_open`) fails if any other route becomes public.

| Route name | Why it's open |
|---|---|
| `health` | The container's health check can't sign in |
| `system_info` | The sign-in screen asks which kind of install this is |
| `coach_setup` | Claiming a new school before any login exists. The setup code is the proof |
| `login_link_lookup`, `login_link_redeem` | An athlete using the link their coach sent, before they have a login. The link is the proof |
| `token_obtain_pair`, `token_refresh` | Signing in and renewing a sign-in |
| `sensor_claim` | Remote only. A sensor claiming its login with an athlete's code. The code is the proof |

The same test checks that every route names its permission classes explicitly, never DRF's default. `test_role_checks.py` (`test_every_route_names_who_it_lets_through`) checks nothing is guarded by "signed in" alone except two routes a signed-in coach needs before their workspace opens: "who am I" and the change-password form.

## How stored text is kept safe

Names, notes, Training Session names and movement names are typed by people and shown to other people. Each place they come out:

| Where it's shown | How it stays text |
|---|---|
| The screens (React) | Ordinary JSX text, which React escapes. No `dangerouslySetInnerHTML`, `innerHTML` or HTML-string rendering anywhere in `react/src/`, and a guard keeps it that way (below) |
| PDF reports | Every value put in a PDF paragraph goes through `html.escape` (`services/report_pdf.py`) |
| Emails | Plain text only, no HTML part (`services/emails.py`) |
| Django admin | Local only, with Django's default escaping |
| Downloads | Built as blob URLs by the app, never links made from stored values |

The database is only reached through Django's ORM or bound parameters. The few places that use raw SQL are on a reviewed list (below). The CSV import has its own checks: UTF-8 only, no NUL bytes, at most 1 MiB and 1,000 rows, and numbers must be finite.

## The guards

Each is a test or check that fails if the risky pattern comes back.

| Guard | What fails it | Where it lives |
|---|---|---|
| No raw HTML in React | `dangerouslySetInnerHTML` anywhere in `react/src/` (the allow-list is empty) | `scripts/check-security-patterns.py` |
| Raw SQL only where reviewed | `.raw(`, `.extra(`, `RawSQL`, `cursor.execute` or `connection.cursor` in a Django file that isn't on the list. Each listed file has a one-line reason: attempt-counter locks, the health query, the baseline tool's `EXPLAIN`, the publisher lock, the shared Training Session row lock, one athlete from a frozen report, two tests. A file that stops using raw SQL must come off the list too | `scripts/check-security-patterns.py` |
| Every route names its permission; the public list | A route with DRF's default permission, or a new public route | `django/event_handler/test_open_on_local.py`, `test_role_checks.py` |
| Nothing named on the broker | The room-changed message carries anything but the change details (no athlete id or name) | `test_room_state_limits.py` (`test_broker_room_notice_contains_only_change_metadata`) |
| The wall gets no ids | An id in the wall's copy of the room feed | `test_room_state_limits.py` (`test_the_wall_gets_names_but_no_ids`) |
| Screens' broker rules | The screens' ACL files list anything but the exact topics below, or the local broker's programs door loses its own settings | `scripts/check-browser-acls.py` |
| Request-body limit | A body over 5 MiB reaches a parser | `test_request_size.py` |
| Wrong-attempt limits | A guesser escapes backoff with a new code, device id or address; a busy counter table drops a live count | `test_remote_hardening.py`, `test_common_login.py` |
| Token rotation | An already-renewed refresh token works again | `test_common_login.py` (`test_rotation_retires_the_original_for_each_login`) |
| Rep jump | One rack update adds more than 50 reps | `test_rep_counting.py` (`test_catch_up_limit_is_checked_before_counting`) |
| Training Block length | A Block over 52 weeks is saved, previewed or scheduled | `test_program_scheduling.py` (`test_block_week_limit`) |

The two `scripts/` checks run in CI (`.github/workflows/ci.yml`) and at the start of every `scripts/ci-stack.sh` run. The rest are in the Django suite.

## Request bodies: 5 MiB at every door

A request body over **5 MiB** is refused with 413 before anything parses it. This stops one large request from tying up a worker.

| Door | How |
|---|---|
| Remote: Traefik | One `api-body-limit` buffering middleware for the whole server, in `kube-system` (`k8s/cluster/api-body-limit.yaml`). Every school's API ingress names it (`k8s/app/base/ingress.yaml`). It is put on with the other server-wide pieces by `eactl apply-cluster` (see {doc}`eactl`), so a new school needs no extra step |
| Local: nginx | `client_max_body_size 5m` (`nginx/nginx.conf`) |
| Django | `basestation_config/request_size.py`, first in the middleware after CORS. A declared `Content-Length` over the limit is refused without reading a byte. A streamed body with no length is read only up to the first byte past 5 MiB. This is needed because DRF's JSON parser doesn't respect Django's own upload limit |

If the middleware were missing on a remote server, Traefik would drop every school's API route and the API would answer with the web page. So `eactl apply-cluster` must run on a server before its first release with the limit. Changing Traefik's settings restarts it, which takes the server offline for a few seconds.

The CSV import keeps its own 1 MiB limit inside the 5 MiB.

## Sign-in and code-guess limits

Remote only. Counted by `LimitWrongAttempts` in `event_handler/coach_auth.py`. **Only wrong attempts count**, so a right password is never slowed. After the limit, the next attempt gets 429 with `Retry-After` until the minute is up. It's a backoff for the rest of the window, not a lockout.

| What's guessed | Counted by | Limit |
|---|---|---|
| A password (`/api/auth/login/`) | The username typed | 10 wrong a minute |
| | And the caller's address | 60 wrong a minute |
| A setup code, login link, or sensor claim code | The caller's address | 10 wrong a minute |

- **Never counted by what the caller makes up.** Counting by the code typed, or by a common-login tablet's device id, would give every guess a fresh count. So one tablet's wrong passwords can slow another tablet on the same common login for that minute.
- **Why two counters for passwords.** A whole class signs in from one school address, so 60 lets honest typos through. One address trying a password against every username is stopped.
- **The address** is the last entry of `X-Forwarded-For` behind the cluster's front door.
- **Shared by every worker.** The counts live in Postgres, in a separate named cache (`CACHES['attempts']`, table `sign_in_attempts`), so three workers don't give a guesser three times the tries. The table is made by `createcachetable` in the Docker entry point, the Kubernetes init step, CI and `scripts/ci-stack.sh`. Keys are SHA-256 digests, so a typed code is never stored.
- Each attempt takes a Postgres advisory lock on its keys, in key order, so two workers can't both read the same count.
- The cache (`basestation_config/attempt_cache.py`) only ever deletes **expired** counts when it gets full. Django's stock database cache would also delete live ones, ending someone's backoff early.
- The **default** cache stays in each worker's memory. Only the attempt counts use Postgres.

A local install has none of this in Django. Its nginx allows 10 a minute per address (burst 5) on `POST /api/auth/login/`, `setup/` and `password/`.

## Tokens: rotation, blacklist and clean-up

| Token | Lasts |
|---|---|
| Access token | 8 hours |
| Refresh token, coach and common login | 7 days |
| Refresh token, athlete | 30 days (signs in on their own phone) |

- **Each renewal retires the old refresh token** (SimpleJWT's blacklist, `ROTATE_REFRESH_TOKENS` and `BLACKLIST_AFTER_ROTATION`). A copied refresh token stops working as soon as the real device renews.
- Two renewals of the same token at once can't both win: renewal locks the user row and checks the token again.
- The database keeps only each token's id, owner and final expiry, **never the usable token**.
- A new password, or a coach signing a common-login device out, refuses every earlier sign-in on its next request, and on renewal (`event_handler/authentication.py`).
- **Clean-up:** the publisher's daily clean-up runs `flush_expired_sign_ins` (`coach_auth.py`), which deletes expired token rows and their blacklist rows. An expired token is refused anyway, so its row only takes space.

## The broker's topic rules

The broker has separate doors, each with its own rules (`per_listener_settings true`).

| Door | Who | May do |
|---|---|---|
| Programs door, 1883 | Django and the workers (and, locally, the sensors on the gym's Wi-Fi) | Anything. Not reachable from outside |
| Screens door, 9001 | Every browser, no login | **Read only**, exactly these topics: `edgeathlete/dashboard/state`, `edgeathlete/node/+/rep`, `edgeathlete/node/+/pulse`, `edgeathlete/rack/command`, and locally `edgeathlete/system/wifi`. Nothing can be sent |
| Sensors door, 9002 (remote only) | Each sensor with its own login | Send only its own `edgeathlete/node/<its id>/pulse` and `…/rep`. Nothing else, not even listening |

- The screens' rules are `k8s/app/base/browser.acl` (remote) and `mosquitto/browser.acl` (local). `scripts/check-browser-acls.py` checks both lists exactly.
- **Nothing named goes on the broker.** Screens hear "the room changed" and then ask the signed-in API. The broadcasts that once carried athlete names at Start Set, End Set and Back to set are gone.
- Sensor logins are kept by the broker's dynamic-security plugin. Django adds and removes them while it runs (`services/sensor_logins.py`). Re-claiming a sensor replaces its login and disconnects the old one.
- A sensor paired before v0.15.1 keeps its older, wider grant (anything under its own `node/<id>/`) until it is paired again. Screens still can't read its motion messages. This is a marked shortcut (decision record 012).

## Other limits

- **One rack update can add at most 50 reps** over the rack's count. More gets 400 before counting starts (`views.py`). A real set adds one rep per update.
- **A Training Block runs at most 52 weeks** (`services/cadence.py`), checked on save and before any date list is built for a preview or a schedule.
- **Athlete PDF reports** cover at most 92 days and have page and size ceilings.

## Known and accepted

Findings from the Phase 3 audit (`specs/later/15b-backend-scale-and-security/03-security-findings.md`) that were deliberately not fixed. Decision record 011.

| # | Finding | Why it stays |
|---|---|---|
| 3 | An athlete's sensor code can take over another athlete's sensor or a school sensor | **By design.** Passing a sensor on with a fresh code is how pairing is meant to work |
| 4 | An athlete online can create and finish sets for themselves without a rack, which can raise their future target weights | Not picked for 15b. Ranked high; it stays open for a later spec or the audit spec |
| 9 | While Postgres is down, the public health check shows the raw database error | Not picked. A `DEBUG`-only detail was offered and declined. The readiness container already hides the detail |
| 10 | A sensor code's hash covers only four of its eight characters | Matters only to someone who already holds a database copy, and the code lasts 15 minutes |
| 11 | A 92-day PDF range ending on 9999-12-31 gives a 500 | Not picked; no further reason recorded. It affects only the athlete asking |

Also checked and fine: no reply is compressed, so there is no BREACH case. If compression is ever added, compress only large replies with no secrets in them, such as the room feed.
