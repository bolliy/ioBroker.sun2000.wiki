
## Statistics (statistics)

The statistics module automatically builds structured time-series datasets from the raw inverter data — hourly, daily, weekly, monthly and yearly — and stores them as JSON states in ioBroker. No configuration needed.

## Monitored values

The following values are collected automatically from the `collected.*` path:

| State | Description |
|---|---|
| `collected.consumptionToday` | House consumption today |
| `collected.dailySolarYield` | PV yield today |
| `collected.dailyInputYield` | Input yield today |
| `collected.dailyExternalYield` | External yield today |
| `collected.dailyEnergyYield` | Total energy yield today |
| `collected.SOC` | Battery state of charge |
| `collected.currentDayChargeCapacity` | Battery charged today |
| `collected.currentDayDischargeCapacity` | Battery discharged today |
| `collected.gridExportToday` | Grid export today |
| `collected.gridImportToday` | Grid import today |

## How aggregation works

Each level is built from the one below it:

```
Raw data (collected.*)
       ↓  every full hour
 jsonHourly
       ↓  daily (aggregated from hourly)
 jsonDaily
       ↓  weekly / monthly / annual
 jsonWeekly / jsonMonthly / jsonAnnual
```

## Statistics states

After the update the following new states appear under `sun2000.0.statistics.*`:

| State | Content |
|---|---|
| `statistics.jsonHourly` | Current and previous day, per full hour |
| `statistics.jsonDaily` | Current year, per calendar day |
| `statistics.jsonWeekly` | Current year, per week (Mon–Sun) |
| `statistics.jsonMonthly` | Current year, per month |
| `statistics.jsonAnnual` | All years since commissioning |

Each JSON entry always has this structure:

```json
{
  "from": "2025-03-14T08:00:00.000+01:00",
  "to":   "2025-03-14T09:00:00.000+01:00",
  "solarYield":  { "value": 1.234, "total": 5.678, "unit": "kWh" },
  "gridExport":  { "value": 0.512, "total": 3.210, "unit": "kWh" },
  "SOC":         { "value": 72.0,  "unit": "%" }
}
```

## Data retention

Every midnight the adapter automatically removes outdated entries:

- `jsonHourly` — last 2 days only
- `jsonDaily`, `jsonWeekly`, `jsonMonthly` — current year only

## What you can do with it

**Without any additional adapter** — the JSON states can be read directly in ioBroker VIS, Lovelace, jarvis or any other dashboard and displayed as charts. Blockly or JavaScript scripts can also parse the states directly, for example to send a daily solar yield push notification.

**With ioBroker.flexcharts** *(coming soon)* — the adapter already has built-in support for the flexcharts adapter. Once fully enabled, simply point the flexcharts widget at the adapter, pass the desired chart type (`hourly`, `daily`, `monthly` …) and receive a ready-to-render Apache ECharts configuration — no scripting required.

Previously, this kind of analysis required setting up `ioBroker.history`, `InfluxDB` or `SQL` and writing custom queries manually. The statistics module handles aggregation, delta calculation and data retention fully automatically in the background.
```