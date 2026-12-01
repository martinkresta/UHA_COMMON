# UHA energy topology (house + workshop)

Reference for GUI work (monitoring schematics, Grafana, control) and future measurement tasks. Reviewed with
Martin 2026-11-21. House part based on Martin's drawing "Blokové schéma FVE" (2022, 3 sheets: DC block diagram,
AC distribution board FVE, ground-floor sub-board); the workshop part from his description.

Off-grid, no utility grid. Two 48 V LiFePO4 DC buses (house, workshop) joined by one cable.

## Tree

```
HOUSE — DC bus 48 V (Cu bars 25x3 mm)
├─ PV house 5.4 kWp (3s2p + 3s4p, Voc 120 V)
│  └─ MPPT charge controller ─────────────► DC bus      MPPT_SOLAR_* (PV side), MPPT_BAT_* (bus side),
│                                                        MPPT_YIELD_TODAY_WH, CHARGING_A
├─ Storage 1 (STRG1_*) ─ shunt (SHUNT_PCK2_CURRENT_A, "ShuntHome", between packs and bus, = current into STRG1)
│  ├─ Pack 220 Ah, ~14 kWh, fuse 120 A                  BMS2_*
│  └─ Pack 80 Ah, ~5 kWh, fuse 80 A                     BMS3_*
├─ DC loads
│  ├─ Electric heater 3 kW in the tank (transistor, 80 A)   EL_HEATER_* (measured)
│  ├─ DC/DC 48→12 V 300 W: lights ground floor + loft, home automation, IT, TV   — not measured
│  ├─ Work desk 48 V                                    — not measured
│  └─ Recuperation fans 48 V BLDC                       — not measured
└─ Inverters DC/AC (each with an AC energy meter in the "AC rozvaděč FVE")
   ├─ 5 kW (fuse 200 A)   POW_AC5KW_W / CONS_AC5KW_WH, state ST_AC_5KW
   │  ├─ sub-board ground floor, meter "Other": exterior, living room + hall + terrace,
   │  │  bedroom + corridor + bathroom                  POW_OTHER_W / CONS_OTHER_WH
   │  ├─ sub-board ground floor, meter "Kitchen A": oven, stove A, kitchen A   POW_KITCHEN_A_W / CONS_KITCHEN_A_WH
   │  └─ kids room, office (sockets, no own meter)
   ├─ 3 kW (fuse 120 A)   POW_AC3KW_W / CONS_AC3KW_WH, state ST_AC_3KW
   │  ├─ meter "Kitchen B": stove B, kitchen B          POW_KITCHEN_B_W / CONS_KITCHEN_B_WH
   │  └─ meter "Washing machine"                         POW_WASCHMACHINE_W / CONS_WASCHMACHINE_WH
   │     (the old "Dílna" circuit on the 3 kW inverter is no longer connected)
   └─ 300 W               POW_AC300_W / CONS_AC300_WH, state ST_AC_300W
      ├─ meter "Fridge"                                  POW_FRIDGE_W / CONS_FRIDGE_WH
      └─ meter "Technical room"                          POW_TECHM_W / CONS_TECHM_WH

        ║  LVDC link house ↔ workshop: 20 m, Cu 25 mm² (loop ~0.028 Ω cable only, 0.038 Ω fitted with
        ║  fuses/terminals, 2026-11-30). Current NOT measured. Both storages are in parallel through it, but not at the
        ║  same voltage: energy equalises at a rate set by the cable, depending on local production/consumption.

WORKSHOP — DC bus 48 V
├─ PV workshop ~5.8 kWp: 2 identical strings, 8 × 365 Wp each   AXPERT_PVS1_W/V/A, AXPERT_PVS2_W/V/A
├─ Axpert 8 kW — combined MPPT + DC/AC inverter ◄──► DC bus      AXPERT_* (AXPERT_BAT_CURRENT_A, _POWER_W,
│  │                                                             _SOLAR_W, _ENERGY_TODAY_WH …), state ST_AC_AXPERT
│  └─ AC output, meter POW_AXPERT_W / CONS_AXPERT_WH = WHOLE Axpert AC output, including the EV charger
│     ├─ EV charger via enable contactor (ST_EVSE_RELAY)          POW_EVSE_W / CONS_EVSE_WH
│     └─ workshop: all machines, workshop lights, sockets         derived: POW_AXPERT_W − POW_EVSE_W
├─ Victron 2 kW DC/AC inverter                                    state ST_AC_VICTRON
│  └─ air conditioner (used for heating the workshop) — today its only load
│                                                                 POW_WS_HEATING_W / CONS_WS_HEATING_WH
├─ Storage 2 (STRG2_*) = pack 251 Ah                              BMS1_* (current from the BMS; the workshop
│                                                                 shunt SHUNT_PCK1 is broken and not used)
└─ DC loads — not measured: lights cellar (ST_LIGHT_SKLEP), bike shed (ST_LIGHT_KOLARNA), exterior in front of
   the workshop (ST_LIGHT_EXTERIOR_WS), akupack heater (ST_AKUPACK_HEATER)

GLOBAL (computed by ELECON): SOLAR_POWER_W, SOLAR_ENERGY_TODAY_WH, LOAD_W, LOAD_A, CONS_TODAY_WH, BAT_*;
per storage LLOAD1/2_* (local load) and LPV1/2_* (local PV).
```

## Derived values (for GUI / Grafana)

- **Workshop consumption without the car** = `POW_AXPERT_W − POW_EVSE_W` (today: `CONS_AXPERT_WH − CONS_EVSE_WH`).
  Martin wants this shown.
- **House kitchen total** = `CONS_KITCHEN_WH` / `POW_KITCHEN_W` (Kitchen A + B, summed in IOBOARD_D per Martin;
  A/B separately are not logged).
- **LVDC link current** (estimate) from the current balance of the workshop bus:
  Axpert battery current (Axpert → bus, positive when it charges) + link current (house → workshop) = pack current
  (into the pack, positive when charging) + workshop DC loads. The **Victron is a DC load on the workshop bus**
  (up to ~1 kW with the air conditioner), so:
  `P_link ≈ (BMS1_CURRENT_A − AXPERT_BAT_CURRENT_A) × STRG2_VOLTAGE_V + POW_WS_HEATING_W / 0.9`
  (house → workshop positive; Victron η ≈ 0.9; small DC loads — lights, akupack heater — neglected). Signs verified on
  data 2026-11-21 (both currents positive when charging); agrees with the voltage-difference estimate within ~1 A.
  **Replaced 2026-11-30** (the Axpert battery current comes in whole A, the loads jumped by ~50-100 W) by the
  **voltage-difference estimate** (UHARPI `tasks/lvdc_voltage_estimate.md`, in `WS/js/uha-common.js` `U.LVDC` and the
  Grafana generator): `I_link = (STRG1_V − STRG2_V − 0.0161 + 0.0045·I_BMS2 + 0.0029·I_BMS3 − 0.0007·I_BMS1) / 0.0381`
  — R_link **0.038 Ω** fitted on 15 days of data (not 0.05), 16 mV offset between the two BMS, pack-drop terms;
  about ±1 A on minute means, ±0.2 A quantisation (house BMS 5 mV, JK-BMS 10 mV). Clamp-meter check pending.
- Unmeasured DC load in the house can only be estimated as a remainder (MPPT + storage − inverters − el. heater).

## Measurement caveats

- Values come from different sources with **different refresh rates** (Axpert, BMS, MPPT, meters). Values computed
  from several of them fluctuate, e.g. while the MPPT tracks the maximum power point and changes PV power quickly,
  a computed load can briefly go negative. Accepted for now; smooth or clamp in the UI where it matters.
- Axpert currents are accurate to about ± 1 A.
- Unmeasured today, planned to be measured or estimated later: lights (per light), DC/DC 12 V loads, work desk,
  recuperation fans, workshop DC lights, LVDC link current.

## Consumption breakdown (agreed approach)

- Goal: optimisation — the daily total broken down into what consumed it.
- **Two views, never mixed or summed in one chart:** (1) consumption breakdown by load/circuit; (2) inverters
  (their meters are for overload checks and lifetime energy, not for consumption analysis).
- Total = DC-side consumption (`CONS_TODAY_WH` / `LOAD_W`: PV − storage, house + workshop; the LVDC flow cancels).
- Categories: house AC circuits (meters; kids room + office have no meter and fall into "Ostatní"), workshop without
  the car (Axpert − EVSE), EV charger, workshop air conditioner (Victron meter), water heater (`EL_HEATER_CONS_WH`),
  **Axpert losses** (= Axpert DC input − AC output = ∫`AXPERT_LOAD_W` − `CONS_AXPERT_WH`; rough — the Axpert reports battery
  current in 1 A steps ≈ 50 W, but its own consumption incl. fans runs even with the AC output off, so it matters),
  **"Ostatní" = total − all of the above** (lights, other DC loads, inverter losses, measurement errors).
- Now: "Ostatní" stays one category. Later it is split when lights / recuperation are measured and inverter losses
  are modelled (idle power × run time from `ST_AC_*` + (1/η − 1) × AC energy, η ≈ 85–90 %) — computed in UhaGatePy
  from energies, parameters in a config file.

## Daily energies available today (no FW change)

- Workshop PV today = `LPV2_PROD_WH` (ELECON_D LEMON integrates Axpert PV power). House PV today: `MPPT_YIELD_TODAY_WH`
  (MPPT register) or `LPV1_PROD_WH` (integrated).
- `AXPERT_ENERGY_TODAY_WH` is **not** PV yield: it integrates the Axpert battery power (net energy into the battery
  through the Axpert, negative when it discharges; it is not monotonic, so the logger's `agg: delta` reset rule
  mangles it in the DB — do not use it there). Axpert DC input today = `LPV2_PROD_WH − AXPERT_ENERGY_TODAY_WH` on the
  node; in the DB integrate `AXPERT_LOAD_W` (= PV − battery power, logged as avg) instead;
  Axpert AC output today = `CONS_AXPERT_WH`; their difference ≈ Axpert losses (rough).
- Storage net energy today = local PV − local load: STRG1 = `LPV1_PROD_WH − LLOAD1_CONS_WH`,
  STRG2 = `LPV2_PROD_WH − LLOAD2_CONS_WH` (each includes the LVDC flow); all storages =
  `SOLAR_ENERGY_TODAY_WH − CONS_TODAY_WH` (what old index.html shows as "Daily diff").
- Per pack: `BMSx_TODAY_ENERGY_WH` is only the BMS "charged today" register (field `ChargedToday_Wh`), not a net
  balance; the workshop JK-BMS driver does not fill it. A per-pack net balance needs a FW change — **not done for now;
  the GUI shows no per-pack daily balance** (only per storage and global).
