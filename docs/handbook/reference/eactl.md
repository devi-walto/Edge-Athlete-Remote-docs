<!--
this page — every eactl command on one page, for looking things up.

eactl is how the remote server is run: SSH in, type eactl. Each command prints the
kubectl it runs before running it, so you can see (and learn) what it did. For the
step-by-step version, see the Remote server guide.
-->

# eactl

The remote server's commands. **It runs on the server:** SSH in, then type `eactl`. `eactl help` prints this list. Every command prints the `kubectl` it runs before running it.

A school is named by its **name** (`"Demo U"`) or its **short name** (`demo-u-u3fyig`, made once from the name and never changed). Tab completion fills in both.

For the step-by-step version, see {doc}`../guides/remote-server`.

## Set up the server (once per server)

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl init` | Asks this server's settings (app domain, certificate email, commerce domain, an older Porkbun domain if any, the from address for emails and your address for schools' requests) and saves them to `/etc/edgeathlete/eactl.env`. Puts the `eactl` shortcut in `/usr/local/bin` | settings only |
| `eactl check` | Is this server's cluster answering? | no |
| `eactl apply-cluster` | Puts the server-wide add-ons on (`k8s/cluster`: cert-manager, Let's Encrypt issuers, the one wildcard certificate, Traefik settings, the one request-body limit every school's API uses, the hairpin DNS rule, the address updater, the holding page, the deploy login). **Shows a preview first** | yes, server-wide |
| `eactl apply-db` | Puts the shared Postgres on (`k8s/db`). Applied on its own, with its own preview, because if it goes wrong every school is affected | yes, every school |

## Schools

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl new "Name"` | Makes a school: its namespace, its database and database login in the shared Postgres, its settings and secrets, and the app. Public over HTTPS straight away; nobody can do anything there until it's claimed with its setup code | yes |
| | `--version v0.8.2` a different release than the other schools · `--address x.y.com` an address outside the domain (gets its own certificate; its DNS record is yours to make) · `--canary` updated first on every deploy (the demo) | |
| `eactl list` | Every school: name, short name, status, release, address | no |
| `eactl status "Name"` | One school's health: each part, its release, its certificate | no |
| `eactl move "Name"` | Moves a school to `<short name>.<domain>` (or `--address` another name under the domain). It answers at both addresses until `eactl move "Name" --finish` retires the old one | yes |
| `eactl remove "Name"` | Deletes a school: app, settings, database and database login. **Takes a safety copy first**, and only goes ahead once you type its short name | **deletes** |

## Releases

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl update "Name"` | Brings one school up to date with the template, at its current release. Also gives it the current email key and settings; if those changed, django restarts, which **ends open sets** | yes |
| `eactl update "Name" v0.8.1` | Moves one school to a release, forward or back. Before it changes release, its database changes are checked against that release; going back offers to undo them behind a safety copy, and **holds the school** | yes |
| `eactl update --all` | Every school. Schools marked `ea/canary=true` (the demo) go first; **if one fails, no other school is touched**. Held schools are skipped | yes |
| | `--version 0.8.2` same as typing the version · `--yes` no questions (what the automatic deploy uses) | |
| `eactl hold "Name"` | Keeps a school at its release. Automatic deploys and `update --all` skip it; updating it by name still works | label only |
| `eactl unhold "Name"` | Lets it follow releases again | label only |

## Logins

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl setup-code "Name"` | Issues the one-time code that claims a new school's first administrator. Send it to the school's coach. Running it again replaces the old code, which is also how to cancel one | yes |
| `eactl make-admin "Name" USER` | Makes an existing login an administrator again, for a school whose only administrator is locked out. Never makes a login or sets a password. `--reactivate` if that login was switched off | yes |

## Subscriptions

What a school pays for. The app never handles money: you send a quote or invoice yourself and record it here. A school with no subscription recorded has no limits.

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl subscription "Name"` | Shows the subscription in force, and athlete accounts and coach seats used against it | no (starts or stops the over-limit clock if the school has crossed its limit) |
| `eactl subscription "Name" --tier Trial --trial 2027-01-11:2027-02-07` | Starts an unpaid, unlimited Trial. It needs no paid limits or renewal date | adds a row |
| `eactl subscription "Name" --tier Starter --athletes 70 --coaches 2 --renews 2027-08-01` | Records a paid subscription. The first paid row needs all four; after that, give only what changes and the rest stays. Every change is a new line in the school's history, which its admin coaches see | adds a row |
| | `--purchased 2027-02-01` the purchase date (today on the first paid row, then carried) · `--tz America/Chicago` the school's time zone · `--trial 2027-01-11:2027-02-07` past or current trial dates · `--add-on-ends 2027-08-31` the last day of an add-on · `--grace-until 2027-03-20` nothing pauses before this date · `--note "..."` your own note, never shown to the school · `--trial none`, `--add-on-ends none`, `--grace-until none` take one off | |
| `eactl invoice "Name" add --number EA-2027-004 --amount 2000` | Records an invoice you sent. `--issued DATE` (today if left out), `--paid DATE` | adds a row |
| `eactl invoice "Name" paid EA-2027-004` | Marks it paid. `--on DATE` | yes |
| `eactl invoice "Name" list` | The school's invoices | no |
| `eactl usage` | Every school, one row each: this week's lifting, the previous four full weeks, athlete accounts and coach seats against limits, scheduling/limit warnings, and open subscription requests. A school whose command fails appears as Unavailable | no |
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

## Demo data

Only ever adds. It recognizes its own rows and never touches real ones.

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl seed "Name"` | Four invented athletes, each with a simulated sensor, a plan, a live session and a few finished sets. Refuses on a school with no coach yet, with another session running, or with a real athlete under a demo name. Asks for the short name. `--reset` removes its earlier demo rows first | adds rows |
| | `--guest-logins` (remote only) adds three guest seats for a live demo, Taylor Grant, Morgan Hayes and Sam Ortiz, each with a rack waiting in the room before anyone signs in. They and Jordan Lee get demo logins: first name / first name + `pass123` (`jordan` / `jordanpass123`). Someone who already has a login keeps it. A guest is never a phantom, so a seat nobody takes stays an empty rack | adds rows and logins |
| | `--usage-scenario mid-trial`, `finished-trial`, `renewal` or `coming-back` adds scheduled historical weeks, real sets and counted reps, max history, and the matching demo subscription. Finished trials freeze their report; renewal includes a Year Summary; coming-back has no open training. Use `--reset` to switch scenarios. Existing real subscription or usage history is refused, never mixed | adds rows and a demo subscription |
| `eactl sim "Name"` | Wakes the demo athletes' sensors for 2 hours. Each sends reps while its athlete's set is running | adds rows |
| | `--phantom` the athletes also lift on their own, set after set (except the hands-on demo athlete) · `--hours N` · `--stop` ends it early | |

## Safety copies

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl backup "Name"` | A safety copy of one school's database, now | no |
| `eactl restore "Name"` | Lists the school's safety copies (newest first, with why each was taken), asks which, and replaces the database with it. **Takes a fresh safety copy first**, so a restore can be undone too | **replaces the database** |

Safety copies are `pg_dump` files in `/var/lib/edgeathlete/snapshots/<short name>/`, root only. The last 5 per school are kept, none older than 30 days. `remove` and `restore` take one by themselves. **They're on the same Dell as the schools**, so they don't survive losing the machine. Nightly copies off the server aren't built yet.

## Looking inside a school

| Command | What it does | Changes anything? |
|---|---|---|
| `eactl test-email "Name"` | Sends one harmless test email from the school. Asks for the address. Counts toward the school's email limits | sends an email |
| `eactl get-session-link "Name"` | The link athletes use to join: the running session, plus any set up but not started | no |
| `eactl logs "Name" PART` | The last 100 lines a part printed. PART is `django`, `react`, `mosquitto`, `mqtt-listener`, `monitoring-publisher`, `setup` (Django's start-up step: migrations, rack recovery) or `sim`. `-f` keeps following | no |
| `eactl shell "Name"` | A command line inside the school's Django, for `manage.py` commands by hand. `exit` to leave | whatever you type |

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
