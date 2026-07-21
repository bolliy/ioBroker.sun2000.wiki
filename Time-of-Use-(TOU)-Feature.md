

### Time of Use (TOU) – Battery Charge/Discharge Scheduling

The adapter supports Huawei's **Time of Use (TOU)** feature, which lets you define fixed time windows during which the battery should either **charge** or **discharge**. This is useful for dynamic electricity tariffs (e.g. Tibber), where you want to force charging during cheap hours and discharging during expensive ones.

TOU is supported for **both** device types:

|
 Device 
|
 Modbus register 
|
 State ID 
|
|
---
|
---
|
---
|
|
 EMMA 
|
`40004`
|
`emma.control.battery.tou.chargeDischargeTimeWindows`
|
|
 SUN2000 Inverter (with battery) 
|
`47255`
|
`sun2000.<inverterIndex>.control.battery.tou.chargeDischargeTimeWindows`
|

#### JSON format

The state accepts a JSON array of up to **14 segments**. Each segment looks like:

```json
[
  { "start": "00:00", "end": "06:00", "mode": "charge", "days": ["Mon","Tue","Wed","Thu","Fri"] },
  { "start": "17:00", "end": "20:00", "mode": "discharge", "days": ["Sat","Sun"] }
]
```

- `start` / `end` — `HH:MM`, 24h format. `start` must be before `end`.
- `mode` — `"charge"` or `"discharge"` (German `"laden"` / `"entladen"` are also accepted).
- `days` — any combination of weekdays. Both English (`Mon`, `Tue`, …, `Sun`, `Monday`, …) and German (`Mo`, `Di`, …, `So`, `Montag`, …) names are accepted.

Behind the scenes, the adapter converts this JSON into the 43-word register block Huawei expects (1 count word + 14 × 3 words: start-minutes, end-minutes, and a packed byte containing the charge/discharge flag + day bitmask).

#### Prerequisites

- **A battery must be present** (`numberBatteryUnits() > 0`).
- The device's working mode register must be set to **TOU mode (value 5)**:
  - EMMA: `battery.ESSControlMode` (reg. `40000`)
  - Inverter: `battery.workingModeSettings` (reg. `47086`)

If this working mode is not already `5` and the adapter setting **"transfer default TOU"** (`adapter.settings.cb.tou`) is enabled, the adapter automatically writes a default 24/7 charging window on first initialization, so the TOU state is not left empty.

#### Initial read-back (EMMA only)

On startup, the EMMA driver reads the current TOU configuration directly from register `40004` and converts it back into the JSON representation, pre-filling the state — but only if the state is still empty (`null`, `""`, or `"[]"`), so an already pending user edit is never overwritten.

#### Writing a new schedule

Simply write a new JSON array (with `ack: false`) to the state. The adapter validates it and only writes to the device if the format is valid:

- Invalid JSON, out-of-range times, unknown weekday names, or `start >= end` → the write is rejected and a single warning is logged (repeated invalid writes are not spammed in the log).
- On success, the adapter logs how many segments were transferred and acknowledges the state (`ack: true`).

#### Notes / limitations

- Maximum of 14 time segments per device.
- Segments are **not** validated for overlap — overlapping windows are passed through as-is; Huawei's own firmware handles resolution of conflicting windows.
- The feature works independently for EMMA and each SUN2000 inverter — if you run both an EMMA and standalone inverters, each has its own TOU state and register.
