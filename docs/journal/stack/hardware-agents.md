# Hardware agents

*Local install*

:::{note}
**One agent now.** The WT901 Bluetooth agent was unused from Oct 27, when every rack moved to the MQTT sensor ({doc}`esp32`), and it was removed with spec 10 (Nov 16). A tablet provisioned earlier has its old unit removed the next time it is re-provisioned. The NFC wristband agent is the one way a rack reads a tag.
:::

**What it is.** A small Python program on a rack laptop that talks to hardware a
browser cannot reach.

**How we use it.** It runs beside the browser, not inside it:

```
NFC reader   ──USB──► ccid_rack_agent  ──HTTP──► the rack screen (localhost:8766)
```

The browser cannot do this job: browsers have no access to USB card readers at all.

**Where it lives.** `scripts/hardware/`, with its one dependency in
`requirements-nfc.txt` (pyusb, any Python). It used to be split from a Bluetooth
requirements file on purpose, so a machine that could not run one still got the other;
with only one agent left there is nothing to split.

**Worth knowing.** Online there is no wristband reader: the check-in list does the job.
Bluetooth may come back for the ESP32 sensor, and nothing here makes that harder.

**More:** {doc}`../../handbook/guides/rack-screen` · {doc}`../core/rack-screen`
