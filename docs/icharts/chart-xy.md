# Line / Bar / Area

Shared `XYData` shape (aliases: `LineData`, `BarData`, `AreaData`). Options: `XYChartOptions` plus per-type variants.

## ECharts 6.1 compatibility

The dependency now starts at ECharts 6.1.0. Existing icharts chart methods,
data shapes, axis options, and tooltip callbacks keep their signatures.
The upgrade includes upstream fixes for time-axis precision, tick alignment,
dataZoom, and tooltip refresh behavior.

ECharts 6.1 keeps edge shapes such as bars within the plot area by default.
Numeric/time-axis bars, or category-axis bars with native `boundaryGap: false`,
can therefore have different widths and positions from ECharts 6.0. To retain
the old edge layout on a particular axis, set `containShape: false`:

```ts
createChart(el, 'bar', data, {
  xAxis: { type: 'value', containShape: false },
});
```

Omit `containShape` to use ECharts' current default, or set it to `true` to
request containment explicitly. Both X and Y axes accept the setting,
including horizontal bars, race variants, and individual entries in a
`yAxis` array. It controls series shapes; `grid.containLabel` and the library's
layout reserves separately control label spacing. Native `options.echarts`
overrides retain their existing precedence.

If you supply native ECharts options, check these upstream changes:

- The second argument to `echarts.tooltip.valueFormatter` is the original
  input data index (`rawDataIndex`), rather than the index after dataZoom
  filtering. The library's `tooltip.formatValue(value, name)` contract is
  unchanged; its native XY formatter path continues to pass an empty name.
- Native axis `startValue` no longer implicitly sets the axis minimum. Set
  both `startValue` and `min` explicitly when relying on the old behavior.
  This change concerns axis options, not `dataZoom.startValue`.

See the [upstream ECharts 6.1.0 release notes](https://github.com/apache/echarts/releases/tag/6.1.0).

## Data format (`XYData`)

```ts
{
  categories: ['Jan', 'Feb', 'Mar'],   // x-axis labels or time values
  series: [
    { name: 'Revenue', data: [120, 200, 150] },
    { name: 'Cost',    data: [90,  170, 130] },
  ],
}
```

Line, bar, and area share the same runtime shape. The library exports `LineData`, `BarData`, and `AreaData` aliases for `XYData` so call sites and adapters can declare intent explicitly.

Use `null` at a supplied category to mark a missing observation. A line or
area series leaves a gap there by default, and a bar series omits that bar.
Use `0` when the observed value is zero. Callers supply any categories where
they want to show an explicit gap.

### Time axis

Pass date strings or timestamps as `categories` to select a continuous time
axis automatically. Accepted strings include `YYYY-MM-DD`, `YYYY/MM/DD`,
`YYYY-MM-DD HH:mm`, and ISO date-times with fractional seconds and offsets
such as `2026-11-25T00:00:00.000Z` or `2026-11-25T05:30:00+05:30`.
Strings without a timezone use the rendering environment’s local time.

For time coordinates, X axis bounds, and X-only `dataZoom` value bounds,
numeric values with a 10-digit magnitude are interpreted as Unix seconds. Other numeric
coordinates are passed through as milliseconds. Use a date string if a
historical millisecond timestamp also has a 10-digit magnitude. Explicit
`xAxis.type: 'value'` or `'category'` preserves the input values.

Time axes position the supplied points by elapsed time. If dates are
missing, the caller decides whether to supply values for those dates.

### Numeric value axis

Set `xAxis.type: 'value'` when `categories` contains continuous numeric x
coordinates such as seconds, milliseconds, or microseconds. Explicit axis
types take precedence over the time-axis heuristic. The existing data shape is
preserved: `categories[i]` is paired with `series[j].data[i]` and emitted to
ECharts as `[x, y]`.

```ts
const waveform: LineData = {
  categories: [0, 0.000001, 0.000002], // x coordinates, in seconds
  series: [{ name: 'Vout', data: [0, 0.0032, 0.0033] }],
};

createChart(el, 'line', waveform, {
  xAxis: {
    type: 'value',
    includeZero: false,
    formatLabel: (value) => `${Number(value) * 1e6} µs`,
  },
  series: {
    '*': { showPoints: false, lineWidth: 1.2 },
  },
});
```

`xAxis.formatLabel` is called at runtime for value-axis ticks. Rich-text
segments are flattened to plain text on value/time axes because ECharts chooses
their tick values at render time; plain string formatting works normally.

For axis tooltips, `ctx.series[i].value` is the Y value, which can be `null`.
`ctx.series[i].rawValue` preserves the original ECharts value, including the
`[x, y]` pair on a time or numeric X axis. The built-in tooltip represents a
missing observation with `-` when ECharts includes it in the hover result.

### Dual Y axes

Line, area, and default vertical bar charts share an X axis. Pass a `yAxis`
array to configure each Y axis independently. Series use axis `0` (left) by
default. Set `series.<name>.yAxisIndex` to `1` to use the right axis. A single
`yAxis` object still configures axis `0`, and a series can still select axis
`1` with default settings when no second configuration was supplied.

```ts
createChart(el, 'bar', data, {
  yAxis: [
    { name: 'Revenue', min: 0, max: 2000, unit: ' USD' },
    {
      name: 'Growth rate', min: 0, max: 20, unit: '%',
      formatLabel: (value) => Number(value).toFixed(1),
    },
  ],
  series: { Growth: { yAxisIndex: 1 } },
});
```

Each axis can define its own `name`, `min`, `max`, `includeZero`, `formatLabel`,
and other `AxisOptions`. On value axes, `unit` is appended to the tick label
after formatting. Include a leading space in the unit when needed. Units
affect the displayed labels. With `stacked: true`, each axis stacks its
series independently.

Numeric Y axes in the same grid align ticks by default. An axis with an
explicit `interval`, `minInterval`, or `splitNumber` keeps its own tick
settings. Axes using automatic ticks can still align to the first reference
axis. Use `echarts.yAxis` for native controls such as `alignTicks: false`.

Line race also supports separate Y axes. Sparklines use the configured
value ranges and keep their axes hidden. Horizontal bars and bar races
use one category Y axis and read the first item when given an array.

### Axis ticks and grid lines

| `AxisOptions` field | Applies to | Effect |
| --- | --- | --- |
| `splitNumber` | Value and time | Approximate number of divisions. ECharts can adjust the count to choose readable ticks. |
| `minInterval` | Value and time | Minimum automatic tick spacing. Use `1` for integer counts or `60_000` for a minute on a time axis. |
| `interval` | Value | Fixed tick spacing in axis units. Takes precedence over the automatic spacing options. |
| `labelInterval` | Category | Label frequency. `0` shows every label, `1` shows every other label, and `'auto'` adjusts for available space. |
| `inverse` | All | Reverse the axis direction with `true`. |
| `containShape` | Cartesian axes | Reserve room for edge shapes such as bars. Omit for ECharts' default; `false` restores the ECharts 6.0 edge-overflow layout. |
| `show` | All | Show or hide the entire axis, including its name and grid lines. |
| `axisLine` | All | Show or hide the axis baseline. |
| `axisTick` | All | Show or hide the major tick marks along the axis. |
| `axisLabel` | All | Show or hide the tick labels, such as numbers, dates, or category names. |
| `splitLine` | All | Show or hide grid lines from this axis. X draws vertical lines and Y draws horizontal lines. The line color follows the theme. |

`show: false` hides every axis element even if an individual switch is
`true`. Series still use the axis scale. With the axis visible, each switch
works independently and omitted switches use the chart and theme defaults.
For example, the category axis in a bar race shows labels by default while
its baseline and tick marks are hidden.

For dual Y axes, enable grid lines on one side when the axes use independent
tick spacing. This example uses fixed revenue ticks and grid lines on the
left, and shows just the order counts on the right.

```ts
createChart(el, 'bar', data, {
  yAxis: [
    { min: 0, max: 2000, interval: 500, splitLine: true },
    {
      minInterval: 1, splitNumber: 3,
      axisLine: false, axisTick: false, axisLabel: true, splitLine: false,
    },
  ],
  series: { Orders: { yAxisIndex: 1 } },
});
```

Omit `inverse` and `splitLine` to use the chart variant's defaults. Ordinary
vertical charts show Y grid lines by default. Horizontal bars keep the first
category at the top and show value-axis grid lines. Set `xAxis: { show: false }`
on a horizontal bar chart to hide its value axis while keeping the category
axis visible. Bar race keeps its top rank at the top and hides grid lines by
default. Sparkline axes stay hidden even when visibility switches are enabled.

### Thresholds and event markers

Use `series.<name>.markLines` on line, area, and ordinary bar charts. Mix
`'average'`, `'min'`, and `'max'` with objects containing one of `xAxis` or
`yAxis`. Fixed lines span the plot at the specified coordinate, preserve
decimal precision, and display `name` when supplied.

```ts
const chart = createChart(el, 'line', telemetryData, {
  variant: 'race',
  xAxis: { type: 'time' },
  yAxis: [{ name: 'CPU', unit: '%' }, { name: 'Latency', unit: ' ms' }],
  series: {
    CPU: {
      markLines: ['average', { xAxis: '2026-12-11T09:00:00+08:00', name: 'Deploy' }],
    },
    Latency: {
      yAxisIndex: 1,
      markLines: [{ yAxis: 80.125, name: 'Latency threshold' }],
    },
  },
});
```

Use a finite number on a value axis, a date string or timestamp using the
[time axis conventions](#time-axis), and a configured category label or
zero-based index on a category axis. A fixed Y line follows its series'
`yAxisIndex`. Use `xAxis` for a numeric threshold on a horizontal bar chart.
Lines outside the current visible range are hidden.

To clear a line during streaming, pass an empty `markLines` array or omit
the setting when replacing the series options. Use an empty array to override
lines inherited from `'*'`. Series options are replaced as a group, so
include the per-series options you still need.

```ts
chart.appendData(nextBatch, {
  options: {
    series: {
      CPU: { markLines: ['average'] },
      Latency: { yAxisIndex: 1, markLines: [] },
    },
  },
});
```

### Line gaps, steps, and sampling

Set these options by series name or under `series['*']`. They apply to line
series in line, area, and mixed charts.

- `connectNulls: false` leaves a gap at a `null` observation. `true` joins
  the valid points on either side and keeps the observation as `null`.
- `step: false` uses the usual line. Between two samples, `'start'` changes
  the value at the first sample, `'middle'` changes it halfway, and `'end'`
  holds the first value until the next sample. Steps take precedence over
  `smooth`.

| `sampling` | Rendered result for dense series |
| --- | --- |
| `'none'` (default) | Draws all points. |
| `'lttb'` | Selects original points to preserve the broad shape and turning points. |
| `'minmax'` | Keeps each bucket's minimum and maximum points in their original order. |
| `'average'` | Plots the average in each bucket. |
| `'min'` | Plots the minimum in each bucket. |
| `'max'` | Plots the maximum in each bucket. |
| `'sum'` | Plots the total in each bucket. |

Sampling is opt-in and ECharts activates it according to point density and
plot size. The input data and `appendData()` retention still follow the usual
data rules. Use `'none'` when every gap or state change needs to be visible.

```ts
const chart = createChart(el, 'line', data, {
  series: {
    CPU: { sampling: 'minmax' },
    Mode: { step: 'end' },
    Signal: { connectNulls: true },
  },
});

// Replacing the series settings restores the defaults for the omitted fields.
chart.updateOptions({ series: { CPU: {}, Mode: {}, Signal: {} } });
```

Use `false` or `'none'` on a named series to override the corresponding
setting inherited from `'*'`.

## Options

### `XYChartOptions` (shared by line / bar / area, extends `ChartOptions`)

```ts
{
  stacked?: boolean;                 // stack series (line / bar / area)

  xAxis?: {
    type?: 'category' | 'time' | 'value';
    includeZero?: boolean;          // include 0 in automatic value-axis range
    show?: boolean;                   // show the entire axis
    axisLine?: boolean;               // show the axis baseline
    axisTick?: boolean;               // show major tick marks
    axisLabel?: boolean;              // show tick labels
    name?: string;
    unit?: string;                     // suffix for value-axis tick labels
    dateFormat?: string;              // e.g. 'MM/DD', 'YYYY-MM-DD'
    cursorFormat?: string;            // axis-pointer label; falls back to dateFormat
    formatLabel?: (value: string | number, index: number) => string | RichTextSpec;
    rotate?: number;                  // tick-label rotation in degrees (e.g. 45 / -45)
    labelInterval?: number | 'auto';  // label density: 0 = all, N = every N+1, 'auto' = hide overlap
    splitNumber?: number;             // approximate divisions on value and time axes
    minInterval?: number;             // minimum automatic tick spacing (ms for time)
    interval?: number;                // fixed tick spacing on value axes
    inverse?: boolean;                // reverse the axis direction
    splitLine?: boolean;              // show this axis's grid lines
    min?: number | string;            // pin lower bound (value/time axes; also 'dataMin')
    max?: number | string;            // pin upper bound (value/time axes; also 'dataMax')
  };
  yAxis?: AxisOptions | AxisOptions[];

  // Per-series overrides (keyed by series name, '*' applies to all)
  series?: Record<string, {
    type?: 'line' | 'bar';
    smooth?: boolean | number;        // true, false, or 0–1 curveness
    connectNulls?: boolean;            // defaults to false
    step?: false | 'start' | 'middle' | 'end';
    sampling?: 'none' | 'lttb' | 'minmax' | 'average' | 'min' | 'max' | 'sum';
    lineWidth?: number;
    lineStyle?: 'solid' | 'dashed' | 'dotted';
    showLabel?: boolean;
    labelPosition?: 'inside' | 'outside' | 'center';
    showPoints?: boolean;
    progressive?: number | false;   // ECharts series progressive chunk size
    progressiveThreshold?: number;  // enable progressive above this size
    progressiveChunkMode?: 'mod';
    yAxisIndex?: number;              // dual-axis: 0 (left) or 1 (right)
    markLines?: SeriesMarkLine[];     // statistic or a fixed X/Y coordinate
    markPoints?: ('max' | 'min')[];
  }>;
  dataZoom?: boolean | DataZoomOptions | DataZoomOptions[];
  toolbox?: ToolboxOptions;
}
```

`dataZoom` is opt-in. Set `dataZoom: true` to enable the standard XY setup:
inside zoom/pan, a bottom X slider, and a right-side Y slider. The library
automatically supplies the single-axis indexes and `filterMode: 'filter'`.
Use an object or array when you need fine-grained control; an `inside` entry
enables wheel zooming and panning, while a `slider` entry provides a visible
axis slider. Use `xAxisIndex` for horizontal time/value navigation and
`yAxisIndex` for vertical amplitude navigation.
`toolbox.feature.dataZoom` enables rectangle selection and `restore` returns to
the initial zoom window. The library does not enable these controls by default,
and `dataZoom: false` explicitly disables them.
ECharts button tooltip labels can be localized through `title.zoom`,
`title.back`, and `restore.title`:

```ts
toolbox: {
  feature: {
    dataZoom: {
      title: {
        zoom: t('chart.zoom'),
        back: t('chart.zoomBack'),
      },
    },
    restore: { title: t('chart.restore') },
  },
}
```

These labels are used for the toolbox button tooltips; they do not change the
icons themselves. Omitting them preserves ECharts' default labels.

For an explicit numeric `value` x-axis, the library applies conservative
performance defaults to line, area, and vertical bar charts based on the
current payload size, without changing category/time chart defaults:

- 20,000 total XY points or more: first-render `animation` defaults to `false`.
- 100,000 points or more in one series: that series receives
  `progressive: 20_000` and `progressiveThreshold: 100_000`.
- A value-axis line series defaults to `showPoints: false`, as dense numeric
  data rarely benefits from hundreds of thousands of point symbols.

Every automatic value can still be overridden explicitly with the inherited
[`animation`](chart-options-common.md#chartoptions-cross-cutting-base-for-every-chart)
option, `showPoints`, `progressive`, or `progressiveThreshold`. `dataZoom` and
`toolbox` remain opt-in because they change interaction and layout rather than
just rendering cost. Progressive rendering is passed to ECharts as-is; its
effectiveness depends on the ECharts series type and renderer. Enable
[sampling](#line-gaps-steps-and-sampling) explicitly on dense line series.

> **Axis tick rich-text** — `formatLabel` on X and Y axes accepts
> the same `string | RichTextSpec` return as `legend.formatLabel`. Use
> `RichTextSpec` to inject icons, images, or styled segments next to tick
> labels (flag icons after country names, status pills, multi-style values).
> The library compiles each segment into ECharts' `{key|text}` rich-text
> markup and registers the matching styles on `axisLabel.rich` automatically.
>
> RichText support is currently limited to **category axes** — vertical
> bar / line / area x-axis with named `data.categories`, horizontal-bar
> y-axis, and bar-race y-axis. Value and time axes pick their tick values
> at runtime, so the per-segment style map cannot be pre-registered;
> `RichTextSpec` returns there are flattened to plain text. Plain string
> returns work everywhere. See the **Population by Country** chart in the
> Dynamic Data demo for a runnable example (country name + flag SVG via
> `RichTextStyle.backgroundImage`).

### `LineChartOptions` (extends `XYChartOptions`)

```ts
{
  variant?: 'default' | 'spark' | 'race';
  bands?: Array<{
    between: [string, string];        // fill between two named series
    color?: string;                   // defaults to the perceptual midpoint of both series colors
    opacity?: number;                 // 0–1, default 0.18
  }>;

  // Variant-specific sub-namespace — only consulted when `variant === 'race'`.
  race?: {
    frameDuration?: number;   // race update duration in ms
    showValueLabel?: boolean; // animated end-of-line label, default: true
  };

}
```

`bands` adds fill between two line or area series. The fill is excluded from
the legend and tooltip. It follows straight segments between observations and
narrows to zero where two segments cross. The series `smooth` option changes
the lines only. Missing or non-finite values create a gap in the fill. Both
boundary series must use the same Y axis. The fill works with category, time,
and numeric X axes and is clipped to the visible plot when using `dataZoom`.
The `spark` view omits it.

```ts
createChart(el, 'line', waveform, {
  bands: [{ between: ['Vout', 'Vref'], opacity: 0.18 }],
});
```

### `BarChartOptions` (extends `XYChartOptions`)

```ts
{
  variant?: 'default' | 'horizontal' | 'spark' | 'race';

  // Bar sizing + per-bar coloring — apply to every variant, flat on the subtype.
  barWidth?: number | string;       // bar thickness, e.g. 24 or '60%'
  barMaxWidth?: number | string;    // cap on bar thickness
  barMinWidth?: number | string;    // floor on bar thickness
  barGap?: number | string;         // gap between bars of different series, default: '30%'
  barCategoryGap?: number | string; // gap between bar groups, default: '20%'
  colorByCategory?: boolean;        // color each bar by category name (auto-hides legend)

  // Variant-specific sub-namespace — only consulted when `variant === 'race'`.
  race?: {
    topN?: number;            // visible bars; maps to yAxis.max = topN - 1
    frameDuration?: number;   // race update duration in ms
    showValueLabel?: boolean; // animated value label at bar end, default: true
  };
}
```

### `AreaChartOptions` (extends `XYChartOptions`)

```ts
{
  variant?: 'default' | 'spark';
  bands?: Array<{
    between: [string, string];
    color?: string;
    opacity?: number;
  }>;
}
```

### Bar race (`variant: \"race\"`)

### Bar Race (Dynamic Sorting Bar Chart)

`variant: 'race'` renders one ranked snapshot per call. Call `chart.setData(nextFrame)` on an interval to animate value and position transitions between frames.

```ts
const racers = ['USA', 'China', 'India', 'Brazil', 'Japan'];

function frameFor(year: number) {
  return {
    categories: racers,                       // stable across frames — defines bar identity
    series: [{
      name: 'Population (M)',
      data: populationLookup[year],           // current values, unsorted
    }],
  };
}

const chart = createChart(el, 'bar', frameFor(1950), {
  variant: 'race',
  race: { topN: 10 },             // frameDuration auto-measured (see below)
  title: 'Population — 1950',
});

let year = 1950;
const timer = setInterval(() => {
  year++;
  if (year > 2023) { clearInterval(timer); return; }
  chart.setData(frameFor(year), { options: { title: `Population — ${year}` } });
}, 1000);
```

Rules for the data you feed each frame:

- `categories` defines the racer set — keep its **order and contents stable** across frames. ECharts uses the index to match bars between frames, so any reorder will scramble the animation.
- Do **not** pre-sort. `realtimeSort: true` is on by default; just supply raw values for each racer in their registered order.
- For racers that are absent in a given frame, use `0` (or `null`) rather than removing them from `categories`.
- Use only `series[0]` — bar race shows a single ranked metric. Additional series are ignored.
- See [race animation timing](#race-animation-timing) to set the transition duration or follow the `setData()` cadence automatically.
- **Right-side label headroom is automatic.** The plot area's `grid.right` is sized to the widest value string in the current frame (canvas-measured) and grows monotonically across frames so digit flips don't jitter the layout. Set `grid.right` explicitly to opt out, or `race.showValueLabel: false` to skip the reserve entirely.

Race-specific options live under `race`:

```ts
{
  variant: 'race',
  race: {
    topN?: number;            // visible bars (omit to show all); maps to yAxis.max = topN - 1
    frameDuration?: number;   // race update duration in ms
    showValueLabel?: boolean; // animated value label at bar end (default: true)
  },
}
```

Add `colorByCategory: true` to give every racer its own color (matches the look of the official ECharts country-race demo). The library auto-hides the legend in that mode.

### Line race (`variant: \"race\"`)

### Line Race (Animated Multi-Line Trail Chart)

`variant: 'race'` on a line chart animates each data change. Each line extends with the new tail point, and its tracking label shows the latest value.

```ts
const racers = ['China', 'India', 'USA', 'Nigeria', 'Pakistan'];

function frameFor(year: number) {
  const years = range(START_YEAR, year);            // [1960, 1961, …, year]
  return {
    categories: years,                              // grows by one each frame
    series: racers.map((name) => ({
      name,                                         // stable across frames
      data: years.map((y) => historyLookup[name][y]), // trail up to `year`
    })),
  };
}

const chart = createChart(el, 'line', frameFor(1960), {
  variant: 'race',                // frameDuration auto-measured from setInterval
  title: 'Population — 1960',
});

let year = 1960;
const timer = setInterval(() => {
  year++;
  if (year > 2030) { clearInterval(timer); return; }
  chart.setData(frameFor(year), { options: { title: `Population — ${year}` } });
}, 500);
```

Rules for the data you feed each frame:

- `series[i].name` is the racer identity — keep names **stable across frames**. ECharts diffs series by name to animate transitions; renaming a series will reset its trail.
- Pass the **full trail** to `setData()`. If the source sends new observations as batches, use [`appendData()`](#appending-xy-data).
- See [race animation timing](#race-animation-timing) to set the transition duration or follow the data update cadence automatically.
- **Right-side end-label headroom is automatic.** The plot area's `grid.right` is sized to the widest `<seriesName> <value>` string in the current frame and grows monotonically as labels widen, so digit flips don't jitter the lines. Set `grid.right` explicitly to opt out, or `race.showValueLabel: false` to skip the reserve entirely.
- A reasonable racer count is 3–8 lines. More lines work but end-labels start overlapping.

Race-specific options live under `race`:

```ts
{
  variant: 'race',
  race: {
    frameDuration?: number;   // race update duration in ms
    showValueLabel?: boolean; // animated end-of-line label (default: true)
  },
}
```

#### Race animation timing

For both line and bar races, the update duration uses the first available
value in this order:

1. `echarts.animationDurationUpdate`
2. `race.frameDuration`
3. `animationDurationUpdate`
4. The measured gap between two consecutive data updates (`setData()` or
   `appendData()`), clamped to 80–3000 ms.
5. `500 ms` when there is no measured interval.

The measured gap is based on when the data calls arrive. For automatic timing,
leave all explicit update durations unset. A finite, non-negative explicit
duration can fall outside the automatic range, including `0` for an immediate
update. `animationDuration` controls entry animations independently and defaults
to `0` in race mode. Automatic bar-race rank movement keeps its separate 300 ms
default. An explicit update duration also sets the rank timing, with
`echarts.yAxis.animationDurationUpdate` available as an axis-level override.

#### Smooth streaming feel (axis pinning)

On time or value axes, line race auto-pins `xAxis.min` to the first coordinate unless you provide a lower bound. On a category axis (e.g. `[1960, 1961, …]` as plain 4-digit numbers, or strings like `'Q1'`), ECharts re-lays out the axis every frame and existing points slide horizontally — the line appears to "compress" instead of extend.

For a truly smooth, ticker-style stream, do both:

1. Pass categories as **timestamps** so the time-axis path kicks in.
2. Pin `xAxis.max` yourself (the adapter only auto-pins `min`). With both edges fixed, existing points never move pixel-wise — only the new tail slides in.

```ts
const START = Date.UTC(1960, 0, 1);
const END   = Date.UTC(2031, 0, 1);

createChart(el, 'line', frameAt(1960), {
  variant: 'race',
  xAxis: { min: START, max: END, dateFormat: 'YYYY' },
});
```

For live streaming, move both X-axis bounds with each batch. Line race measures the interval between data updates to set the animation duration. A time axis lets the animation match retained points by timestamp after older points leave the buffer.

### Appending XY data

Use `chart.appendData(batch, { maxPoints, options })` on a `line`, `area`, or non-race `bar` instance. The batch contains the new categories and observations in the normal `XYData` shape. Declare the series with unique names when creating the chart. The batch can supply those series in any order. Each supplied series must have one finite number or `null` per new category, and omitted series receive `null` for those categories. Use `setData()` to reset the frame or change the set of series.

`maxPoints` is an optional positive safe integer. It keeps the newest categories and their aligned values in the order they were supplied. Set it on each append to keep the buffer bounded. The optional `options` patch applies in the same render.

```ts
const now = Date.now();
chart.appendData({
  categories: [now],
  series: [
    { name: 'CPU %', data: [42.1] },
    { name: 'Memory %', data: [63.5] },
  ],
}, {
  maxPoints: 600,
  options: { xAxis: { type: 'time', dateFormat: 'mm:ss', min: now - 60_000, max: now } },
});
```

The Dynamic Data demo uses this pattern for a 60-second visible window. The X-axis bounds control what's visible, and `maxPoints` controls how much data the chart retains.

> **Trap — don't `shift()` per tick.** ECharts diffs line series by array **index**, not by timestamp. If you prune one point at the head every tick (e.g. `data.shift()` to keep the array bounded), every remaining index shifts by one, which morphs each point to its right neighbor's old position and fights the axis-slide animation. The visible symptom is a "shudder" at the leftmost edge once the line has filled the window. Fix: keep a generous buffer (e.g. 5× the visible window) and prune in rare, large batches — the dropped points are far off-screen by then, so the visible portion stays index-stable.

### Mixed line + bar

### Mixed Line + Bar

```ts
createChart(el, 'line', data, {
  series: {
    'Revenue': { type: 'bar' },
    'Trend':   { type: 'line', smooth: true, lineStyle: 'dashed' },
  },
});
```
