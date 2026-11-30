# VARS2: energy values every 1 s + faster Axpert polling (ELECON, ELECON_D, IOBOARD_D)

Repos UHA_COMMON (YAML, generator), ASW_ELECON, ASW_ELECON_D, ASW_IOBOARD_D, UHARPI (YAML deploy only).
Lightweight mode. Branch `feature/energy-1s` in each repo touched. Bump `ASW_VERSION` of each node whose FW changes
(ELECON 204 → 205, ELECON_D 203 → 204, IOBOARD_D 203 → 204) before the first build, CHANGELOG entries, build only
these nodes, restore `Deployment/` after check builds. **Do not flash** — Martin flashes and tests; he may roll
ELECON_D back to the previous version (see Rollout).

Why: derived values (loads, LVDC estimate, "Other", workshop consumption) combine variables refreshed at 1–5 s and
show nonsense while one input is fresh and another old. Sending the energy values every second shortens that.
TECHM's variables are **not** part of this task (they change with `ASW_TECHM/tasks/techm_elheater_power.md`).
RECU is not touched.

## Part 1 — YAML periods

In `UHA_COMMON/VarDefs/uha_vars.yaml` set `period_ms: 1000` for the periodic **energy** variables (units W, A, V,
%-SOC) produced by **ELECON, ELECON_D and IOBOARD_D** that are slower today. Current list (check it against the YAML):

- ELECON: `BAT_POWER_W`, `SOLAR_POWER_W`, `BMS2_CURRENT_A`, `BMS2_VOLTAGE_V`, `BMS3_CURRENT_A`, `BMS3_VOLTAGE_V`,
  `MPPT_SOLAR_CURRENT_A`, `SHUNT_PCK2_CURRENT_A`, `STRG1_SOC`, `STRG1_POWER_W`, `STRG1_CURRENT_A`,
  `STRG1_VOLTAGE_V`, `LLOAD1_POWER_W`, `LPV1_POWER_W`, `POW_AC300_W`, `POW_AC3KW_W`, `POW_AC5KW_W`.
- ELECON_D: `AXPERT_AC_POWER_W`, `AXPERT_BAT_CHARGING_A`, `AXPERT_BAT_DISCHARGING_A`, `AXPERT_BAT_VOLTAGE_V`,
  `AXPERT_PVS1_W/V/A`, `AXPERT_PVS2_W/V/A`, `AXPERT_BAT_POWER_W`, `AXPERT_BAT_CURRENT_A`, `AXPERT_SOLAR_W`,
  `AXPERT_LOAD_W`, `POW_EVSE_W`, `POW_WS_HEATING_W`.
- IOBOARD_D: `POW_KITCHEN_A_W`, `POW_KITCHEN_B_W` (if produced; and any other `POW_*` of IOBOARD_D slower than 1 s).

Leave slow on purpose: daily maxima (`MPPT_MAX_TODAY_W`, `MPPT_SOLAR_MAX_VOLTAGE_V`, `MPPT_MAX_BAT_CURRENT_A`),
`STRG1_OPT_CHARGING_A`, temperatures, counters, states (`on_change`). If the YAML groups periods on a group or
subgroup, change it where it is defined, but do not speed up non-energy variables of the same group — split the
period per variable if needed.

Regenerate (`tools/gen_all.py`), run the validator. Report the bus load before/after (frames/s on CAN and on the
ELECON → RPi serial link, with the link's baud rate) — expected ~70 → ~120 frames/s on CAN (~6 % of 250 kbit/s).

## Part 2 — Axpert polling as fast as the line allows (ELECON_D, variant 1)

Today `AXPERT_Update_1s()` sends one query per second, alternating QPIGS / QPIGS2, so every Axpert value is fresh
only every 2 s. The line is 2400 Bd (~240 B/s); QPIGS answers ~110 B, QPIGS2 ~50–70 B, so both together take
~0.8–1 s plus the inverter's reaction time.

Change to **send the next query as soon as the previous answer is complete** (or timed out):
- Keep it **simple and robust** — Martin fought with this inverter's communication before. A small state machine
  called from an existing fast scheduler slot (e.g. 10–50 ms): IDLE → send query → WAIT (answer complete via the
  existing UART idle/DMA callback) → parse → next query. A **timeout** (e.g. 1.5 s) aborts the receive, counts a
  timeout and goes on with the next query. A short gap between answer and next query (e.g. 50 ms) if the inverter
  needs it.
- Keep the existing parsing, CRC check and the "valid after both QPIGS and QPIGS2 seen" rule untouched.
- The calculated values (battery current/power, solar total, load, energy today) and the publishing stay in the 1 s
  task, using the newest parsed data.
- Minimal changes to the scheduler: add one fast call if none fits; do not restructure the scheduler.
- Counters for Martin's test, visible over UHAMON or the existing log/debug channel (whatever exists, no new
  protocol): answers OK, CRC/parse errors, timeouts, and the measured cycle time of the last QPIGS+QPIGS2 pair.

## Rollout (write this into the report for Martin)

The YAML timeouts are `auto` = 3 × period: once a receiver has the new table, a producer still sending at the old
period would make its values go invalid there. So:
1. Martin flashes ELECON, ELECON_D and IOBOARD_D in one session.
2. Only then deploy the new YAML to the Pi (UhaGatePy `deploy.sh` way) — the agent prepares it but does **not**
   deploy before Martin says the nodes are flashed.
3. Rollback of ELECON_D alone: also revert the Axpert periods in the YAML (or the whole YAML) on the Pi and in the
   nodes' table, else the Axpert values time out. Write the exact revert steps.

## Check

- All three nodes build clean. Desk review of the Axpert state machine: what happens on no answer, on a partial
  answer, on garbage, on an answer arriving after the timeout.
- Report: periods changed (list), bus load numbers, Axpert design in a few lines, counters and where to read them,
  rollout and rollback steps, versions and CHANGELOG entries.
