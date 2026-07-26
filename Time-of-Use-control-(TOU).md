### Time of Use (TOU) – Battery Charge/Discharge Time Windows

Starting with this version 2.6.0, the adapter supports Huawei's **Time of Use (TOU)** feature. It lets you define fixed time windows during which the battery should either **charge** or **discharge** — useful, for example, with dynamic electricity tariffs (Tibber & co.), when you want to charge from the grid during cheap hours.

The feature is available for **both the EMMA and the SUN2000 inverter** (with battery):

| Device | Modbus register | State |
|---|---|---|
| EMMA | `40004` | `emma.control.battery.tou.chargeDischargeTimeWindows` |
| SUN2000 inverter | `47255` | `sun2000.<index>.control.battery.tou.chargeDischargeTimeWindows` |

#### Format

The state accepts a JSON array with up to **14 time windows**:

```json
[
  { "start": "00:00", "end": "06:00", "mode": "charge", "days": ["Mon","Tue","Wed","Thu","Fri"] },
  { "start": "17:00", "end": "20:00", "mode": "discharge", "days": ["Sat","Sun"] }
]
```

- `start` / `end` — time in `HH:MM` format (24h). `start` must be before `end`.
- `mode` — `"charge"` or `"discharge"`.
- `days` — weekdays `(Mon, Tue, Wed, Thu, Fri, Sat, Sun)`; both short and full names ("Monday" etc.) are accepted.

Internally, this JSON is converted into the 43-word register format expected by Huawei (1 count word + 14 × 3 words per segment: start minute, end minute, and one packed byte containing the charge/discharge flag and the weekday bitmask).

#### Setting a new time window

Simply write a new JSON array (with `ack: false`) to the `tou.chargeDischargeTimeWindows` state. The adapter validates the input and only writes to the device if the format is valid:

- Invalid JSON, out-of-range times, unknown weekday names, or `start >= end` → the write is rejected and a single warning is logged (repeated invalid values do not flood the log).
- On success, the number of transferred segments is logged and the state is acknowledged (`ack: true`).

#### Transferring the default TOU setting

If the working mode is **not** set to `5` and the "transfer default TOU" option is enabled in the adapter configuration, the adapter automatically writes a default time window (charging, 24h, every day) on first startup. This makes it easy to initiate grid charging simply via the working mode — see [Battery control – charging the storage system via dynamic electricity tariffs](https://github.com/bolliy/ioBroker.sun2000/wiki/Battery-control#laden-des-speichers-%C3%BCber-dynamische-stromtarife) for details.

#### Notes / limitations

- Maximum of 14 time windows per device.
- Overlapping time windows are **not** validated — they are transferred as-is; resolving overlapping windows is handled by Huawei's own firmware.
- EMMA and each SUN2000 inverter each have **their own** TOU state/register — when an EMMA is used, the settings on the inverters may be overridden by the EMMA's setting.

