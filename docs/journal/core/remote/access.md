<!--
this page — who gets a login, how a remote athlete gets to their own rack, and
what each kind of login can do.

The local install's rules were written for a closed network, and the journal
said so (journal/apis: "if this ever runs on a network that is not private, this
is the first decision to revisit"). This page is that revisit. The local install
stays exactly as it was; logins only appear where the internet makes them
necessary.
-->

# Access

*Oct 5 – Oct 20, 2026 · specs 01, 03, 05; the common login added Nov 12–16, spec 10; coaches' login links Dec 24, spec 17; new sign-in limits Dec 26, spec 18.2*

## Tool changes at a glance

| Job | Local install | Remote server | Where it lives |
|---|---|---|---|
| Who's a coach | anyone logged in | **a login attached to a coach profile** (no stored role) | {doc}`../../../handbook/reference/api` |
| Athlete logins | none | **login links** a coach sends | `AthleteLoginLink` |
| One-time secrets (setup code, login links, sensor codes) | — | **one shared file** that makes, hashes and checks all of them | `services/one_time_secrets.py` |
| Sign-in limit | nginx: 10 sign-in tries a minute | **Django**: only *wrong* tries count, and past a limit the page does a small sum before each try | `attempt_limits.py` |
| Staying signed in | 8-hour sign-in, never renewed | **simplejwt refresh tokens**: athletes 30 days, coaches 7 | `coach_auth.py`, `settings.py` |

:::{warning}
**Making a new one-time secret? Use `one_time_secrets.py`.** Before it, each secret made, hashed and checked itself its own way. Now there's one set of rules: only a hash is stored, it works once, a newer one cancels the older one, and every kind of failure gives the same answer. A fix there reaches all of them.
:::

## The problem

In the gym, **the network is the lock.** Only devices on the base station's Wi-Fi can connect, so the rack screen needs no login, and "coach" can just mean "logged in."

Online, anyone on the internet can reach the server. Every open route is open to everyone. And the moment an athlete has a login, "logged in" stops meaning "coach."

So I needed three things: athletes who can only be themselves, coaches who can't be faked, and a remote athlete who lands on their own rack without picking anything.

## Try 1: the gym rules, as is

No login at the rack. Tap your name, lift. Any login is a coach.

**What worked:** in the gym, it's perfect. Nobody types a password between sets, and the results go up on the room's screens like a PR board. **The local install still works this way.**

**Why I moved on:** online, anyone with the address could lift as anyone, and it writes into a real athlete's history. And an athlete login would get full coach powers over the roster, plans and sessions. That check guarded 32 endpoints.

## Try 2: a session link where the athlete picks their name

The coach shares one link in the video call's chat. The athlete opens it and picks themselves.

**What worked:** one link for the whole group. That part stayed.

**Why I moved on:** it's Try 1 again with an extra step. Whoever has the link can pick any name. Linking a login *through* the session link has the same hole: it's shared with a whole group, so it can't prove who you are.

## Where I landed: two links, two jobs

**The login link says who you are.** Every athlete on the coach's roster has one button: **Send login link.** The coach sends it to that athlete directly, by text or DM. The athlete opens it and sets a username and password. Lost their phone, or forgot the password? The coach sends another.

A link touches the login, never the data. Every set, max and report stays where it was, so resending is always safe. Since whoever opens it *becomes* that athlete, it's treated like a password:

- **Single use, 3 days.** A newer link cancels an older one.
- **The secret goes after a `#`** (`https://<school>/login-link#<lookup>.<secret>`). Browsers never send that part to the server, so it never shows up in a request log, and the page wipes it from the address bar once read.
- **There are two kinds now.** A login link signs an athlete who already has a login back in and leaves their password alone. A **reset link** (24 hours) sets a new password and signs every other device out, so if an old password leaked, the other person is locked out.
- **The coach sees who has a login** and can remove it if the wrong person claimed it.

**The session link says which session.** It isn't a secret. The server only lets you in if your login is linked to an athlete who's on that session's roster, or in a training group that's part of it. Everyone else is turned away, logged in or not.

:::{warning}
**Two links, two rules.** A session link is fine in a group chat. A login link is personal: posted in a group chat, anyone in it can claim that athlete. The coach screen says so beside the button.
:::

**Once they're in, the server makes them a rack.** That's its own page: {doc}`virtual-racks`.

**What an online athlete sees.** Their own numbers on their own pages, and the live room while they're in the session, the same as the wall in the gym. The wall that matters is *between* programs, and that one is a separate database per school ({doc}`databases`).

## How the server tells logins apart

Nothing stores a role. A login attached to a coach profile is a coach. With the staff flag on, an administrator. A login attached to an athlete record is an athlete. A login attached to neither, or both, is refused everywhere, including at sign-in. Archiving an athlete switches their login off at once and keeps their history.

The coach side is work Braydon did on the team repository, brought in and built the same way for both installs:

- **One coach role.** Every coach can do everything. "Head coach" is only a label on a training group.
- **One administrator flag.** It covers running the school's account: inviting, resetting, switching off and promoting coaches, exporting the school's data, and its subscription. There's always at least one.
- **Administrators have an order** (Dec 26, spec 17.1). Nobody can change a login that was an administrator before theirs, so one stolen login can't lock the others out.
- **Coaches join with a one-time login link** (Dec 24, spec 17), or a typed code on a gym box. It replaced temporary passwords.
- **Changing your own login takes two things** (spec 20.3): the password, and a code sent to the email on file. A link from an administrator needs no code; it is the way back in.
- **An address for replies is not a login** (spec 20.4). A coach can add one when writing to support. It is kept with their own login, only they see it, and it never gets a login link or a code.
- **A one-time setup code** printed on the machine claims a new install, so the first visitor can't make themselves the administrator. Online, I hand the code to the school's coach.
- **No public sign-up.** The development login refuses to exist outside development.

**The demo is its own school**, with its own database and fake athletes. A demo coach inside a real school would see real athletes, because a coach login says who's coaching, not what they can see.

## The common login: one login for the room's screens (spec 10)

**The problem.** At the gym a rack tablet needs no login, because the network is the lock. Online, a tablet or a TV on the wall has nobody to sign in, but it still can't be open to the internet. And an athlete's login is the wrong tool: it says *who is lifting*, and a tablet is shared by everyone.

**Try 1: a login per tablet.** Every tablet would have its own username and password, made by a coach. **Why not:** that's a password to make, type and lose for every device, and a replaced tablet needs a new one.

**Try 2: tablets sign in as a coach.** **Why not:** a coach login can change plans and read every athlete. A tablet in a gym bag shouldn't hold that.

**Where I landed: one common login per school.** It is made for rack tablets and TVs and does little: set up and run a rack, show the room display, and nothing else. It is a real login row with its own kind, so the same checks that tell an athlete from a coach also tell it apart ({doc}`../../../handbook/reference/api`).

- **Every coach can see it** in Room Layout, behind **Show**, because they are the ones who type it into a tablet.
- **Administrators set it up and change it**, typing it straight in. There's no login link, because nobody owns this login the way an athlete owns theirs.
- **A tablet signs in on the athlete sign-in page.** The page notices it is the common login and goes on to **Set up this rack**.
- **Changing the password signs every device out at once.** The password is also kept sealed so Show can read it back, which no other password here is.
- **A coach can sign one device out** and the rest keep working: that device's next call is refused at once.
- **Only a gym that is online has one.** At the gym every route behind it answers 404, since there's no login on a rack.

**Why nothing in the seeder makes it.** The demo seeder never makes a login of its own: a login with a password written in the repository would be an open door on a real school's server. So the common login starts empty. An administrator sets it up in Room Layout, and the demo school does the same.

## Things I passed on

- **Athletes recovering a password by themselves, by email.** I'd have to collect and verify an email for every athlete, for a recovery path the coach already has. (Since Nov 29 a coach *can* email a link instead of texting it.)
- **Athletes signing themselves up.** The roster would fill with records the coach didn't make.
- **Athlete logins at the gym rack.** Tapping a name already answers "who's lifting," and logins cost forgotten passwords between sets.
- **An "invite the whole group" button.** Once athletes are linked, the session link plus their group already lets in exactly the right people.
- **The login link's secret in the path** (`/login-link/<secret>`). Every request log on the way would record it.
- **Deleting the old login when a new link is used.** Rows that record who made a training block point at it. It's switched off and renamed out of the way instead.

## What it cost

- **The coach is the only recovery path.** An athlete who forgets their login waits for their coach. With 30-day sign-ins, that should be rare.
- **The open routes behave differently on the two installs**: open on the local install, signed-in online. That's one setting tested both ways in CI, never two copies of the routes.
- **Removing an athlete from a group removes their remote access** to that group's sessions. That's on purpose.
- **An athlete in two programs has two logins** for now. One sign-in across programs is future work.
