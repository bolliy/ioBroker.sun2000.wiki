# Grid Scheduling (Active Power Derating)

The two states under `sun2000.0.inverter.0.control.grid.scheduling.*` limit the **AC output power (active power) of the inverter**.

## What is it needed for?

In certain cases, grid operators may (or must) specify how much power a PV system is allowed to feed into the grid at most. Typical reasons:

- Requirement of the grid operator at registration/commissioning (e.g. a fixed limit as a percentage of the system's rated power)
- Systems without a smart metering system or control box, where the limit is set permanently in the inverter
- Grid connection requirements (e.g. VDE-AR-N 4105) or legal obligations (e.g. EEG in Germany)

> [!NOTE]
**Important notice:** The limitation is usually based on **legal or regulatory requirements** and on the conditions of your grid operator. The value that applies to you is stated in your registration / grid connection confirmation. Changing or removing the limit without agreement may have consequences (e.g. loss of the feed-in tariff or shutdown of the system). If in doubt, ask your grid operator or installer. This is not legal advice.

>[!NOTE]
> **Wichtiger Hinweis:** Die Begrenzung beruht in der Regel auf **gesetzlichen bzw. regulatorischen Vorgaben** und den Bedingungen deines Netzbetreibers. Der Wert, der bei dir gilt, steht in der Anmeldung/Netzanschlusszusage. Eine Änderung oder Aufhebung der Begrenzung ohne Absprache kann Folgen haben (z. B. Verlust der Einspeisevergütung oder Anlagenabschaltung). Im Zweifel beim Netzbetreiber oder Installateur nachfragen. Dies ist keine Rechtsberatung.

Since the values are normally set **only once**, no script example is provided here.

## Difference to feed-in limitation

- `grid.scheduling.*` : limits the **output power of the inverter**, regardless of household consumption
- `grid.maximumFeedGridPower` / `grid.activePowerControlMode` : limits the [feed-in at the grid connection point](https://github.com/bolliy/ioBroker.sun2000/wiki/Begrenzung-Netzeinspeisung-(Export-Control)) (household consumption is taken into account, requires a meter)

Which variant is permitted or required depends on the requirements of your grid operator.

## States

All states are located under `sun2000.0.inverter.0.control.grid.scheduling.`

| State | Unit | Range | Register |
|---|---|---|---|
| `activePowerPercentageDerating` | % | 0 – 100 | 40125 |
| `FixedActivePowerDerated` | W | 0 – (rated power + 10 %) | 40126 |

### activePowerPercentageDerating

- Limits the active power as a percentage of the inverter's rated power
- `100` : no limitation
- Example: `70` on a 10 kW inverter limits the output power to 7 kW
- Values outside 0 – 100 are clamped to this range by the adapter

### FixedActivePowerDerated

- Limits the active power to a fixed value in watts
- Example: `6000` limits the output power to 6000 W
- The maximum is the inverter's rated power plus 10 % (clamped by the adapter), the minimum is `0`

## Configuration

1. Clarify the requirement of your grid operator (percentage **or** fixed value in watts)
2. Set the matching state to the desired value (unacknowledged, i.e. `ack: false`)
3. The adapter writes the value to the inverter and then acknowledges it (`ack: true`)
4. Verification: the state of the same name under `sun2000.0.inverter.0.grid.scheduling.*` shows the value read back from the inverter

Notes:

- Only **one** of the two values should be used (percentage **or** watts)
- The states are only writable if a meter is configured for the inverter (usually the master inverter)
- With an EMMA or SmartGuard, the power setpoint may be overridden by the respective device; the feed-in limitation is configured there via `emma.control.grid.*`

---

## Verarbeitung der Sollwerte durch den Adapter

https://github.com/bolliy/ioBroker.sun2000/wiki/Verarbeitung-der-Sollwerte
