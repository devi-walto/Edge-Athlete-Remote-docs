<!--
this guide — running the remote server day to day, and setting up a new one.

Day to day is at the top because it's what you'll open most. Setting up a new
server is below it, once per machine. Like the local install guide, the detail
is folded into dropdowns so the page skims in a minute. Add inside a dropdown.
-->

# Remote server

:::{note}
How to run it. For why it's built this way (k3s on the Dell, Traefik, one database per school, demo school first), see {doc}`../../journal/core/remote/hosting` and {doc}`../../journal/core/remote/releases`. Every command is in {doc}`../reference/eactl`.
:::

Everything happens **on the server**, over SSH through Tailscale:

```bash
ssh <you>@<server>
eactl list
```

## Day to day

| I want to… | Run |
|---|---|
| see every school | `eactl list` |
| check one school | `eactl status "Name"` |
| add a school | `eactl new "Name"`, then `eactl setup-code "Name"` |
| ship a release | nothing: it deploys itself once its tag reaches `main` |
| get the athletes' link | `eactl get-session-link "Name"` |
| run a demo | `eactl seed "Demo U"`, then `eactl sim "Demo U" --phantom` |
| take a safety copy | `eactl backup "Name"` |
| read a school's logs | `eactl logs "Name" django -f` |
| stop a school, keeping its data | `eactl suspend "Name"`, then `eactl reactivate "Name"` |

::::{dropdown} Add a school
1. **Make it:** `eactl new "Lincoln High"`. It's live at `<short name>.<your domain>` over HTTPS within a minute or two: the domain's wildcard record and wildcard certificate already cover it, so there's no DNS or certificate step. `eactl status "Lincoln High"` shows when every part is up.
2. **Issue its setup code:** `eactl setup-code "Lincoln High"`. Send the code to the school's coach.
3. **The coach claims it:** they open the school's address, type the code on the first-run screen, and make the first administrator login. Until then, nobody can do anything there.

**A demo school** gets `--canary` so it's updated first on every deploy: `eactl new "Demo U" --canary`.

**An address outside your domain** (`--address`) gets a certificate of its own, and needs its DNS record leading to the server first. **Not working yet:** that certificate is checked over port 80, which now only redirects to HTTPS, so the request fails until port 80 lets Let's Encrypt's check through.

**Moving a school to its address under the domain** (one made before the wildcard): `eactl move "Demo U"`. It answers at both addresses until you've checked the new one, then `eactl move "Demo U" --finish` retires the old one.
::::

::::{dropdown} Ship a release
**Normally there's nothing to type.** Pull request into `SprintBranch`, CI green, merge, tag the merge (`v0.8.3`). When "Move main forward" brings the tag to `main`, GitHub builds the images and the runner on the server moves every school to it, demo first. **The demo steps through every released version it hasn't run yet**, oldest first, so each one is proved to start (and to migrate from the one before, which a rollback to it relies on); every other school then jumps straight to the newest. If a step breaks, the demo's code goes back to the last version that worked (eactl warns if the broken one had already changed its database: see "Roll a school back"), no other school is touched, and the run fails naming the version. Watch it under the repo's **Actions** tab. The release page publishes itself once every school is on it.

**By hand**, if the runner is down:

```bash
eactl update --all v0.8.3
```

**One school only:** `eactl update "Name" v0.8.3`.

**A version that won't start on the demo blocks every release after it** (each one steps the demo through it again). Once you've decided to skip it, move the demo past it by hand, which never steps: `eactl update "Demo U" v0.12.0`, then let the next release go out as usual.

**Roll a school back:** `eactl update "Name" v0.8.2`. It checks which database changes v0.8.2 doesn't know about, offers to undo them behind a safety copy, and **holds** the school so the next deploy doesn't move it forward again. `eactl unhold "Name"` when it's fixed.

**When an update breaks, the code goes back but the database doesn't.** If the broken version had already changed the database, eactl says **"its DATABASE is not"** and lists the changes. The older version may then fail (v0.16.2 can't sign anyone in after v0.17.0's change). Two ways out: release a fixed version and update the school to it (loses nothing); or, if people can't wait, `eactl restore "Name"` with a copy from before the update (an update takes none itself, so usually last night's: "Bring back last night's copy"), which loses what was recorded since.
::::

::::{dropdown} Run a demo
```bash
eactl seed "Demo U"                 # four invented athletes, a plan, a live session
eactl sim "Demo U" --phantom        # they lift on their own for 2 hours
eactl get-session-link "Demo U"     # the link for a real athlete to join
eactl sim "Demo U" --stop           # end it early
```

`seed` only adds, and refuses if the school has no coach yet or another session is running. `--reset` removes its earlier demo rows first. The hands-on demo athlete is never a phantom; a real person lifts as them.
::::

::::{dropdown} Back up and restore
```bash
eactl backup "Name"       # a safety copy now
eactl restore "Name"      # lists them, newest first, and asks which
```

`restore` replaces the school's database, **after taking a fresh safety copy**, so it can be undone too. `remove` takes one by itself. Copies live in `/var/lib/edgeathlete/snapshots/<short name>/`: the last 5, none older than 30 days.

**Once the off-site bucket is set up** (step 10 below), a locked copy also leaves the server every night. `eactl backups` shows each school's last one, whether the storage refuses to delete it, and any that's late, paused, unsigned or not set up.

A restore **refuses** a copy from a newer release (move the school to that release first), a copy cut off halfway, and anything that isn't a school's database. A copy from an older release is fine: the school's start-up brings it up to date. While it works, the school's daily jobs are paused, so nothing writes to the database or copies it half-loaded.

**A copy is signed when it's made, and checked before it's restored** (v0.18.2). A copy somebody changed is refused, always. **A copy from before v0.18.2 has no signature**: it's refused too, until you run the same command again with `--unsigned`. Do that only for a copy you know came from this server and never left your hands. Either way, whatever is in a copy runs with that one school's rights, never the database administrator's.

**A restore also brings back who could sign in** when the copy was taken: a coach you removed since is back, with their old rights, and a password changed since is the old one again (someone who was still on a temporary password then has none, and shows **Needs a reset**; if that's the only administrator, see "A coach is locked out"). Tablets and phones signed out since may be signed in again: sign a lost one out again. The founding administrator is also whoever it was then: `restore` says who that is now, and warns if it changed or if every coach login was reset since the copy. Look at Coaches straight afterwards. Login links and codes that were waiting to be used stop working (one used since the copy must not work twice): send new ones.

**Bring back last night's copy** (a dead disk, or a rebuilt server):

1. On your laptop, download the school's newest file from the bucket (`daily/<short name>/`), then unlock it **under the school's short name** (every school's files have the same date names): `gpg --decrypt 2026-12-14-083000.sql.gz.gpg > lincoln-high-k7m2qx-2026-12-14.sql.gz`. The key never goes to the server.
2. Copy it over: `scp lincoln-high-k7m2qx-2026-12-14.sql.gz <you>@<server>:/tmp/`
3. Check it without touching the school: `eactl restore-check "Name" --file /tmp/lincoln-high-k7m2qx-2026-12-14.sql.gz`. It loads the copy into a throwaway database and shows its athletes, sets and reports beside the school's (on a rebuilt, empty school there's nothing to compare yet, and it says so).
4. Put it back: `eactl restore "Name" --file /tmp/lincoln-high-k7m2qx-2026-12-14.sql.gz`, then delete the file from `/tmp`.

Every copy names its school inside, and `restore` and `restore-check` **refuse another school's copy**, so a swapped file can't put one school's athletes in another. (Moving a school's data into another on purpose: `--from-school <its short name>`.)

:::{warning}
**The copies `eactl backup` makes stay on the same machine as the schools.** If that machine dies, so do they. The nightly off-site copies are for that.
:::
::::

::::{dropdown} Something's wrong with a school
1. `eactl status "Name"`: which part is down, which release, is the certificate valid.
2. `eactl logs "Name" django`: what it printed. Other parts: `react`, `mosquitto`, `mqtt-listener`, `monitoring-publisher`, `setup` (start-up: migrations, rack recovery), `sim`. Add `-f` to keep following.
3. `eactl shell "Name"`: a command line inside its Django, for `python manage.py …` by hand.

**Every school down at once?** Check the cluster before any one school: `eactl check`, then `kubectl get pods -A` for anything not `Running`. If it started right after a reboot, see the kernel warning under "The machine" below.
::::

::::{dropdown} Someone broke into a coach's or administrator's login
Do these in order. Nothing here touches athletes' training history, groups or plans.

1. **Phone the school's founding administrator** on a number from Edge Athlete's own records, and agree an email address for them on that call. Don't use a number or address from the school's app: whoever broke in may have changed it.
2. **Check who that is:** `eactl founding-admin "Name"`. If it's wrong or says NOT RECORDED: `eactl founding-admin "Name" --set <username>`.
3. **Switch every coach login off:** `eactl reset-coach-logins "Name"`. It asks for a reason, that email address, and the school's name typed back. Every coach is signed out, no old password works, unused links and codes stop, and the common login on the rack tablets stops. If athletes' logins were taken over too, add `--athletes`; each athlete then needs a new login link.
4. **Read the report it prints, with the founding administrator on the phone.** Is every administrator real? Is each email really theirs? Was every new coach login and every athlete login on the list asked for?
5. **They open the link in their email** (it works once, for 24 hours), choose a password, and open **Coaches**. If the link is lost: `eactl founding-admin "Name" --recover`.
6. **They remove whoever shouldn't be there** before letting anyone back in: **Remove admin**, then **Deactivate coach**, both in the ⋮ on their row.
7. **They let the others back in one at a time**, checking each email with the person first. An administrator with a wrong email: remove them as administrator, put their right email on their row, send the reset, and make them an administrator again after they've signed in.
8. **They give the common login a new password** and sign the rack tablets and TV back in.
9. **For each athlete login on the report nobody asked for:** unlink it on the Roster, then send that athlete a new link.

It refuses to run again within an hour, and asks once more within a day. **Putting back a safety copy taken before this brings the old passwords back**, so run step 3 again after any such restore.
::::

::::{dropdown} The founding administrator changes, or is locked out
Nobody at a school can change a login that was an administrator before they were, and the **founding administrator**, whoever claimed the school, comes before everyone. The school's app never says who that is or who came first, so a stolen login doesn't show whom to go after. Don't tell anyone who asks through the app or by email. Changing it takes the server. **First confirm who you are talking to**, by phone, on a number you already had.

- **See who it is:** `eactl founding-admin` (every school) or `eactl founding-admin "Name"`. It lists every login that is or was an administrator, first one first; each can change only the ones below it.
- **Hand it over:** `eactl founding-admin "Name" --set <username>`. The new one must already be an active administrator. They now come before everyone; the others keep their order. Both are emailed.
- **The order of the others is wrong** (at a school from before v0.18.1 it is by when each login was made): run `--set` for each of them, the newest first and the founding administrator last. Each `--set` emails the two people it concerns, so tell them first.
- **An administrator wants to stop being one, and nobody came before them:** hand the founding administrator over first; the new one can then remove them on Coaches.
- **They can't sign in:** `eactl founding-admin "Name" --recover` emails a one-time link to the address you confirmed with them. That address becomes the one the school's app keeps for them.
::::

::::{dropdown} A coach is locked out
- **"Too many wrong passwords for this login today":** somebody typed 300 wrong ones for that username within a day, so new devices can't use its password until those tries are a day old. Their own devices still work. To get in on a new one, an administrator sends a login link (**Reset password** on their row; an athlete's coach, **Send new link**). For the shared tablets' login, sign in on the new tablet as a coach first, sign out, then use the shared login. If the only administrator is the one stuck and has no device they used before: `eactl founding-admin "Name" --recover`.
- **An administrator forgot their password and the others are refused** ("Your account hasn't been an administrator as long as theirs"): confirm who they are by phone, then `eactl founding-admin "Name" --recover` if they are the founding administrator, else set a new one with them, with the `changepassword` command below.
- **The only administrator lost their login:** `eactl make-admin "Name" <username>` makes an existing login an administrator again. Add `--reactivate` if it was switched off. It never makes a login or sets a password. If they were an ordinary coach, it takes their email off: another administrator could have typed it, and an administrator's reset link goes there. They add their own on Your account.
- **The only administrator forgot their password:** `eactl shell "Name"`, then inside it
  `python manage.py changepassword <username>` (it asks for the new password twice). The same
  command a gym box runs with `docker compose exec django python manage.py changepassword <username>`.
  Without eactl: `kubectl -n ea-<short name> exec -it deploy/django -- python manage.py changepassword <username>`.
  It also signs out every device that was signed in as them.
  This is also the way back for an administrator whose temporary password was switched off when
  login links came in (spec 17 Phase 4): it shows **Needs a reset** on Coaches, and if no other
  administrator can sign in to send them a link, it takes the server.
- **Another administrator forgot their password:** any administrator presses **Reset password** in
  the ⋮ on their row. The link goes only to the email that administrator keeps, and is never shown. With no
  email there, use `changepassword` as above.
- **A coach forgot their password:** any administrator presses **Reset password** in the ⋮ on their row
  and copies or emails them the login link it makes (works once, 24 hours). Their old password
  keeps working until they use it. (A typed code is a gym box's way; online none works.)
- **An administrator left, or lost the role:** every login link they made for another
  coach stops working at once. If someone was still waiting to use one, send them a new link.
- **An athlete forgot theirs:** their coach sends a new login link (⋮ on their Roster row → **Send new login link**, or **Reset password** for a new one: copy it, or email it). Nothing to do on the server.
::::

::::{dropdown} A school wants all of its data, or is moving to another install
**Their own copy.** An administrator opens the account menu → **Export my data**, then
**Make the spreadsheets** (only the ones they tick) or **Make a complete copy** (every table, one
JSON Lines file each, every row exactly as stored: the one to move a school with), then **Download**
when it is ready. While a Training Session is Live it waits, and is made right after. A big school
takes a few minutes; the file is kept a day. It works in every plan, including a school whose
subscription has lapsed. **Never in it:** passwords, sign-in
tokens, login links and codes, sensor claim codes, the common login, the rack Wi-Fi password, the
setup code, or your own notes on their subscription. `eactl export "Name"` makes the complete copy
for you; the school's page lists it as "Operator export", with nothing to download. It holds athletes' names and records: keep it private.

**Into another install** (a school moving servers, or a gym box filled from the hosted one):

1. Both on the same release (the import refuses a file from another version).
2. On the new install, set up as usual (setup code, its first administrator, with **the same
   username, spelled the same**, as in the old one if it's the same person), and nothing else:
   it must have no athletes, groups, plans or sessions yet.
3. Send the complete copy's zip straight in, so no copy is left inside the server:
   online `kubectl -n ea-<short name> exec -i deploy/django -c django -- python manage.py import_school - < school.zip`;
   on a gym box `docker compose exec -T django python manage.py import_school - < school.zip`.
   (`import_school FILE` also takes a path inside the container; delete that copy afterwards.)
4. Read what it prints. Coaches come back **without passwords** (give each a login link from
   Coaches; on a gym box, a login code); each takes a coach seat. **Nobody comes back an administrator**: it lists who was one,
   and `eactl make-admin "Name" <username>` restores them. Name the one who has been an administrator
   longest first: nobody can change an administrator who came before them. (The file never says who that is.) The list comes from the file, which
   anyone could have edited: check the names with the school first, or use a file from `eactl export`. Athletes come back without logins (send
   new links) and without their NFC tags (they tap again). Sensors the new install already knows
   keep the settings a coach gave them there. The subscription and usage records are not brought
   in: set the plan with `eactl subscription`.

It is all or nothing: a refused or broken file leaves the install as it was.
::::

::::{dropdown} Nobody can add or remove a sensor
Adding a sensor says the school can't take sensors right now, removing one fails too, and the django log says *"The sensors door refused django's administrator login"*.

**What it means:** the broker's own administrator, the login the app adds and removes sensors with, is gone. Sensors already set up keep working. v0.18.1 fixed the cause.

**1. Check. This only reads.** `yes` is right. `NO` means the administrator is gone:

```bash
kubectl get ns -l ea/school -o name | cut -d/ -f2 | while read -r NS; do
  printf '%s: ' "$NS"
  kubectl -n "$NS" exec deploy/mosquitto -c mosquitto -- cat /mosquitto/data/dynamic-security.json </dev/null |
    python3 -c 'import json,sys; print("yes" if any(c["username"]=="django" and any(r["rolename"]=="admin" for r in c.get("roles",[])) for c in json.load(sys.stdin)["clients"]) else "NO")'
done
```

**2. Update the school to v0.18.1 or later first.** Sensors already set up keep working meanwhile.

**3. Put the administrator back.** Every sensor's own login is kept. The broker restarts, so live screens and sensors drop for a few seconds: don't do it during a session.

```bash
NS=ea-<short name>
cd "$(mktemp -d)" && umask 077          # these files hold login secrets
FILE=/mosquitto/data/dynamic-security.json
broker() { kubectl -n "$NS" exec -i deploy/mosquitto -c mosquitto -- sh -c "$1"; }

broker "cat $FILE" </dev/null > before.json     # keep this one until it works again
# A new administrator, made with the school's own secret:
{ kubectl -n "$NS" get secret broker-admin -o jsonpath='{.data.password}' | base64 -d; echo; } |
  broker 'read -r p; rm -f /tmp/f; mosquitto_ctrl dynsec init /tmp/f django "$p" >/dev/null; cat /tmp/f; rm /tmp/f' > fresh.json
python3 - > after.json <<'PY'
import json
before, fresh = json.load(open('before.json')), json.load(open('fresh.json'))
clients = [c for c in before['clients'] if c['username'].lower() not in ('django', 'admin')]
roles = [r for r in before['roles'] if r['rolename'].lower() not in ('admin', 'sensor-django', 'sensor-admin')]
print(json.dumps({**before, 'clients': fresh['clients'] + clients, 'roles': fresh['roles'] + roles}))
PY
[ -s after.json ] && broker "cat > $FILE" < after.json && kubectl -n "$NS" rollout restart deploy/mosquitto
```

**4. Run the check again**, then add a sensor in the app. When it works, delete the folder you just made. If something looks wrong, put `before.json` back the same way.
::::

::::{dropdown} Remove a school
```bash
eactl remove "Name"
```

Deletes its app, settings, database and database login. It takes a safety copy first, and only goes ahead once you type the school's short name.
::::

::::{dropdown} eactl itself is out of date
eactl updates itself every hour. `eactl version` shows eactl's release next to each school's. `eactl self-update` updates it now (asks for your password). Neither touches a school.
::::

## Set up a new server

Once per machine. It works the same on a PC at home or a machine on AWS or Azure; only "The router" step is home-only. The same steps **rebuild the whole service on a blank machine** (a dead Dell, a move to the cloud): see "Rebuild from a blank machine" after them.

::::{dropdown} 1. The machine (by hand, from this list)
1. **Ubuntu Server**, with your user.
2. **Tailscale** joined, so the server is reachable privately.
3. **Your laptop's SSH key** added (`ssh-copy-id <you>@<server>`) and SSH passwords turned off. AWS and Azure ask for the key when the machine is made.

Nothing else: the bootstrap (step 3) installs k3s.

:::{warning}
**Watch kernel updates.** On Nov 5, 2026, Ubuntu's kernel 7.0.0-42 started applying the host's AppArmor rules inside containers, and every container broke after a reboot (Postgres hung, the brokers crash-looped). Booting the previous kernel brought everything back. To choose when a new kernel arrives, hold it:

```bash
sudo apt-mark hold linux-generic linux-image-generic linux-headers-generic
```

Then try each new kernel soon, with a planned reboot, never a surprise one.
:::
::::

::::{dropdown} 2. The router (home only)
Forward **80 and 443** to the server, and nothing else. Port 80 only sends visitors on to HTTPS. Never forward 6443, the cluster's control port.

Check first that the connection has its own public address (no CGNAT): the address the router reports must match what `curl -4 ifconfig.me` prints on the server.
::::

::::{dropdown} 3. k3s, the code, and eactl (the bootstrap)
From your laptop:

```bash
scp scripts/remote/bootstrap.sh <you>@<server>:/tmp/
ssh -t <you>@<server> 'sudo bash /tmp/bootstrap.sh'
```

It installs **k3s at the pinned version** (the Dell's, `v1.36.5+k3s1`), with **Secrets encrypted on disk from the first start**: a copy of the cluster's database file then doesn't give any password away. On a cloud machine add `EA_CLOUD=yes` after `sudo` (k3s's own load balancer off; the cloud's brings visitors in). A machine that already has k3s keeps it as it is: upgrading k3s is its own planned step.

The first run prints **this server's own public key** and waits. Add it on GitHub (the repo → **Settings → Deploy keys → Add deploy key**) with **"Allow write access" unchecked**, then press Enter. It clones the code to `/srv/edge-athlete/Edge-Athlete-Remote`, installs the hourly self-update, and hands off to `eactl init`, which asks for your domains and email addresses.

`-t` on the `ssh` matters: without a terminal there's nothing to wait on, so it prints the key and stops.

**Run it again any time**: it says what it changed, or `✓ nothing changed`. `eactl init` makes your own copy of the cluster key (`~/.kube/config`), so `kubectl` works in the next steps.
::::

::::{dropdown} 4. Your domain
Bought anywhere; its DNS (the address book that turns names into the server's address) is on **Cloudflare's free plan**, because the server edits it by itself: the address updater when the home address changes, and the temporary proof record Let's Encrypt needs before it issues **one wildcard certificate for every school**. None of this is done for you:

1. Add the domain to Cloudflare, then switch its **nameservers** at the registrar to Cloudflare's two. Wait for **Active**.
2. **Delete the records Cloudflare copied in** from the old DNS host (parking A, AAAA, CNAME). The address updater makes the two the server needs (the bare domain and `*`) on its first run.
3. **Make an API token**: My Profile → API Tokens → "Edit zone DNS" template; **Zone · DNS · Edit** and **Zone · Zone · Read**, on **this one zone** only.
4. Store it on the server, typed by hand, never saved in a file. Two copies of the same token (cert-manager only reads keys from its own namespace):

   ```bash
   kubectl create namespace ddns
   kubectl create namespace cert-manager   # "already exists" is fine
   read -rs CF_API_TOKEN
   for ns in ddns cert-manager; do printf %s "$CF_API_TOKEN" | kubectl -n $ns create secret generic cloudflare-api --from-file=api-token=/dev/stdin; done
   unset CF_API_TOKEN
   ```

Leave **proxy off** ("DNS only", the grey cloud): visitors then reach the server directly, so the app sees each visitor's real address (the sign-in limit needs it), the certificate is the server's own, and live updates aren't cut by Cloudflare. The address updater keeps it off.

An older domain at Porkbun can keep its own address updater while schools move off it: see `scripts/remote/README.md`, item 5.
::::

::::{dropdown} 5. The server's two secrets
Both go in the shared namespace, typed on the server, never saved in a file.

```bash
kubectl create namespace edge-athlete
```

**The image pull key**, so the server can download the app's private images: a GitHub token with only `read:packages`. It expires, so renew it before then.

```bash
read -rs GHCR_TOKEN
kubectl -n edge-athlete create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io --docker-username=<github user> \
  --docker-password="$GHCR_TOKEN"
unset GHCR_TOKEN
```

**The database's administrator password**, made and stored in one step so it's never shown. Nobody types it again; eactl reads it from here.

```bash
openssl rand -base64 32 | tr -d '\n' \
  | kubectl -n edge-athlete create secret generic postgres-admin --from-file=POSTGRES_PASSWORD=/dev/stdin
```
::::

::::{dropdown} Optional: email
Schools can email login links, and their requests are emailed to you. It's off until a school has the service's key and settings. Verify your app domain at the service (Resend today), make a key that can only send, and store it on the server:

```bash
read -rs EMAIL_API_KEY
printf %s "$EMAIL_API_KEY" | kubectl -n edge-athlete create secret generic email-api --from-file=api-key=/dev/stdin
unset EMAIL_API_KEY
```

`eactl init` asks for the from address, your address for schools' requests, and a support email: where feature requests and problem reports from the app's help button go (none: the same address as requests). Change that one later for every school with `eactl support-email you@example.com`. If you already have schools, run `eactl update --all` afterwards, **outside training hours**: it restarts each school's django, which ends open sets. Then `eactl test-email "Demo U"` sends a test.

Releases never change a school's email. After changing the key or a setting, run `eactl update --all` yourself (and update held schools by name). Replacing the key, turning email off and moving to Amazon SES: see `scripts/remote/README.md`, "Email".
::::


::::{dropdown} 6. The server-wide pieces
```bash
eactl check            # is the cluster answering?
eactl apply-cluster    # cert-manager, Let's Encrypt, the wildcard certificate, Traefik settings, the hairpin rule, the address updater, the holding page
eactl apply-db         # the shared Postgres
```

Both `apply` commands show a preview and ask before changing anything.
::::

::::{dropdown} 7. The first schools
The demo first, so the template proves itself:

```bash
eactl new "Demo U" --canary
eactl setup-code "Demo U"
```

Then the real school the same way, without `--canary`. See "Add a school" above.
::::

::::{dropdown} Recording the server's use (spec 21)
The **usage recorder** writes down what the server and each school use, so the size of server and the cost per school come from real history. History can't be collected later, so start it early. It is read-only, with its own database (`ea_usage`) and login. What it may and may not reach: {doc}`../reference/security`.

**Not run against a real server yet.** Both steps are **yours to do**.

1. **You: start it,** once the server and `eactl` are at v0.21.0 or later:

   ```bash
   eactl apply-usage
   ```

   It makes the recorder's login and database, lets it read each school's day counts (and nothing else of a school), applies its two jobs (a sample every 5 minutes, a roll-up each night at 10:30 UTC, after the schools' own daily count) and runs one roll-up at once. Safe to run again. The recorder stays at the release it was applied from: a new release doesn't move it, and only one whose notes say so needs `eactl apply-usage` again.
2. **You: read it.** For the whole server, or one school (`--days N` for a different stretch, `--json` for JSON):

   ```bash
   eactl load --server
   eactl load "Lincoln HS" --days 30
   ```

   Busy-hour and average CPU and memory, database sizes, the server's disk and each school's counts. A figure that couldn't be measured says so: **the broker's disk is not measured.** A night missed while the server was off is caught up the next night; samples missed meanwhile are simply missing, and each day says how many it rests on.
3. **You: read the month,** and what it means, when the month is over:

   ```bash
   eactl load --month 2027-01              # what was used, and the cost per athlete, set and school
   eactl load --month 2027-01 --estimate   # what that would cost on AWS
   eactl load --month 2027-01 --forecast   # when this server stops being enough
   ```

   Optional lines in `eactl.env` (the Dell's watts, your price per kWh, the growth you expect, the AWS region): {doc}`../reference/eactl`.
::::

::::{dropdown} 8. Automatic deploys (the runner)
So a version tag deploys itself. Once per server.

**A user for the runner**, with no password and no sudo:

```bash
sudo useradd --create-home --shell /bin/bash ea-deploy
```

**Its own cluster login** (made by `eactl apply-cluster`):

```bash
TOKEN=$(kubectl -n edge-athlete get secret ea-deployer-token -o jsonpath='{.data.token}' | base64 -d)
CA=$(kubectl -n edge-athlete get secret ea-deployer-token -o jsonpath='{.data.ca\.crt}')
sudo -u ea-deploy mkdir -p /home/ea-deploy/.kube
sudo -u ea-deploy tee /home/ea-deploy/.kube/config >/dev/null <<EOF
apiVersion: v1
kind: Config
clusters:
  - name: local
    cluster: { server: https://127.0.0.1:6443, certificate-authority-data: $CA }
users:
  - name: ea-deployer
    user: { token: $TOKEN }
contexts:
  - name: deploy
    context: { cluster: local, user: ea-deployer }
current-context: deploy
EOF
sudo chmod 600 /home/ea-deploy/.kube/config
unset TOKEN CA
```

Check it can see the schools:

```bash
sudo -u ea-deploy kubectl get namespaces -l ea/school
```

**The runner.** On GitHub: the repo → **Settings → Actions → Runners → New self-hosted runner** → Linux. It shows a one-time registration token; use it below and never save it.

```bash
sudo -u ea-deploy bash -c 'mkdir -p ~/actions-runner && cd ~/actions-runner \
  && curl -fsSLo runner.tar.gz https://github.com/actions/runner/releases/download/v2.337.0/actions-runner-linux-x64-2.337.0.tar.gz \
  && echo "70920811a4f8ad4328818682bca5c6469c1c942fab52448868071d0063816613  runner.tar.gz" | sha256sum -c \
  && tar xzf runner.tar.gz && rm runner.tar.gz'
sudo -u ea-deploy bash -c 'cd ~/actions-runner && ./config.sh --unattended \
  --url https://github.com/devi-walto/Edge-Athlete-Remote \
  --token <the registration token> --name "$(hostname)-deploy" --labels ea-deploy'
sudo bash -c 'cd /home/ea-deploy/actions-runner && ./svc.sh install ea-deploy && ./svc.sh start'
```

On GitHub it then shows as **Idle** with the label `ea-deploy`. It's a service, so it survives logouts and reboots.

**Keep strangers' code off it:** Settings → Actions → General → **"Require approval for all outside collaborators"**, and a tag rule so only you can push `v*` tags.
::::

::::{dropdown} 9. Only the 3-day job can move main
So a pull request can never be merged straight into `main`. Once per repo, not per server.

1. **Make a key on your laptop**, no passphrase: `ssh-keygen -t ed25519 -N "" -C "promote-main" -f ~/promote-main-key`
2. **Public half to GitHub:** Settings → Deploy keys → Add deploy key, title `promote-main`, paste `~/promote-main-key.pub`, tick **Allow write access**.
3. **Private half to the job:** Settings → Secrets and variables → Actions → New repository secret, name `PROMOTE_MAIN_KEY`, paste `~/promote-main-key`. Then delete both files from your laptop.
4. **Check the job works with the key:** Actions → Move main forward → Run workflow, while `main` is behind `SprintBranch`.
5. **Turn the rule on:** Settings → Rules → Rulesets → protect main → **Restrict updates**, bypass list → **Deploy keys** → Always.
6. **Check both sides:** a pull request into `main` can't be merged, and the next Move main forward still moves it.
::::

::::{dropdown} 10. Copies off the server
Every school copies itself off the server each night, once the bucket and the locking key are set up: `scripts/remote/README.md`, "Off-site copies". The next morning, `eactl backups` shows every school `ok`.
::::

::::{dropdown} Rebuild from a blank machine
When the server is gone (a dead disk, a theft) or the service moves (to a cloud machine), the steps above rebuild it, then each school comes back from last night's copy.

1. Steps 1–6 on the new machine. **Then give it the old server's signing key** from your password manager (`scripts/remote/README.md`, "Off-site copies", *On a new server*), or it will refuse the old copies. Skip the router on a cloud machine; there, run the bootstrap with `EA_CLOUD=yes`. The bootstrap installs the same k3s with Secrets encrypted. If the machine's public address changed, the address updater fixes the DNS records itself.
2. **Each school, under its old short name** (from your last `eactl list`, or the folder names in the bucket), so its address, its database and its off-site folder are the same as before:

   ```bash
   eactl new "Demo U" --canary --short-name demo-u-<its code>
   eactl new "Lincoln High" --short-name lincoln-high-k7m2qx
   ```

   No setup code: the restore brings back every login. A school that had an address of its own (not `<short name>.<domain>`) needs `--address` again; a held school comes back unheld (`eactl hold` it again).
3. **Each school's last copy**, as in "Back up and restore": download, unlock on your laptop, copy over, `eactl restore-check`, then `eactl restore "Name" --file …`. Its database is replaced and the app restarts on it.
4. Everyone signs in again (a new server means new sign-in keys). Athletes' and coaches' passwords are unchanged. Login links, login codes and setup codes that were waiting to be used stop working: send new ones. **The common login's password and the rack Wi-Fi password are lost**: they're kept locked with the old server's secret key, which the new server doesn't have. Show says they can't be read; an administrator sets new ones (and signs the rack tablets in again).
5. Step 8 (a new runner: register it again, and remove the old one on GitHub) and step 10 (make the Secret `offsite-backup` again, then `eactl update --all` copies it in). Subscriptions, invoices and usage are in each school's database, so the restore already brought them back.
6. `eactl status "Name"` for each school, then a sign-in on each.
::::
