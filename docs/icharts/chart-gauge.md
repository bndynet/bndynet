# Gauge

## Data format (`GaugeData`)

```ts
{ value: 72, max: 100, label: 'Score' }
```

Use `chart.patchData({ value })` to update the reading
and keep the previous `max` and `label`. Include either key in the patch to
override it. `label: ''` clears the caption, and `max: undefined` restores
the default `100`.

## Options (`GaugeChartOptions`)

### `GaugeChartOptions` (extends `ChartOptions`)

```ts
{
  variant?: 'default' | 'percentage';
  gaugeWidth?: number;                // arc thickness in px
}
```

For the `percentage` variant, omitting `gaugeWidth` enables auto-sizing:
the ring thickness and the inner number / label font sizes are derived
from the rendered container — `min(width, height)` — so the gauge keeps
balanced proportions across small KPI tiles and large hero cards, and
re-flows when the chart resizes. An explicit `gaugeWidth` always wins.
The `default` variant keeps fixed defaults regardless of container size.
