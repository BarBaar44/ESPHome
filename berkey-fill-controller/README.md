# Berkey fill controller

ESP32 on the rev G carrier board. It fills the upper chamber of a Berkey water filter from the mains, through a motorised ball valve and a backup solenoid. Two Modbus level probes measure the chambers and a flow sensor measures the supply.

- Logic: [`berkeyfillcontroller.yml`](berkeyfillcontroller.yml) (package).
- Settings: [`base/berkey-fill-controller.yaml`](../base/berkey-fill-controller.yaml) (device file).

## When it fills

An **automatic fill** starts when all of these are true:

- filling is enabled, and no abort is latched;
- the float switch is dry;
- both probes are answering;
- the **lower** chamber is under `fill_below_cm`;
- **no fill has started yet this cycle**. A new cycle starts when the lower rises above `fill_below_cm + rearm_margin_cm` (the last fill's water has come down), or when the upper drops under `upper_empty_cm`;
- **Allowed addition** is at least `min_fill_cm`.

So the upper is filled as full as allowed once, and the controller waits for that water to come down before it fills again. There are no small top-ups while the upper drains.

**Fill now** skips the lower-level and once-per-cycle conditions, but not the safety checks.

### Home Assistant: needed to start, not to finish

`input_boolean.waterfilter_fill_permitted` ("somebody home"):

- **Starting a fill** (automatic or *Fill now*) needs an API connection and the flag on. Fill status shows `waiting - no HA connection` or `waiting - nobody home`.
- **A running fill** stops normally (no latch) when the flag goes off while connected. A lost connection does not stop it: it finishes on its own stops and aborts.
- Caveats: "connected" means any API client, the dashboard log viewer included, and the sensor keeps the last value HA sent. An `unknown` or `unavailable` from HA may not clear it.

Calibration needs the API.

## The invariant: allowed addition

Everything added to the upper ends up in the lower. So the limit is the lower's headroom, not the upper's capacity:

```
allowed_mL = (lower_full - lower_now - safety_margin) x ml_per_cm
             - upper_now x upper_ml_per_cm
allowed    = allowed_mL / upper_ml_per_cm      (cm of UPPER level)
             and never more than upper_full - upper_now - upper_margin
```

The sum is done in millilitres because a centimetre holds less in the upper: the filter elements stand in it. The lower holds 366 mL per cm (21.6 cm across, empty); the upper about 290 with 2 elements. A third element lowers the upper's value a little.

## Stops

Three normal stops. Whichever fires first closes the valve. They are not fully independent: all three are sized from the upper reading at the start, so a probe that reads too low over-sizes all of them (see *upper not rising* below, and the float):

1. The upper level reaches the target (needs the upper probe).
2. The flow meter counts the target volume (needs the flow sensor).
3. The time limit runs out (needs nothing). It's sized per fill:
   ```
   timeout = allowed_L / expected_flow_lpm x 60 x timeout_factor + valve_travel_s
   ```
   capped at `max_fill_seconds`. Reaching it means stops 1 and 2 both failed, so it's an abort.

**Aborts** close the valve and latch: no fill or calibration until someone presses *Clear abort latch*. They are:

- stale probe;
- no flow with the valve open (after `no_flow_grace_ms`);
- flow above `max_flow_lpm` for `high_flow_s` readings in a row (the restrictor has drifted open);
- upper not rising: once more than `rise_slack_ml` has flowed, the upper must have risen at least `rise_min_fraction` of what the counted water beyond that should give. This catches an upper probe that keeps answering but reads too low;
- timeout;
- float switch;
- *Stop fill*.

A reboot during a fill ends it; it never resumes.

**Leak check:** flow with the valves closed latches an abort. The flow sensor is upstream of the valves and always full, so any reading is real flow.

## The float: a stop in hardware

The float switch's NC contact feeds the coil supply of both relays. When water lifts the float, both relays drop and the valve's close wire is powered, whatever the GPIOs do. GPIO33 only lets the firmware see the trip.

With nothing plugged into J5, the relays can never switch on and the float reads tripped. For a bench test, bridge J5.

## Valve and relays

- **K1** switches the valve between open and close. At rest, its NC contact powers the close wire.
- **K2** sits in series with the open wire and is off at rest, so a welded K1 contact can't open the valve. Opening needs both.
- After a stop, K2 stays on for `valve_travel_hold` so the valve can finish closing. Valve travel: 15 s on the label, 11 s measured. `no_flow_grace_ms`, `valve_travel_hold`, `valve_travel_s` and `cal_settle` all depend on it.

## Water path

```
shutoff -> flow sensor -> ball valve -> backup solenoid -> restrictor -> lid inlet
```

- The backup solenoid is wired in parallel with the valve's open wire and shuts within a second when K1 drops.
- With both valves in series, the leak check only catches both passing. Once a year, lift the solenoid's ferrule and run a fill to test the ball valve on its own.
- The restrictor is after the solenoid, so the solenoid must be a 0 bar type (direct or semi-direct). Pilot types won't stay open.

## Calibration

Put the outlet pipe in a bucket on a tared kitchen scale with 1 g resolution. This works with filling disabled and without the probes.

1. Set *Calibration run time*. Mind the bucket: unrestricted flow is about 5.75 L/min.
2. Press *Calibration run*. The valve opens, waits `cal_settle` while it travels, counts during the timed window, then closes and holds.
3. When *Calibration active* goes off, weigh **all** the water and enter the grams in *Calibration water weight*. Starting a run resets it to 0.
4. Read the results:
   - *Calibration pulses per litre* is K → `pulses_per_litre`.
   - *Calibration steady flow* is the flow during the window only → `expected_flow_lpm`. It needs the weight from the same run.

Procedure: one run fully open, then close the restrictor until the steady flow is about 2.0 L/min, then three runs of 60–90 s. Average K, enter both values, reflash.

## Filter counter

- *Water filtered total*: all water since the counter was added. Never reset.
- *Water since filter change*: goes to 0 when you press *Filters replaced*.

Both count everything that passes the flow sensor, except calibration runs (that water goes in the bucket). They are stored in litres in the ESP32's flash, so they survive reboots and OTA updates, and a new `pulses_per_litre` only affects water from then on. A power cut during a fill can lose up to about a minute of counting. A full flash erase over USB resets both.

## Wiring notes

- **J4 silkscreen is wrong on rev G** (SIG and GND swapped). Wire it like this:

  | Screw printed | Sensor wire | Really |
  |---|---|---|
  | VCC | red | VCC |
  | SIG | black | GND |
  | GND | yellow | signal |

- **Probes (J2/J3):** red 24 V, green GND, blue A, yellow B.
- **Transceiver:** THVD1406 at 3.3 V, auto-direction, so no `flow_control_pin`.

**Probe registers**, to check after swapping a probe (each needs `reuse_previous_range: false`):

- 0x0002 is the unit code: 17 = cm;
- 0x0003 is the number of decimals: 1, hence the /10 divisor;
- 0x0004 is the level.

## Measured values

These are the measurements behind the device file's numbers:

| What | Value |
|---|---|
| Upper float trips at | 18.2 cm |
| Lower overflows at | 19.0 cm |
| Lower empty reads | −0.4 cm |
| Upper empty reads | about 0.7–1.0 cm |
| Lower | 366 mL per cm |
| Upper, 2 elements | about 290 mL per cm (one overnight drain suggested 303) |
| Flow, unrestricted | 5.75 L/min |
| Flow, restricted | 2.05–2.14 L/min |
| K at the restricted flow | 930–938 pulses per litre (935 used) |
| Valve travel | 11 s measured, 15 s on the label |
