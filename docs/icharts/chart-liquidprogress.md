# Liquid Progress

## Data format (`LiquidProgressData`)

```ts
{ value: 72, max: 100, label: 'Storage' }
```

`LiquidProgressData` matches gauge's single-metric shape.
`chart.patchData({ value })` updates the reading and
keeps `max` and `label` from the previous frame. Include either key in
the patch to override it.

## Options (`LiquidProgressChartOptions`)

### `LiquidProgressChartOptions` (extends `ChartOptions`)

```ts
{
  variant?: 'default';
  radius?: string | number;           // default: '70%'
  waveCount?: number;                 // default: 3
  borderWidth?: number;               // default: 2
}
```
