# Statistics

The statistics module automatically builds structured time-series datasets from the raw
inverter data — hourly, daily, weekly, monthly and yearly — and stores them as JSON
states in ioBroker. Previously, this kind of analysis required setting up
ioBroker.history, InfluxDB or SQL and writing custom queries manually. The statistics
module handles aggregation, delta calculation and data retention fully automatically in
the background. No configuration needed.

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

**Without any additional adapter** — the JSON states can be read directly in ioBroker
VIS, Lovelace, jarvis or any other dashboard and displayed as charts. Blockly or
JavaScript scripts can also parse the states directly, for example to send a daily solar
yield push notification.

**With ioBroker.flexcharts** — the adapter has built-in support for the flexcharts
adapter. Simply point it at one of the `jsonOutput.*` states — no scripting required.

---

# FlexCharts Integration

The adapter automatically builds an Apache ECharts configuration every hour and stores
it in the `statistics.flexCharts.jsonOutput.*` states. These can be used directly with
the [ioBroker.flexcharts](https://github.com/MyHomeMyData/ioBroker.flexcharts) adapter
to display charts in ioBroker VIS without any scripting.

## Requirements

The following adapters must be installed and running:

- **ioBroker.web** — provides the HTTP server (default port `8082`)
- **ioBroker.flexcharts** — renders Apache ECharts from ioBroker states

Both adapters can be installed via the ioBroker Admin interface.

## How it works

Each chart type has its own template and output state:

| Template state | Output state | Updated |
|---|---|---|
| `statistics.flexCharts.template.hourly` | `statistics.flexCharts.jsonOutput.hourly` | every hour |
| `statistics.flexCharts.template.daily` | `statistics.flexCharts.jsonOutput.daily` | every day |
| `statistics.flexCharts.template.weekly` | `statistics.flexCharts.jsonOutput.weekly` | every week |
| `statistics.flexCharts.template.monthly` | `statistics.flexCharts.jsonOutput.monthly` | every month |
| `statistics.flexCharts.template.annual` | `statistics.flexCharts.jsonOutput.annual` | every year |

Leave the template state empty (`{}`) to use the built-in default chart layout.

## Built-in default chart

The default chart includes the following features out of the box:

- Solar Yield, Grid Import and Discharge shown **above** the zero line
- Grid Export and Charge shown **below** the zero line — making energy flows immediately
  readable at a glance
- Battery SOC as a **dashed orange line** on a second Y-axis (0–100 %) — hourly chart only
- House Consumption in a **separate panel** below the main chart
- Day-break areas with alternating shading for hourly charts spanning multiple days
- Zoom slider covering the full available time range
- Tooltip always showing **positive values** regardless of which side of the zero line
  a series is on

## Displaying a chart

Charts are displayed by opening the flexcharts URL in a browser or embedding it in
ioBroker VIS as an iFrame widget. The `source=state` mode is used — the chart
configuration is read directly from the corresponding output state.

The URL pattern is:
```
http://[ioBroker-ip]:8082/flexcharts/echarts.html?source=state&id=[state-id]
```

### Examples

| Chart | URL |
|---|---|
| Hourly | `http://[ioBroker-ip]:8082/flexcharts/echarts.html?source=state&id=sun2000.0.statistics.flexCharts.jsonOutput.hourly` |
| Daily | `http://[ioBroker-ip]:8082/flexcharts/echarts.html?source=state&id=sun2000.0.statistics.flexCharts.jsonOutput.daily` |
| Weekly | `http://[ioBroker-ip]:8082/flexcharts/echarts.html?source=state&id=sun2000.0.statistics.flexCharts.jsonOutput.weekly` |
| Monthly | `http://[ioBroker-ip]:8082/flexcharts/echarts.html?source=state&id=sun2000.0.statistics.flexCharts.jsonOutput.monthly` |
| Annual | `http://[ioBroker-ip]:8082/flexcharts/echarts.html?source=state&id=sun2000.0.statistics.flexCharts.jsonOutput.annual` |

Replace `[ioBroker-ip]` with the IP address or hostname of your ioBroker instance
and `sun2000.0` with your actual adapter instance if it differs.

## Embedding in VIS

Add an **iFrame** widget to your VIS view and set the URL to the flexcharts URL above.
The chart updates automatically whenever the output state is refreshed by the adapter.

---

## Data placeholders

When writing a custom template, use these placeholders for the series data. They are
replaced automatically with the current values when the chart is built.

> **Important:** Placeholders must be written as a quoted string in the template JSON —
> e.g. `"data": "%%solarYield%%"` — so that the JSON remains valid and the replacement
> works correctly.

Every data placeholder is available in two variants — the original positive value and
a negated variant (prefixed with `Neg`) for mirrored / below-zero layouts.

### Axis and metadata placeholders

| Placeholder | Content |
|---|---|
| `"%%xAxisData%%"` | X-axis labels with full date and time (used for slider) |
| `"%%xAxisDataShort%%"` | X-axis labels with time only (used for main axis in hourly) |
| `"%%xAxisMax%%"` | Maximum X-axis index |
| `"%%chartTitle%%"` | Chart title including chart type |
| `"%%dayAreas%%"` | Day-break shaded areas (hourly charts only) |
| `"%%tooltipFormatter%%"` | Built-in tooltip function — shows positive values, filters DayBreak, adds correct units (kWh / %) |

### Series data placeholders

| Placeholder | Negated variant | Content |
|---|---|---|
| `"%%solarYield%%"` | `"%%solarYieldNeg%%"` | PV solar yield |
| `"%%consumption%%"` | `"%%consumptionNeg%%"` | House consumption |
| `"%%gridExport%%"` | `"%%gridExportNeg%%"` | Grid export (feed-in) |
| `"%%gridImport%%"` | `"%%gridImportNeg%%"` | Grid import |
| `"%%chargeCapacity%%"` | `"%%chargeCapacityNeg%%"` | Battery charged |
| `"%%dischargeCapacity%%"` | `"%%dischargeCapacityNeg%%"` | Battery discharged |
| `"%%SOC%%"` | `"%%SOCNeg%%"` | Battery state of charge (0–100 %) |
| `"%%inputYield%%"` | `"%%inputYieldNeg%%"` | Input yield |
| `"%%externalYield%%"` | `"%%externalYieldNeg%%"` | External yield |
| `"%%energyYield%%"` | `"%%energyYieldNeg%%"` | Total energy yield |

> New stats added to the adapter in future versions will automatically become available
> as placeholders without any further changes.

---

## Template Examples

### Example 1: Minimal bar chart

Only Solar Yield, Grid Export and Grid Import — straightforward positive values.
```json
{
  "backgroundColor": "#fff",
  "animation": false,
  "title": { "text": "%%chartTitle%%", "left": "center" },
  "legend": {
    "top": 30,
    "left": "center",
    "data": ["Solar Yield", "Grid Export", "Grid Import"]
  },
  "tooltip": {
    "trigger": "axis",
    "backgroundColor": "rgba(245,245,245,0.95)",
    "borderWidth": 1,
    "borderColor": "#ccc",
    "textStyle": { "color": "#000" }
  },
  "grid": [{ "left": "8%", "right": "4%", "top": 80, "bottom": 60 }],
  "xAxis": [{
    "type": "category",
    "data": "%%xAxisDataShort%%",
    "axisLabel": { "interval": 0, "fontSize": 11 },
    "boundaryGap": true
  }],
  "yAxis": [{
    "name": "Energy (kWh)",
    "nameLocation": "middle",
    "nameGap": 50,
    "axisLabel": { "formatter": "{value} kWh" }
  }],
  "dataZoom": [
    { "type": "inside", "start": 0, "end": 100 },
    { "type": "slider", "bottom": 5, "start": 0, "end": 100 }
  ],
  "series": [
    { "name": "Solar Yield", "type": "bar", "data": "%%solarYield%%", "itemStyle": { "color": "#FFD700" } },
    { "name": "Grid Export", "type": "bar", "data": "%%gridExport%%", "itemStyle": { "color": "#32CD32" } },
    { "name": "Grid Import", "type": "bar", "data": "%%gridImport%%", "itemStyle": { "color": "#FF4500" } }
  ]
}
```

---

### Example 2: Mirrored layout with SOC

Grid Export and Charge appear below the zero line. SOC is shown as a dashed line on
a second Y-axis. The built-in `%%tooltipFormatter%%` ensures the tooltip always shows
positive values with the correct unit.
```json
{
  "backgroundColor": "#fff",
  "animation": false,
  "title": { "text": "%%chartTitle%%", "left": "center" },
  "legend": { "top": 30, "left": "center" },
  "tooltip": {
    "trigger": "axis",
    "formatter": "%%tooltipFormatter%%"
  },
  "grid": [{ "left": "8%", "right": "8%", "top": 80, "bottom": 60 }],
  "xAxis": [{
    "type": "category",
    "data": "%%xAxisDataShort%%",
    "boundaryGap": true,
    "axisLabel": { "interval": 0, "fontSize": 11 }
  }],
  "yAxis": [
    {
      "name": "Energy (kWh)",
      "nameLocation": "middle",
      "nameGap": 50,
      "axisLabel": { "formatter": "{value} kWh" }
    },
    {
      "type": "value",
      "min": 0,
      "max": 100,
      "name": "SOC (%)",
      "nameLocation": "middle",
      "nameGap": 40,
      "axisLabel": { "formatter": "{value} %" },
      "splitLine": { "show": false }
    }
  ],
  "dataZoom": [
    { "type": "inside", "start": 0, "end": 100 },
    { "type": "slider", "bottom": 5, "start": 0, "end": 100 }
  ],
  "series": [
    { "name": "Solar Yield", "type": "bar", "data": "%%solarYield%%",        "itemStyle": { "color": "#f6c94e" } },
    { "name": "Grid Import", "type": "bar", "data": "%%gridImport%%",        "itemStyle": { "color": "#ec0000" } },
    { "name": "Discharge",   "type": "bar", "data": "%%dischargeCapacity%%", "itemStyle": { "color": "#ed50e0" } },
    { "name": "Grid Export", "type": "bar", "data": "%%gridExportNeg%%",     "itemStyle": { "color": "#5cb85c" } },
    { "name": "Charge",      "type": "bar", "data": "%%chargeCapacityNeg%%", "itemStyle": { "color": "#5bc0de" } },
    {
      "name": "SOC",
      "type": "line",
      "yAxisIndex": 1,
      "data": "%%SOC%%",
      "itemStyle": { "color": "#ff9f40" },
      "lineStyle": { "type": "dashed", "width": 2 },
      "symbol": "none",
      "smooth": true
    }
  ]
}
```

---

### Example 3: Line chart with area fill

Smooth curves with a light area fill below each line.
```json
{
  "backgroundColor": "#fff",
  "animation": false,
  "title": { "text": "%%chartTitle%%", "left": "center" },
  "legend": { "top": 30, "left": "center" },
  "tooltip": {
    "trigger": "axis",
    "axisPointer": { "type": "cross" },
    "formatter": "%%tooltipFormatter%%"
  },
  "grid": [{ "left": "8%", "right": "4%", "top": 80, "bottom": 60 }],
  "xAxis": [{
    "type": "category",
    "data": "%%xAxisDataShort%%",
    "boundaryGap": false,
    "axisLabel": { "interval": 0, "fontSize": 11 }
  }],
  "yAxis": [{
    "name": "Energy (kWh)",
    "nameLocation": "middle",
    "nameGap": 50,
    "axisLabel": { "formatter": "{value} kWh" }
  }],
  "dataZoom": [
    { "type": "inside", "start": 0, "end": 100 },
    { "type": "slider", "bottom": 5, "start": 0, "end": 100 }
  ],
  "series": [
    { "name": "Solar Yield", "type": "line", "data": "%%solarYield%%",        "smooth": true, "areaStyle": { "opacity": 0.15 }, "itemStyle": { "color": "#f6c94e" } },
    { "name": "Grid Export", "type": "line", "data": "%%gridExport%%",        "smooth": true, "areaStyle": { "opacity": 0.15 }, "itemStyle": { "color": "#5cb85c" } },
    { "name": "Grid Import", "type": "line", "data": "%%gridImport%%",        "smooth": true, "areaStyle": { "opacity": 0.15 }, "itemStyle": { "color": "#ec0000" } },
    { "name": "Charge",      "type": "line", "data": "%%chargeCapacity%%",    "smooth": true, "areaStyle": { "opacity": 0.15 }, "itemStyle": { "color": "#5bc0de" } },
    { "name": "Discharge",   "type": "line", "data": "%%dischargeCapacity%%", "smooth": true, "areaStyle": { "opacity": 0.15 }, "itemStyle": { "color": "#ed50e0" } }
  ]
}
```

---

### Example 4: Hourly chart with day-break areas

Alternating shaded day areas — useful when the hourly chart spans more than one day.
```json
{
  "backgroundColor": "#fff",
  "animation": false,
  "title": { "text": "%%chartTitle%%", "left": "center" },
  "legend": { "top": 30, "left": "center" },
  "tooltip": {
    "trigger": "axis",
    "formatter": "%%tooltipFormatter%%"
  },
  "grid": [{ "left": "8%", "right": "4%", "top": 80, "bottom": 60 }],
  "xAxis": [{
    "type": "category",
    "data": "%%xAxisDataShort%%",
    "boundaryGap": true,
    "axisLabel": { "interval": 0, "fontSize": 11 }
  }],
  "yAxis": [{
    "name": "Energy (kWh)",
    "nameLocation": "middle",
    "nameGap": 50,
    "axisLabel": { "formatter": "{value} kWh" }
  }],
  "dataZoom": [
    { "type": "inside", "xAxisIndex": [0], "start": 0, "end": 100 },
    { "type": "slider", "xAxisIndex": [0], "bottom": 5, "start": 0, "end": 100 }
  ],
  "series": [
    { "name": "Solar Yield", "type": "bar", "data": "%%solarYield%%", "itemStyle": { "color": "#f6c94e" } },
    { "name": "Grid Export", "type": "bar", "data": "%%gridExport%%", "itemStyle": { "color": "#5cb85c" } },
    { "name": "Grid Import", "type": "bar", "data": "%%gridImport%%", "itemStyle": { "color": "#ec0000" } },
    {
      "name": "DayBreak",
      "type": "bar",
      "barWidth": 0,
      "data": [],
      "legendHoverLink": false,
      "silent": true,
      "markArea": { "silent": true, "data": "%%dayAreas%%" }
    }
  ]
}
```

---

### Example 5: Extended yield overview

Uses the additional yield placeholders (`inputYield`, `externalYield`, `energyYield`)
that are available alongside the standard series.
```json
{
  "backgroundColor": "#fff",
  "animation": false,
  "title": { "text": "%%chartTitle%%", "left": "center" },
  "legend": { "top": 30, "left": "center" },
  "tooltip": {
    "trigger": "axis",
    "formatter": "%%tooltipFormatter%%"
  },
  "grid": [{ "left": "8%", "right": "4%", "top": 80, "bottom": 60 }],
  "xAxis": [{
    "type": "category",
    "data": "%%xAxisDataShort%%",
    "boundaryGap": true,
    "axisLabel": { "interval": 0, "fontSize": 11 }
  }],
  "yAxis": [{
    "name": "Energy (kWh)",
    "nameLocation": "middle",
    "nameGap": 50,
    "axisLabel": { "formatter": "{value} kWh" }
  }],
  "dataZoom": [
    { "type": "inside", "start": 0, "end": 100 },
    { "type": "slider", "bottom": 5, "start": 0, "end": 100 }
  ],
  "series": [
    { "name": "Solar Yield",    "type": "bar", "data": "%%solarYield%%",    "itemStyle": { "color": "#f6c94e" } },
    { "name": "Input Yield",    "type": "bar", "data": "%%inputYield%%",    "itemStyle": { "color": "#f0ad4e" } },
    { "name": "External Yield", "type": "bar", "data": "%%externalYield%%", "itemStyle": { "color": "#d9534f" } },
    { "name": "Energy Yield",   "type": "line","data": "%%energyYield%%",   "smooth": true, "itemStyle": { "color": "#5cb85c" } }
  ]
}
```

---

## Reset to built-in default

To restore the built-in chart layout for any chart type, set the corresponding
template state to an empty object:
```json
{}
```