## Statistics — FlexChart Integration

The adapter automatically builds an Apache ECharts configuration every hour and stores
it in the `statistics.flexChart.jsonOutput.*` states. These can be used directly with
the [ioBroker.flexcharts](https://github.com/MyHomeMyData/ioBroker.flexcharts) adapter
to display charts in ioBroker VIS without any scripting.

## How it works

Each chart type has its own template and output state:

| Template state | Output state | Updated |
|---|---|---|
| `statistics.flexChart.template.hourly` | `statistics.flexChart.jsonOutput.hourly` | every hour |
| `statistics.flexChart.template.daily` | `statistics.flexChart.jsonOutput.daily` | every day |
| `statistics.flexChart.template.weekly` | `statistics.flexChart.jsonOutput.weekly` | every week |
| `statistics.flexChart.template.monthly` | `statistics.flexChart.jsonOutput.monthly` | every month |
| `statistics.flexChart.template.annual` | `statistics.flexChart.jsonOutput.annual` | every year |

Leave the template state empty (`{}`) to use the built-in default chart layout.

## Requesting a chart via flexcharts message

The chart can also be requested on demand via the flexcharts adapter message:

| Parameter | Values | Description |
|---|---|---|
| `chart` | `hourly`, `daily`, `weekly`, `monthly`, `annual` | Time period |
| `style` | `bar`, `line` | Chart type |

## Data placeholders

When writing a custom template, use these placeholders for the series data.
They are replaced automatically with the current values when the chart is built.

> **Important:** Placeholders must be written as a quoted string in the template JSON —
> e.g. `"data": "%%solarYield%%"` — so that the JSON remains valid and the replacement
> works correctly.

| Placeholder | Content |
|---|---|
| `"%%xAxisData%%"` | X-axis labels with full date and time (used for slider) |
| `"%%xAxisDataShort%%"` | X-axis labels with time only (used for main axis in hourly) |
| `"%%solarYield%%"` | PV solar yield |
| `"%%consumption%%"` | House consumption |
| `"%%gridExport%%"` | Grid export (feed-in) |
| `"%%gridImport%%"` | Grid import |
| `"%%chargeCapacity%%"` | Battery charged |
| `"%%dischargeCapacity%%"` | Battery discharged |
| `"%%dayAreas%%"` | Day-break shaded areas (hourly charts only) |
| `"%%chartTitle%%"` | Chart title including chart type |
| `"%%xAxisMax%%"` | Maximum X-axis index |

---

## Template Examples

### Example 1: Change series colours

Only the colour of each series is overwritten — all other properties use the built-in
defaults. Not possible with the placeholder approach; use this together with the
built-in default (empty template `{}`), or include the full series definition in your
custom template.
```json
{
  "series": [
    { "name": "Solar Yield",  "itemStyle": { "color": "#FFD700" } },
    { "name": "Grid Export",  "itemStyle": { "color": "#32CD32" } },
    { "name": "Grid Import",  "itemStyle": { "color": "#FF4500" } },
    { "name": "Charge",       "itemStyle": { "color": "#1E90FF" } },
    { "name": "Discharge",    "itemStyle": { "color": "#FF8C00" } },
    { "name": "Consumption",  "itemStyle": { "color": "#4169E1" } }
  ]
}
```

---

### Example 2: Show only Solar Yield

All other series are hidden by default but can still be toggled in the legend.
```json
{
  "legend": {
    "selected": {
      "Solar Yield":  true,
      "Grid Export":  false,
      "Grid Import":  false,
      "Charge":       false,
      "Discharge":    false,
      "Consumption":  false
    }
  }
}
```

---

### Example 3: Custom title and background
```json
{
  "title": {
    "text": "My PV System",
    "textStyle": {
      "color": "#333",
      "fontSize": 18,
      "fontWeight": "bold"
    }
  },
  "backgroundColor": "#f9f9f9"
}
```

---

### Example 4: Dark theme
```json
{
  "backgroundColor": "#1a1a2e",
  "title": {
    "textStyle": { "color": "#eee" }
  },
  "legend": {
    "textStyle": { "color": "#ccc" }
  },
  "tooltip": {
    "backgroundColor": "rgba(30,30,50,0.9)",
    "borderColor": "#555",
    "textStyle": { "color": "#eee" }
  },
  "yAxis": [
    {
      "axisLabel": { "color": "#aaa" },
      "nameTextStyle": { "color": "#aaa" },
      "splitArea": {
        "show": true,
        "areaStyle": {
          "color": ["rgba(255,255,255,0.02)", "rgba(255,255,255,0.05)"]
        }
      }
    }
  ],
  "series": [
    { "name": "Solar Yield",  "itemStyle": { "color": "#FFD700" } },
    { "name": "Grid Export",  "itemStyle": { "color": "#00FA9A" } },
    { "name": "Grid Import",  "itemStyle": { "color": "#FF6347" } },
    { "name": "Charge",       "itemStyle": { "color": "#00BFFF" } },
    { "name": "Discharge",    "itemStyle": { "color": "#FFA500" } },
    { "name": "Consumption",  "itemStyle": { "color": "#6495ED" } }
  ]
}
```

---

### Example 5: Full custom template with placeholders

A completely custom chart layout using data placeholders. This example shows a
minimal bar chart with only Solar Yield, Grid Export and Grid Import — including
a custom tooltip and axis configuration.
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
    { "name": "Solar Yield", "type": "bar", "data": "%%solarYield%%",  "itemStyle": { "color": "#FFD700" } },
    { "name": "Grid Export", "type": "bar", "data": "%%gridExport%%",  "itemStyle": { "color": "#32CD32" } },
    { "name": "Grid Import", "type": "bar", "data": "%%gridImport%%",  "itemStyle": { "color": "#FF4500" } }
  ]
}
```

---

### Example 6: Full custom template — line chart with area fill

A line chart with smooth curves and a light area fill below each line.
```json
{
  "backgroundColor": "#fff",
  "animation": false,
  "title": { "text": "%%chartTitle%%", "left": "center" },
  "legend": { "top": 30, "left": "center" },
  "tooltip": { "trigger": "axis", "axisPointer": { "type": "cross" } },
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

### Example 7: Hourly chart with day-break areas

Uses the `%%dayAreas%%` placeholder to show alternating shaded day areas —
useful when the hourly chart spans more than one day.
```json
{
  "backgroundColor": "#fff",
  "animation": false,
  "title": { "text": "%%chartTitle%%", "left": "center" },
  "legend": { "top": 30, "left": "center" },
  "tooltip": { "trigger": "axis" },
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

## Reset to built-in default

To restore the built-in chart layout for any chart type, set the corresponding
template state to an empty object:
```json
{}
```