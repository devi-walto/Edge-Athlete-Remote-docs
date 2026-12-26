<!--
this guide — everything about a RACK SCREEN, in one place.

It used to be a section inside base-station.md, which put the tablet's install,
its sensor and its NFC reader inside a document about the server. Two
different machines, two different jobs: the base station runs the stack, a screen
runs a browser. If you add to this file, add inside a dropdown — same rule as the
base station guide.
-->

# Rack screen

:::{note}
A rack screen is the **opposite of the base station**. The base station broadcasts
the Wi-Fi and runs the server; a screen is a **client** that joins that Wi-Fi and
boots into a locked full-screen browser. It runs no server and no Docker.

For the base station itself, see {doc}`local-install`. For the decisions behind
this setup, see {doc}`../../journal/core/local/base-station` and {doc}`../../journal/core/rack-screen`.
:::

## Install it

```bash
scp scripts/rack-screen/rack-bootstrap.sh pi@<screen>:/tmp/
ssh -t pi@<screen> 'sudo bash /tmp/rack-bootstrap.sh'
```

Use whatever account the screen was imaged with in place of `pi`. Like the base
station, the first run prints the screen's public key and waits while you add it as a
read-only deploy key.

**To update later: `ea-update`** on the screen.

No role argument — a rack screen is a rack screen. A **coach tablet** is the one
exception and is provisioned by hand:

```bash
sudo scripts/rack-screen/rack-kiosk-setup.sh coach
```

Two things it will not guess, and both have caught people out:

| | |
|---|---|
| `AP_PASSWORD=` | needed once the base station is off the default password. Without it the screen fails to join and says *"is the base station powered on?"* — which points at the wrong thing entirely. |
| `SCREEN_ROTATE=` | rack screens install **portrait** (`right`) by default. Pass `normal` for a landscape tablet, or fix it afterwards with `ea rotate-left`. |

```bash
ssh -t pi@<screen> "sudo AP_PASSWORD='your-password' SCREEN_ROTATE=normal bash /tmp/rack-bootstrap.sh"
```

⚠️ The assignments go **after** `sudo`. It scrubs the environment, so anything set
before it never reaches the script — and the screen would install with defaults
while looking like it took your settings.

## The short commands

On the screen, from any shell. These are the SCREEN's commands — the base station
has a different set under the same names.

| | |
|---|---|
| `ea-update` | pull latest code and re-provision this screen |
| `ea-restart` | restart the browser, keeping this screen's identity |
| `ea-rotate-<dir>` | turn the screen: `left`, `right`, `normal`, `inverted` |
| `ea-kiosk-log` | the last lines the launcher printed |
| `ea-kiosk-exit` | leave the kiosk for the desktop (Ctrl+Alt+K) |
| `ea-help` | the full list |

`ea rotate-left` takes effect **now and at the next boot** — it writes
`/etc/edgeathlete/screen.conf`, which re-provisioning deliberately leaves alone.
Do not prefix it with `sudo`: it needs your desktop session to reach the display,
and elevates internally for the part that writes `/etc`.

:::{dropdown} Which way is "left"?

`left` and `right` are both portrait; which one depends on how the tablet is
mounted. Try one, and use the other if the picture is upside down.

⚠️ **Check a corner tap, not just the middle.** Rotation remaps touch input to
match the display, and when that goes wrong the picture looks perfect while every
tap lands somewhere else. Pressing near an edge is how you notice.

X11 only. Under Wayland (Raspberry Pi OS Bookworm defaults to labwc) `xrandr` is
not the mechanism and rotation quietly does nothing — it belongs in the
compositor's config there.
:::

## Set a rack up

A rack makes itself. There are no numbered slots to hand out and no node IDs to type.

1. **Open the tablet.** A fresh device opens straight on **Set up this rack**. At a gym
   there is no sign-in. Online, the tablet signs in first with the school's common login
   (one login per school, for rack tablets and TVs; see {doc}`../../journal/core/remote/access`).
   If it says there were too many wrong passwords today, sign in on the tablet as a coach,
   sign out, then use the common login.
2. **It makes its rack the moment the screen opens**, named with the next free name
   (*Rack 1*, *Rack 2*, …). Keep it or type another name.
3. **Pick the sensor on this bar** from the list. A sensor already on a rack whose tablet
   is live is not offered.
4. **Press *Start the 60-second check* and do one rep with the bar.** When the sensor
   counts that rep it is linked to the rack and the tablet goes on to the rack screen.
   *No sensor for now* skips the check.

A coach can do the same from **Room Layout** (*Link sensor* or *Change sensor* on the rack's
card). Both screens show the same 60-second countdown, and the tablet moves on when the
rep arrives.

:::{dropdown} At a gym: a sensor shows up by itself
On a local install the first pulse from a sensor the base station does not know makes its
row: no owner, no rack, named by its ID until a coach names it in Room Layout (name it the
same as the sticker). Online a sensor exists only by claiming itself with a one-time code,
so nothing appears on its own there.
:::

:::{dropdown} A gym tablet that is really a coach tablet
At the bottom of **Set up this rack** a small link, **This is a Coach Tablet**, gives back
the rack the screen just made (refused while a set is open) and opens the coach app. The
tablet remembers the choice. The old three-way picker (Rack Tablet, Base Station Display,
Coach Admin) is gone: the room display is reached from a rack's corner switch.
:::

:::{dropdown} The corner switch: rack screen and room display
While nothing is happening at the rack, a small button in the corner flips the tablet to
the room display, and the room display has one back to the rack. Each asks first; Cancel
changes nothing, and a reload keeps whichever the tablet was showing. It is not shown
during a set.
:::

:::{dropdown} Clear or Remove (Room Layout)
Both end a set in progress as a false set, because its reps were on the tablet, and the
confirm says so. Athletes' sets and check-ins are kept either way.

- **Clear** is for a tablet that is still there but stuck. The rack keeps its name, its
  tablet and its sensor, and is ready for the next lifter.
- **Remove** is for a tablet that is gone (broken, taken away, replaced). The rack leaves
  the list and its sensor is freed to link elsewhere. If that tablet ever comes back it
  goes to **Set up this rack** and makes a new rack.

*Clear all racks* clears every rack, one at a time.
:::

## What the installer sets up

:::{dropdown} Wi-Fi: why it joins the right network

The screen joins `EdgeAthlete` as a client, and the connection is given
`connection.autoconnect-priority 100`.

That priority is the whole point. `autoconnect yes` only means *eligible*, not
*preferred* — every NetworkManager connection defaults to priority 0, so a tablet
that has ever joined a home or campus network has that saved and equally eligible.
Without the priority it boots looking perfectly connected, to the wrong network,
and cannot reach the base station at all.

Other networks are deliberately left enabled as a fallback, so the tablet is still
reachable on a bench.

```bash
nmcli -f NAME,DEVICE,STATE connection show --active
```
:::


:::{dropdown} The hardware agent, and when it is skipped

A rack screen can own one piece of hardware, a systemd service:

| | |
|---|---|
| `edgeathlete-nfc-agent` | the USB NFC wristband reader |

Its dependency (`pyusb`) installs on its own, and a failure there does not stop the rest of
provisioning: the browser and the kiosk still come up, with the card reader skipped and a
message saying why.

**The WT901 Bluetooth sensor is retired**: every sensor now talks MQTT over the
base station's Wi-Fi. Provisioning no longer installs a Bluetooth agent, and re-provisioning
an old tablet removes the old `edgeathlete-rack-agent` unit and its config.
:::

:::{dropdown} NFC reader

One reader type is supported, a USB CCID contactless reader (`2ce3:9567`). Browsers can't
talk to it, so the agent does, over USB. It hands each tap to the rack's own browser at
`http://localhost:8766`, on that machine only. Tag IDs never cross MQTT, page addresses or
the normal logs.

The installer sets it up as the `edgeathlete-nfc-agent` service. Its settings are in
`/etc/edgeathlete/nfc-agent.conf`, including the rack number it reports for:

```bash
sudo RACK_NUMBER=3 bash scripts/rack-screen/rack-kiosk-setup.sh
```

Tap a tag on the contactless face. The agent waits for CCID slot-change notifications and
limits event processing to five cycles per second. A held tag creates one event;
remove it before tapping again. After USB recovery, remove and retap the tag to
generate a fresh notification. Unknown and off-roster tags both display
`Wristband not recognized`. USB errors close and reopen the reader every two
seconds until it recovers. Setting up a rack and finishing a set do not depend on NFC.

Which tag is whose is kept on the athlete. Write a tag ID as uppercase hex with no
separators, and never put a real one in the repository or a log.
:::

:::{dropdown} Firmware flashing

The sensor's firmware is an Arduino sketch in `esp32/edge_athlete_node/`, version 2.3.5. The
board is a Seeed XIAO ESP32-C6; `sketch.yaml` beside it sets the build up, so no options are
needed.

```bash
cd esp32/edge_athlete_node
cp site.h.example site.h        # then set the schools' domain in it (git ignores this file)
arduino-cli compile
arduino-cli upload -p <USB port>
```

Then join it to the Wi-Fi from its own setup page (it opens a network of its own when it has
no Wi-Fi saved). See {doc}`../../journal/stack/esp32` for how it works.

No sensor to hand? `ea-sim` plays one, with nothing to flash.
:::

## When something is wrong

:::{dropdown} The screen is blank, or stuck on "waiting for basestation"

```bash
ea-kiosk-log
```

That is where the launcher's own messages go — including the two that matter most,
"waiting for basestation" and the snap warning.
:::

:::{dropdown} The wristband reader does nothing

```bash
systemctl status edgeathlete-nfc-agent
journalctl -u edgeathlete-nfc-agent -n 30
```

**Restarting every five seconds means it never started**, not that the reader is
broken. The usual cause was a missing `/run/edgeathlete` socket directory; the unit
now creates it with `RuntimeDirectory=`, so a screen provisioned before that fix
needs an `ea-update`.

If the service is genuinely running and the screen still says *"Card reader
unavailable"*, the browser is being blocked from reaching it: the page comes from
`http://basestation` and asks `http://localhost:8766`, which newer Chrome versions can
refuse. Lifters can still pick their name on the screen.
:::

:::{dropdown} It joined the wrong Wi-Fi

```bash
sudo nmcli connection modify "EdgeAthlete-client" connection.autoconnect-priority 100
sudo nmcli connection up "EdgeAthlete-client"
```

Only needed on a screen provisioned before the priority was set.
:::

:::{dropdown} The rack screen shows a set that will not finish

That is `recovery_required` — an open set whose screen is gone, or a controller
lease that got stuck. The rack screen renders it as `active`, so it looks like an
ordinary set with no way out.

A coach clears it from **Room Layout**: **Clear** on that rack's card. It ends the open
set as a false set, resets the controller, and leaves the rack with its name, its tablet
and its sensor, ready for the next lifter. If the tablet itself is gone, use **Remove**
instead.
:::
