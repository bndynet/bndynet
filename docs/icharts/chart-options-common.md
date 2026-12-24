# Common chart options

Cross-cutting `ChartOptions` shared by every chart type. `legend` and `grid` live on chart-specific interfaces — see each chart doc.

The library uses ECharts 6.1 or later within major version 6. Existing
`tooltip.formatValue(value, name)` callbacks keep their argument contract.
Consumers using native `echarts.tooltip.valueFormatter` or axis `startValue`
should review the [ECharts 6.1 compatibility notes](chart-xy.md#echarts-61-compatibility).

### `ChartOptions` (cross-cutting, base for every chart)

`autoResize` is enabled by default for both `createChart()` and `<i-chart>`.
The engine observes the chart container, coalesces notifications to one browser
frame, and skips zero-sized layouts (such as `display: none` tabs or collapsed
panels). Once the container reports a positive width and height, it resizes the
ECharts instance and re-runs container-aware adapter sizing. Set
`autoResize: false` to disable observation; you can also toggle it later with
`chart.updateOptions({ autoResize: false })`. If `ResizeObserver` is not
available, the engine listens for window resizes; call `chart.resize()` after
container-only layout changes in that fallback environment.

Assigning a new `<i-chart>.options` object replaces the previous component
options, including clearing settings omitted from the new object. The
imperative `chart.updateOptions(options)` method applies the supplied options
as a shallow patch. Data methods accept the same patch under `{ options }`.
Pass `undefined` for an individual setting to clear it.

Set `animation: false` on any chart type to disable ECharts animation. Use
`chart.updateOptions({ animation: true })` to enable it on a live chart, or
pass `animation: undefined` to restore the chart's default. A raw
`echarts.animation` value takes precedence.

`animationDuration` controls entry transitions, including the first render.
`animationDurationUpdate` controls transitions for existing chart elements on
variants that animate between frames. Both accept finite, non-negative
millisecond values. Use `0` to skip the
corresponding transition, or omit the setting to use the chart's default.
Raw ECharts durations take precedence, including explicit series-level
overrides. For the race variants, see [race animation timing](chart-xy.md#race-animation-timing).

```ts
chart.updateOptions({ animationDuration: 250, animationDurationUpdate: 150 });
chart.updateOptions({ animationDurationUpdate: undefined }); // restore default update timing
```

Plugin-specific motion keeps its own settings. ECharts-driven effects such
as the liquid progress wave use ECharts keyframes, so the ECharts switch
also controls their playback.

#### Screen-reader descriptions

Supply `aria` to enable browser chart labeling. For `createChart()`, pass it
in the fourth argument. For `<i-chart>`, set it on the `options` property.

```ts
createChart(el, 'line', data, {
  aria: { description: 'CPU usage over the past 60 seconds' },
});
```

Use `aria: { enabled: true }` for an ECharts-generated description. Use
`chart.updateOptions({ aria: { enabled: false } })` or clear `aria` to turn
labeling off. Explicit `echarts.aria` settings take precedence. For SVG from
`renderChartToSVGString()`, supply an accessible name where you embed it, for
example using `alt` text on an `<img>`.

#### Chart background

`backgroundColor` sets the background for one chart, including SVG from
`renderChartToSVGString()`. Use an ECharts-supported solid color such as
`'#ffffff'`, `'rgba(30, 41, 59, 0.5)'`, or `'transparent'`. By default the
chart uses its theme's `colors.background`, which is transparent in
the built-in light and dark themes. An explicit `echarts.backgroundColor`
takes precedence.

```ts
chart.updateOptions({ backgroundColor: 'transparent' });
chart.updateOptions({ backgroundColor: undefined }); // restore the theme background

const svg = renderChartToSVGString('line', data, { width: 640, height: 320 }, {
  backgroundColor: '#ffffff',
});
```

#### Option reference

```ts
{
  /**
   * Automatically resize when the chart container changes size. Default: true.
   * Set false to call chart.resize() manually. Hidden containers are skipped
   * while they have zero size and resized when they become visible again.
   */
  autoResize?: boolean;
  animation?: boolean;               // global ECharts animation switch
  animationDuration?: number;        // entry animation duration in ms
  animationDurationUpdate?: number;  // update animation duration in ms
  aria?: {
    enabled?: boolean;               // defaults to true when aria is supplied
    description?: string;            // falls back to ECharts' generated description
  };

  // Appearance
  theme?: string;                    // 'light' (default) | 'dark' | custom; pinned
  backgroundColor?: string;          // defaults to the theme background
  /**
   * Chart title. Pass a plain string as shorthand, or a TitleOptions object
   * for full control over alignment, font size, and padding.
   */
  title?: string | {
    text: string;
    align?: 'left' | 'center' | 'right';  // default: 'center'
    fontSize?: number;                     // default: 16
    padding?: number;                      // vertical whitespace above/below, default: 8
  };
  /**
   * Outer whitespace (px) between chart content and all canvas edges.
   * Applies to title, legend, and the plot area. Default: 12.
   */
  padding?: number;
  colors?: string[];                 // override color palette
  colorMap?: Record<string, string>; // pin series/node names to specific colors

  /**
   * Global font size (px) for data labels and edge labels across every
   * chart type that renders them.
   *
   * Applies to:
   *   - line / bar / area `series.label` (when `showLabel: true`) +
   *     line-race tracking labels (`endLabel`) + bar-race value labels
   *   - pie slice labels
   *   - sankey / chord / tree node labels (parent + leaf for tree)
   *   - network node `series.label` and `series.edgeLabel` (when
   *     `showLinkLabel: true`)
   *
   * Does NOT apply to:
   *   - gauge `title` / `detail` inner text (container auto-sized by
   *     the `percentage` variant)
   *   - radar `axisName` (indicator names, not data labels)
   *   - `markPoint.label`
   *
   * Default: 12.
   */
  labelFontSize?: number;

  /**
   * Emphasis (hover / programmatic-highlight) behavior. By default ECharts
   * only emphasizes the hovered/highlighted item, which is easy to miss on a
   * busy multi-series chart. Set `blurOthers: true` to additionally fade every
   * other item so the focused one clearly stands out.
   *
   * Applies to BOTH real mouse hover AND `chart.highlight(...)` (same emphasis
   * state) — so cross-chart hover linkage gets the fade for free. Honored by
   * line / area / bar / pie / radar; graph charts (sankey / chord / network)
   * already blur via their own adjacency focus. Off by default.
   */
  emphasis?: {
    blurOthers?: boolean;   // fade non-highlighted items, default false
    blurOpacity?: number;   // 0–1 opacity of faded items, default 0.12
  };

  // Tooltip
  tooltip?: {
    enabled?: boolean;
    /** Format the tooltip header when using a time x-axis (line/bar/area). */
    dateFormat?: string;
    /** Format each displayed value as plain text. Use the HTML hooks for markup. */
    formatValue?: (value: number | string, name: string) => string;
    /**
     * Replace the chart's default synchronous tooltip body with custom
     * asynchronously loaded HTML. The user-supplied function fully owns the
     * tooltip body — the built-in name / value / percent / axis row is
     * NOT rendered when this hook is set. Use `appendHtml` instead when you
     * want to keep the default body and add extras below it.
     *
     * Receives a normalized TooltipContext — narrow with `ctx.kind`:
     *   - 'axis' for line / bar / area
     *   - 'item' for pie slice, sankey/chord/network/tree node, word in word-cloud
     *   - 'edge' for sankey/chord/network link
     *
     * ctx fields by kind:
     *   - axis: axisValueLabel, dataIndex, rawAxisValue,
     *           series: [{ name, value, marker?, color? }]
     *   - item: name, value, dataIndex, marker?, color?,
     *           percent? (pie only)
     *   - edge: source, target, value, dataIndex,
     *           sourceColor?, targetColor?
     *
     * Color semantics:
     *   - `color` / `series[i].color` is the resolved hex/rgb of that
     *     slice / series / node, respecting `options.colors` /
     *     `options.colorMap` / `node.color` / theme palette.
     *   - `sourceColor` / `targetColor` (edge) are looked up from the
     *     source/target node names (NOT ECharts' `params.color`, which
     *     is the literal string "gradient" for sankey/chord links by
     *     default). They report the source/target NODE color and do
     *     not reflect per-link `lineStyle.color` overrides on
     *     `data.links[i]`.
     *
     * Can be combined with `appendHtml`: customHtml provides the body,
     * appendHtml is rendered below it with a thin separator.
     *
     * Not applied to spark variants or when `tooltip.enabled === false`.
     */
    customHtml?: (ctx: TooltipContext) => Promise<string>;
    /**
     * Append asynchronously loaded HTML below the synchronous tooltip body.
     *
     * The "synchronous body" is whichever of these the chart resolves to:
     *   - the chart's built-in default sync row (when `customHtml` is not
     *     set), or
     *   - the HTML returned by `customHtml` (when it is set).
     *
     * appendHtml's output is rendered below that body, separated by a thin
     * dashed rule. This is the option to reach for when you want to keep
     * the default tooltip layout and just **add extras** (latency, owner,
     * last-updated timestamp, …) — unlike `customHtml` which fully replaces
     * the default body.
     *
     * Receives the same normalized TooltipContext as `customHtml` and
     * shares the same `placeholder` while pending. Not applied to spark
     * variants or when `tooltip.enabled === false`.
     */
    appendHtml?: (ctx: TooltipContext) => Promise<string>;
    /** Shown while `customHtml` / `appendHtml` is pending. Default: 'Loading…' */
    placeholder?: string;
    /**
     * Attach the tooltip DOM to `<body>` so it escapes ancestors with
     * `overflow: hidden` (card / KPI / dialog containers).
     *
     * Auto-decided when omitted:
     *   - Light DOM (`createChart(divEl, ...)`)  → true
     *   - Shadow DOM (`<i-chart>` web component) → false
     *
     * Set explicitly only for edge cases — e.g. `<i-chart>` rendered
     * inside a Vue `<Teleport>` where you want the tooltip in `<body>`
     * regardless of shadow, or a light-DOM chart whose tooltip should
     * stay glued to the host stacking context.
     */
    appendToBody?: boolean;
    /**
     * Pixel gap between the cursor and the nearest edge of the tooltip
     * box.
     *
     * Defaults:
     *   - `variant: 'spark'` (line / area / bar)  → 6 px
     *     (tight default for KPI-card-sized charts; 20 px is too
     *     much for a 96×48 box)
     *   - all other charts                         → ECharts' built-in
     *     20 px (existing charts keep original spacing)
     *
     * Pass any number to override either default. `0` is meaningful —
     * the tooltip sits right at the cursor.
     *
     * Implementation: the library translates this into a `position`
     * callback that mirrors ECharts' built-in edge-flip logic with
     * your gap substituted for 20. `echarts.tooltip.position`
     * (passthrough) still wins via the final deep merge.
     */
    cursorGap?: number;
  };

  // Typed mouse-interaction handlers. Each receives a normalized
  // ChartEventContext (the same item/edge shape tooltip.customHtml gets)
  // instead of raw ECharts params. Kept in sync across renders.
  events?: {
    onClick?: (ctx: ChartEventContext) => void;
    onDoubleClick?: (ctx: ChartEventContext) => void;
    onMouseOver?: (ctx: ChartEventContext) => void;
    onMouseOut?: (ctx: ChartEventContext) => void;
  };

  // Optional initial state + custom DOM presentation for loading/empty/error.
  status?: { type: 'ready' | 'loading' | 'empty' | 'error'; message?: string; error?: unknown };
  // Per-chart override; otherwise uses configure({ statusRenderer }) when set.
  statusRenderer?: (status, layer: HTMLElement) => void | (() => void);

  // Advanced passthrough — for anything not covered above
  echarts?: Record<string, unknown>;
}
```

`configure({ statusRenderer })` sets a global default for charts created with
`createChart()` and `<i-chart>`. It also updates mounted charts. A renderer in
the individual chart options or a matching `<i-chart>` named slot takes
precedence. The global renderer is used by `<i-chart>` even before its first
data frame arrives.

For text-only customization, set `configure({ statusMessages })` instead. It
accepts optional `loading`, `empty`, and `error` strings and works with the
built-in view. An individual `status.message` takes precedence over the
configured message, which takes precedence over the library default.

> **Events.** `options.events` gives you typed `onClick` / `onDoubleClick` /
> `onMouseOver` / `onMouseOut` handlers without reaching into the raw ECharts
> instance. Each handler receives a normalized `ChartEventContext`:
>
> ```ts
> interface ChartEventContext {
>   type: 'click' | 'dblclick' | 'mouseover' | 'mouseout';
>   // Reuses the tooltip item/edge normalization — narrow with data.kind.
>   data?: TooltipContextItem | TooltipContextEdge;
>   componentType?: string; // 'series' | 'markPoint' | 'title' | …
>   seriesType?: string;    // 'line' | 'pie' | 'sankey' | …
>   seriesIndex?: number;
>   raw: unknown;           // raw ECharts params — escape hatch
> }
> ```
>
> `data` mirrors what `tooltip.customHtml` receives — a click on a pie slice or
> sankey node is a `TooltipContextItem`, a click on a sankey/chord/network link
> is a `TooltipContextEdge`. There is no `'axis'` event kind: ECharts clicks
> always land on a single data item. `data` is `undefined` when the hit wasn't
> on a series item (legend, title, empty canvas) — use `componentType` and
> `raw` for those. The engine binds these on the live instance and re-syncs
> them on every render. Passing new handlers to `updateOptions()` replaces the old ones
> without stacking listeners; all are detached on `dispose()`. A throwing
> handler is swallowed so it can't break ECharts' event dispatch. For events
> not covered here (`legendselectchanged`, `datazoom`, …) use
> `getEChartsInstance().on(...)` directly.

> `legend` and `grid` are intentionally **not** on the base — only chart types
> that actually render them expose the field. `legend` lives on `XYChartOptions`,
> `PieChartOptions`, and `RadarChartOptions`; `grid` lives on `XYChartOptions`.
> Gauge, sankey, and chord render neither.

> Set `legend.selection` to enable independent background highlights. Clicking
> a legend item then changes only its highlight, leaving chart data visible.
> `mode` defaults to `'multiple'`; `'single'` highlights at most one name.
> `selected?: string[]` supplies initial highlighted names (default `[]`), and
> explicitly passing it to `updateOptions()` resets highlights. `onChange` receives
> `{ name, active, selected }`. Names are original series, slice, or category
> names, even when `formatLabel` changes the text. Highlights persist through
> data updates, theme changes, and resize. Removed names are forgotten. Without
> `legend.selection`, ECharts' native legend behavior applies.
> The selection background is an HTML overlay and is not included in ECharts
> image exports or server-rendered SVGs.
>
> The legend defaults to `type: 'scroll'` — long series lists paginate with
> arrows instead of wrapping onto a second row. This keeps the chart-body
> layout reserve (a single legend-row height) accurate regardless of how many
> series are present. Pass `legend: { type: 'plain' }` to opt back into
> native ECharts wrapping; you'll then need to bump `padding` (or move the
> legend to a side edge) so wrapped rows don't overlap the plot area.
>
> Customize each entry's text via `legend.formatLabel: (name, index) => string`.
> Maps to ECharts' native `legend.formatter` and is the typed entry point
> for "show more info next to each entry" use cases — appending values,
> units, status, or rich-text segments. Returns plain strings or ECharts
> rich-text (`{key|text}`); paired with `echarts.legend.textStyle.rich`
> when you want multi-style labels. Side-edge legends (`position: 'left'`
> / `'right'`) automatically re-measure with the formatted text so long
> values don't bleed into the chart body. See the **Custom Legend**
> page in the demo site for runnable examples across line / bar / pie /
> radar / network.
