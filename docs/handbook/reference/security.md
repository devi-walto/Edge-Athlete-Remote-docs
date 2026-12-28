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
| Django admin (`/admin/`) | There, for debugging, for the founding administrator only. Logins aren't editable there | **Not there at all** (`basestation_config/urls.py`) |
| Wrong-attempt limits | nginx, per address | Django, shared in Postgres (below) |

A remote server refuses to start with `DEBUG` on or without its addresses set (`basestation_config/deployment_mode.py`). Its cookies only travel over HTTPS, and no other website may call its API from a browser unless it is named on purpose. The screens sign in with a bearer token, not a cookie.

Each school has its own database and its own database login in the shared Postgres. One school's rows are never in another school's tables.

## Who may reach what

How a login's role is worked out is in `event_handler/roles.py`; what each role may do is in `event_handler/permissions.py`.

| Role | Who it is | May reach |
|---|---|---|
| **Founding administrator** | The one administrator recorded as having claimed the install (`InstallationSetup.founding_admin`) | The same as any administrator. They were one before everyone, so nobody else can change this login. The app never says who it is |
| **Administrator** | A coach with the administrator flag | Everything a coach can, plus managing coach logins, making administrators, and the school's common login. Never a login that was an administrator before theirs |
| **Coach** | A login attached to a coach profile | The coach workspace. Made with a one-time login link (a typed code on a local install), so the coach chose its password |
| **Athlete** | A login attached to an athlete (remote only) | Their own pages. On the rack routes, only their own rack and their own sets, and only while they are in the running Training Session or one joined to it. The room feed only while they are in the running Training Session, and then only the wall's copy |
| **Common login** | The school's shared login for rack tablets and the TV (remote only) | Read-only room and roster reads; rack routes only for racks its own device made. A coach can sign one device out and the next request from it is refused |
| **Nobody signed in** | | The public routes below, and on a local install the routes marked open on local |

### One stolen administrator login can't take the school

Spec 17.1, decision record 026. `services/founding_admin.may_change()` is the one place the rule is written; every route that changes a coach login asks it.

- **Nobody can change a login that was ever an administrator before they first were**, even if it isn't one now: not make or remove it as administrator, switch it off or on, reset it or change its email. The time is `CoachProfile.first_admin_at`; it is written once and never moves. An order that is unknown or equal means no. The server decides, holding the same lock for every such change.
- **No reply to a browser says who came first**, so someone with a stolen login isn't shown whom to go after. `GET /api/coaches/` is the same for every administrator, every refusal is the same sentence, lists of administrators are by name, and a try that no administrator could make (another's email, say) is answered the same for all of them.
- **An administrator's reset** is emailed to the address they keep themselves and is never in a reply. On a gym box it takes the server.
- **Changing your own password or email** takes the password and a 6-digit code (spec 20.3): online, for a coach with an email on file. The code goes to the address on file, never to a new one, and that address is told afterwards. `services/own_login.py`.
- **A message to support** (spec 20.4) is signed by the server: who is signed in and which school never come from the page. The reply address a coach picks is only ever put in Reply-To, nothing is sent to it, and it never becomes the login's email. Limits: 10 messages a day for one login, 50 for a school. `services/support.py`.
- **A picture with a problem report** is optional and covered on the coach's device: only text that is whole in the app's own source is drawn (`react/src/lib/coverPage.ts`). The server reads it only as a JPEG, checks its size before unpacking it, makes a new one from its dots, attaches that to the email and serves it nowhere. Deleted 30 days after the email went. `services/support_picture.py`.
- **A link is checked when it's used**, not only when it's made. It works only if its maker came first, and one that somebody saw stops working for a coach who has since become an administrator. Only the server can make the founding administrator's.
- **The founding administrator is emailed** when administrator access changes (online). Those emails don't count toward the daily limits, so nobody can use the limits up first.
- **Correcting who came first, getting back in and "reset all coach logins"** are commands on the server (`founding_admin`, `reset_coach_logins`), never routes: a button in the app would be a button for a thief too.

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
| `sign_out` | Ending a sign-in. The sign-in itself is the proof, and the answer is the same whether it worked or not |
| `login_link_lookup`, `login_link_redeem` | An athlete using the link their coach sent, before they have a login. The link is the proof |
| `coach_link_lookup`, `coach_link_redeem` | Remote only. A coach using the login link an administrator sent. The link is the proof |
| `login_code_check`, `login_code_use` | Local only. A coach typing the login code an administrator gave them. The code is the proof |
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
| Downloads | Built as blob URLs by the app (`lib/saveFile.ts`), never links made from stored values |
| Export spreadsheets (spec 19) | A text cell that starts like a formula (`=`, `+`, `-`, `@`, their full-width forms, after any spaces or line breaks) gets a leading `'`, so a spreadsheet shows it as text (`services/school_export.cell`) |

The database is only reached through Django's ORM or bound parameters. The few places that use raw SQL are on a reviewed list (below). The CSV import has its own checks: UTF-8 only, no NUL bytes, at most 1 MiB and 1,000 rows, and numbers must be finite.

## The guards

Each is a test or check that fails if the risky pattern comes back.

| Guard | What fails it | Where it lives |
|---|---|---|
| Restores | A changed, forged or unsigned copy is restored; commands slipped into a copy reach past its own school; the nightly job's key can delete a copy | `scripts/remote/tests/school-backups.sh` |
| No raw HTML in React | `dangerouslySetInnerHTML` anywhere in `react/src/` (the allow-list is empty) | `scripts/check-security-patterns.py` |
| Every typed code is guess-limited on a local install | A route that takes a typed secret and isn't in nginx's sign-in limit | `scripts/check-security-patterns.py` |
| Links and codes keep to their own installation | A code that opens anything online, or a link on a local install | `test_coach_login_codes.py` (`OneDoorPerInstallationTests`) |
| A login link points at the school | A link built from the address a request claims to have come to | `test_coach_login_codes.py`, `test_athlete_logins.py` |
| Hosted servers say so | A web server inside a Kubernetes cluster that would start as a gym box | `test_deployment.py` (`HostedButSaysGymBoxTests`) |
| Every password check is slowed down | A route that checks somebody's password without the shared limit on wrong tries | `scripts/check-security-patterns.py` |
| 300 wrong passwords a day, and no more | A sum, many tries at once, a renewal or another form gets past the daily cap; or it reaches a device used before, a login link, another login or a gym's new tablet | `test_attempt_limits.py` (`DailyCapTests`) |
| Changing your own login takes a code too (spec 20.3) | A coach's new password or email goes through without the code from that inbox; a code works twice, late, after 5 wrong tries, for another login, action or address; it can flood an inbox | `test_own_login.py` |
| The help buddy can't be misused (spec 20.4) | An athlete, a common login, a signed-out page or a gym box reaches it; typed words pass for the server's own or reach an email header; an added address is seen by another coach or changes a login; a file that isn't a small JPEG is kept; a name, number or typed word is in a picture | `test_help_buddy.py`, `e2e/tests/picture.spec.ts` |
| What's new only tells people what is theirs (spec 20.5) | A signed-out page or a common login gets news; a coach is sent administrators' lines, or an athlete a coach's; one login marks another's news as read, or a thing as opened | `test_whats_new.py` |
| Nobody can be locked out by wrong tries | With every other count full, the right password no longer gets in, on a device used before or a new one; or guessing stops being slowed | `test_attempt_limits.py` |
| Raw SQL only where reviewed | `.raw(`, `.extra(`, `RawSQL`, `cursor.execute` or `connection.cursor` in a Django file that isn't on the list. Each listed file has a one-line reason: attempt-counter locks, the health query, the baseline tool's `EXPLAIN`, the publisher lock, the shared Training Session row lock, one athlete from a frozen report, a finished report's stored text, the export's snapshot, the import's table lock and id reset, and their tests. A file that stops using raw SQL must come off the list too | `scripts/check-security-patterns.py` |
| Every route names its permission; the public list | A route with DRF's default permission, or a new public route | `django/event_handler/test_open_on_local.py`, `test_role_checks.py` |
| Nothing named on the broker | The room-changed message carries anything but the change details (no athlete id or name) | `test_room_state_limits.py` (`test_broker_room_notice_contains_only_change_metadata`) |
| The wall gets no ids | An id in the wall's copy of the room feed | `test_room_state_limits.py` (`test_the_wall_gets_names_but_no_ids`) |
| Screens' broker rules | The screens' ACL files list anything but the exact topics below, or the local broker's programs door loses its own settings | `scripts/check-browser-acls.py` |
| Live connections' limits | A limit is gone, so low that a full gym at one address could be refused, or so high that one address could fill the broker | `scripts/check-browser-acls.py` |
| A full gym stays connected | Four full rooms at one address don't all get in and hear reps; a gym elsewhere can't connect during a flood; screens don't come back by themselves after a Wi-Fi drop | `scripts/remote/tests/live-limits.sh` |
| What a person typed shows as text | `dangerouslySetInnerHTML`, `innerHTML` or `insertAdjacentHTML` in the app's own files; or a script, an `onerror` image or a `javascript:` address typed in a note doing anything but showing | `scripts/check-security-patterns.py`, `react/tests/coach/analytics/notesList.test.jsx` |
| Page rules | The built pages come without their rules or only watch them, or a hosted page's allow a gym box's addresses | `scripts/check-react-image.sh` |
| Only the app's files are compressed | An API answer is compressed (its size could give away a secret in it), or the app's own files aren't | `scripts/check-security-patterns.py`, `scripts/check-react-image.sh`, `e2e/tests/files.spec.ts` |
| Request-body limit | A body over 5 MiB reaches a parser | `test_request_size.py` |
| Nothing secret in an export (spec 19) | A table neither written nor left out with a reason; a column written that isn't on the pinned list; any password, hash, token, code, sealed password, coach email, the operator's subscription note, or anything that says which administrator came first, found anywhere in an invented school's export | `test_school_export.py` (`TableListTests`, `test_no_secret_is_anywhere_in_the_file`) |
| Nobody made an administrator by a file | An import makes an administrator, gives a password, or turns a login that wasn't a coach into one | `test_school_import.py` |
| Wrong-attempt limits | A guesser escapes backoff with a new code, device id or address; a busy counter table drops a live count | `test_attempt_limits.py`, `test_remote_hardening.py`, `test_common_login.py` |
| Sign out | A sign-in, or any renewal of it, works after signing out | `test_sign_out.py` |
| The pod limit (spec 20) | A school made before it stops running or can't be updated, back or forward, with it on; the release robot can start a program with control of the server, or take a school's limit off | `scripts/remote/tests/pod-limit.sh` (a throwaway k3s; not in CI) |
| Token rotation | An already-renewed refresh token works again | `test_common_login.py` (`test_rotation_retires_the_original_for_each_login`) |
| Rep jump | One rack update adds more than 50 reps | `test_rep_counting.py` (`test_catch_up_limit_is_checked_before_counting`) |
| Training Block length | A Block over 52 weeks is saved, previewed or scheduled | `test_program_scheduling.py` (`test_block_week_limit`) |

The three quick `scripts/check-*.py` checks are CI's **Security checks** job (`.github/workflows/ci.yml`), and start every `scripts/ci-stack.sh` run. The ones that need containers run in CI's other jobs. The rest are in the Django suite. Known holes in other people's parts are looked for every Monday (`.github/workflows/security.yml`), not on pull requests: a failure there is an email to act on.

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

Online. `LimitWrongAttempts` in `event_handler/attempt_limits.py`. **Only wrong tries count**, and **no limit ever shuts anyone out**: a whole school shares one internet address, and anyone can type anyone's username, so a closed door would let one person keep a school out (Devin, 2026-12-25).

**Past a password limit the page does a small sum first.** The server answers 429 with a sum; the sign-in page works it out by itself (`react/src/api/extraWork.ts`, about a second on a phone) and sends the same password again with the answer. The right password gets in. Every guess needs a new sum, so guessing stays slow.

| What's guessed | Counted by | Wrong tries before the sum |
|---|---|---|
| A password, on a device that signed in as that person before | That device and login | 10 a minute, 60 an hour. Nobody else's tries touch it |
| A password, on any other device | The username, from that address | 10 a minute |
| | The username, from anywhere | 100 an hour |
| | The address, whatever the username | 60 a minute, 600 an hour |
| Your own password again (Your account, the shared tablets' password, a gym box's Wi-Fi page) | The signed-in login, one count for all three | 10 a minute, 100 an hour |
| The first-run setup code | The address | 10 a minute |

The code emailed for a new password or email has a limit of its own (`services/own_login.py`): it works once, for 10 minutes, and the fifth wrong try stops it. One is sent a minute at most, and five a day for each of the two; after that, one an hour for a new password.

**300 wrong passwords in 24 hours close a password** (online). This is the one limit that refuses, on purpose:

| Counted by | Past 300 |
|---|---|
| The username, whoever types it from wherever, on devices it wasn't used on before | Those devices can't sign in to that login with a password, even the right one |
| One device used before (or signed in) and its login: its sign-ins and the forms that ask for the password again | That device can't guess that password any more. Nobody else's tries touch this count |

- **It never touches** an address, the school, another login, a signed-in device, another device used before, or a login link.
- **It opens by itself** as tries become a day old. Refused tries aren't counted. Someone who keeps at it can close it again each day; a login link still gets the person in, and makes that device one used before.
- **It reads the same for a username nobody has.** No sum gets past it, and tries sent together are counted one by one.
- **The shared rack login:** a tablet a coach has signed in on counts as used before, since no login link can be sent for it. Any coach can read that password anyway.

**A link or sensor code** has no sum. One that names no real link is counted by address, 10 a minute, and then refused until the minute is up. One that names a **real** link or code is always checked, whatever else came from that address, up to 10 wrong a minute at that very link or code.

- **A device used before** carries a signed cookie, `ea_known`: the ids of the logins it has signed in as. It lets nobody in, scripts can't read it, it goes only to `/api/auth/`, and it lasts 180 days, past signing out. Signing in, using a login link or renewing a sign-in sets it.
- **Tries that came with a sum** are checked four at a time for the whole school and one at a time for one address, so they can't use up the server, and one address can't take every place. When there's no place the page waits a moment and sends the same answer again.
- **Never counted by what the caller makes up:** not the code typed, nor a tablet's device id. An IPv6 address counts as its whole /64 network.
- **The address** is the last entry of `X-Forwarded-For`, which the front door adds.
- **Shared by every worker**, in Postgres (`CACHES['attempts']`, table `sign_in_attempts`). Keys are SHA-256 digests, so a typed code is never stored. A try is counted before it is checked and taken off if it was right, so tries sent together can't slip past, and nothing is locked while a password is being checked.
- The cache (`basestation_config/attempt_cache.py`) only ever deletes **expired** counts when it gets full.

A local install counts only the Wi-Fi page this way. Its nginx slows the rest: 10 a minute per device (burst 5) on `POST /api/auth/login/`, `setup/`, `password/`, `code/` and `code/check/`. `scripts/check-security-patterns.py` fails if a route that takes something typed is missing from nginx's list.

## Tokens: rotation, blacklist and clean-up

| Token | Lasts |
|---|---|
| Access token | 8 hours |
| Refresh token, coach and common login | 7 days |
| Refresh token, athlete | 30 days (signs in on their own phone) |

- **Each renewal retires the old refresh token** (SimpleJWT's blacklist, `ROTATE_REFRESH_TOKENS` and `BLACKLIST_AFTER_ROTATION`). A copied refresh token stops working as soon as the real device renews.
- Two renewals of the same token at once can't both win: renewal locks the user row and checks the token again.
- **A refusal ends only the sign-in that was refused** (v0.20.5). A page left open with an older one can't end a newer one, in the browser or on the server; pressing Sign out still leaves nobody signed in on the device.
- **Sign out ends the sign-in on the server** (`POST /api/auth/sign-out/`, spec 18.2). Every token of one sign-in carries the same mark, and signing out refuses that mark from then on, so a copy taken from the device stops too. Other devices stay signed in. A device that is offline when somebody signs out forgets its sign-in, but can't tell the server; a new password ends every copy.
- The database keeps only each token's id, owner and final expiry, **never the usable token**.
- A new password, or a coach signing a common-login device out, refuses every earlier sign-in on its next request, and on renewal (`event_handler/authentication.py`).
- **Clean-up:** the publisher's daily clean-up runs `flush_expired_sign_ins` (`coach_auth.py`), which deletes expired token rows and their blacklist rows. An expired token is refused anyway, so its row only takes space.

## Safety copies

- **Signed.** Every copy ends with a signature made with a key only this server has (`scripts/remote/copy-signing.py`). Each school signs with its own key, worked out from the server's, so a school broken into can't sign as another. `eactl restore` and `restore-check` refuse a changed copy, and an unsigned one unless told `--unsigned`.
- **Loaded with one school's rights.** A copy is a list of database commands. It runs signed in as that school's own login, from a throwaway container that holds no other password, with psql's own commands switched off. `restore-check` uses a throwaway login too. eactl never works inside a school's database as the administrator.
- **Off the server, copies can't be deleted early**, once the storage is set up: it refuses until each copy's date, whoever asks, and the nightly job tries it every night. The copies are locked before they leave, with a key the server doesn't have, so nobody can read one there.
- **No secret is on a command line** in eactl or the set-up guides, where other logins on the server could see it.

## The broker's topic rules

The broker has separate doors, each with its own rules (`per_listener_settings true`).

| Door | Who | May do |
|---|---|---|
| Programs door, 1883 | Django and the workers (and, locally, the sensors on the gym's Wi-Fi) | Anything. Not reachable from outside |
| Screens door, 9001 | Every browser | **Read only**, exactly these topics: `edgeathlete/dashboard/state`, `edgeathlete/node/+/rep`, `edgeathlete/node/+/pulse`, `edgeathlete/rack/command`, and locally `edgeathlete/system/wifi`. Nothing can be sent |
| Sensors door, 9002 (remote only) | Each sensor with its own login | Send only its own `edgeathlete/node/<its id>/pulse` and `…/rep`. Nothing else, not even listening |

- The screens' rules are `k8s/app/base/browser.acl` (remote) and `mosquitto/browser.acl` (local). `scripts/check-browser-acls.py` checks both lists exactly.
- **Nothing named goes on the broker.** Screens hear "the room changed" and then ask the signed-in API. The broadcasts that once carried athlete names at Start Set, End Set and Back to set are gone.
- Sensor logins are kept by the broker's dynamic-security plugin. Django adds and removes them while it runs (`services/sensor_logins.py`). Re-claiming a sensor replaces its login and disconnects the old one. A sensor can't be called `django` or `admin`: those are the broker's own (`sensor_logins.usable_id`).

### Live connections

Online, the screens door has limits (v0.18.2). They're sized well above a full gym, where everyone comes from **one** address.

| Limit | Value | Where |
|---|---|---|
| Open at once, one address, one school | 600 (sensors counted apart) | Traefik, `k8s/cluster/live-limits.yaml` |
| New ones, one address, one school | 600 at once, then one more each second | the same |
| Open at once, one door, the whole school | 3,000 | `k8s/app/base/mosquitto-remote.conf` |
| Messages kept for a screen that dropped off | 100, for an hour | the same |

- **At a limit nobody is locked out for good.** Whoever is connected stays connected. A refused screen tries again every second by itself and gets in as soon as there's room. Saving sets doesn't use this channel.
- They are put on by `eactl apply-cluster`. Until then a school's live route goes without them, and `eactl update` says so.
- A gym box has none: only its own Wi-Fi can reach it.

## The page rules

The React image (`react/nginx.conf`) sends these with every page and file, on a gym box and online:

- **A Content-Security-Policy, switched on since v0.19.0** (watch-only in v0.18.2): scripts only from our own files, connections only to the page's own address (on a gym box also its broker's port and the tablet's wristband reader). The browser blocks anything else and names it in its console. The browser tests (`e2e/`) fail on anything blocked. To only watch again, name the header `Content-Security-Policy-Report-Only`.
- **No other site may show our pages inside its own**, files are only what their type says, and links out don't carry the page's address.
- Online, a browser that has visited a school uses only HTTPS for it for a year (`k8s/cluster/hsts.yaml`).

## Other limits

- **One rack update can add at most 50 reps** over the rack's count. More gets 400 before counting starts (`views.py`). A real set adds one rep per update.
- **A Training Block runs at most 52 weeks** (`services/cadence.py`), checked on save and before any date list is built for a preview or a schedule.
- **Athlete PDF reports** cover at most 92 days and have page and size ceilings.

## What may run in a school's space on the server

Every school has a space of its own on the server (a Kubernetes namespace). Each space has a **pod limit**, Kubernetes' own "baseline" rules: it refuses a program that asks for full rights over the server, or for the server's own files or network, whoever starts it.

- **Who has it.** `eactl new` turns it on for a new school. Every `eactl update` turns it on for a school that lacks it, and a release is the same update, so a school gets it with the first release that has this. Nothing restarts for it. A held school gets it from the same release, though its release doesn't move; `eactl suspend` turns it on too.
- **The release robot, the login that moves schools to a new release, can't take it off.** `k8s/cluster/school-namespaces.yaml` is a rule the server checks on every change it makes to a namespace: only a school's; only its release, held and status labels; and the limit may be turned on, never off or loosened. **`eactl apply-cluster` puts this rule on**; `eactl check` says when it is missing.
- **Proof.** `scripts/remote/tests/pod-limit.sh` makes a school with the release before, on a throwaway cluster, then updates it with the robot's real login, goes back and forward, suspends and reactivates it, and tries what the limit and the rule are there to stop.

## The usage recorder (spec 21)

The recorder is two scheduled jobs that write down what the server and each school used (`eactl apply-usage`; files in `k8s/usage/`). It runs from the schools' own app image with **settings and a login of its own** (`basestation_config/usage_settings.py`, the Postgres login `ea_usage`), never a school's. Everything it may do is a read.

### What it can reach in the cluster

| It can | It can't |
|---|---|
| **List** namespaces (to find the schools), nodes (their size and address), and metrics-server's CPU and memory figures | Change anything: every verb it has is a read |
| Read the kubelet's own figures through **`nodes/stats`** (disk use) | Use **`nodes/proxy`**, which could reach into pods. The kubelet's pod list and run paths answered it 403 when tried |
| | Read a **Secret**, a pod's contents, or run anything in a pod (`exec`) |

### What it can reach in Postgres

- **Its own database**, `ea_usage`, where it keeps its five-minute samples and its daily rows.
- **In a school's database, one table**: the school's day counts (`event_handler_usageday`, numbers only: athletes, sessions, sets, reps, coaches). It can open the database only to read that table. It **can't read a row of any other table** of a school: the school's database grants it nothing else. Like any login that can open a Postgres database, it can see the database's table names and their approximate sizes (Postgres's own catalogue: about how many rows, how many bytes), never what is in them. The school writes its own counts, so one counting rule lives in the school's code and nothing but those five numbers a day leaves it. A school's grant to it comes from the school's own migration, from `eactl new` and from `eactl restore` (a restore makes the database anew).
- **No school's login can open `ea_usage`.**
- **Reports only read.** `eactl load` works in a pod of its own, for that one report: signed in as the recorder with every transaction read-only (Postgres refuses it a write), holding no key to the cluster, gone when the report is printed.
- A server's "database size" is given only for databases the recorder may open (the schools' and its own). A bigger right (`pg_read_all_stats`) would let it read other sessions' queries, so it isn't given.

### What it reads over the network (traffic and doors)

- **A door counter inside each school's broker container** (`k8s/app/base/door-count.sh`, started in the background by the broker's container and started again if it stops). Not a container of its own: a failing container takes the whole pod out of "ready" and the broker's address with it (checked on k3s 1.36), while this can fail without touching the broker (checked by `usage-in-cluster.sh`). It counts only: every 5 seconds it reads the kernel's table of connections and counts how many are open at the programs, screens and sensors doors, and it keeps the last 5 minutes' peak. **It reads no message.** It answers those numbers on port **9180**, inside the cluster, to anyone who asks (it holds nothing else). It runs as the broker's own user, not root (switched to with `su` by the container's start-up line). It uses the broker's own image, so nothing new is downloaded. It arrived with v0.21.0.
- **Traefik's metrics Service** (`traefik-metrics`, in `kube-system`): Traefik's own byte counters, as a name the recorder can ask inside the cluster. Numbers only. It is a ClusterIP Service with no ingress, so nothing outside the cluster reaches it. Inside the cluster, any pod can read it today (every school's namespace name and its traffic), as any pod can reach the door counters on 9180: both belong with the roadmap's NetworkPolicy item (spec 15c finding 5).
- **No new cluster right.** Traffic and doors come over the network. The broker pod's network figures come from `nodes/stats`, which the recorder already had.

**Not closed here: the cluster's network.** Like every pod today, the recorder's pod could reach any school's broker programs door (1883, anonymous) and the shared Postgres's port over the network; no NetworkPolicy keeps schools apart yet. That is the roadmap's NetworkPolicy item (spec 15c finding 5), not part of spec 21. The rights above are what it is *given*.

**Not measured:** the broker's disk. A read-only recorder can't measure it without reaching school files, so the report says "not measured".

**Proof:** `scripts/remote/tests/usage-in-cluster.sh` starts a throwaway k3s in Docker, applies the real files and checks, as the recorder's login, what it may and may not do in the cluster and in Postgres, including loading a copy where its login does not exist. It isn't in CI, and it has not been run against a real server. The recorder's own tests run in CI. Decision record 023 has each call and why.
