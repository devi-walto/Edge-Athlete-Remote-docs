<!--
this page — the big screen on the gym wall, and why it's the same file as the
coach's live room.

The live-room hook (react/src/live/useLiveRoomState.ts) is mostly guards against showing
the room something untrue. Each guard here came from a real way it went wrong;
read the list before removing one.
-->

# Room display

The big screen on the gym wall. In a second mode, it's also the coach's live room: they started as the same file, `Dashboard.jsx`, and are now split: the wall is `react/src/room-display/RoomDisplay.tsx`, the coach's live room is `react/src/coach/session/SessionRoom.tsx`, and one shared hook (`app/useRoomScreen.ts`) takes `mode="wall"` or `mode="coach"`.

## Tool changes at a glance

| Job | First | Now | Where it lives |
|---|---|---|---|
| Wall and coach views | — | **one hook, `mode="wall"` or `mode="coach"`**, two screens | `app/useRoomScreen.ts` |
| Knowing the room changed | MQTT messages only | **MQTT `room_state_changed`, plus a backstop poll** (every 90 seconds while live, 20 while reconnecting) | `live/useLiveRoomState.ts` |
| Online | a coach signed in on the TV (v0.8.1) | **the school's common login** (v0.10.0); still the wall's own snapshot | `app/useRoomScreen.ts` |

## The problem

The wall and the coach's screen show the same room, changing at the same moments. The wall is **public**: anyone walking past sees it, other athletes, visiting teams, parents. And a scoreboard that's quietly wrong is worse than no scoreboard: a coach who catches it lying once stops trusting it.

## Try 1: two separate screens

**Why I passed on it:** they'd drift. The same event would need handling twice, and the two views would eventually disagree about what the room looks like, which is exactly what a coach would notice.

**Where I landed:** one component with a `mode` prop. They share a file because they share a heartbeat: the same live-room hook drives both, and both ask the same route for different amounts of detail. **The mode check matters**, not cosmetic: every change has to be thought through for both audiences.

## The wall gets less than the coach

The wall gets names and numbers: who's at each rack, the set, the reps, the speed. It never gets database ids, the roster or anyone's history. Those are only in the coach view.

Both views call {ref}`GET /api/room-state/ <mc-room-state>`. The coach view adds `?details=true`, and that needs a coach login. The wall can't receive the rest by accident: it never asks for it.

**Online it's one step stricter.** The server only shows the room to someone signed in. From Oct 30 (v0.8.1) that meant a coach signing in on the TV; before it, the online wall got a `401`, and the refusal signed the coach out of that browser. Since v0.10.0 the TV signs in with the school's common login ({doc}`remote/access`). An athlete in the running session can open the same view on their phone. On the local install nothing changed: no sign-in, and no login sent even if one is left in the browser.

## How it finds out the room changed

MQTT only ever says "look again," never "here's the data": a `room_state_changed` with a revision number, then the screen fetches the room. That design, and why, is in {doc}`real-time`.

**Try 1: refresh only when a message says so.** Efficient while messages arrive, and a dead end when one goes missing. The screen sat on stale data until someone reloaded it. On Aug 11 the wall display never heard a session start.

The trap: a 15-second staleness timer looked like a refresh timer, and wasn't. It only changes a status label.

**Where I landed:** a **backstop poll** calls the same refresh, every 20 seconds at first. Since spec 15b it's every 90 seconds while messages are arriving and 20 while it's reconnecting, and a hidden screen doesn't fetch at all. It keeps the last good snapshot if the poll fails, and it yields to a fetch already running instead of stacking on top of one. Messages are still the fast path; the poll means a missed one can't freeze the room.

## The careful part: not lying to the room

Most of the live-room hook exists to stop a screen showing something untrue. Each guard came from a specific way it could go wrong:

- **A fetch in flight blocks a second one**, but remembers a newer revision arrived and fetches again once the first lands. Without it, a burst of changes could leave the screen on an older answer that happened to return last.
- **Answers meant for a previous mode or login are thrown away.** Switching wall to coach fires a new request; without a generation check, the old reply could land after the new one and overwrite it.
- **A failed refresh keeps the last good snapshot** and marks the connection stale, rather than blanking a wall screen mid-session. Stale but readable beats empty.
- **Incoming messages are checked hard before they're trusted:** schema version, message type, a sane positive revision, an ID matching a strict pattern, and a size cap. A screen shouldn't trust a message just because it arrived.
- **Revisions only move forward.** A replayed or out-of-order message can't rewind the screen.
- **If the broker goes quiet for 15 seconds, the connection shows as stale.** A frozen scoreboard that looks live is worse than one that admits it.

## The settings cog

The wall has a small settings cog holding one thing: **Change device role.** A wall-mounted screen has no keyboard and is often out of reach. Without an on-screen way to change what the device is, repurposing it means getting a keyboard up to a screen above head height. The cog is the difference between a two-minute change and a ladder.

## Things I passed on

- **Two separate screens.** Try 1.
- **Ids, the roster or history on the wall.** It's public.
- **Data in the broadcast.** See {doc}`real-time`.
- **Assigning athletes to a rack ahead of time** on this screen. Who's at a rack is decided by who checks in there, not by a plan made earlier (see {doc}`rack-screen`).

## What it cost

- **One file, two audiences.** Every change gets thought through twice.
- **A room update is a message and a fetch,** plus a backstop fetch per screen even when nothing changed. Cheap, and it buys a room that can't freeze.
- **Online, the wall has to be signed in** once, with the common login.
