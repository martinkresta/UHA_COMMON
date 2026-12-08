# KI-002: BMS2 (House 220 Ah) invalid for 13 min, recovered by itself

| | |
|---|---|
| Status | open |
| Severity | medium |
| Area | ASW_ELECON (node 4), UART2 -> BMS 220 Ah (`UHA_COMMON/Src/BMS.c` via `LEMON.c`) / BMS 220 Ah itself |
| First seen | 2026-11-15 10:46 |
| Occurrences | **periodic**: every ~309 min (5 h 9 min), 108 times 2026-11-15 .. 12-08, see "Periodicity" below. First: 2026-11-15 10:46:10 - 11:04:00 (13 min fully invalid, then 4 min intermittent) |

## Symptom

In Grafana all BMS2 series (SOC, current, voltage, energy, 16 cell voltages, 16 cell temperatures) stopped at
10:46. All other ELECON data (BMS3, power, energy meters, temperatures) kept going. It came back by itself, nobody
reset ELECON or the BMS.

## Evidence

- VARS2 log DB: last valid 10-s slot 10:46:00, then every BMS2 slot NULL until 10:59:30.
- Recovery was not clean. Single valid 10-s slots appeared at 10:59:40, 11:00:30, 11:02:10, 11:02:50, 11:03:00,
  11:03:30 and 11:03:40. The data has been continuously valid since 11:04:00.
- The tunnel packets for BMS2 **kept arriving** at the normal rate (age 0-3 s in `uha2.json`), with flag
  VALID = 0. The values were frozen at the last good frame (e.g. `BMS2_CURRENT_A` = 40.25 A constant) while BMS3 and
  `BAT_POWER_W` kept changing.
- `log.txt`: no STARTUP of ELECON (last one 14.11. 15:49), so it was not a reset. Gateway journal: no errors, only
  `VARS2 stream: 213 of 258 fresh; invalid 41 (BMS2_SOC, ...)` at 10:52 and 11:02.

## Periodicity (added 2026-12-08)

It is not a single event. VARS2 log DB, `BMS2_CURRENT_A` raw 10-s slots, 2026-11-15 07:42 .. 2026-12-08 08:46
(all raw data kept):

- **108 outages**, every **308-310 min** (median 308.8 min = 5 h 9 min), the phase drifts by ~1 min a day.
  Examples: 12-02 02:13, 07:20, 12:28, 17:35, 22:44, 12-03 03:54, 09:04.
- Each: **10-16 min fully invalid** (median 11.8 min), then **~5 min intermittent** (4-10 single valid / invalid
  slots), then valid again.
- BMS2 is invalid **5.1 %** of the time in total.
- The phase **jumps only at ELECON restarts** (`log.txt` "ELECON STARTUP"):
  - 11-16 07:55 (all nodes restarted): interval 128 min instead of 309,
  - 11-17 07:52 / 12:28 / 16:27: intervals 219 and 573 min,
  - 11-30 13:47 (FW flash): interval 246 min.
  Restarts of the other nodes (ELECON_D, IOBOARD_U on 12-01, ELECON_D on 12-06) do not move it. Small irregular
  steps without a restart: 294, 300, 303 min on 11-24, 11-25, 11-29.
- The offset of the next outage after an ELECON start is not constant (25, 93, 114, 172 min), so the cycle does not
  simply start at the ELECON start.

What this changes in the analysis below: a cycle that the BMS 220 Ah runs on its own would not move when ELECON
restarts. So the cause is most likely on the ELECON side, or in the interaction with it (e.g. the BMS reacts to
something ELECON sends or stops sending). Worth checking in ELECON / `BMS.c` / `LEMON.c`: anything with a period of
~309 min, e.g. a 16-bit counter or index that wraps (65536 x ~283 ms = 309 min), a periodic task that blocks or
re-inits UART2, a DMA / buffer pointer that wraps.

Effect on the web: the energy scheme loses both loads (house and workshop) while BMS2 is invalid, because the LVDC
link estimate uses `STRG1_VOLTAGE_V` = BMS2 voltage (UHARPI `tasks/lvdc_voltage_estimate.md`).

DB query (log DB on the Pi, read only):

```sql
SELECT ts, value FROM raw WHERE var_id = (SELECT id FROM vars WHERE name = 'BMS2_CURRENT_A') ORDER BY ts;
-- runs of value IS NULL longer than 5 min = outages
```

## Analysis

ELECON marks the whole `PackHome220Ah` group invalid when `BMS_Update()` has run `BMS_TIMEOUT_S` (5) times without
a valid frame (`BMS.c`: length 58/59 B and checksum OK). The last values are kept and sent with VALID = 0, which is
what we saw.

So from 10:46 to 10:59 ELECON received **no valid frame** on UART2 (and the same every ~309 min since, see "Periodicity"). In the next 4 min it got only occasional valid
frames. The gateway and the tunnel are not involved.

Possible causes, not yet told apart:
1. The BMS 220 Ah stopped sending or sent damaged frames (BMS FW glitch, sleep, its own comm board).
2. Line or cable / level converter problem on UART2 (intermittent at the end fits this or 1).
3. ELECON UART2 receive stuck. `BMS_Update()` re-arms `HAL_UARTEx_ReceiveToIdle_DMA` each call but ignores the
   return value and the error (`UartError` is read and dropped). Recovery without a reset makes this less likely,
   but a UART error state (overrun / framing / noise) that clears later is possible. Invalid checksums and wrong
   lengths are silently ignored (`// TBD, report invalid checksum`), so there is no counter to look at.

## How to detect it next time

- Grafana: gap in the BMS2 lines.
- Journal: `VARS2 stream: ... invalid N (BMS2_...)`.
- DB query in `README.md` (NULL slots of BMS2).

## Workaround

None needed, it recovered. If it does not, check the BMS (display / app), then reset ELECON (NMT `81 04`).

## Proposed fix / next steps

- ELECON FW: count per BMS and publish (VARS2 diagnostic vars or the SysInfo / log message):
  - frames OK
  - checksum errors
  - wrong length
  - UART errors (`HAL_UART_ErrorCallback`, ORE/FE/NE)
  - re-arm failures (`HAL_UARTEx_ReceiveToIdle_DMA` != HAL_OK)

  Next time it will show whether bytes still arrive (BMS side) or not (line / UART).
- Send a CMD_LOG_MSG event when a BMS goes invalid / valid again, so it appears in `log.txt` with the exact time.
- If it repeats: look at the BMS 220 Ah side (its log / app) at the same time.
- Related: [KI-003](KI-003_bms3_periodic_invalid.md) (the other BMS on the same ELECON),
  [KI-004](KI-004_elecon_bms_active_never_cleared.md) (what ELECON does with the stale data meanwhile).
