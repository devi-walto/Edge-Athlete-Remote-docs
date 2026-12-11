<!--
this page — every MQTT topic: what starts it, how it travels, who hears it, and
what they do next. The REST side of each step is in the message contract.

Built from the code on Nov 6, 2026: the publishers (realtime/broadcast/publisher.py,
simulate_node, the firmware's messages.cpp) and the subscribers (realtime/mqtt_ingester,
react/src/live/brokerClient.ts). Checked again Dec 9, 2026, after spec 15b removed the
named broadcasts and narrowed the screens' listener (browser.acl, sensor_logins.py).
When a topic changes, change it here.
-->

# MQTT topics

Everything that moves live. For what each REST route takes and returns, see the {doc}`message-contract`. For who may call a route, see {doc}`api`. For *why* live data goes through the broker instead of the web server, see {doc}`../../journal/core/real-time`.

**Everything is collapsed below the two flows.** Open the topic you need.

## How one rep travels

```mermaid
flowchart LR
  S[Sensor] -- "node/{id}/rep" --> B[(Mosquitto)]
  B -- "node/{id}/rep" --> R[Rack screen]
  R -- "saves it in the browser" --> I[(IndexedDB)]
  R -- "PATCH rack state" --> D[Django]
  R -- "set ends: POST sets/{id}/complete" --> D
  D --> P[(Postgres)]
```

1. **The sensor** publishes each rep on `edgeathlete/node/{id}/rep` the moment it ends, at QoS 1.
2. **The rack screen** linked to that sensor hears it, but only while a set is running. It saves the rep in the browser's own storage first (`live/repBuffer.ts`), dropping a repeat.
3. **It tells the server the rep count and latest speed** with `PATCH /api/racks/{n}/state/` ({ref}`rack controller <mc-rack-controller>`), so the room can show it. That makes a room update (the flow below).
4. **When the set ends,** it sends every rep at once with {ref}`POST /api/sets/{id}/complete/ <mc-set-complete>`. That's the only place `Rep` rows are written. The browser's copy is cleared only after the server confirms.

**Django never hears a rep over MQTT.** It only gets reps in that one set-complete request.

## How a room update travels

```mermaid
flowchart LR
  A[Any change: set started or ended, rack state, session started] --> E[(MonitoringEvent row)]
  E --> W[monitoring-publisher]
  W -- "dashboard/state (retained)" --> B[(Mosquitto)]
  B --> V[Room display / coach's live room]
  V -- "GET /api/room-state/" --> D[Django]
```

1. **Something changes:** a set starts or ends, a rack's state moves, a session starts or ends. The handler writes a `MonitoringEvent` row.
2. **The `monitoring-publisher` worker** wakes once a second and, if rows are waiting, sends **one** `room_state_changed` message on `edgeathlete/dashboard/state` for the newest of them, retained. Once the broker confirms, every row up to it is marked sent. Many changes in one second make one message.
3. **The room display and the coach's live room** hear it. The message carries no athlete data, only "revision 418 happened."
4. **They fetch the truth** with {ref}`GET /api/room-state/ <mc-room-state>`, skipping any revision they've already seen, at most one fetch a second on the coach's screen and one every 2.5 seconds on the wall display and phones.

## At a glance

| Topic | Published by | Heard by | QoS |
|---|---|---|---|
| `edgeathlete/node/{id}/rep` | sensor firmware, `simulate_node` | the rack screen linked to that sensor | 1 |
| `edgeathlete/node/{id}/pulse` | sensor firmware, `simulate_node` | Django's subscriber | 0 |
| `edgeathlete/node/{id}/motion` | sensor firmware | **nothing**: screens may not listen to it | 0 |
| `edgeathlete/dashboard/state` | `monitoring-publisher` (retained) | the room display, the coach's live room | 1 |
| `edgeathlete/rack/command` | Django | every rack screen | 1 |
| `edgeathlete/system/wifi` | Django, local only | rack screens, the room display | 1 |

## How messages get to the broker

| | Local install | Remote server |
|---|---|---|
| Sensors and Django | plain MQTT, port **1883**, anyone on the base station's Wi-Fi | sensors: **`wss://<school>/sensors`**, each with its own token, publishing only its own `edgeathlete/node/<id>/pulse` and `rep`. Django and the workers: 1883, inside the cluster only |
| Browsers | MQTT over WebSockets, port **9001**, listen only: the four topics in the next column plus `system/wifi` | **`wss://<school>/mqtt`**, no login, listen only: `dashboard/state`, `node/+/rep`, `node/+/pulse`, `rack/command` |

**Who can read what.** The browsers' listener has no login, on either install, so treat anything on those topics as public. Since spec 15b none of them carries an athlete's name or id: a rep or pulse has a sensor id and numbers, a room change has a revision, a rack command has a rack number or a screen's id. Screens fetch names from the API, behind its own access rules. The rules files are `mosquitto/browser.acl` (local) and `k8s/app/base/browser.acl` (online). A sensor paired online before spec 15b keeps its older grant to everything under its own `node/<id>/` until it's paired again, so it can still send `motion`; no screen can read it.

**Rules for every message:** JSON, every topic under `edgeathlete/`, timestamps in ISO 8601 UTC (`"2026-07-07T07:23:55Z"`), and **no athlete names or ids**. The screens look those up through the API.

## From the sensor

:::::{dropdown} `edgeathlete/node/{id}/rep` — one completed rep
**What starts it:** a rep ending. The firmware ends a rep once the bar has slowed and stopped.

**How it travels:** QoS 1. The firmware keeps a rep that ended while it was offline and sends it on reconnect. A rep can arrive twice.

**Who hears it, and what next:** the rack screen linked to this sensor, only while a set is running. It saves the rep, drops a repeat, and updates the rack's state (step 3 of the rep flow).

```json5
{
  "node_id": "ea-169a84",   // "ea-" + the last 3 bytes of the chip's Wi-Fi address
  "rep_number": 1,          // 1 to 100, then wraps. Advisory ordering only
  "mean_velocity": 0.72,
  "peak_velocity": 0.91,
  "duration_ms": 640,
  "timestamp": "2026-07-07T07:23:55Z"
}
```
- **Not sent** until the sensor's clock is set: a rep without a time is dropped.
- **Not here:** `velocity_color`. The rack screen works it out ([Who computes what](database-tables.md#who-computes-what)).

:::::

:::::{dropdown} `edgeathlete/node/{id}/pulse` — heartbeat, every 5 seconds
**What starts it:** a timer on the sensor.

**How it travels:** QoS 0. A lost one is replaced 5 seconds later.

**Who hears it, and what next:** Django's MQTT subscriber (`realtime/mqtt_ingester`), which listens to `edgeathlete/node/+/pulse` **only** and updates that sensor's `Node` row: battery, signal, firmware, last seen. **On a local install the first pulse from a sensor the base station does not know also makes its row** (no owner, no rack, named by its ID until a coach names it); online an unknown sensor's pulse is ignored, since a sensor there exists only by claiming itself with a code.

```json5
{
  "node_id": "ea-169a84",
  "event_type": "pulse",
  "battery_level": 100,      // fixed at 100 for now: the sensor is USB-powered
  "signal_strength": -55,    // Wi-Fi RSSI, -120 to 0
  "firmware_version": "2.3.5",
  "timestamp": "2026-07-07T07:23:55Z"
}
```

:::::

:::::{dropdown} `edgeathlete/node/{id}/motion` — live bar speed, 10 a second
**What starts it:** a timer on the sensor, every 100 ms.

**How it travels:** QoS 0.

**Who hears it:** nothing. It was meant for a live speed readout on the rack screen. Since spec 15b the screens' listener may not subscribe to it, and the broker refuses it from a sensor paired since then.

```json5
{ "node_id": "ea-169a84", "event_type": "motion", "velocity": 0.412, "timestamp": "2026-07-07T07:23:55Z" }
```

:::::

## From the server

:::::{dropdown} `edgeathlete/dashboard/state` — "the room changed"
**What starts it:** any handler that writes a `MonitoringEvent` row: a set started or ended, a rack's state changed, a controller taken or released, a session started or ended, a sensor linked.

**How it travels:** QoS 1 and **retained**, so a screen that connects late still gets the newest one. The `monitoring-publisher` worker sends at most one a second: the newest waiting revision, standing for every row before it, and waits for the broker to confirm before marking them sent. Its reason is the newest one that isn't `node_health_changed`, so a sensor heartbeat can't hide a set ending. How long rows are kept, and why it's built this way: {doc}`../../journal/core/real-time`.

**Who hears it, and what next:** the room display and the coach's live room (`live/roomMonitor.ts`, `live/useLiveRoomState.ts`). They ignore anything but `room_state_changed`, skip a revision they've seen, and call {ref}`GET /api/room-state/ <mc-room-state>`.

```json5
{ "schema_version": 1, "type": "room_state_changed",
  "reason": "set_completed",               // set_started, set_completed, session_started, rack_state_changed, …
  "revision": 418,                          // goes up each time
  "event_id": "6f1c…", "occurred_at": "2026-07-07T07:23:55Z" }
```

Until spec 15b, Django also sent a `leaderboard_update` here after every completed set, with the athlete's name, id and numbers. Nothing listened to it, and anyone could read it online. It's gone.

:::::

:::::{dropdown} `edgeathlete/rack/command` — "go back to setup"
**What starts it:** a coach removing a rack. {ref}`POST /api/racks/{n}/remove/ <mc-rack-remove>` sends it with that rack's number, once the rack is gone. (*Clear* does not: that tablet stays on its rack.)

**How it travels:** QoS 1, fire-and-forget. A screen that's off finds out the next time it asks the server who it belongs to.

**Who hears it, and what next:** every rack screen, from boot, assigned or not (`rack/RackCommandListener.tsx`, shown by `app/App.tsx`). If the target matches itself, it goes to `/rack/setup` (*Set up this rack*), where it makes a new rack.

```json5
{ "type": "enter_setup", "target": "all" }   // "all", a rack number, or a screen's device_id
```
- `type` is an envelope: an `identify` command (flash a screen so a coach can spot it) is reserved but not built.

:::::

:::::{dropdown} `edgeathlete/system/wifi` — the Wi-Fi password is about to change (local only)
**What starts it:** a coach changing the base station's Wi-Fi password (`POST /api/system/wifi-password/`). The host agent waits a few seconds after this before it restarts the access point.

**How it travels:** QoS 1, **not retained**.

**Who hears it, and what next:** rack screens and the room display (`app/WifiChangeOverlay.tsx`), which show the new password so someone can rejoin them after they drop off. The coach typed it, so the coach's screen doesn't need it.

```json5
{ "type": "wifi_password_changing", "password": "the-new-password" }
```
- **It puts the password on the broker in the clear.** Anything on the gym's Wi-Fi can read it. That's an accepted trade on a closed network with trusted screens.

:::::

:::::{dropdown} Removed in spec 15b: `rack/{n}/state` and `coach/state`
**`edgeathlete/rack/{n}/state`** carried Start Set, End Set and Back to set, each with the athlete's name and id. No screen listened to it, and online anyone could read it, so spec 15b removed it. The rack screen and the room learn about sets from the API and `dashboard/state`.

**`edgeathlete/coach/state`** was reserved for a fatigue alert and never sent. Its unused publisher is gone too. A new topic needs a line in both `browser.acl` files before any screen can hear it, and must carry no athlete names or ids.

:::::
