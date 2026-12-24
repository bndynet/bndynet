# @bndynet/icharts

A lightweight charting library with a Web Component (`<i-chart>`) and a simple `createChart()` API.

## Installation

```bash
npm install @bndynet/icharts
```

The library requires ECharts **6.1.0 or later within major version 6**;
ECharts is installed automatically as a dependency. Existing chart methods,
data formats, and options remain supported. For native ECharts overrides
and the updated edge-bar layout, see the
[ECharts 6.1 compatibility notes](./chart-xy.md#echarts-61-compatibility).

---

## Quick Start

### Option 1 — Web Component (HTML)

```html
<script type="module">
  import '@bndynet/icharts';
</script>

<i-chart id="myChart" type="line" style="width: 600px; height: 400px;"></i-chart>

<script type="module">
  const chart = document.getElementById('myChart');
  chart.data = {
    categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
    series: [
      { name: 'Revenue', data: [120, 200, 150, 80, 270] },
      { name: 'Cost',    data: [90,  170, 130, 60, 210] },
    ],
  };
  chart.options = { title: 'Monthly Overview' };
</script>
```

### Option 2 — JavaScript / TypeScript

```ts
import { createChart } from '@bndynet/icharts';

const chart = createChart(
  document.getElementById('app'),
  'bar',
  {
    categories: ['Q1', 'Q2', 'Q3', 'Q4'],
    series: [{ name: 'Sales', data: [300, 450, 280, 600] }],
  },
  { title: 'Quarterly Sales' }
);

// Update / resize later:
chart.setData(newData, { options: newOptions });
chart.resize();

// Container changes are observed automatically by default. Set
// { autoResize: false } in the initial options to manage resize() yourself.

// Disposal is automatic — the chart releases itself the moment its
// container leaves the DOM (e.g. when a Vue/React component unmounts).
// Calling `chart.dispose()` explicitly is still supported and idempotent
// for cases where you want to free resources eagerly.
chart.dispose();
```

`createChart()` and `<i-chart>` observe their chart container and resize
automatically by default. The first non-zero layout and later size changes are
handled after the browser reports them. A hidden container with zero width or
height is skipped; when it becomes visible, the next size notification resizes
the chart. Set `autoResize: false` in options to manage calls to `resize()`
yourself. Browsers without `ResizeObserver` use a window-resize fallback, so
call `chart.resize()` after a container-only layout change in those browsers.

Native legend visibility and zoom survive resize, data updates, and theme
changes. Pass a new `dataZoom` setting or set `echarts.legend.selected` in
`chart.updateOptions()` to replace the corresponding user selection.

### Loading, empty, and error states

Set an initial state in the chart options or change it on the instance. The
chart data remains mounted underneath the status layer, so a loading overlay
does not blank the previous result. Empty data is explicit because the library
cannot infer emptiness consistently across all chart data formats.

```ts
const chart = createChart(el, 'line', data, {
  statusRenderer: (status, layer) => {
    const content = document.createElement('section');
    content.className = `report-state report-state-${status.type}`;
    content.textContent = status.message ?? (
      status.type === 'loading' ? 'Loading report…' :
      status.type === 'empty' ? 'No results' : 'Report unavailable'
    );

    if (status.type === 'error') {
      const image = document.createElement('img');
      image.src = '/images/report-error.svg';
      image.alt = '';
      const retry = document.createElement('button');
      retry.textContent = 'Retry';
      retry.onclick = () => reloadReport();
      content.replaceChildren(image, document.createTextNode(status.message ?? 'Unable to load report'), retry);
    }

    layer.appendChild(content);
    return () => content.remove(); // optional renderer cleanup
  },
});

chart.setStatus({ type: 'loading', message: 'Refreshing…' });
// After your request completes:
chart.setData(nextData);
chart.setStatus({ type: 'ready' });

// Or show an explicit empty / error state:
chart.setStatus({ type: 'empty', message: 'No results for these filters' });
chart.setStatus({ type: 'error', message: 'Could not load report', error });
```

The default status view is a small accessible overlay. A custom
`statusRenderer(status, layer)` can append any DOM, including images, icons,
buttons, or a framework mount point. It may return a cleanup function, which
runs before the next status render and when the chart is disposed. Content is
created as DOM rather than inserted from an HTML string.

For `<i-chart>`, provide named slots to replace individual views:

```html
<i-chart id="report-chart" type="line">
  <section slot="loading" class="report-state">
    <img src="/images/spinner.svg" alt="" /> Updating report…
  </section>
  <section slot="empty" class="report-state">
    <img src="/images/no-results.svg" alt="" /> No results
  </section>
  <section slot="error" class="report-state">
    <img src="/images/report-error.svg" alt="" />
    <p>Report unavailable</p>
    <button onclick="reloadReport()">Try again</button>
  </section>
</i-chart>
```

```ts
const element = document.querySelector('i-chart');
if (element) element.status = { type: 'error', message: 'Report unavailable' };
```

Slots are named `loading`, `empty`, and `error`; when a slot is absent, the
component's default view is used. Style the default overlay with
`--ichart-status-color` and `--ichart-status-background` on the chart host.
The `status` property also works before `data` is available, so the component
can show its initial loading state while the application fetches the first
frame.

### Option 3 — CDN (no bundler)

```html
<script src="./node_modules/@bndynet/icharts/dist/index.global.js"></script>

<div id="chart" style="width: 600px; height: 400px;"></div>
<script>
  iCharts.createChart(document.getElementById('chart'), 'pie', [
    { name: 'Chrome',  value: 65 },
    { name: 'Firefox', value: 15 },
    { name: 'Safari',  value: 12 },
    { name: 'Edge',    value: 8  },
  ]);
</script>
```

### Option 4 — SSR / Server-Side Rendering (Next.js, Nuxt, Astro, SvelteKit, Vite SSR…)

Import from the SSR-safe subpath `@bndynet/icharts/core` so the module
graph never touches the `<i-chart>` web component, Lit, or the
`@echarts-x` plugin installers. There are two distinct SSR scenarios
this entry supports:

#### 4a. Client-side chart, SSR-safe import (the common case)

The page is server-rendered to HTML, the chart is instantiated **on the
client** inside a lifecycle hook (`onMounted`, `useEffect`, `'use client'`
boundary, …). The server import only needs to be safe to evaluate.

```ts
// SSR-safe: this import does not access `window` / `document` /
// `customElements` and is safe to evaluate on the server.
import { createChart } from '@bndynet/icharts/core';

// In client-only lifecycle code:
onMounted(() => {
  createChart(el.value, 'line', {
    categories: ['Jan', 'Feb', 'Mar'],
    series: [{ name: 'Sales', data: [10, 20, 30] }],
  });
});
```

#### 4b. Server-rendered chart image (no browser needed)

Generate a complete `<svg>...</svg>` document directly on the server —
inline it into HTML, save it to disk, attach it to an email, or pipe it
through `sharp` / `@resvg/resvg-js` to produce PNG. No DOM, no canvas,
no headless browser required. Powered by ECharts 6's built-in SSR mode.

```ts
import { renderChartToSVGString } from '@bndynet/icharts/core';
import { writeFileSync } from 'node:fs';

const svg = renderChartToSVGString(
  'line',                                                              // chart type
  {                                                                    // data
    categories: ['Jan', 'Feb', 'Mar', 'Apr', 'May'],
    series: [
      { name: 'Revenue', data: [120, 200, 150, 80, 270] },
      { name: 'Cost',    data: [90,  170, 130, 60, 210] },
    ],
  },
  { width: 800, height: 400 },                                         // SSR options
  { title: 'Quarterly Revenue', theme: 'dark' },                       // chart options
);

writeFileSync('chart.svg', svg);
```

`RenderChartToSVGStringOptions` controls the rendered viewport:

| Field            | Required | Description                                                                                         |
|------------------|----------|-----------------------------------------------------------------------------------------------------|
| `width`          | yes      | Viewport width in px (used as the SVG coordinate system).                                           |
| `height`         | yes      | Viewport height in px.                                                                              |
| `locale`         | no       | ECharts locale (default `'EN'`).                                                                    |
| `useViewBox`     | no       | `true` (default) → root `<svg>` carries `width` + `height` + `viewBox`. `false` → no `viewBox` (strictly fixed-size). |

The underlying ECharts instance is created and disposed entirely
inside the function, so calling it in a hot request loop never leaks
engine state.

To convert the SVG to PNG (for emails, social cards, server-side
rasterization), use a standalone library — icharts deliberately stays
SVG-only so SSR consumers don't pay for a native canvas dependency
they may not need:

```ts
import { renderChartToSVGString } from '@bndynet/icharts/core';
import { Resvg } from '@resvg/resvg-js';

const svg = renderChartToSVGString(
  'pie',
  [{ name: 'Apple', value: 30 }, { name: 'Banana', value: 50 }, { name: 'Cherry', value: 20 }],
  { width: 800, height: 500 },
  { title: 'Fruit Mix', legend: { show: true, position: 'bottom' } },
);

const png = new Resvg(svg).render().asPng();   // Buffer
// or with sharp:
//   const png = await sharp(Buffer.from(svg)).png().toBuffer();
```

**SSR-mode fallbacks** — a few canvas-based features degrade
gracefully when no DOM / canvas is available:

- Label-width measurement falls back to a `chars × 7px` estimate, so
  race-chart `grid.right` headroom and tree label widths can drift by
  1–2 px from browser output.
- `ResizeObserver` is unavailable, so the pie adapter's resize-driven
  pixel-perfect center / radius recompute is replaced by the static
  percent fallback (still legible, slightly less centered).
- ECharts' SVG renderer approximates text widths internally, so very
  long labels can wrap differently than in the browser. Pad your
  widths slightly if you depend on exact parity.

These trade-offs are intrinsic to the SSR contract; the library
documents them but does not paper over them with hidden polyfills.

#### Entry-point cheat sheet

| Entry                              | Auto-loads `<i-chart>`                       | Auto-loads wordcloud + liquid-progress | Safe to import on the server | `renderChartToSVGString` |
|------------------------------------|----------------------------------------------|----------------------------------------|------------------------------|--------------------------|
| `@bndynet/icharts` (default)       | yes (no-op when `customElements` is absent)  | yes                                    | no — the `@echarts-x` plugins reference `window` / `document` at module load | yes (re-exported from /core) |
| `@bndynet/icharts/core` (SSR)      | no                                           | no                                     | yes                          | yes                          |

If you import the default entry from a server bundle, keep the
import inside a client-only branch (Next.js `'use client'` files,
Nuxt `<client-only>` islands, dynamic `await import()` inside
`onMounted`, …).

#### Plugin-backed chart types under `/core` (`liquidprogress`, `wordcloud`)

The SSR-safe entry deliberately does NOT auto-register the
`@echarts-x/*` plugins on import. Opt in per chart type:

- **`liquidprogress` (server + client):** call the SSR-safe installer
  once at boot. It hides the `echarts` and `@echarts-x/*` packages —
  you stay on `@bndynet/icharts/core`-only imports.

  ```ts
  import { installLiquidProgress, renderChartToSVGString } from '@bndynet/icharts/core';

  installLiquidProgress(); // idempotent — call once at boot or per request

  const svg = renderChartToSVGString(
    'liquidprogress',
    { value: 0.65 },
    { width: 400, height: 400 },
    { title: 'CPU' },
  );
  ```

  For the **client** path under `/core`, the same `installLiquidProgress()`
  call works from a client-only branch (`onMounted`, `useEffect`, …).
  The browser entry registers both liquid-progress and wordcloud. Load it
  from a client-only hook before creating either chart:

  ```ts
  await import('@bndynet/icharts');
  ```

- **`wordcloud` (browser-only):** the `@echarts-x/custom-word-cloud`
  package requires a real `window` at module-load and a real `<canvas>`
  with `addEventListener` at render-time — both fundamental browser
  dependencies that `renderChartToSVGString` cannot fake. There is
  intentionally no `installWordCloud()` helper. Render wordcloud only
  on the client, via `createChart('wordcloud', …)` from the main
  `@bndynet/icharts` entry (or from a client-only branch when using
  `/core`).

  If you genuinely need wordcloud as a server-rendered image, run
  the chart in a real browser (Playwright / Puppeteer) and screenshot
  it — there is no pure-Node path today.

---

## Chart Types

| Type   | `type` value | Variants |
|--------|-------------|----------|
| Line   | `line`   | `default`, `spark`, `race` |
| Bar    | `bar`    | `default`, `horizontal`, `spark`, `race` |
| Area   | `area`   | `default`, `spark` |
| Map    | `map`    | `default` |
| Pie    | `pie`    | `default`, `doughnut`, `half-doughnut`, `nightingale` |
| Gauge  | `gauge`  | `default`, `percentage` |
| Liquid Progress | `liquidprogress` | `default` |
| Sankey | `sankey` | `default`, `vertical` |
| Chord  | `chord`  | `default` |
| Radar  | `radar`  | `default`, `circle` |
| Network | `network` | `default`, `circular`, `manual` |
| Tree   | `tree`   | `default` (use `direction` for layout orientation) |
| Treemap | `treemap` | `default` |
| Heatmap | `heatmap` | `default` |
| Calendar Heatmap | `calendarheatmap` | `default` |
| Word Cloud | `wordcloud` | `default`, `diamond`, `poster` |

### Map resources (`type: 'map'`)

`map` charts require a pre-registered map resource. Register your GeoJSON (or SVG map) once with `registerMap`, then reference it via `options.mapName`:

```ts
import { registerMap, createChart } from '@bndynet/icharts';

// `chinaGeoJson` can come from your own local file or a remote fetch.
registerMap('china', chinaGeoJson);

createChart(el, 'map', [
  { name: '北京市', value: 92 },
  { name: '上海市', value: 88 },
  { name: '广东省', value: 97 },
  { name: '浙江省', value: 85 },
], {
  title: '中国区域评分',
  mapName: 'china',
  visualMap: { min: 60, max: 100 },
});
```

---

## Data Formats

Each chart type expects a specific data shape. Full schemas, field notes, and chart-specific options live in [`docs/`](./) (one file per family).

| Chart | Data type | Reference |
|-------|-----------|-----------|
| Line / Bar / Area | `XYData` (`LineData` / `BarData` / `AreaData`) | [./chart-xy.md](./chart-xy.md) |
| Map | `MapData` | [./chart-map.md](./chart-map.md) |
| Pie | `PieData` | [./chart-pie.md](./chart-pie.md) |
| Word Cloud | `WordCloudData` | [./chart-wordcloud.md](./chart-wordcloud.md) |
| Gauge | `GaugeData` | [./chart-gauge.md](./chart-gauge.md) |
| Liquid Progress | `LiquidProgressData` | [./chart-liquidprogress.md](./chart-liquidprogress.md) |
| Sankey | `SankeyData` | [./chart-sankey.md](./chart-sankey.md) |
| Chord | `ChordData` | [./chart-chord.md](./chart-chord.md) |
| Radar | `RadarData` | [./chart-radar.md](./chart-radar.md) |
| Network | `NetworkData` | [./chart-network.md](./chart-network.md) |
| Tree | `TreeData` | [./chart-tree.md](./chart-tree.md) |
| Treemap | `TreemapData` | [./chart-treemap.md](./chart-treemap.md) |
| Heatmap | `HeatmapData` | [./chart-heatmap.md](./chart-heatmap.md) |
| Calendar Heatmap | `CalendarHeatmapData` | [./chart-calendar-heatmap.md](./chart-calendar-heatmap.md) |

**Shared options** (theme, title, colors, tooltip, …): [./chart-options-common.md](./chart-options-common.md).

Runnable demos for every variant live in the [demo site](site/) (`npm start`).

---

## Options Reference

All options fields are optional. Each chart type extends the base `ChartOptions`; line / bar / area also share `XYChartOptions`.

| Chart type | Options interface | Extends | Reference |
|------------|-------------------|---------|-----------|
| `line` | `LineChartOptions` | `XYChartOptions` | [./chart-xy.md](./chart-xy.md) |
| `bar` | `BarChartOptions` | `XYChartOptions` | [./chart-xy.md](./chart-xy.md) |
| `area` | `AreaChartOptions` | `XYChartOptions` | [./chart-xy.md](./chart-xy.md) |
| `map` | `MapChartOptions` | `ChartOptions` | [./chart-map.md](./chart-map.md) |
| `pie` | `PieChartOptions` | `ChartOptions` | [./chart-pie.md](./chart-pie.md) |
| `gauge` | `GaugeChartOptions` | `ChartOptions` | [./chart-gauge.md](./chart-gauge.md) |
| `liquidprogress` | `LiquidProgressChartOptions` | `ChartOptions` | [./chart-liquidprogress.md](./chart-liquidprogress.md) |
| `sankey` | `SankeyChartOptions` | `ChartOptions` | [./chart-sankey.md](./chart-sankey.md) |
| `chord` | `ChordChartOptions` | `ChartOptions` | [./chart-chord.md](./chart-chord.md) |
| `radar` | `RadarChartOptions` | `ChartOptions` | [./chart-radar.md](./chart-radar.md) |
| `network` | `NetworkChartOptions` | `ChartOptions` | [./chart-network.md](./chart-network.md) |
| `tree` | `TreeChartOptions` | `ChartOptions` | [./chart-tree.md](./chart-tree.md) |
| `treemap` | `TreemapChartOptions` | `ChartOptions` | [./chart-treemap.md](./chart-treemap.md) |
| `heatmap` | `HeatmapChartOptions` | `ChartOptions` | [./chart-heatmap.md](./chart-heatmap.md) |
| `calendarheatmap` | `CalendarHeatmapChartOptions` | `ChartOptions` | [./chart-calendar-heatmap.md](./chart-calendar-heatmap.md) |
| `wordcloud` | `WordCloudChartOptions` | `ChartOptions` | [./chart-wordcloud.md](./chart-wordcloud.md) |

`createChart` accepts `AnyChartOptions` — a chart-specific literal type-checks without importing the subtype. For stricter validation, import the matching `XxxChartOptions` and annotate explicitly.

Cross-cutting fields (`theme`, `backgroundColor`, `title`, `padding`, `colors`, `colorMap`, `labelFontSize`, `animation`, `animationDuration`, `animationDurationUpdate`, `aria`, `tooltip`, `status`, `statusRenderer`, `echarts`): [./chart-options-common.md](./chart-options-common.md).

Internal design notes: [./COLORS.md](./COLORS.md) (color pipeline), [./LAYOUT.md](./LAYOUT.md) (title + legend layout).

---

## Theming

Two built-in themes: `light` (default) and `dark`.

### Custom Theme

```ts
import { registerTheme } from '@bndynet/icharts';

registerTheme({
  name: 'ocean',
  colorMode: 'dark',           // inherit unspecified tokens from 'dark'
  colors: {
    background:  '#0c1a2e',
    textPrimary: '#ccd6f6',
  },
  palette: ['#64ffda', '#00b4d8', '#48cae4'],
});

createChart(el, 'bar', data, { theme: 'ocean' });
```

Call `registerTheme` once at application start, before any charts are created.

Restore a persisted preference safely and build a picker from the registry:

```ts
import { hasTheme, isDarkTheme, listThemes, switchTheme } from '@bndynet/icharts';

// Unknown names are already a warned no-op — the check keeps it quiet.
if (hasTheme(saved)) switchTheme(saved);

// Built-ins first, then every theme you registered.
const options = listThemes().map((name) => ({ name, dark: isDarkTheme(name) }));
```

### Global Default Theme via `configure`

You can also set a library-level default theme through `configure`. When a chart does not specify `options.theme`, this configured theme will be used.

```ts
import { configure } from '@bndynet/icharts';

configure({
  theme: {
    name: 'ocean',
    colorMode: 'dark',
    colors: {
      background: '#0c1a2e',
      textPrimary: '#ccd6f6',
    },
    palette: ['#64ffda', '#00b4d8', '#48cae4'],
  },
});
```

`options.theme` still takes precedence over the global config for that specific chart.

### Per-chart theme precedence

A chart created with `options.theme` — or pinned later via `chart.setTheme(name)`
/ `chart.updateOptions({ theme })` — keeps that theme when the global theme
changes. `switchTheme()`, `configure({ theme })`, and
`syncThemeWithElementAttribute()` all skip pinned charts:

```ts
createChart(el, 'pie', revenue, { theme: 'ocean' });

switchTheme('dark');              // every OTHER chart goes dark; this one stays ocean
configure({ theme: darkConfig }); // same — the pinned chart is untouched

chart.getTheme();                 // the theme this chart actually uses

chart.clearTheme();               // stop pinning → follow global switches again
chart.updateOptions({ theme: undefined }); // same effect

switchTheme('dark', { force: true }); // escape hatch: override pinned charts too
```

### Global Status Messages

Customize the built-in status text without supplying a renderer or custom
elements. Per-chart `status.message` overrides the matching global message.

```ts
configure({
  statusMessages: {
    loading: '正在加载…',
    empty: '暂无数据',
    error: '加载失败，请稍后重试',
  },
});
```

Partial updates merge with existing messages. Pass `statusMessages: undefined`
to restore all built-in defaults.

### Global Default Status Renderer

Set a shared loading / empty / error presentation once with `configure`. Charts
use it by default, including `<i-chart>` while it is waiting for its first data
frame. A chart-level `statusRenderer` or matching named slot takes precedence
when a chart needs a different presentation. Updating or clearing the global
renderer also refreshes charts that are already mounted.

```ts
import { configure } from '@bndynet/icharts';

configure({
  statusRenderer: (status, layer) => {
    const content = document.createElement('section');
    content.className = `app-chart-state app-chart-state-${status.type}`;
    const icon = document.createElement('img');
    icon.alt = '';
    icon.src = `/assets/${status.type}.svg`;
    const message = document.createElement('span');
    message.textContent = status.message ?? 'Please wait…';
    content.append(icon, message);
    layer.append(content);
    return () => content.remove();
  },
});
```

Use `configure({ statusRenderer: undefined })` to return to the built-in
loading / empty / error UI. Each chart still controls its own runtime state via
`chart.setStatus(...)` or the `<i-chart>` `status` property.

### Consistent Colors Across Charts

When building dashboards with multiple charts, enable `consistentColors` so that the same name always gets the same color — regardless of which chart it appears in or how many series that chart has.

```ts
import { configure } from '@bndynet/icharts';

configure({ consistentColors: true });
```

With this enabled, if "Revenue" is palette color #1 in a line chart, it will also be #1 in a pie chart, a bar chart, or any other chart on the page.

**Pre-register specific name → color mappings (sticky pins):**

```ts
import { setColorMap } from '@bndynet/icharts';

// Apply to all themes
setColorMap({
  'Revenue':  '#ff6384',
  'Expenses': '#36a2eb',
  'Profit':   '#4bc0c0',
});

// Apply only to the dark theme
setColorMap({ 'Revenue': '#ff8fab' }, 'dark');
```

Pins set via `setColorMap` are **sticky**: they survive `switchTheme()` and
`resetColorMap()`, so a single call at app startup is enough. The auto-
assigned palette slots get wiped by SPA navigation, but your pinned colors
do not.

**Between-page state — usually automatic:**

`switchTheme(name)` now clears the target theme's auto-assigned color
slots as part of the switch, so most SPA pages do not need to call
`resetColorMap()` directly — mounting a page that calls
`switchTheme(currentTheme)` automatically restarts palette consumption
at index 0, while preserving any `setColorMap` pins.

```ts
import { resetColorMap } from '@bndynet/icharts';

// Use these only if a page doesn't call switchTheme on mount, or to wipe
// state mid-page without changing theme:
resetColorMap();          // every theme — auto entries cleared, pins kept
resetColorMap('dark');    // single theme — auto entries cleared, pins kept
```

Per-chart `colors` and `colorMap` options always take highest priority regardless of the global setting.

---

## Global API

| Function | Description |
|----------|-------------|
| `configure(opts)` | Set global options (e.g. `{ consistentColors: true }` or `{ theme: { name, colors, palette } }`) |
| `switchTheme(name, options?)` | Switch every chart that does not pin its own theme. `{ force: true }` overrides pinned charts too. |
| `syncThemeWithElementAttribute(attribute, options?)` | Watch a DOM element attribute (default `<html>`) and switch every unpinned chart whenever it changes |
| `syncThemeWithMediaQuery(query?, options?)` | Follow the OS color scheme (`prefers-color-scheme`) and switch every unpinned chart |
| `syncThemeWithPreference(options?)` | Combine an attribute and the OS preference with one precedence rule (attribute wins) |
| `onThemeChange(listener)` | Subscribe to active-theme changes; returns an unsubscribe function |
| `THEME_CHANGE_EVENT` | The DOM event name dispatched on `window` (`'icharts:themechange'`) |
| `registerTheme(config)` | Register a custom theme |
| `listThemes()` | Names of every registered theme (built-ins first) |
| `hasTheme(name)` | Whether a theme name is registered |
| `setColorMap(map, themeName?)` | Pre-register name → color mappings (all themes or one) |
| `resetColorMap(themeName?)` | Clear accumulated color assignments (all themes or one) |
| `getSeriesColor(name)` | Get the assigned color (with hover/active/disabled states) for a name |
| `getCurrentTheme()` | Get the active **application** theme object (set by `switchTheme` / `configure`) |
| `getTheme(name?)` | Get a theme definition (defaults to the active theme) |
| `getThemeMode(name?)` | Resolved `'light'` / `'dark'` mode of a theme |
| `isDarkTheme(name?)` | `true` when a theme's mode is dark |
| `getThemeColors(name?)` | Get a theme's UI color tokens (defaults to the active theme) |
| `registerAdapter(type, adapter)` | Register a custom chart type adapter (warns when shadowing a built-in type) |
| `getAdapter(type)` | Look up the registered adapter for a type (or `undefined`) |
| `hasAdapter(type)` | Whether an adapter is registered for `type` |
| `listAdapters()` | Type strings of every registered adapter (built-in + custom) |
| `unregisterAdapter(type)` | Remove a registered adapter; returns whether one existed |

### Reading the active theme (light / dark)

```ts
import { getThemeMode, isDarkTheme } from '@bndynet/icharts';

isDarkTheme();                  // active theme
getThemeMode('dark');           // any registered theme, no switching
isDarkTheme(options.theme);     // the theme this chart is painting with
```

`getTheme(name?)` returns the theme definition, `getThemeMode(name?)` and
`isDarkTheme(name?)` resolve its mode. With no argument they read the active
theme; with a name they answer for that theme without switching to it.
Registered themes always have a mode — a custom theme defaults to `'light'`
when `colorMode` is omitted. `ChartTheme`, `ChartThemeColors` and `ColorMode`
are exported for typing.

`getCurrentTheme()` / `getThemeColors()` describe the **application** theme —
the one selected by `switchTheme()`, `configure({ theme })`, or
`syncThemeWithElementAttribute()`. Rendering never changes it: a chart with
`options.theme: 'ocean'` paints with ocean without affecting
`getCurrentTheme()`, the default theme of charts created afterwards, or a
subsequent server-side render.

That also means an adapter should ask for the theme it is actually painting
with instead of the active one:

```ts
import { getThemeColors } from '@bndynet/icharts';

const tokens = getThemeColors(options.theme); // undefined → active theme
```

Custom themes default to `colorMode: 'light'` when omitted; declare it
explicitly for dark themes so the stored theme reports the right mode:

```ts
registerTheme({ name: 'ocean', colorMode: 'dark', colors: { ... } });
```

Unregistered theme names never mix two themes: `switchTheme('typo')` is a
no-op, while a per-chart `theme: 'typo'` renders with the **active** theme —
both log a one-time console warning pointing at `registerTheme`.

### Auto-sync theme from the OS preference

When the app should follow the system color scheme instead of (or in addition
to) a DOM attribute, call `syncThemeWithMediaQuery` once at app start. It
watches `(prefers-color-scheme: dark)` — matching switches to `dark`, the
rest to `light`:

```ts
import { syncThemeWithMediaQuery } from '@bndynet/icharts';

const stop = syncThemeWithMediaQuery();

// Custom themes:
const stopCustom = syncThemeWithMediaQuery('(prefers-color-scheme: dark)', {
  resolve: (isDark) => (isDark ? 'ocean-dark' : 'ocean-light'),
});

// On unmount:
stop();
```

Notes:

- The current preference is applied **immediately** on start.
- The listener fires on every OS / browser color-scheme change; `resolve`
  returning `undefined` keeps the current theme.
- Charts that pin their own theme (`options.theme` / `chart.setTheme()`) are
  left untouched — same precedence as `switchTheme()`.
- Browser-only: without `window.matchMedia` (SSR, older environments) it
  returns a no-op stop handle instead of throwing.

### Auto-sync theme from a DOM attribute

When your site drives its theme through an attribute on a DOM element (the
common `html[data-theme="dark"]` pattern, or a `class="dark"` toggle), call
`syncThemeWithElementAttribute` once at app start — the library keeps every
unpinned chart in sync as the attribute changes:

```ts
import { syncThemeWithElementAttribute } from '@bndynet/icharts';

const stop = syncThemeWithElementAttribute('data-theme');

// Attribute value is not a theme name? Map it:
const stop2 = syncThemeWithElementAttribute('data-color-mode', {
  resolve: (value) => (value === 'dark' ? 'dark' : 'light'),
});

// Watch <body> instead of <html>:
const stop3 = syncThemeWithElementAttribute('class', {
  target: document.body,
  resolve: (value) => (value?.includes('dark') ? 'dark' : 'light'),
});

// On unmount, disconnect the observer:
stop();
```

Notes:

- The current attribute value is applied **immediately** on start, so charts
  created earlier (and the first paint) already match the document state.
- The switch only fires when the resolved name differs from the active theme.
- The resolved name must be a registered theme (`light` / `dark` built-in, or
  one added via `registerTheme`).
- Browser-only: in SSR / non-DOM environments it returns a no-op stop handle
  instead of throwing, so it is safe to call from client entry code.

### Combining the attribute and the OS preference

If the app has a site-level toggle **and** should follow the OS as a fallback,
call one helper instead of both — running `syncThemeWithElementAttribute` and
`syncThemeWithMediaQuery` together would let them overwrite each other.
`syncThemeWithPreference()` applies a single rule: **the attribute wins
whenever it maps to a theme; otherwise the media query decides.**

```ts
import { syncThemeWithPreference } from '@bndynet/icharts';

const stop = syncThemeWithPreference(); // data-theme + prefers-color-scheme

// Custom mapping:
const stop2 = syncThemeWithPreference({
  attribute: 'data-mode',
  resolveAttribute: (value) =>
    value === 'day' ? 'light' : value === 'night' ? 'dark' : undefined,
  resolveMedia: (isDark) => (isDark ? 'dark' : 'light'),
});
```

- Defaults: attribute `data-theme` on `<html>`, query
  `(prefers-color-scheme: dark)`.
- `null`, `'auto'` and `'system'` attribute values defer to the media query.
- Applies the current combination **immediately**, then on attribute changes
  and media `change` events; `stop()` tears down both watchers.
- Unknown names resolve through the normal theme fallback (warned once), and
  pinned per-chart themes are still left untouched.

### Theme change notifications

React to an active-theme change with the callback API, or with the DOM event
when the listener is not part of the icharts consumer (e.g. a stylesheet
manager). `switchTheme()`, `configure({ theme })` and both auto-sync helpers
notify. Per-chart `setTheme()` and `updateOptions({ theme })` affect only that chart.

```ts
import { onThemeChange, THEME_CHANGE_EVENT } from '@bndynet/icharts';

const off = onThemeChange(({ name, previous, colorMode }) => {
  document.documentElement.dataset.theme = name;
});

// Or, for non-icharts code:
window.addEventListener(THEME_CHANGE_EVENT, (event) => {
  event.detail; // { name, previous, colorMode }
});

off(); // unsubscribe
```

- Fires only when the active theme **name** changes — re-switching the same
  theme, or re-registering a theme's tokens under the same name, does not fire.
- Unknown theme names are a no-op (no event).
- Fires after the switch, once every unpinned chart has been repainted.
- A throwing listener is isolated and cannot abort `switchTheme()`.
- SSR-safe: the callback works, the DOM event is skipped without `window`.
- `WindowEventMap` is augmented, so `addEventListener('icharts:themechange',
  …)` types `event.detail` as `ThemeChangeDetail`.

---

## Instance API

`createChart()` returns an instance with these methods:

| Method | Description |
|--------|-------------|
| `setData(data, { options }?)` | Replace the data with a complete snapshot. |
| `appendData(batch, { maxPoints, options }?)` | Append new observations to line, area, and non-race bar charts. |
| `patchData(data, { options }?)` | Update a gauge or liquid-progress reading and retain omitted fields. |
| `updateOptions(options)` | Apply a shallow patch to the current chart options. |
| `setStatus(status)` | Show a loading, empty, error, or ready state without replacing chart data |
| `setTheme(name)` | Pin this chart to a registered theme (survives global theme switches) |
| `getTheme()` | The theme this chart is currently rendering with |
| `clearTheme()` | Stop pinning a per-chart theme and follow global switches again |
| `resize()` | Trigger resize (e.g. after container size change) |
| `dispose()` | Destroy the chart and free memory. Called automatically when the container leaves the DOM (idempotent — safe to call again). |
| `getEChartsInstance()` | Access the underlying ECharts instance |
| `highlight(target)` | Put data into the highlight (emphasis) state. `target` is a name string (shorthand for `{ name }`, matches across all series) or `{ name?, seriesName?, seriesIndex?, dataIndex? }`. Pair with `unhighlight` — see [Cross-chart linkage](#cross-chart-linkage). |
| `unhighlight(target?)` | Clear a highlight (the counterpart to `highlight`; wraps ECharts' `downplay`). Call with no argument to clear every highlight on the chart. |

### Dynamic updates

Pass data as the first argument. In the optional second argument, place chart options under `options` to apply them in the same render as the data change. For `appendData()`, `maxPoints` sits alongside `options` and caps the retained points for that call. The example below keeps up to 600 points and displays the most recent 60 seconds. [Appending XY data](./chart-xy.md#appending-xy-data) covers batch alignment.

```ts
raceChart.setData(nextFrame, { options: { title: 'Next year' } });

const now = Date.now();
telemetryChart.appendData(nextBatch, {
  maxPoints: 600,
  options: { xAxis: { type: 'time', dateFormat: 'mm:ss', min: now - 60_000, max: now } },
});

// Update the reading and chart title together, keeping the existing max and label.
gaugeChart.patchData({ value: 72 }, {
  options: { title: 'Live CPU utilization' },
});

gaugeChart.updateOptions({ title: 'CPU utilization' });
```

`<i-chart>.data` sets a complete snapshot. For imperative updates on the component, use the instance returned by `getChartInstance()` after it mounts.

### Legend selection

Charts with a legend accept `legend.selection` for independent background
highlights. Enabling it replaces native legend click behavior: clicking a label
changes its background but leaves every series and slice visible. Its `mode`
defaults to `'multiple'`; set `'single'` to highlight at most one entry.
Names are original legend names, regardless of `formatLabel`:

```ts
import type { LegendSelectionChangeEvent } from '@bndynet/icharts';

const onLegendChange = ({ selected }: LegendSelectionChangeEvent) => console.log(selected);
const chart = createChart(el, 'line', data, {
  legend: {
    selection: {
      selected: ['Revenue'],
      onChange: onLegendChange,
    },
  },
});

// Click another name, then update data: background highlights are retained.
chart.setData(nextData);

// Explicitly passing selected replaces the current highlights.
chart.updateOptions({ legend: { selection: { selected: ['Revenue'], onChange: onLegendChange } } });

// Single mode is also available.
chart.updateOptions({ legend: { selection: { mode: 'single', onChange: onLegendChange } } });
```

Highlights survive data updates, theme switches, and resize. New names start
unhighlighted; removed names are forgotten. Clicking an active item clears it,
including in single mode. Without `legend.selection`, the native ECharts legend
remains in use. The **Custom Legend** demo has interactive line and pie examples.
The custom highlight view is an HTML overlay, so ECharts canvas/SVG exports and
server-rendered SVGs do not include its background highlights.

---

## Events

Listen for clicks and hovers with typed `options.events` handlers — no need to
reach into the raw ECharts instance. Each handler receives a normalized
`ChartEventContext` whose `data` reuses the **same item/edge shape** that
`tooltip.customHtml` gets:

```ts
createChart(el, 'pie', data, {
  events: {
    onClick: (ctx) => {
      // ctx.type === 'click'
      if (ctx.data?.kind === 'item') {
        console.log('clicked slice', ctx.data.name, ctx.data.value, ctx.data.color);
      }
    },
    onMouseOver: (ctx) => {
      /* ctx.data?.kind: 'item' (slice / node / word) | 'edge' (link) | undefined */
    },
  },
});
```

`ChartEventContext`:

```ts
interface ChartEventContext {
  type: 'click' | 'dblclick' | 'mouseover' | 'mouseout';
  data?: TooltipContextItem | TooltipContextEdge; // narrow with data.kind
  componentType?: string; // 'series' | 'markPoint' | 'title' | …
  seriesType?: string;    // 'line' | 'pie' | 'sankey' | …
  seriesIndex?: number;
  raw: unknown;           // raw ECharts params — escape hatch
}
```

- A click on a pie slice / sankey node / word-cloud word → `data.kind === 'item'`;
  on a sankey / chord / network link → `data.kind === 'edge'`. There is no
  `'axis'` event kind (ECharts clicks always hit a single data item).
- `data` is `undefined` when the hit wasn't on a series item (legend, title,
  empty canvas) — fall back to `componentType` / `raw`.
- Handlers stay in sync across `updateOptions({ events })` (no stacked listeners) and
  are detached on `dispose()`. A throwing handler is swallowed so it can't
  break ECharts' event dispatch.
- For events not covered (`legendselectchanged`, `datazoom`, …) use
  `getEChartsInstance().on(...)` directly.

### Cross-chart linkage

Combine the hover handlers with the instance's `highlight()` / `unhighlight()`
methods to link charts that share names — hovering one chart emphasizes the
matching data everywhere:

```ts
const charts = [revenueLine, revenuePie, revenueRadar];

const link = {
  onMouseOver: (ctx) => {
    if (ctx.data?.kind !== 'item') return;
    for (const c of charts) c.highlight(ctx.data.name); // string → { name }
  },
  onMouseOut: () => {
    for (const c of charts) c.unhighlight(); // no target → clear all
  },
};

createChart(lineEl, 'line', data, { events: link });
createChart(pieEl, 'pie', data, { events: link });
createChart(radarEl, 'radar', data, { events: link });
```

- `highlight(name)` matches every same-named item across all series; pass
  `{ seriesIndex, dataIndex }` for finer targeting.
- `unhighlight()` is the counterpart to `highlight` (it wraps ECharts'
  `downplay` action) — always pair hover-in `highlight` with hover-out
  `unhighlight`, otherwise the emphasis state lingers.
- Both are no-ops after `dispose()`.

> **Make the highlight pop.** By itself `highlight()` only emphasizes the
> target, which is subtle on a busy multi-series chart. Set
> `emphasis: { blurOthers: true }` (a base `ChartOptions` field) to additionally
> **fade every other item** so the focused one clearly stands out. It applies
> to real hover and `highlight()` alike, and is honored by line / area / bar /
> pie / radar (graph charts already blur via adjacency). Tune the fade with
> `emphasis.blurOpacity` (0–1, default `0.12`).
>
> ```ts
> createChart(el, 'line', data, {
>   emphasis: { blurOthers: true },        // fade the other lines on hover/highlight
>   events: { onMouseOver: (ctx) => { /* … */ } },
> });
> ```

---

## Type-safe by chart type

`createChart` infers `data` and `options` from the `type` argument, so a
mismatch is a **compile-time** error (not a runtime throw) and editors offer
accurate completions for the chart you picked:

```ts
// ✅ data is narrowed to PieData, options to PieChartOptions
createChart(el, 'pie', [{ name: 'A', value: 1 }], { variant: 'doughnut' });

// ❌ compile error — XYData is not assignable to PieData
createChart(el, 'pie', { categories: [], series: [] });
```

Passing a dynamic `string` type still works and falls back to the broad
`ChartData` / `AnyChartOptions` unions. The same inference applies to
the instance's data and options methods.

---

## Extensibility

Custom chart types can be registered via `registerAdapter`. Each adapter implements a `validate` guard and a `resolve` function that returns a full ECharts option object.

```ts
import { registerAdapter, createChart, type ChartAdapter } from '@bndynet/icharts';

interface ScatterPoint { x: number; y: number }

const scatterAdapter: ChartAdapter = {
  validate(data) {
    return Array.isArray(data) && data.every((d) => 'x' in d && 'y' in d);
  },
  resolve(data) {
    const points = data as ScatterPoint[];
    return {
      option: {
        xAxis: { type: 'value' },
        yAxis: { type: 'value' },
        series: [{ type: 'scatter', data: points.map((d) => [d.x, d.y]) }],
      },
    };
  },
};

registerAdapter('scatter', scatterAdapter);

createChart(el, 'scatter', [{ x: 1, y: 2 }, { x: 3, y: 5 }]);
```

### Making a custom type first-class (no `as` casts)

Fold your type into `ChartTypeRegistry` via declaration merging and the
custom `type` gets the same inference as a built-in — `createChart('scatter', …)`
will type-check `data` as your shape with full editor completions:

```ts
declare module '@bndynet/icharts' {
  interface ChartTypeRegistry {
    scatter: { data: ScatterPoint[]; options: ChartOptions };
  }
}

// data is now inferred as ScatterPoint[] — no cast in the adapter or call site
createChart(el, 'scatter', [{ x: 1, y: 2 }]);
```

### Adapter capabilities

The object returned by `resolve` and the adapter itself support a few optional hooks:

| Field | On | Purpose |
|-------|----|---------|
| `onInit(instance)` | resolve result | Runs after the first `setOption` — attach event listeners, read canvas dimensions, etc. |
| `notMerge` | resolve result | Forwarded to ECharts `setOption(option, notMerge)`. Default `true` (full replace); set `false` to let ECharts animate transitions across successive data updates. |
| `mergeData(prev, next)` | adapter | Fold `patchData(data)` into the previous frame. The engine only calls it when both frames pass `validate`. |
| `appendData(prev, batch, maxPoints, options)` | adapter | Build the next frame for `chart.appendData()`. Receives the effective chart options and the requested point limit. |
| `clearOnThemeChange` | adapter | When `true`, the engine clears the instance before repainting on `setTheme()` — needed by custom-series renderers (e.g. wordcloud) that leave stale marks during diff/merge. |

**`onInit` cleanup.** If `onInit` wires a `ResizeObserver`, event listener, or
timer, return a teardown function. The engine runs it before the next render's
`onInit` and once more on `dispose()` — so you never leak observers and never
have to poll `isDisposed()`:

```ts
const adapter: ChartAdapter = {
  validate: (d) => Array.isArray(d),
  resolve: (data) => ({
    option: buildOption(data),
    onInit: (chart) => {
      const ro = new ResizeObserver(() => chart.resize());
      ro.observe(chart.getDom());
      return () => ro.disconnect(); // engine calls this on re-render + dispose
    },
  }),
};
```

### Registry introspection

`getAdapter(type)` / `hasAdapter(type)` / `listAdapters()` / `unregisterAdapter(type)`
let you inspect and manage the registry — branch before calling `createChart`,
build a type picker, or swap an adapter during hot-reload. Re-registering a
**built-in** type logs a `console.warn` (the override still applies); use a
distinct type string for custom charts to avoid the warning.

> For the full runtime model — the `_apply` render loop, the `onInit` teardown
> lifecycle, the engine-vs-adapter boundary, and how to add per-type behavior
> without touching the engine — see the design guide in
> [`docs/LIFECYCLE.md`](./LIFECYCLE.md).

---

## Development

```bash
npm install
npm run dev        # Watch mode
npm run build      # Build all formats
npm run typecheck  # Type check
```

## Verify the npm package

From the source checkout, run `npm run verify:package` after installing
dependencies. It builds the library, runs `npm pack`, and installs the actual
tarball into a temporary consumer using the local dependency versions. The
checks exercise the ESM and CommonJS entries, SSR, and the standalone browser
script. The ESM and CommonJS builds include source maps for debugging. The
standalone `index.global.js` bundle ships without a source map.

## License

MIT
