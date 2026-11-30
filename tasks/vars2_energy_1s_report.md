# Report: VARS2 energy values every 1 s + faster Axpert polling

Task: `tasks/vars2_energy_1s.md`. Branch `feature/energy-1s` in UHA_COMMON (from `feature/ui-steps`, so the UI
`step:` keys are included), ASW_ELECON, ASW_ELECON_D, ASW_IOBOARD_D (from `main`). Committed, **not merged, not
pushed, not flashed, YAML not deployed to the Pi**.

## Versions

| Node | Version | CRC | Size | Change |
|------|---------|-----|------|--------|
| ELECON | v002.05 | `0x9F56DD82` | 92860 B (+0) | VARS2 table only (rebuilt 13:39: `STRG1_VOLTAGE_V` on CAN) |
| ELECON_D | v002.04 | `0x7EA499E5` | 111756 B (+760) | VARS2 table + Axpert polling |
| IOBOARD_D | v002.04 | `0xA8F877FF` | 66212 B (+64, step 3c table entries) | VARS2 table only |

All three build clean (no new warnings; the old ones in `AXPERT.c` stay). Artifacts in `Deployment/vXXX.YY/`,
CHANGELOG entries written. No older `Deployment/` folder was touched.

## Part 1 - periods set to 1000 ms (35 variables)

- ELECON (all `on_can: false`, tunnel only): `BAT_POWER_W` (5 s), `SOLAR_POWER_W` (3 s), `BMS2_CURRENT_A`,
  `BMS2_VOLTAGE_V`, `BMS3_CURRENT_A`, `BMS3_VOLTAGE_V`, `MPPT_SOLAR_CURRENT_A` (3 s), `SHUNT_PCK2_CURRENT_A` (5 s),
  `STRG1_SOC`, `STRG1_POWER_W`, `STRG1_CURRENT_A`, `STRG1_VOLTAGE_V`, `LLOAD1_POWER_W`, `LPV1_POWER_W` (2 s),
  `POW_AC300_W`, `POW_AC3KW_W`, `POW_AC5KW_W` (3 s).
- ELECON_D (on CAN): `AXPERT_AC_POWER_W`, `AXPERT_BAT_CHARGING_A`, `AXPERT_BAT_DISCHARGING_A`,
  `AXPERT_BAT_VOLTAGE_V`, `AXPERT_PVS1_W/V/A`, `AXPERT_PVS2_W/V/A` (3 s), `AXPERT_BAT_POWER_W`,
  `AXPERT_BAT_CURRENT_A`, `AXPERT_SOLAR_W`, `AXPERT_LOAD_W`, `POW_EVSE_W`, `POW_WS_HEATING_W` (5 s).
- IOBOARD_D: `POW_KITCHEN_A_W`, `POW_KITCHEN_B_W` (5 s). Note: they are `on_can: false` with producer IOBOARD_D, so
  they are **never sent** anywhere (the tunnel only carries ELECON's local variables); they are just the inputs of
  `POW_KITCHEN_W` (1 s, on CAN). Changed for consistency, no effect on any bus. All other IOBOARD_D `POW_*` were 1 s.

Left slow: daily maxima, `STRG1_OPT_CHARGING_A`, Wh counters, temperatures, `AXPERT_TEMP_C`, states. Periods are per
variable in the YAML, no group split needed. `gen_all.py` regenerated, validator 0 errors / 0 warnings.

## Bus load (VARS2 frames, without heartbeats / logs / commands)

| | before | after |
|--|--|--|
| CAN (250 kbit/s, ~130 bit per 8-byte frame) | 71.2 frames/s (~3.7 %) | 83.7 frames/s (~4.4 %) |
| ELECON -> RPi serial (115200 Bd, 14-byte RPISERP frame = 140 bit) | 113.2 frames/s (~13.8 %) | 135.2 frames/s (~16.4 %) |

The task expected ~120 frames/s on CAN: most of the faster ELECON variables are `on_can: false`, so they load only
the serial link, not CAN. Per node on CAN after: ELECON_D 43.8/s (VARS2 limit 200/s), ELECON 8.5/s (`STRG1_VOLTAGE_V` moved to CAN for TECHM, see `ASW_TECHM/tasks/techm_elheater_power.md`). Serial: well
below the ~800 frames/s capacity; ELECON's tunnel limit is 4 local frames per 10 ms, TX FIFO 64 frames.

## Part 2 - Axpert polling (ELECON_D)

- `AXPERT_Update_10ms()` (new call in the 10 ms task) is a 2-state machine: **GAP** (wait 50 ms) -> clean the
  receiver (`HAL_UART_AbortReceive` + RX data flush), start `ReceiveToIdle_DMA`, send the next query (QPIGS /
  QPIGS2 alternating) -> **WAIT**: answer complete -> CRC check (counter only) -> existing `ParseResponse()` ->
  GAP; or 1.5 s without a complete answer -> abort, count timeout -> GAP (next query).
- "Complete" = the RX event (IDLE or DMA half transfer) whose last received byte is CR. Events while not waiting
  are ignored.
- Expected cycle: QPIGS ~110 B = 0.46 s + QPIGS2 ~60 B = 0.25 s + 2 x 50 ms gap + queries + inverter reaction
  -> pair about 0.9-1.1 s (was 2 s). Every Axpert value is fresh about every second.
- Unchanged: parsing and length checks, "group valid after QPIGS and QPIGS2 both seen once", calculated values
  (battery current / power, solar, load, energy today) and publishing in `AXPERT_Update_1s()` from the newest data.
- Fixed on the way: `ParseRspQPIGS()` / `ParseRspQPIGS2()` fell off the end without `return` on success (the result
  was undefined); now `return 0`, needed for the counters.
- There was **no CRC check** on answers before. I added one as a **counter only** (Voltronic quirk: CRC bytes
  0x28 / 0x0D / 0x0A come incremented, both accepted); a bad CRC does not reject the answer, as before. If the
  counter stays at 0 in your test, we could reject on CRC later.
- `AXPERT_SetChargingVoltage()` / `AXPERT_SetMaxChargingCurrent()` are unused (calls commented out in LEMON) and would
  collide with the polling; a comment in `AXPERT.h` says so.

### Desk review

| Case | What happens |
|------|--------------|
| No answer | 1.5 s timeout, `Timeouts++`, receiver aborted, 50 ms later the next query. Values keep their last value, group stays valid (as before: a silent Axpert is not detected). |
| Partial answer (stops without CR) | IDLE stops the DMA without CR -> no completion -> timeout, `Timeouts++` and `TimeoutsPartial++`. The partial data is not parsed. |
| Garbage | If it ends in CR: parser length check rejects it (`ParseErrors++`) or, if long enough, it is parsed as before (`CrcErrors++` shows it). Without CR: timeout as above. |
| `(NAK` | ends in CR, too short -> `ParseErrors++`, next query. |
| Answer after the timeout | Reception was aborted; before the next query the receiver is aborted again, flags cleared and the RX data register flushed, so a stale byte does not shift the next answer. If the late answer is still streaming when the next query starts, its tail can end the new reception -> parse / CRC error once, then it recovers. |
| DMA half-transfer event (75 B, QPIGS) | Last byte is not CR -> ignored, reception goes on. |
| Answer > 150 B | DMA buffer full, normal DMA stops -> no IDLE event with CR -> timeout. (Answers are ~110 B.) |

### Counters (read them during your test)

`volatile sAxpertStat gAxpertStat` (debugger / .map) and SysInfo request CAN `0x550` data `[7, type]` -> answer
`0x560` `[7, type, u32 LE]`:

| Type | Counter |
|------|---------|
| `0x20` | answers OK |
| `0x21` | parse errors |
| `0x22` | CRC mismatches (counted only) |
| `0x23` | timeouts |
| `0x24` | timeouts with partial data |
| `0x25` | last QPIGS-to-QPIGS period in ms (= refresh of every Axpert value) |

Expect `0x25` around 900-1100 and `0x23` growing only if the inverter is off / disconnected.

## Rollout

Timeouts are `auto` = 3 x period. A receiver with the new table and a producer still sending at the old period
-> the value goes invalid there. The opposite (old table, faster producer) is harmless.

1. Flash ELECON v002.05, ELECON_D v002.04 and IOBOARD_D v002.04 in one session.
2. Check the counters (above) and on the Pi that Axpert / home values are fresh.
3. Only then deploy the YAML to the Pi (agent does it on your go):
   `cd /c/Martin/GIT/UHARPI/UHA/UhaGatePy && ./deploy.sh` (takes `UHA_COMMON/VarDefs/uha_vars.yaml` with UHA_COMMON on
   `feature/energy-1s`), then `ssh uharpi sudo systemctl restart uhagatepy`.
   Until then the Pi keeps the old (longer) timeouts, which is fine with the faster nodes.
4. Other nodes (TECHM, IOBOARD_U, RECU) keep their old tables: they receive faster than their timeouts, fine.

## Rollback

**ELECON_D alone** (e.g. the Axpert communication misbehaves):
1. Flash ELECON_D v002.03 (`ASW_ELECON_D/Deployment/v002.03`).
2. If the new YAML is already on the Pi, put the old one back (the Axpert values and `POW_EVSE_W` /
   `POW_WS_HEATING_W` would otherwise go stale on the Pi after 3 s):
   ```
   cd /c/Martin/GIT/UHA_FW/UHA_COMMON
   git show feature/ui-steps:VarDefs/uha_vars.yaml > /tmp/uha_vars_old.yaml
   cd /c/Martin/GIT/UHARPI/UHA/UhaGatePy && UHA_VARS_YAML=/tmp/uha_vars_old.yaml ./deploy.sh
   ssh uharpi sudo systemctl restart uhagatepy
   ```
   The whole old YAML is fine on the Pi even with the new ELECON / IOBOARD_D (old = longer timeouts).
3. Node tables: no reflash of ELECON / IOBOARD_D needed. The affected ELECON_D variables are read only by the RPi
   (YAML `receivers: [RPI]`); ELECON forwards CAN frames into the tunnel as received, its own timeout does not
   filter them. To make the YAML match again later, revert the periods on the branch: ids 279-288 to 3000,
   ids 271, 272, 290-292, 294 to 5000.

**Everything**: flash ELECON v002.04, ELECON_D v002.03, IOBOARD_D v002.03 and put the old YAML on the Pi (step 2).
