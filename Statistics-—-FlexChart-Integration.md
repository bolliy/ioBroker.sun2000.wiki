```markdown
## Statistics — FlexChart Integration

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

### Example 1: Full custom template with placeholders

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
    { "name": "Solar Yield", "type": "bar", "data": "%%solarYield%%", "itemStyle": { "color": "#FFD700" } },
    { "name": "Grid Export", "type": "bar", "data": "%%gridExport%%", "itemStyle": { "color": "#32CD32" } },
    { "name": "Grid Import", "type": "bar", "data": "%%gridImport%%", "itemStyle": { "color": "#FF4500" } }
  ]
}
```

---

### Example 2: Full custom template — line chart with area fill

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

### Example 3: Hourly chart with day-break areas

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
````