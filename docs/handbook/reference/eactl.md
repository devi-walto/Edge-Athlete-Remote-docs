<!--
this page — every eactl command on one page, for looking things up.

eactl is how the remote server is run: SSH in, type eactl. Each command prints the
kubectl it runs before running it, so you can see (and learn) what it did. For the
step-by-step version, see the Remote server guide.
-->

# eactl

The remote server's commands. **It runs on the server:** SSH in, then type `eactl`. `eactl help` prints this list. Every command prints the `kubectl` it runs before running it.

A school is named by its **name** (`"Demo U"`) or its **short name** (`demo-u-` and a few random letters and digits, made once from the name and never changed). Tab completion fills in both.

For the step-by-step version, see {doc}`../guides/remote-server`.

## Set up the server (once per server)

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl init` | Asks this server's settings (app domain, certificate email, commerce domain, an older Porkbun domain if any, the from address for emails and your address for schools' requests) and saves them to `/etc/edgeathlete/eactl.env`. Puts the `eactl` shortcut in `/usr/local/bin` | settings only |
| `eactl check` | Is this server's cluster answering? | no |
| `eactl apply-cluster` | Puts the server-wide add-ons on (`k8s/cluster`: cert-manager, Let's Encrypt issuers, the one wildcard certificate, Traefik settings, the one request-body limit every school's API uses, the limits on live connections, the hairpin DNS rule, the address updater, the holding page, the deploy login). **Shows a preview first** | yes, server-wide |
| `eactl apply-db` | Puts the shared Postgres on (`k8s/db`). Applied on its own, with its own preview, because if it goes wrong every school is affected | yes, every school |

## The server's use (once per server)

What the server and each school used, kept so the size of server and the cost per school can be worked out from real history (spec 21). History can't be collected later, so the recorder is started early. Set up in {doc}`../guides/remote-server` ("Recording the server's use"); its rights are in {doc}`security`.

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl apply-usage` | Starts the recorder, or brings it to this release. Runs from the schools' own app image. Needs metrics-server answering (k3s has it unless it was turned off). Makes the recorder's own Postgres login and database (`ea_usage`) and its settings, lets it read each school's day counts (and nothing else of a school), applies its two scheduled jobs (a sample every 5 minutes, a roll-up nightly) and runs one night's roll-up at once. Safe to run again. New releases don't move it; run it again when a release's notes say so | yes, server-wide |
| `eactl load "Name"` | One school's last 30 days: busy-hour and average CPU and memory (the busy hour is the day's highest average over any 60 minutes in a row; `-` when too many samples are missing), its database size, its traffic (web out and broker out, kept apart) and the busiest moment's screens and sensors, and its day counts. A `-` means not measured. `--days N` (1 to 3660) a different stretch · `--json` the same as JSON. Worked out in a short-lived pod that may read the recorder's database and never write it. Refuses if nothing is being recorded yet | no |
| `eactl load --server` | The same for the whole server, with its disk. A figure that couldn't be measured shows as `-`, never a guess (the broker's disk is not measured) | no |
| `eactl load --month 2026-11` | One month's page for the server and every school: busy hour and quiet level, days that stood out, database size and growth, traffic, the busiest connections (the server's line says how many schools those busiest moments cover, at the sample where the peak happened and at worst on any day), and **cost per unit** (per school at rest, per active athlete in the busiest hour, per set, per athlete-day, and the server besides its schools), each saying how many school-months it rests on ("one month is a guess" when it is only one). Not combined with a school or `--server`. `--json` the same as JSON | no |
| `eactl load --month 2026-11 --estimate` | What that month would have cost on AWS, beside the Dell's electricity: the smallest instance that fits the busy hour plus headroom, its disk, the backups' storage (estimated from database size, not measured), and the traffic out. **Downloads AWS's public price list** (about 280 MB, each time; nothing about the school or the business is sent) and says which region and publication dates its prices come from. Says how many of the month's days were recorded and marks the total "partial month" when not all were; says plainly when no instance fits or a line wasn't measured. A price list that can't be read fully gives no estimate | no |
| `eactl load --month 2026-11 --forecast [--estimate-prices]` | When the Dell would have run out of CPU, memory, disk or database connections, looking back over the recorded months, and when it will, two ways side by side in one table: the **trend** of the months so far and **growth** (new schools and athletes a month at the cost per unit), each with its month and range (earliest–latest). Names the limit crossed first, what each figure rests on (months with readings, or the cost per unit), and any limit that **couldn't be forecast** (not measured, or a trend that needs two months), which is never treated as safe. Shows what doubling the growth changes: the largest move among the limits dated both times, and any limit newly within 3 years (with "at least N months" when that is the biggest move). Comparisons are exact: an exact fit is not a crossing. **Route 1, plain:** no prices are fetched. **Route 2, `--estimate-prices`:** also downloads AWS's public price list (as `--estimate` does, in the region and families below) and names the instance each past month needed. That instance **sizes CPU and memory only**; disk and database connections aren't part of it. Not combined with `--estimate` | no |

**Settings for `--estimate` and `--forecast`** are optional lines in `eactl.env` (a wrong value is refused with a plain message before anything runs):

| Setting | What it means |
|---|---|
| `USAGE_AWS_REGION` | The AWS region the estimate (and the forecast's `--estimate-prices`) is priced in; default `us-east-2` |
| `USAGE_AWS_FAMILIES` | The instance families the estimate (and `--estimate-prices`) may pick from (a comma list); default `t3,m7i,c7i,r7i` |
| `USAGE_HEADROOM` | Percent added on top of what was measured, for both the estimate and the forecast; default 30 |
| `USAGE_DELL_WATTS` | The Dell's power draw in watts, for its electricity line |
| `USAGE_KWH_PRICE` | The price of one kilowatt-hour; with the watts it gives the Dell's electricity cost. Without both, that line says "not set" |
| `USAGE_GROWTH_SCHOOLS` | New schools a month, for the forecast's growth; default 1 |
| `USAGE_GROWTH_ATHLETES` | Athletes each new school has on its busiest day, for the forecast; default 30 |
| `USAGE_TIME_ZONE` | The time zone that decides where a recorded day starts and ends (read when the recorder is applied) |

`eactl load` is not `eactl usage`: `eactl usage` is the schools' trial and plan summary (below); `eactl load` is how much of the server they used.

## Schools

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl new "Name"` | Makes a school: its namespace, its database and database login in the shared Postgres, its settings and secrets, and the app. Public over HTTPS straight away; nobody can do anything there until it's claimed with its setup code. Its space on the server refuses programs that want control of the server itself (the pod limit, see {doc}`security`) | yes |
| | `--version v0.8.2` a different release than the other schools · `--address x.y.com` an address outside the domain (gets its own certificate; its DNS record is yours to make) · `--canary` updated first on every deploy (the demo) | |
| | `--short-name SHORT` rebuilding a school on a new server under its old short name, so its address, database name and off-site folder stay the same (refused if malformed or already used) | |
| `eactl list` | Every school: name, short name, status, release, held, address. | no |
| `eactl status "Name"` | One school's health: each part, its release, its certificate | no |
| | `--json` the same as JSON, plus the school's nightly-copy job | |
| `eactl move "Name"` | Moves a school to `<short name>.<domain>` (or `--address` another name under the domain). It answers at both addresses until `eactl move "Name" --finish` retires the old one | yes |
| `eactl remove "Name"` | Deletes a school: app, settings, database and database login. **Takes a safety copy first**, and only goes ahead once you type its short name | **deletes** |

## Releases

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl update "Name"` | Brings one school up to date with the template, at its current release. Also gives it the current email key and settings; if those changed, django restarts, which **ends open sets**. Turns on the school's **pod limit** if it isn't on yet (from v0.20.0; nothing restarts for it, and a release does it too). **Refuses a suspended school** (applying the template would start it again): `eactl reactivate` first | yes |
| `eactl update "Name" v0.8.1` | Moves one school to a release, forward or back. Before it changes release, its database changes are checked against that release; going back offers to undo them behind a safety copy, and **holds the school** | yes |
| `eactl update --all` | Every school. Schools marked `ea/canary=true` (the demo) go first; **if one fails, no other school is touched**. Held schools are skipped | yes |
| | `--steps "v0.9.0 v0.10.0 …"` every released version (the release workflow gives it): the demo moves through each one it hasn't run yet, oldest first, each started and ready before the next; the others still jump straight to the newest. A step that breaks puts the demo back on the last version that worked and stops the run, naming it | |
| | `--version 0.8.2` same as typing the version · `--yes` no questions (what the automatic deploy uses) | |
| `eactl suspend "Name"` | Stops a school: its parts are scaled to nothing, its address shows a notice with its name and who to ask (a small web server answering as the school's screens, `k8s/app/suspended-notice.yaml`), its status becomes `suspended`. **Nothing is deleted.** The API answers nothing meanwhile. Releases and `update --all` skip it | yes |
| `eactl reactivate "Name"` | Starts a suspended school again: the notice goes, each part is scaled back to one and waited for, status `active` | yes |
| `eactl set-name "Name" "New name"` | Writes the name on the school's sign-in card into its own settings (`EA_INSTALLATION_NAME`, up to 120 characters), then restarts django, which **ends open sets**. A school with no name set shows "Coach workspace". | yes |
| `eactl hold "Name"` | Keeps a school at its release. Automatic deploys and `update --all` skip it; updating it by name still works | label only |
| `eactl unhold "Name"` | Lets it follow releases again | label only |

## Logins

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl setup-code "Name"` | Issues the one-time code that claims a new school's first administrator. Send it to the school's coach. Running it again replaces the old code, which is also how to cancel one | yes |
| `eactl make-admin "Name" USER` | Makes an existing login an administrator again, for a school whose only administrator is locked out. Never makes a login or sets a password. `--reactivate` if that login was switched off | yes |
| `eactl founding-admin` | Every school's founding administrator, and everyone who is or was an administrator there, first one first, with their emails | no |
| `eactl founding-admin "Name"` | The same for one school. `--set USER` hands the role to another active administrator, who then comes before every other; `--recover` emails the founding administrator a one-time link, to an address you confirmed with them | only with `--set` or `--recover` |
| `eactl reset-coach-logins "Name"` | After a break-in: signs every coach out, switches their passwords and the common login off, stops unused links and codes, and lets only the founding administrator back in. Asks for a reason and the school's name typed back, then prints what to check. `--athletes` includes athletes' logins, `--since DATE` sets how far back the report looks. Follow the steps in {doc}`../guides/remote-server` | yes |

## Subscriptions

What a school pays for. The app never handles money: you send a quote or invoice yourself and record it here. A school with no subscription recorded has no limits.

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl subscription "Name"` | Shows the subscription in force, and athlete accounts and Coach Accounts used against it | no (starts or stops the over-limit clock if the school has crossed its limit) |
| `eactl subscription "Name" --tier Trial --trial 2027-01-11:2027-02-07` | Starts an unpaid, unlimited Trial. It needs no paid limits or renewal date | adds a row |
| `eactl subscription "Name" --tier Starter --athletes 70 --coaches 2 --renews 2027-08-01` | Records a paid subscription. The first paid row needs all four; after that, give only what changes and the rest stays. Every change is a new line in the school's history, which its admin coaches see | adds a row |
| | `--purchased 2027-02-01` the purchase date (today on the first paid row, then carried) · `--tz America/Chicago` the school's time zone · `--trial 2027-01-11:2027-02-07` past or current trial dates · `--add-on-ends 2027-08-31` the last day of an add-on · `--grace-until 2027-03-20` nothing pauses before this date · `--note "..."` your own note, never shown to the school · `--trial none`, `--add-on-ends none`, `--grace-until none` take one off | |
| `eactl invoice "Name" add --number EA-2027-004 --amount AMOUNT` | Records an invoice you sent. `--issued DATE` (today if left out), `--paid DATE` | adds a row |
| `eactl invoice "Name" paid EA-2027-004` | Marks it paid. `--on DATE` | yes |
| `eactl invoice "Name" list` | The school's invoices | no |
| `eactl usage` | Every school, one row each: this week's lifting, the previous four full weeks, athlete accounts and Coach Accounts against limits, scheduling/limit warnings, and open subscription requests. A school whose command fails appears as Unavailable | no |
| `eactl usage "Name" --json` | One school's summary as JSON, with a `plan` block (its stretch, trial dates and targets, the 2 weeks to buy, renewal and grace dates). It never carries athletes | no |
| `eactl usage --resolve "Name" REQUEST_ID` | Marks that school's request resolved. The original request and its usage snapshot stay saved | sets `resolved_at` |

**Warnings and open requests.** "Stopped scheduling" means no session was scheduled in the last
2 full weeks (1 during a trial); the current partial week does not count. "Near limit" starts at
80%, while "Over limit" means actually past the limit, not exactly at it. Open means
`resolved_at` is empty. The table shows request ids and what was asked for, never athlete names,
requester identities or private request notes.

**Over the limit.** Past its limit a school has a cushion of 10% (rounded up), then new logins are refused. Being over the limit at all starts a 28-day clock; from day 29 the newest accounts above the limit are paused until the school is back under (admin coaches never are). `--grace-until` pushes that date out.

**While an add-on runs.** A line with `--add-on-ends` stops being in force the day after that date, and the school goes back to the line before it. Anything you change in between keeps the same end date, so it ends too. For a change that should stay, add `--add-on-ends none` with the limits you want from now on. The command says so when it applies.

**Trials and buying.** Trial is unlimited through its last day and the 14-day bonus. If the school
has not bought after that, it becomes history-and-export only; no over-limit clock or pausing
starts. Record a paid tier to restore full access. `--purchased` sets the date (the day you record
the first paid row if left out), and paid limits start that day even during a trial or its bonus.

**Elite's limits are each school's own.** `--tier Elite --renews 2027-08-01` starts it with none:
nothing is limited, nobody is paused, and the school sees only its counts. Once you have agreed
limits, record both with `--athletes N --coaches N`. From then on the school sees its own numbers
and gets the same bars, notices, 10% cushion and 28-day clock as any other plan. Moving a school to
or from Elite never carries the old plan's limits along, so give the new ones in the same command.

**A plan's size changes for new schools only.** Each school keeps the limits on its own record. To
give an existing Program school the current 500 athletes: `eactl subscription "Name" --athletes 500`.
Everything else stays, and its history says "Limits changed". Until then its own box shows the
limits it has, with "Request a quote" for the price.

**When a paid plan isn't renewed.** From the day after `renews_on`, every coach sees "renewal
overdue" for 30 days; everything keeps working. The day after that, the plan stops: history and
export only, as after a trial nobody bought, with the stopped plan's own words ("Your school's
subscription has stopped") on sign-in and refused actions. Record the new renewal date
(`--renews`) to restart it. `--grace-until` pushes the stop out to that date, the same way it
pushes out over-limit pausing ("nothing pauses before this date"). `eactl subscription "Name"`
says when a plan is overdue or stopped.

**The operator's name.** The screens name whoever runs the service ("Edge Athlete support
will reply with a quote or invoice"). It comes from the server setting `SUBSCRIPTION_CONTACT_NAME`
("Edge Athlete support" when unset), beside
`SUBSCRIPTION_CONTACT`, the address requests are emailed to. What coaches send from the help
button goes to `SUPPORT_EMAIL` when that is set (`eactl support-email`).

**Ending a trial early, and a second trial.** To end a trial early, give it a new last day:
`--trial 2027-01-11:2027-01-24`. The 14 days to buy then count from that day, exactly as if it had
run out, and its report covers the weeks it ran. Dates that overlap a trial re-date it (a finished
trial's report is frozen again on its new dates); dates that overlap none start another trial. A
school can have several. Its screens follow the newest, and each past one keeps its own report.

## Demo data

Only ever adds. It recognizes its own rows and never touches real ones.

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl seed "Name"` | Four invented athletes, each with a simulated sensor, a plan, a live session and a few finished sets. Refuses on a school with no coach yet, with another session running, or with a real athlete under a demo name. Asks for the short name. `--reset` removes its earlier demo rows first | adds rows |
| | `--guest-logins` (remote only) adds three guest seats for a live demo, Taylor Grant, Morgan Hayes and Sam Ortiz, each with a rack waiting in the room before anyone signs in. They and Jordan Lee get demo logins, which the command prints. Someone who already has a login keeps it. A guest is never a phantom, so a seat nobody takes stays an empty rack | adds rows and logins |
| | `--usage-scenario mid-trial`, `finished-trial`, `renewal` or `coming-back` adds scheduled historical weeks, real sets and counted reps, max history, and the matching demo subscription. Finished trials freeze their report; renewal includes a Year Summary; coming-back has no open training. Use `--reset` to switch scenarios. Existing real subscription or usage history is refused, never mixed | adds rows and a demo subscription |
| `eactl sim "Name"` | Wakes the demo athletes' sensors for 2 hours. Each sends reps while its athlete's set is running | adds rows |
| | `--phantom` the athletes also lift on their own, set after set (except the hands-on demo athlete) · `--hours N` · `--stop` ends it early | |

## Safety copies

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl backup "Name"` | A safety copy of one school's database, now | no |
| `eactl restore "Name"` | Lists the school's safety copies (newest first, with why each was taken), asks which, and replaces the database with it. **Takes a fresh safety copy first**, so a restore can be undone too. Refuses a copy from a newer release, a cut-off copy, or one that isn't a school's. Pauses the school's daily jobs while it works | **replaces the database** |
| | `--file FILE` a copy from elsewhere: a nightly copy off the server, unlocked on your laptop (`.sql.gz`), or a `.sql`. A copy names its school inside; another school's is refused unless `--from-school SHORT` says so on purpose | |
| | `--unsigned` restore a copy that has no signature: one from before v0.18.2. A copy whose signature is **wrong** (changed since, or another server's) is always refused | |
| `eactl restore-check "Name"` | Loads a copy (the newest, or `--file FILE`) into a throwaway database, with a throwaway login, and shows its athletes, sets and reports, with their original times, beside the school's; then deletes the throwaway database | no |
| `eactl backups` | Every school's nightly copy off the server: the last one that worked, whether the storage refuses to delete it, and any late (over 26 hours), paused, unsigned or not set up | no |

Safety copies are `pg_dump` files in `/var/lib/edgeathlete/snapshots/<short name>/`, root only. The last 5 per school are kept, none older than 30 days. `remove` and `restore` take one by themselves. **They're on the same Dell as the schools**, so they don't survive losing the machine: that's what the nightly copy off the server is for (the `offsite-backup` job, once it is set up: see `scripts/remote/README.md`, "Off-site copies"). Both are the same format; the nightly one is gzipped and locked with a key only you hold.

## Looking inside a school

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl support-email` | Says where coaches' feature requests and problem reports go | no |
| `eactl support-email you@example.com` | Changes it for every school on this server, without a release (`-` for none: they go to the address for schools' requests). Shows the schools and asks first. Each running school's django restarts, which ends open sets, so do it outside training hours | yes |
| `eactl test-email "Name"` | Sends one harmless test email from the school. Asks for the address. Counts toward the school's email limits | sends an email |
| `eactl get-session-link "Name"` | The link athletes use to join: the running session, plus any set up but not started | no |
| `eactl logs "Name" PART` | The last 100 lines a part printed. PART is `django`, `react`, `mosquitto`, `mqtt-listener`, `monitoring-publisher`, `setup` (Django's start-up step: migrations, rack recovery) or `sim`. `-f` keeps following | no |
| `eactl shell "Name"` | A command line inside the school's Django, for `manage.py` commands by hand. `exit` to leave | whatever you type |
| `eactl export "Name"` | Everything the school has recorded, in one zip: the **complete copy** an administrator can download from **Export my data** (spec 19). The school's page lists it as "Operator export", with nothing to download. Written to `<short>-export-<date>.zip` here, or `--to FILE`; only you can read it; never replaces a file; nothing is kept if the export fails or is stopped. **It holds athletes' names and records**: keep it private and delete it once it has gone where it's going | no (writes a file here) |

## eactl itself

| Command | What it does |
|---|---|
| `eactl version` | eactl's release, the newest release, and each school's |
| `eactl self-update` | Brings eactl to the newest release now instead of waiting for the hourly timer. Asks for your password. Never touches a school; that's `eactl update` |
| `eactl help` | The command list |

## Where things live

| What | Where | Why there |
|---|---|---|
| The code and YAML eactl uses | `/srv/edge-athlete/Edge-Athlete-Remote` (root) | Belongs to the machine, not whoever's logged in. Replaced on update, never edited in place |
| The settings | `/etc/edgeathlete/eactl.env` | The machine's settings. They survive every code update |
| The server's read-only repo key | `/etc/edgeathlete/deploy-keys/` | Same place a local install keeps its own |
| The `eactl` shortcut | `/usr/local/bin/eactl` | Typeable from any folder |
| Your cluster login | `~/.kube/config` | It *is* your access, so it stays personal |
| Safety copies | `/var/lib/edgeathlete/snapshots/` | Root only |

The script itself is `scripts/remote/eactl.sh`. Each command's block opens with a comment saying what it does and why.
