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

In addition, the following values are **calculated automatically** from the measured data:

| Value | Description | Formula |
|---|---|---|
| `selfSufficiency` | Self-sufficiency ratio | `(1 - gridImport / consumption) × 100` |
| `selfConsumption` | Self-consumption ratio | `(1 - gridExport / (solarYield + externalYield)) × 100` |

Both ratios are clamped to 0–100 % and available in all time-series states and charts.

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

### Live entries

Every aggregated state always contains two entries for the current period:

- The **completed previous period** (yesterday, last week, last month, last year) —
  finalized once and never changed again
- The **running current period** (today, this week, this month, this year) — updated
  every hour with the latest accumulated values, marked internally with `_live: true`

This means charts always show up-to-date values for the current period without waiting
for it to end.

## Statistics states

After the update the following new states appear under `sun2000.0.statistics.*`:

| State | Content | Updated |
|---|---|---|
| `statistics.jsonHourly` | Current and previous day, per full hour | every hour |
| `statistics.jsonDaily` | Current year, per calendar day incl. live today | every hour |
| `statistics.jsonWeekly` | Current year, per week (Mon–Sun) incl. live week | every hour |
| `statistics.jsonMonthly` | Current year, per month incl. live month | every hour |
| `statistics.jsonAnnual` | All years since commissioning incl. live year | every hour |
| `statistics.jsonToday` | Live summary of today's values | every hour |

Each JSON entry in the time-series states always has this structure:
```json
{
  "from": "2025-03-14T00:00:00.000+01:00",
  "to":   "2025-03-14T14:00:00.000+01:00",
  "_live": true,
  "solarYield":       { "value": 8.42,  "unit": "kWh" },
  "gridExport":       { "value": 3.91,  "unit": "kWh" },
  "SOC":              { "value": 72.0,  "unit": "%" },
  "selfSufficiency":  { "value": 89.0,  "unit": "%" },
  "selfConsumption":  { "value": 75.3,  "unit": "%" }
}
```

The `_live` flag is only present on the running current-period entry. Finalized entries
do not carry this flag. The `to` timestamp of a live entry always reflects the time of
the last update.

## Today summary — `statistics.jsonToday`

The `statistics.jsonToday` state provides a flat, always up-to-date summary of the
current day's energy values — useful for dashboards, push notifications or Blockly
scripts that don't need full time-series data.
```json
{
  "solarYield":        { "value": 8.42,  "unit": "kWh" },
  "consumption":       { "value": 5.10,  "unit": "kWh" },
  "gridExport":        { "value": 3.91,  "unit": "kWh" },
  "gridImport":        { "value": 0.59,  "unit": "kWh" },
  "chargeCapacity":    { "value": 2.10,  "unit": "kWh" },
  "dischargeCapacity": { "value": 1.30,  "unit": "kWh" },
  "SOC":               { "value": 72.0,  "unit": "%" },
  "selfSufficiency":   { "value": 88.4,  "unit": "%" },
  "selfConsumption":   { "value": 53.6,  "unit": "%" },
  "updatedAt": "2025-03-14T14:00:00.000+01:00"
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
yield push notification using `statistics.jsonToday`.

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
| `statistics.flexCharts.template.daily` | `statistics.flexCharts.jsonOutput.daily` | every hour |
| `statistics.flexCharts.template.weekly` | `statistics.flexCharts.jsonOutput.weekly` | every hour |
| `statistics.flexCharts.template.monthly` | `statistics.flexCharts.jsonOutput.monthly` | every hour |
| `statistics.flexCharts.template.annual` | `statistics.flexCharts.jsonOutput.annual` | every hour |

Leave the template state empty (`{}`) to use the built-in default chart layout.

## Built-in default chart

The default chart includes the following features out of the box:

- Solar Yield, Grid Import and Discharge shown **above** the zero line
- Grid Export and Charge shown **below** the zero line — making energy flows immediately
  readable at a glance
- Battery SOC as a **dashed line** on the right Y-axis (0–100 %) — hourly chart only
- **Self-sufficiency** (purple) and **Self-consumption** (orange) as dashed lines on the
  right Y-axis — all chart types
- House Consumption in a **separate panel** below the main chart
- The running current period is always shown as the last entry in every chart
- Day-break areas with alternating shading for hourly charts spanning multiple days
- Zoom slider covering the full available time range
- Tooltip always showing **positive values** regardless of which side of the zero line
  a series is on
- **No-data hint** when the chart has no entries yet — with a message specific to each
  chart type explaining when the first entry will appear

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
a negated variant (suffix `Neg`) for mirrored / below-zero layouts.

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
| `"%%selfSufficiency%%"` | `"%%selfSufficiencyNeg%%"` | Self-sufficiency ratio 0–100 % |
| `"%%selfConsumption%%"` | `"%%selfConsumptionNeg%%"` | Self-consumption ratio 0–100 % |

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

### Example 2: Mirrored layout with SOC and ratios

Grid Export and Charge appear below the zero line. SOC, Self-sufficiency and
Self-consumption are shown as lines on the right Y-axis.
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
      "name": "Ratio / SOC (%)",
      "nameLocation": "middle",
      "nameGap": 50,
      "axisLabel": { "formatter": "{value} %" },
      "splitLine": { "show": false }
    }
  ],
  "dataZoom": [
    { "type": "inside", "start": 0, "end": 100 },
    { "type": "slider", "bottom": 5, "start": 0, "end": 100 }
  ],
  "series": [
    { "name": "Solar Yield", "type": "bar",  "data": "%%solarYield%%",        "itemStyle": { "color": "#f6c94e" } },
    { "name": "Grid Import", "type": "bar",  "data": "%%gridImport%%",        "itemStyle": { "color": "#ec0000" } },
    { "name": "Discharge",   "type": "bar",  "data": "%%dischargeCapacity%%", "itemStyle": { "color": "#ed50e0" } },
    { "name": "Grid Export", "type": "bar",  "data": "%%gridExportNeg%%",     "itemStyle": { "color": "#5cb85c" } },
    { "name": "Charge",      "type": "bar",  "data": "%%chargeCapacityNeg%%", "itemStyle": { "color": "#5bc0de" } },
    { "name": "SOC",              "type": "line", "yAxisIndex": 1, "data": "%%SOC%%",
      "itemStyle": { "color": "#985e24" }, "lineStyle": { "type": "dashed", "width": 2 }, "symbol": "none", "smooth": true },
    { "name": "Self-sufficiency", "type": "line", "yAxisIndex": 1, "data": "%%selfSufficiency%%",
      "itemStyle": { "color": "#9c27b0" }, "lineStyle": { "width": 2 }, "symbol": "circle", "symbolSize": 4, "smooth": true },
    { "name": "Self-consumption", "type": "line", "yAxisIndex": 1, "data": "%%selfConsumption%%",
      "itemStyle": { "color": "#ff9800" }, "lineStyle": { "type": "dashed", "width": 2 }, "symbol": "circle", "symbolSize": 4, "smooth": true }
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

### Example 5: Extended yield and ratio overview

Combines energy yields with Self-sufficiency and Self-consumption on a second Y-axis —
useful for daily, monthly or annual charts.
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
    { "name": "Energy (kWh)", "nameLocation": "middle", "nameGap": 50,
      "axisLabel": { "formatter": "{value} kWh" } },
    { "type": "value", "min": 0, "max": 100, "name": "Ratio (%)",
      "nameLocation": "middle", "nameGap": 50,
      "axisLabel": { "formatter": "{value} %" }, "splitLine": { "show": false } }
  ],
  "dataZoom": [
    { "type": "inside", "start": 0, "end": 100 },
    { "type": "slider", "bottom": 5, "start": 0, "end": 100 }
  ],
  "series": [
    { "name": "Solar Yield",  "type": "bar",  "data": "%%solarYield%%",    "itemStyle": { "color": "#f6c94e" } },
    { "name": "Grid Import",  "type": "bar",  "data": "%%gridImport%%",    "itemStyle": { "color": "#ec0000" } },
    { "name": "Grid Export",  "type": "bar",  "data": "%%gridExportNeg%%", "itemStyle": { "color": "#5cb85c" } },
    { "name": "Self-sufficiency", "type": "line", "yAxisIndex": 1,
      "data": "%%selfSufficiency%%", "itemStyle": { "color": "#9c27b0" },
      "lineStyle": { "width": 2 }, "symbol": "circle", "symbolSize": 4, "smooth": true },
    { "name": "Self-consumption", "type": "line", "yAxisIndex": 1,
      "data": "%%selfConsumption%%", "itemStyle": { "color": "#ff9800" },
      "lineStyle": { "type": "dashed", "width": 2 }, "symbol": "circle", "symbolSize": 4, "smooth": true }
  ]
}
```
### Build-in (German)

This corresponds to the built-in chart, which has been translated into German.

```json

{
  "backgroundColor": "#fff",
  "animation": false,
  "title": {
    "left": "center",
    "text": "%%chartTitle%%"
  },
  "legend": {
    "top": 35,
    "left": "center",
    "data": [
      "Solarertrag",
      "Netzeinspeisung",
      "Netzbezug",
      "Laden",
      "Entladen",
      "SOC",
      "Eigenversorgung",
      "Eigenverbrauch",
      "Verbrauch"
    ]
  },
  "tooltip": {
    "trigger": "axis",
    "axisPointer": {
      "type": "cross"
    },
    "backgroundColor": "rgba(245,245,245,0.95)",
    "borderWidth": 1,
    "borderColor": "#ccc",
    "padding": 10,
    "textStyle": {
      "color": "#000"
    },
    "formatter": "%%tooltipFormatter%%"
  },
  "axisPointer": {
    "link": [
      {
        "xAxisIndex": "all"
      }
    ],
    "label": {
      "backgroundColor": "#777"
    }
  },
  "toolbox": {
    "feature": {
      "dataZoom": {
        "yAxisIndex": false
      },
      "dataView": {
        "show": true,
        "readOnly": false,
        "title": "Daten"
      },
      "restore": {
        "show": true,
        "title": "Zurücksetzen"
      },
      "saveAsImage": {
        "show": true,
        "title": "Als Bild speichern"
      }
    }
  },
  "grid": [
    {
      "left": "8%",
      "right": "8%",
      "top": 80,
      "height": "45%"
    },
    {
      "left": "8%",
      "right": "8%",
      "top": "72%",
      "height": "15%"
    }
  ],
  "xAxis": [
    {
      "type": "category",
      "data": "%%xAxisDataShort%%",
      "scale": true,
      "boundaryGap": false,
      "axisLine": {
        "onZero": false
      },
      "splitLine": {
        "show": false
      },
      "axisPointer": {
        "z": 100
      },
      "axisLabel": {
        "interval": 0,
        "lineHeight": 16,
        "fontSize": 11
      }
    },
    {
      "type": "category",
      "gridIndex": 1,
      "data": "%%xAxisData%%",
      "scale": true,
      "boundaryGap": false,
      "axisLine": {
        "onZero": false
      },
      "axisTick": {
        "show": false
      },
      "splitLine": {
        "show": false
      },
      "axisLabel": {
        "show": false
      }
    }
  ],
  "yAxis": [
    {
      "scale": false,
      "splitArea": {
        "show": true
      },
      "name": "Energie (kWh)",
      "nameLocation": "middle",
      "nameGap": 50,
      "axisLabel": {
        "formatter": "{value} kWh"
      },
      "splitLine": {
        "show": true
      },
      "axisLine": {
        "show": true
      }
    },
    {
      "type": "value",
      "min": 0,
      "max": 100,
      "name": "SOC / Quote (%)",
      "nameLocation": "middle",
      "nameGap": 50,
      "axisLabel": {
        "formatter": "{value} %"
      },
      "splitLine": {
        "show": false
      },
      "axisLine": {
        "show": true
      }
    },
    {
      "scale": true,
      "gridIndex": 1,
      "splitNumber": 3,
      "axisLine": {
        "show": false
      },
      "axisTick": {
        "show": false
      },
      "splitLine": {
        "show": false
      },
      "name": "Verbrauch\n(kWh)",
      "nameLocation": "middle",
      "nameGap": 50,
      "axisLabel": {
        "formatter": "{value}"
      }
    }
  ],
  "dataZoom": [
    {
      "type": "inside",
      "xAxisIndex": [
        0,
        1
      ],
      "start": 0,
      "end": 100
    },
    {
      "show": true,
      "xAxisIndex": [
        0,
        1
      ],
      "type": "slider",
      "bottom": 5,
      "start": 0,
      "end": 100
    }
  ],
  "series": [
    {
      "name": "Solarertrag",
      "type": "bar",
      "data": "%%solarYield%%",
      "itemStyle": {
        "color": "#f6c94e"
      },
      "emphasis": {
        "focus": "series"
      }
    },
    {
      "name": "Netzeinspeisung",
      "type": "bar",
      "data": "%%gridExportNeg%%",
      "itemStyle": {
        "color": "#5cb85c"
      },
      "emphasis": {
        "focus": "series"
      }
    },
    {
      "name": "Netzbezug",
      "type": "bar",
      "data": "%%gridImport%%",
      "itemStyle": {
        "color": "#ec0000"
      },
      "emphasis": {
        "focus": "series"
      }
    },
    {
      "name": "Laden",
      "type": "bar",
      "data": "%%chargeCapacityNeg%%",
      "itemStyle": {
        "color": "#5bc0de"
      },
      "emphasis": {
        "focus": "series"
      }
    },
    {
      "name": "Entladen",
      "type": "bar",
      "data": "%%dischargeCapacity%%",
      "itemStyle": {
        "color": "#ed50e0"
      },
      "emphasis": {
        "focus": "series"
      }
    },
    {
      "name": "SOC",
      "type": "line",
      "yAxisIndex": 1,
      "data": "%%SOC%%",
      "itemStyle": {
        "color": "#985e24"
      },
      "lineStyle": {
        "width": 2,
        "type": "dashed"
      },
      "symbol": "none",
      "smooth": true
    },
    {
      "name": "Eigenversorgung",
      "type": "line",
      "yAxisIndex": 1,
      "data": "%%selfSufficiency%%",
      "itemStyle": {
        "color": "#9c27b0"
      },
      "lineStyle": {
        "width": 2,
        "type": "dashed"
      },
      "symbol": "circle",
      "symbolSize": 4,
      "smooth": true
    },
    {
      "name": "Eigenverbrauch",
      "type": "line",
      "yAxisIndex": 1,
      "data": "%%selfConsumption%%",
      "itemStyle": {
        "color": "#ff9800"
      },
      "lineStyle": {
        "width": 2,
        "type": "dashed"
      },
      "symbol": "circle",
      "symbolSize": 4,
      "smooth": true
    },
    {
      "name": "Verbrauch",
      "type": "bar",
      "data": "%%consumption%%",
      "itemStyle": {
        "color": "#337ab7"
      },
      "xAxisIndex": 1,
      "yAxisIndex": 2
    }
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