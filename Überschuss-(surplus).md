```markdown
## Surplus Power Control

The sun2000 adapter calculates how much of your self-generated solar energy is available
to power devices in your home — instead of sending it to the grid.

## The idea

Any solar power you don't use yourself gets exported to the grid. By knowing how much
surplus is available at any moment, a smart home system (e.g. ioBroker automations) can
switch on high-consumption devices like washing machines, dishwashers or EV chargers at
exactly the right time — maximising self-consumption and reducing your electricity bill.

## Key states

| State | What it tells you |
|---|---|
| `collected.surplus.Power` | Solar power currently being fed into the grid |
| `collected.surplus.usablePower` | Power available for immediate use, including battery contribution |

For reference, the underlying calculations are:

```
surplus power        = meter.derived.feed-inPower

surplus energy today = collected.gridExportToday
                     - collected.gridImportToday
```

## Usable surplus and the home battery

When a home battery is installed, the adapter can factor in battery power as an additional
source of usable surplus — particularly useful on sunny afternoons when the battery is
well charged. The key difference to plain `surplus.Power`:

- **`surplus.Power`** — grid export only
- **`surplus.usablePower`** — grid export + battery contribution, depending on SOC

The battery is only used as a surplus source once it is sufficiently charged, so that
enough energy remains available overnight.

## Tuning the behaviour

Under `control.usableSurplus` you can adjust how the battery is factored in:

| Parameter | What it does |
|---|---|
| `minSoc` | Below this battery charge level (%), charging the battery takes priority. Usable surplus is determined by grid export only. Above `minSoc`, battery charge power also counts as surplus. |
| `bufferSoc` | Above this level, the battery may additionally contribute up to `bufferPower` watts to the usable surplus. |
| `bufferPower` | How many watts the battery may contribute once `bufferSoc` is reached. |
| `bufferHysteresis` | Prevents rapid on/off switching around the `bufferSoc` threshold. A larger value means fewer switching events; a smaller value gives more precise control. |
| `residualPower` | Fine-tunes the operating point when SOC is between `minSoc` and `bufferSoc`. Positive values shift towards battery charging / grid import; negative values shift towards grid export. |
| `allowNegativeValue` | By default, usable surplus values below 0.1 kW are set to 0. Set to `true` to allow negative values for more precise control logic. |

## In short

Set `minSoc` to protect your overnight battery reserve, set `bufferSoc` and `bufferPower`
to unlock the battery as a surplus source during sunny afternoons — and let your
automations react to `usablePower` to run devices at the best possible moment.
```