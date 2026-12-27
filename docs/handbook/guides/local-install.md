<!--
this guide — the operator's manual for the base station.
Deliberately SHORT at the top: the install is two commands, and a page that buries
them under a wall of reference is a page nobody reads to the end. Everything else is
still here, folded into dropdowns, so the page skims in a minute and still answers
the 2am question. If you add to this file, add inside a dropdown.
-->

# Local install

:::{note}
Day-to-day operation. For the decisions behind this setup — the install location, the
Wi-Fi agent, why a failed access point does not stop the app — see {doc}`../../journal/core/local/base-station`.
:::

The whole system runs as one Docker stack on the base station. No cloud, no internet
dependency, no subscription: the box broadcasts its own private Wi-Fi and serves
everything itself.

## Install it

```bash
scp scripts/basestation/bootstrap.sh edgeathlete@basestation:/tmp/
ssh -t edgeathlete@basestation 'sudo bash /tmp/bootstrap.sh'
```

The first run prints **this machine's own public key** and waits. Add it on GitHub —
the repo → **Settings → Deploy keys → Add deploy key** — and leave **"Allow write
access" unchecked**. Then press Enter and it carries on.

:::{note}
**Why not a `curl … | sudo bash` one-liner?** There used to be one, and it needed the
repo to be public. This one is private, and GitHub answers an anonymous download from
a private repo with a 404 — so the old one-liner would hand `sudo bash` an empty
script, which does nothing and says nothing. `-t` on the `ssh` matters: without a
terminal there is nothing to wait on, so it prints the key and stops.
:::

**To update later: `ea-update`.** Re-running this file also works — it is not
one-shot.

Three scripts, in order:

| | |
|---|---|
| `scripts/basestation/bootstrap.sh` | installs git, enrols this machine's deploy key, clones to `/srv/edge-athlete/Edge-Athlete`, hands off |
| `scripts/basestation/setup.sh` | Docker, Chromium, the Wi-Fi config, the boot service, the short commands |
| `scripts/basestation/startup.sh` | runs on every boot: access point up, then the stack |

Then change the Wi-Fi password — it ships as a default:

```bash
sudo nano /etc/edgeathlete/basestation.conf
sudo systemctl restart edgeathlete.service
```

Join the **EdgeAthlete** network and open **http://basestation**.

## Claim it: the first administrator

A new base station has **no logins at all**, and it will not show the app until
somebody claims it. Every device that opens it, rack tablets included, sees **Set up
this installation**.

1. On the base station itself, print a one-time setup code:

   ```bash
   docker compose exec django python manage.py setup_code
   ```

   It is shown only on that terminal, works once, and expires after 24 hours. Running
   the command again replaces the code, which is also how you cancel one that the
   wrong person saw.
2. On any device on the network, open **http://basestation**. Type the code, choose a
   username and a password, and press **Create administrator**.
3. You are signed in to the coach workspace. The setup screen never appears again.

**Why a code.** Without it, whoever opened the website first would own the gym's
system. The code proves the person setting it up could reach the machine. Only a
scrambled copy of it is stored.

### Adding the other coaches

Open the menu in the top-left corner and choose **Coaches** (administrators only).
**Add coach** asks for the coach's name and shows a **login code once**, like `K7QM-4TXP`.
Read it out or pass it to that coach alone (not in a group chat: whoever enters it becomes a
coach). On the sign-in screen they press **Have a login code?**, type it, and choose their
own username and password. The code works once and stops after 24 hours; until it is used
the coach shows as **Invited**, with **Cancel invitation**.

This is a base station's way. A school online sends a **login link** instead, copied or
emailed; each installation accepts only its own kind.

A coach who forgot their password gets a code too: **Reset password** in the ⋮ on their row. It
keeps the same login (their groups and training blocks stay theirs), and their old password
keeps working until they use the code. A code stops working if the administrator who made it is
deactivated or loses the role, and you can stop an invitation yourself with **Cancel
invitation** in its ⋮. From the same page an administrator can deactivate a
coach who has left. A coach is deactivated, never
deleted, so their name stays on what they made.

### The founding administrator

Any administrator can make another coach one. But nobody can change a login that was an
administrator before they were: not make or remove it as administrator, deactivate it, reset it or change its email.
What counts is the first time a login ever became an administrator; losing it and getting it back
changes nothing. So a newer login that gets stolen can't lock an older one out. **Coaches** never says
who came first: every administrator reads **Admin**, and a press that isn't allowed says "You can't
change this login. Your account hasn't been an administrator as long as theirs."

Whoever claimed the base station came first: its **founding administrator**. Only the commands
below say who that is. An administrator's own password isn't reset from **Coaches** on a base
station; it takes the machine (below).

### Commands that only work on the machine

Anything an administrator cannot do from the website takes access to the box, on
purpose.

| Situation | Command |
|---|---|
| A brand-new base station needs its first administrator | `docker compose exec django python manage.py setup_code` |
| Who is the founding administrator, and who was an administrator before whom? | `docker compose exec django python manage.py founding_admin` |
| Someone else should be the founding administrator (first, before every other), or none is recorded | `docker compose exec django python manage.py founding_admin --set <username>` |
| The founding administrator is locked out | `docker compose exec django python manage.py founding_admin --recover` (prints a code to read out to them) |
| **Someone broke into a coach's login** | `docker compose exec django python manage.py reset_coach_logins` (steps below) |
| Another administrator forgot their password | `docker compose exec django python manage.py changepassword <username>` |
| **An upgraded base station has coaches but no administrator** | `docker compose exec django python manage.py make_admin <username>` |
| The only administrator forgot their password, or shows **Needs a reset** with no other administrator to give them a code | `docker compose exec django python manage.py changepassword <username>` (an online school: `eactl shell "Name"`, then `python manage.py changepassword <username>`) |

`make_admin` promotes a login that already exists; it never creates one or touches a
password. It refuses a deactivated login unless you add `--reactivate`. **Coaches**
appears in that coach's menu the next time they reload the workspace.

**If someone broke into a coach's or administrator's login**, do these in order:

1. Check who the founding administrator is with `founding_admin`, and have them beside you or on the phone.
2. Run `reset_coach_logins`. Every coach is signed out and no old password works. It asks for a
   reason and a phrase typed back, then prints a report and a code for the founding administrator.
3. Read the report with them: is every administrator real, and was every new login asked for?
4. They press **Have a login code?** on the sign-in screen, choose a password, and open **Coaches**.
5. They remove whoever shouldn't be there, then give the others a reset code one at a time. Another
   administrator's takes `changepassword` on the machine, which also signs their devices out.
6. If the Wi-Fi password may be known too, change it on **Room Layout**.

Putting back a database copy from before this brings the old passwords back: run it again after.

:::{note}
**Upgrading a base station that is already in use.** Updating keeps every existing
coach login and its password, and nobody is asked for a setup code. If the login you
have been using was the demo one, it is already an administrator. If nobody sees
**Coaches** in their menu after the update, run `make_admin` for whoever should.

The update to v0.18.1 records the founding administrator: whoever claimed the base station. If it
can't tell who that was, it records nobody and prints so; run `founding_admin --set <username>`. The
other administrators are put in order by when their logins were made, the only date there is. If
that's wrong, run `--set` for each of them, the newest first and the founding administrator last.

A coach who had been given a temporary password and never changed it can't sign in with it
after the update that brought login codes (v0.17.0): it is switched off, because someone else knows it.
Their row on **Coaches** says **Needs a reset**; press **Reset password** in its ⋮ and give them the
code. Their login, groups and blocks are unchanged. **This includes administrators:** if the only
administrator was still on a temporary password, nobody can open Coaches afterwards; run
`changepassword` for them on the machine (table above).
:::

## The short commands

On the box, from any shell. No sourcing, no re-login.

| | |
|---|---|
| `ea-update` | pull latest code and rebuild |
| `ea-seed` | load the demo session, athletes and coach |
| `ea-sim` | start the fake rack sensor |
| `ea-reset` | tear the stack down, update, and bring it back up (database kept) |
| `ea-reset-hard` | same, and wipe the database too (then re-seed) |
| `ea-kiosk-exit` | leave a full-screen screen for the desktop |
| `ea-help` | the full list |

`ea-reset` is the "just make it work again" command: it removes the running
containers (the step `ea-update` deliberately skips — a rebuilt image does not
restart a running container), pulls latest code, and starts fresh containers
from the freshly built images. `ea-reset-hard` adds `-v` to the compose down, so
the postgres volume is deleted too and the demo data is re-seeded — which means
re-assigning any NFC wristbands afterwards (the seeder does not set them).

Rack screens get their own smaller set — `ea-update`, `ea-restart`, `ea-rotate-left` (or `right`, `normal`, `inverted`), `ea-kiosk-log`, `ea-kiosk-exit`.
Same names, different device, different behaviour. See {doc}`../../journal/core/local/base-station`.

## On a monitor

Plug one in and it boots to the wall display, no password. Three launchers are in the
app list — Wall Display, Rack Screen, Coach — all opening full-screen.

Two limits worth knowing before you debug something that is not broken:

- **Full-screen here is not a cage.** Hover the top edge for the toolbar, F11 to
  leave, close to close. Only real rack screens in the gym are locked, and only those
  reopen themselves — that is what `ea-kiosk-exit` is for.
- **These launchers use `localhost`, and gym screens do not.** `localhost` is a
  trusted origin, so the offline cache and app install work here and are switched off
  over `http://basestation`. **A bug that reproduces on a rack but
  not on this machine is often that difference, not a coincidence.**

## Rack screens

A rack screen is the other half of a gym, and it has its own page:
{doc}`rack-screen`.

Worth knowing from here: it is a **client**, not a second server. It joins this
base station's Wi-Fi and boots into a locked browser — no Docker, no database, no
access point of its own. Its setup installs no Bluetooth agent (the WT901 sensor is
retired); the NFC wristband reader is the only host agent.

A new tablet opens on **Set up this rack** and makes its own rack. A new sensor shows up
by itself on its first pulse: it appears in **Room Layout** named by its ID until a coach
names it. Nothing is numbered or registered by hand.

```bash
scp scripts/rack-screen/rack-bootstrap.sh pi@<screen>:/tmp/
ssh -t pi@<screen> 'sudo bash /tmp/rack-bootstrap.sh'
```

Use whatever account the screen was imaged with in place of `pi`. Like the base
station, the first run prints the screen's public key and waits while you add it as a
read-only deploy key.

**To update later: `ea-update`** on the screen.

⚠️ **Run that on the screen, not here.** The two `ea-update` commands resolve to
different bootstraps, and installing the base station's on a tablet would give it a
server it has no use for and stand up a second access point competing with the real
one for the air the gym runs on.

## Reference

Everything below is folded away on purpose. Open what you need.

:::{dropdown} The services, and what each one does

Every service is defined in `docker-compose.yml` and shares one private Docker
network, so services reach each other by name (e.g. `postgres`, `mosquitto`).

| Service | Port(s) | Purpose |
|---|---|---|
| `postgres` | 5432 (internal) | PostgreSQL database — the single source of durable data. Only set-level data is ever written here. |
| `mosquitto` | 1883 (MQTT), 9001 (MQTT-over-WebSockets) | The message broker. Nodes + Django use 1883; browsers connect directly to 9001. |
| `django` | 8000 (internal) | The web/REST server (Gunicorn). Handles all `/api/` and `/admin/` requests, and applies database migrations before it starts. |
| `mqtt-listener` | — | The ONE MQTT subscriber process. Listens to node pulse topics and updates node health. |
| `monitoring-publisher` | — | Tells the screens to fetch again: it reads the changes Django saved and publishes one short live message for each. |
| `react` | 80 (internal) | Builds the front-end to static files and serves them via its own Nginx. |
| `nginx` | 80 (published) | The front door. Routes `/api/`, `/admin/`, `/static/*` to Django and everything else to React. |
| `seed` | — | **On demand only.** Fills an empty database with a demo gym. Profile-gated, so `docker compose up` never starts it. See **Seeding demo data** (in Reference, below). |
| `simulator` | — | **On demand only.** A fake rack sensor for demos without hardware. Also profile-gated. See **Running a demo without hardware** (in Reference, below). |

> There is exactly ONE MQTT listener service (`mqtt-listener`). The reference
> project ran a second, duplicate listener — it has been removed here.
:::

:::{dropdown} Running the tests — read this before trusting a green run
**The Django image contains a *copy* of the source. There is no live mount.** So this
tests whatever you last built, not what is on disk:

```bash
docker compose run --rm django python manage.py test event_handler
```

Edit a file, run that, and you can get a confident pass that never saw your change.
It has already happened once during this project: a whole suite reported OK while the
edit under test was not in the image.

Build first, every time:

```bash
docker compose build django
docker compose run --rm django python manage.py test event_handler
```

The frontend has no such trap — Vite reads the working tree directly:

```bash
cd react && npx vitest run
```

**This does not affect the base station.** `ea-update` runs `setup.sh`, which builds
the images as part of provisioning, so a deployed box is always on current code. The
trap is local development only.

Why it is worth a note rather than a fix: the failure mode is a **passing** test run.
Nothing errors, nothing looks wrong, and the result is wrong in the direction you were
hoping for — which is the hardest kind to catch by noticing.
:::

:::{dropdown} Start, stop, and watch logs

From the repo root (where `docker-compose.yml` lives):

```bash
# Start the whole stack (build images the first time or after changes)
docker compose up --build          # add -d to run detached in the background

# Stop it (containers stop, data volumes persist)
docker compose down

# Stop AND wipe the database volume (destructive — fresh start)
docker compose down -v

# Watch logs for one service
docker compose logs -f django
docker compose logs -f mqtt-listener
```

First boot builds the Django and React images. The `django` container runs the
database migrations before it starts serving. The app is reachable at
`http://<pi-ip>/` (or `http://localhost/` on the dev host).
:::

:::{dropdown} Demo data: what seeding creates

A freshly migrated database is empty — no athletes, no session, and no coach
login, so `/coach` cannot even be signed into. One command fills it:

```bash
docker compose run --rm seed
```

That gives you a running Training Session ("Demo session — Lower + Push"), a Training
Group of four athletes ("Demo Squad"), the plan they train, recorded reference maxes,
a few already-finished sets, a simulated sensor on rack 1, and the demo coach login
(`coach` / `coachpass`).

**That login has a public password, so it is for development only.** Normal start-up
never creates it, and the command that does refuses to run unless `DEBUG` is on. The
`seed` service carries an explicit override, because asking for demo data by name is
asking for a demo box. Never seed a base station a real gym uses; claim it with a
setup code instead (see "Claim it" above).

**`seed` is a one-shot, and it is invisible to `docker compose up`.** It carries a
Compose *profile*, which means the service does not exist unless you name it —
demo data can never appear on its own at boot.

Running it again is safe. The seeder converges instead of piling up: it reuses its own
group, plan and session rather than making a second one. It never ends a session it
didn't make: if a real one is running, it stops and says so. It also stops if a real
athlete already has one of its names.

> **`--reset` starts the demo over.** It removes only the seeder's own rows (the athletes
> marked as simulated, and the demo-only group, plan and session names), then builds them
> again:
>
> ```bash
> docker compose run --rm seed python manage.py seed_active_session --reset
> ```
:::

:::{dropdown} Running a demo with no hardware

The `simulator` service is a fake rack sensor. It publishes the same pulse and
rep messages a real node would, on the same topics, so the tablet and the wall
display can be demoed with nothing bolted to a rack.

```bash
docker compose --profile demo up -d simulator     # runs until you stop it
docker compose logs -f simulator                  # watch it decide
docker compose --profile demo down simulator      # stop it
```

**It stays quiet until the rack is actually being used.** By default the rep
stream is gated on a set being open at the linked rack, so a demo reads like
this:

| What the room is doing | What the node publishes |
|---|---|
| No training day running | pulses only |
| Day running, nobody at the rack | pulses only |
| Athlete checked in, between sets | pulses only |
| **Set open at that rack** | **pulses + reps** |
| Set ended | pulses only |

The heartbeat never stops, on purpose — pulses are how Django knows the node is
alive, so going quiet on those would make an idle rack look like a dead one.

The rack it watches comes from the **node's own database row**, re-read every
couple of seconds. Link the sensor to a rack mid-demo and it wakes up on its
own; there is nothing to restart.

Loosen the gate with `--active-when` if you want a chattier demo:

| Mode | Publishes reps when |
|---|---|
| `lifting` *(default)* | a set is open at the rack |
| `checkin` | anyone is checked in there, set or no set |
| `always` | never pauses — the behaviour from before the gate existed |

Simulating a second rack needs no compose edit:

```bash
docker compose run --rm simulator python manage.py simulate_node --node-id rack_2
```

> The gate reads the database directly rather than calling
> `GET /api/sessions/active/status/`. It is a management command, so it is
> already inside the ORM — the HTTP route would be the same rows with a web
> server and a base URL in the way. It reuses `active_session()` for "which session
> is live", so it can never disagree with the screens about that.
:::

:::{dropdown} Database migrations and rollback

Migrations apply automatically on Django boot. To roll one back, migrate the app
to the migration you want to land on — Django reverses everything after it:

```bash
# Roll back to a specific migration (undoes every later one for this app).
# Example: undo the AthleteReferenceMax table (0003) and land on 0002.
docker exec edgeathlete-django python manage.py migrate event_handler 0002_set_weight_lbs

# See what's applied / what a rollback would undo
docker exec edgeathlete-django python manage.py showmigrations event_handler
```

There are no separate "down" files — each migration reverses itself. Schema
migrations (add/drop a table or column) roll back cleanly. The one thing to
watch: a **data** migration (one that moves or backfills rows, `RunPython`) only
reverses if someone wrote its reverse step — otherwise it's one-way.

**More than twenty of them move data.** Each file says at its top what it moves and why. To
list them:

```bash
grep -l RunPython django/event_handler/migrations/*.py
```

They come in three kinds:

| Kind | Examples | Going back |
|---|---|---|
| Moves something and can put it back | `0005` (typed movement names → the catalog), `0015` (one coach per group → several), `0038` (which reps count), `0053` (one name → first and last), `0062` (one block of notes → separate notes) | The old form is written back |
| Fills in a new column | `0013` (last edited), `0031` (rack names), `0065` (the founding administrator) | Nothing to do: rolling back drops the column |
| Clears something for good | `0018` and `0019` (doubled or unsafe sensor links), `0022` (doubled rack screens), `0033` (retired Bluetooth sensors), `0064` (temporary passwords) | Not restored. Use a database copy from before, or set it up again |

Anything you add from here needs the same treatment — see
{doc}`database-changes`, which is the full
guide to changing this schema safely.
:::

:::{dropdown} Config files, and where they live

| File | What it controls |
|---|---|
| `.env` | Real runtime values (DB login, MQTT host, Django secret). **Gitignored.** |
| `.env.example` | Committed template of `.env` with blank values. |
| `docker-compose.yml` | Which services run and how they're wired together. |
| `mosquitto/mosquitto.conf` | The broker's two listeners: 1883 (MQTT) + 9001 (WebSockets). |
| `nginx/nginx.conf` | Reverse-proxy routing: `/api/`, `/admin/`, `/static/*` → Django, `/` → React. |
| `django/basestation_config/settings.py` | Django configuration (reads everything from `.env`). |
:::

:::{dropdown} MQTT test commands

Run these on the base station itself. The WebSockets door (9001) only lets screens listen, never publish. Online is different: see
{doc}`../../journal/stack/mosquitto`.

```bash
# Watch every Edge Athlete topic (run in its own terminal)
mosquitto_sub -h localhost -t 'edgeathlete/#' -v

# Publish a fake pulse and confirm the subscriber above sees it
mosquitto_pub -h localhost -t edgeathlete/node/test/pulse -m '{}'
```

Browser check (proves the 9001 WebSockets door works — this is the path all
three screen types use). In a browser JS console with an `mqtt.js` client:

```js
const c = mqtt.connect(`ws://${location.hostname}:9001`);
c.on('connect', () => c.subscribe('edgeathlete/node/test/pulse'));
c.on('message', (t, m) => console.log(t, m.toString()));
// then, from a terminal:
//   mosquitto_pub -t edgeathlete/node/test/pulse -m '{}'
// the console should log the message.
```
:::

:::{dropdown} When something is wrong

Every one of these has actually happened. They are ordered by how often.

**`ea-update: command not found`**
The commands are symlinks in `/usr/local/bin` pointing at `scripts/basestation/ea.sh`.
If they are missing, the last `setup.sh` did not finish. Re-run the install command —
it is not one-shot — or call the script directly:
`sudo /srv/edge-athlete/Edge-Athlete/scripts/basestation/ea.sh update`.

They used to be shell *functions* dropped in `/etc/profile.d`, which only login shells
read. That is why this used to come back after every reboot. If it still does, you are
running an old install.

**HTTP 502 on some pages, usually the coach ones**
Nginx is up and Django is not. Almost always a container that failed to restart after
an update:

```bash
cd /srv/edge-athlete/Edge-Athlete
sudo docker compose ps          # anything not "running"?
sudo docker compose logs django --tail 50
```

**The demo runs, but no reps arrive**
Check the simulator is actually saying something:

```bash
ea-sim-log
```

A sensor shows up by itself on its first pulse. Confirm it's listed under **Sensors** in
**Room Layout** and linked to the rack you're looking at. A sensor linked to no rack looks
perfectly healthy in its own log. The simulator also sends no reps until a set is open at its
rack (see **Running a demo with no hardware**).

**A rebuild "succeeded" but behaviour did not change**
Two separate traps, both silent:

- The Django image **bakes the source in**. There is no volume mount, so editing a
  file changes nothing until `sudo docker compose build django`.
- `docker compose build` **skips profile-gated services**. The seeder and the
  simulator sit behind `--profile seed` and `--profile demo`, so a plain build leaves
  them on whatever code they were last built with — which can be months old. `ea-seed`
  and `ea-sim` now build their own image first; a hand-run `docker compose` will not.

**The box takes about two minutes to boot**
It is waiting on a network service that manages nothing here. `setup.sh` masks
`systemd-networkd-wait-online` for this reason. If a machine still stalls:

```bash
systemd-analyze blame | head
```

**No EdgeAthlete Wi-Fi network**
The adapter cannot do AP mode, which cannot be scripted around. The app still comes up
over a cable — the startup log says so plainly rather than failing silently:

```bash
sudo journalctl -u edgeathlete.service -e
```

**Works on the base station's own screen, broken on a rack**
Check the address bar before anything else. The local launchers use `localhost`, which
browsers treat as a trusted origin; rack screens use `http://basestation`, which they
do not. The offline cache and app install are switched off on the second
one. This difference is a real cause of "it only breaks in the gym", not a coincidence
— {doc}`../../journal/core/rack-screen` has the full reasoning.

**The wall display sits on stale numbers**
It refetches when the server announces a change. It also checks on its own: every 90
seconds while it's connected to the live messages, every 20 while it isn't. If it's stuck for
longer than that, reload it.
:::

:::{dropdown} Install reference: paths, service, first-boot flags

One command on a fresh machine. It installs Docker, pulls the code, writes the
boot service, and builds the stack:

```bash
scp scripts/basestation/bootstrap.sh edgeathlete@basestation:/tmp/
ssh -t edgeathlete@basestation 'sudo bash /tmp/bootstrap.sh'
```

The first run prints **this machine's own public key** and waits. Add it on GitHub —
the repo → **Settings → Deploy keys → Add deploy key** — and leave **"Allow write
access" unchecked**. Then press Enter and it carries on.

:::{note}
**Why not a `curl … | sudo bash` one-liner?** There used to be one, and it needed the
repo to be public. This one is private, and GitHub answers an anonymous download from
a private repo with a 404 — so the old one-liner would hand `sudo bash` an empty
script, which does nothing and says nothing. `-t` on the `ssh` matters: without a
terminal there is nothing to wait on, so it prints the key and stops.
:::

**To update later: `ea-update`.** Re-running this file also works — it is not
one-shot.

| | Path |
|---|---|
| The install | `/srv/edge-athlete/Edge-Athlete` |
| This machine's Wi-Fi settings | `/etc/edgeathlete/basestation.conf` (**not** in git) |
| Boot service | `edgeathlete.service` |

Then, before the gym uses it:

```bash
sudo nano /etc/edgeathlete/basestation.conf   # AP_PASSWORD is still the default
sudo systemctl restart edgeathlete.service
```

Nothing depends on which user is logged in, and the scripts work from wherever
the repo was cloned. Full detail — including what to do when the access point
won't start — is in {doc}`../../journal/core/local/base-station`.

The Wi-Fi password is on **Room Layout**'s **Rack Wi-Fi** card: every coach can see it
behind **Show**, and an administrator can change it (with their own password to
confirm). The change applies live via a host agent and **disconnects every device** —
tablets, wall display, and each rack Pi — which must then rejoin by hand; every rack
tablet and TV shows the new password just before dropping, and the tablet that made the
change keeps it on screen for two hours. It's a walk-around; do it between sessions. See "Changing the Wi-Fi password" in
{doc}`../../journal/core/local/base-station`.
:::

:::{dropdown} The long-form first install, step by step

Clean Linux machine to a running base station. Run the same command again later to
**update** a box — it is not one-shot.

### Before you start

- **Debian or Ubuntu** on the mini PC (x86).
- A **Wi-Fi adapter that supports AP mode** — the base station broadcasts its own
  network, so setup refuses without one. Check: `iw list | grep -A5 "Supported interface modes"` (look for `AP`).
- **Internet for the install only** (to pull Docker + build images). It runs fully offline after that.
- **sudo/root** access.

### 1. Install — copy the bootstrap over and run it

```bash
scp scripts/basestation/bootstrap.sh edgeathlete@basestation:/tmp/
ssh -t edgeathlete@basestation 'sudo bash /tmp/bootstrap.sh'
```

The first run prints **this machine's own public key** and waits. Add it on GitHub —
the repo → **Settings → Deploy keys → Add deploy key** — and leave **"Allow write
access" unchecked**. Then press Enter and it carries on.

:::{note}
**Why not a `curl … | sudo bash` one-liner?** There used to be one, and it needed the
repo to be public. This one is private, and GitHub answers an anonymous download from
a private repo with a 404 — so the old one-liner would hand `sudo bash` an empty
script, which does nothing and says nothing. `-t` on the `ssh` matters: without a
terminal there is nothing to wait on, so it prints the key and stops.
:::

**To update later: `ea-update`.** Re-running this file also works — it is not
one-shot.

Installs git + Docker + NetworkManager, clones the repo to
`/srv/edge-athlete/Edge-Athlete`, generates a unique `SECRET_KEY`, detects the
Wi-Fi adapter, installs the boot service, and builds the stack. Slow the first
time — it's building images.

### 2. Set the Wi-Fi password

Ships as `ChangeMe123!` — change it before anything real:

```bash
sudo nano /etc/edgeathlete/basestation.conf
```

Edit the `AP_PASSWORD` line, save, exit. (Can also be done later from the coach page.)

### 3. Start it

```bash
sudo systemctl start edgeathlete.service
```

Brings up the "EdgeAthlete" Wi-Fi and all the containers. Comes up on its own after every reboot from here on.

### 4. Connect and open

Join the **EdgeAthlete** Wi-Fi (password from step 2), then open:

```
http://basestation
```

The first time, it shows **Set up this installation**. Print the setup code on the
base station and create the first administrator:

```bash
cd /srv/edge-athlete/Edge-Athlete && docker compose exec django python manage.py setup_code
```

There is no default login. (A demo box filled in step 5 also gets `coach` /
`coachpass`; a real one must not be seeded.)

### 5. Fill it with demo data (optional)

Empty database otherwise. From the repo folder:

```bash
cd /srv/edge-athlete/Edge-Athlete && docker compose run --rm seed
```

A live session, the team, plans, and some finished sets.

### 6. Fake a rack sensor for a demo (optional)

No hardware needed — publishes reps only while a set is open at rack 1:

```bash
cd /srv/edge-athlete/Edge-Athlete && docker compose --profile demo up -d simulator
```

### Quick checks if something's off

All seven containers up (`postgres`, `mosquitto`, `django`, `mqtt-listener`,
`monitoring-publisher`, `react`, `nginx`):

```bash
cd /srv/edge-athlete/Edge-Athlete && docker compose ps
```

App healthy:

```bash
curl -s http://localhost/api/health/
```

Boot script output (AP + stack startup):

```bash
sudo journalctl -u edgeathlete.service -e
```

> **The one thing that can't be scripted around:** steps 1 and 3 need that Wi-Fi
> adapter to do AP mode. If it can't, the app still comes up (reachable over a
> cable), but there's no gym Wi-Fi — the startup log says so plainly. Everything
> else is hands-off.
:::

:::{dropdown} Architecture diagram

Everything in the dashed box is one Docker stack on the one machine.

```mermaid
flowchart TB
    N["Sensor node<br/>(a Wi-Fi sensor, or ea-sim)"]

    subgraph BOX ["the base station — one machine, one Docker stack"]
        direction TB
        M["Mosquitto<br/>broker"]
        D["Django"]
        P[("PostgreSQL")]
        X["Nginx :80"]
        M -->|"heartbeats ONLY"| D
        D --> P
        X -->|"/api"| D
        M -.->|"MQTT over WebSockets :9001"| X
    end

    R["Rack screen"]
    W["Wall display"]
    C["Coach tablet"]

    N -->|"one message per rep, :1883"| M
    M ==>|"reps"| R
    R ==>|"the whole set, in one POST"| X
    X --> W
    X --> C
```

Two things in that picture do most of the explaining:

**Reps never reach the server one at a time.** Follow the thick line: a rep goes from
the node to the broker to the rack screen and stops there. The screen writes it to
browser storage as it arrives, and only when the set ends does it POST the whole set
in a single request. The database gets **one write per set**, not one per rep — and a
Wi-Fi drop mid-set loses nothing.

**Django is not in the live path.** The only node traffic it listens to is heartbeats.
The screens talk to the broker directly, and there is no WebSocket layer in Django;
adding one was considered and rejected. {doc}`../../journal/core/real-time` covers why.
:::
