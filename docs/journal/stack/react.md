# React

*Both installs*

**Why I picked it.** I learned it at my internship at the Cyber Innovation Center in Bossier, where they also taught me to use IndexedDB in a PWA to keep app state.

**What it is.** The app every screen runs, as a PWA: one app on any phone, tablet or laptop. One codebase, several faces chosen by the address. Vite is the build tool.

**How we use it.** The role comes from the path, and decides the PWA identity:

```
/rack/{n}          the athlete's screen at a rack
/dashboard         the wall display
/coach/planning    the coach's workspace (also /session, /analytics)
/coach/setup       the room layout
/rack/setup        a tablet making its own rack
/athlete           an online athlete's sign-in and own pages  (remote)
/session/{id}      the session link: the athlete's own rack    (remote)
/login-link        setting a login from a coach's link         (remote)
```

The app is built at image build time and served by nginx as static files. There
is no Node process in production. Since v0.20.3 it comes in parts: one each for the coach's
workspace, the account pages, an athlete's pages and a rack's screen, plus the libraries. A
screen left open through a release keeps working, and moves to the new version by itself when
it needs a part that is gone ({doc}`../../handbook/reference/performance`).

**Where it lives.** `react/src/`, in folders by who uses the screen (see "The front end gets tidied" below). Built into `react/dist/`, which is gitignored —
the container builds its own.

**Worth knowing.** `react/src/rack/`, `react/src/live/repBuffer.ts` and `react/src/lib/deviceId.ts` (then `db/repBuffer.js` and `device.js`) were a **frozen contract** for most of the project. The freeze was lifted on Aug 10; they're ordinary files now ({doc}`../core/rack-screen`).

A screen that exists on both installs is **one screen**, with the online-only parts behind `useDeployment()`, never a second copy.

**More:** {doc}`../core/rack-screen` · {doc}`../core/coach-screens` ·
{doc}`../core/room-display`

## The front end gets tidied (Nov 2026)

**The problem.** The coach redesign (four specs of new screens) was about to land on a front end that had grown screen by screen: files with no home, a 1,000-line `Dashboard.jsx` holding most of the coach's console, and old names for things the app calls something else. Building the redesign on top of that would have made every one of those problems worse.

**Where I landed.** A refactor called spec 10-1, done first and on its own, with one rule: **nothing a person can see or do changes**. Folders by who uses the screen (`planning`, `session`, `analytics`, `room-layout`, `accounts`, `rack`, `room-display`, `athlete`, plus shared `ui`, `api`, `live`, `lib`); files named for what they export, in the app's own words; no file over 300 lines of code; every call to the server in one folder and every broker connection in another; the whole front end in TypeScript, strict. Guard tests fail if any of that slips, and a tool fails the build on code nothing uses. Files were moved first and split or typed afterwards, never both at once, so each step could be checked.

**What I passed on.**

- **Refactoring while building the redesign.** The cleanup would have been mixed into new screens, and nothing could have proved the old ones still worked.
- **A routing or state library.** The hand-written router stays; it isn't what was wrong.
- Also kept out on purpose: a lint tool and formatter (they'd touch every file and bury the proof that nothing changed), and turning the tests into TypeScript (they stay as they were, so they prove the conversion changed no behaviour).

**What it cost.** Many days of build time across eleven phases, and spec 10 (rack setup) and spec 11 (the rack screen) waited behind it, paused part-way.

**Still awkward.** Two old pages (the local Room Layout page and the old Bluetooth setup page) stayed over the line limit until spec 10 deleted them. The proof that nothing changed was automatic (the same words, routes and styles as before, and the same tests) plus walks of the app; no before-and-after screenshots were ever taken.
