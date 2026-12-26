<!--
this page — the shortest thing that lets someone read the code.

It used to be twenty minutes: the pitch, the devices, the rep path, a glossary, and
a tour of every service. The service talk now lives one page per service under this
one, so this page can stay the thing you actually read first. If you are about to
explain a tool here, write it in stack/ instead and link to it.
-->

# Orientation

What the system is, in about five minutes.

## What it does

Edge Athlete measures **how fast a barbell moves**, and shows that number to the
athlete while they lift.

Bar speed is the useful signal in strength training. Two athletes can both grind out
five reps at 225 lb, but if one is moving the bar slower than usual they are
fatiguing — and a coach who sees that can change the session before it becomes a bad
week. Counting reps will not tell you that.

Commercial systems that do this cost about **$1,995 per unit** — GymAware, with its
software included, or Perch, which then charges from **$3,000 a year** on top and sells
the mount, bracket and battery separately. Either way a ten-rack room is roughly
$20,000 of hardware. Edge Athlete does the same job with a mini PC and a sensor that
costs tens of dollars, not thousands.

(Prices checked September 2026, from each vendor's public pages. They move; the
comparison that matters is the order of magnitude.)

:::{important}
**There is no internet in the gym.** The local install's base station broadcasts its
own Wi-Fi and everything joins that. No cloud, nothing phoning home. Only coaches have
logins there; athletes just pick their name at a rack.

This one fact explains a surprising number of decisions later — including a whole
class of browser features we can't use there.

**The same app also runs online.** The remote server hosts each school at its own
HTTPS address, with coach and athlete logins and sensors that connect over the
internet ({doc}`journal/core/remote/hosting`). Where the two differ, the page says so.
:::

## The four devices

| | |
|---|---|
| **Node** | a sensor on the bar. Works out each rep's speed **on the device** and sends one message per rep. Never streams raw data. |
| **Base station** | a mini PC in the gym. Runs the database, the web app, the broker, and the Wi-Fi itself. Online, the remote server does this job for many schools. |
| **Rack screen** | a tablet at each rack. What athletes touch. |
| **Wall display / coach tablet** | the same web app in two other modes: the room display, and the coach's screens. Online, an athlete's own phone is one more. |

## How one rep travels

```
sensor ─► broker ─► rack screen ──► browser storage
                                        │  reps pile up here during the set
                                        ▼  ONE post when the set ends
                                     django ──► postgres ──► broker ──► wall + coach
                                                          ("something changed")
```

Two things in that line surprise people, and both are deliberate:

**The server never sees a single rep message.** Reps go sensor → broker → tablet and
stop there. The `Rep` rows are written once per completed **set**. The tablet does
tell the server each new rep count as it goes, so the room can show it; that saves
the rack's live state, not the rep.

**The tablet is what keeps the data safe**, not the server. Reps are written to
browser storage as they arrive, so a Wi-Fi drop mid-set loses nothing.

## Three things that will confuse you otherwise

**A plan stores a percentage, not a weight.** "Back Squat 5×3 at 80%" is written
once for a whole group; each athlete's bar is worked out against their own current
max when the screen is read. That max can go **down**, and prescribed weights follow
it down. That is the design — {doc}`handbook/reference/database-tables`.

**A plan, a date and a training day are three things.** A Training Program is the plan, a slot on
the Calendar says which of its days falls on which date, and a Training Session is the day that
actually happens. {doc}`handbook/reference/database-tables` walks through them.

**Live updates do not go through the web server.** Screens talk to the broker
directly, hear only that something changed, and fetch the details themselves. Adding a WebSocket layer to Django was considered and rejected —
{doc}`journal/core/real-time`.

## The stack

Every tool, what it does here, and why I picked it: {doc}`journal/stack/index`. Short on purpose.

## Then read one journal page

Whichever part you are about to touch — that is where the *why* lives.

- athletes, plans, weights → {doc}`handbook/reference/database-tables`
- endpoints, permissions, auth → {doc}`handbook/reference/api`
- how live data moves → {doc}`journal/core/real-time`
- the machine, its Wi-Fi, deployment → {doc}`journal/core/local/base-station`
- the athlete's screen → {doc}`journal/core/rack-screen`
- the coach's tools → {doc}`journal/core/coach-screens`
- the wall display → {doc}`journal/core/room-display`

For how the project got here instead, read {doc}`journal/timeline`.
