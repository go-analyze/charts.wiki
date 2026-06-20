This guide details how to update between `go-analyze/charts` versions. To upgrade, follow the steps for each version sequentially, starting from your current version. Older versions are at the bottom.

## `v0.5.X` → `v0.6.X` PLANNED CHANGES:

These are API changes expected in v0.6.0 (still in-progress). If any of these are an issue, or you have an opinion on them, please open an [Issue](https://github.com/go-analyze/charts/issues) to discuss.

v0.6 removes the fields and functions that were deprecated during the v0.5 release cycle, and reworks bar charts, symbols, and label formatting. The tables below summarize each removal and its replacement, with details following.

**Quick Reference:**

| Removed | Replacement |
|---|---|
| `*ChartOption.Font` | Set the font on individual elements (`Label.FontStyle.Font`, `Title.FontStyle.Font`, etc.) or use `SetDefaultFont()` |
| `FontOptionFunc()` | Set the font on individual elements or use `SetDefaultFont()` |
| `XAxisOption.FontStyle` | `XAxisOption.LabelFontStyle` |
| `YAxisOption.FontStyle` | `YAxisOption.LabelFontStyle` |
| `YAxisOption.Formatter` | `YAxisOption.ValueFormatter` (function, no `{value}` placeholder) |
| `XAxisOption.DataStartIndex` | Slice labels and series data together (e.g. `allLabels[2:]`, `data[2:]`) |
| `HorizontalBarChartOption` | `BarChartOption` with `Horizontal: true` |
| `NewHorizontalBarChartOptionWithData` | `NewBarChartOptionWithData` (set `Horizontal: true`) |
| `Painter.HorizontalBarChart` | `Painter.BarChart` (with `Horizontal: true`) |
| `HorizontalBarSeries` / `HorizontalBarSeriesList` | `BarSeries` / `BarSeriesList` |
| `NewSeriesListHorizontalBar` | `NewSeriesListBar` (or `NewSeriesListGeneric(..., ChartTypeHorizontalBar)`) |
| `BarChartOption.XAxis` | `BarChartOption.CategoryAxis` |
| `BarChartOption.YAxis` | `BarChartOption.ValueAxis` |
| `BarChartOption.BarWidth` | `BarChartOption.BarSize` (now a 0.0–1.0 slot ratio) |
| `ChartOption.BarWidth` / `ChartOption.BarHeight` | `ChartOption.BarSize` (now a 0.0–1.0 slot ratio) |
| `painter.Pin` | `painter.MarkPin` (pass `0` for rotation) |
| `SeriesLabel.FormatTemplate` | `SeriesLabel.LabelFormatter` or `SeriesLabel.ValueFormatter` |
| `PieChartOption.ValueFormatter` / `FunnelChartOption.ValueFormatter` | `SeriesList[*].Label.ValueFormatter` |
| `SeriesTrendTypeAverage` | `SeriesTrendTypeSMA` (string `"average"` → `"sma"`) |
| `SeriesTrendLine.Window` | `SeriesTrendLine.Period` |
| `Symbol` (string shape type) | `SymbolShape` (shape) / `Symbol{Shape, Size}` (data-point config) |
| `ScatterChartOption.SymbolSize` | `Symbol.Size` |
| `Default` constants in `chartdraw` | Removed (were marked deprecated) |

**Fonts:**
* The `Font` field has been removed from all chart option structs (`BarChartOption`, `ChartOption`, `FunnelChartOption`, `HeatMapOption`, `HorizontalBarChartOption`, `LineChartOption`, `PieChartOption`, `RadarChartOption`, `ScatterChartOption`), along with the `FontOptionFunc()` modifier. Set the font on the specific elements that need it instead — e.g. `Series.Label.FontStyle.Font`, `Title.FontStyle.Font`, `Legend.FontStyle.Font`, `XAxis.LabelFontStyle.Font`, `YAxis[i].LabelFontStyle.Font` — or use `SetDefaultFont(font)` to change the global default.
* `XAxisOption.FontStyle` and `YAxisOption.FontStyle` removed in favor of `LabelFontStyle`.

**Axis & Label Formatting:**
* `YAxisOption.Formatter` (a `{value}`-style string) removed in favor of the `ValueFormatter func(float64) string` function. The `{value}` placeholder is no longer supported; format the float directly.
* `SeriesLabel.FormatTemplate` (with `{b}`/`{c}`/`{d}` placeholders) removed. Use `ValueFormatter` for simple number formatting, or `LabelFormatter func(index int, name string, value float64) (string, *LabelStyle)` for full control (`name` replaces `{b}`, `value` replaces `{c}`).
* `PieChartOption.ValueFormatter` and `FunnelChartOption.ValueFormatter` removed. Set the formatter on each series label instead (`opt.SeriesList[i].Label.ValueFormatter = ...`).
* `XAxisOption.DataStartIndex` removed. It only suppressed leading axis labels/ticks, not series data. Slice your labels and series data together (`allLabels[2:]`, `data[2:]`), or set the unwanted leading labels to empty strings to suppress them without shifting data.

**Bar Charts (unified horizontal/vertical):**
* `HorizontalBarChartOption`, `NewHorizontalBarChartOptionWithData`, and `Painter.HorizontalBarChart` removed. Horizontal bars now use `BarChartOption` with `Horizontal: true` and render through `Painter.BarChart`, so they gain `MarkPoint`, `RoundedBarCaps`, and right-side axis support.
* `HorizontalBarSeries`, `HorizontalBarSeriesList`, and `NewSeriesListHorizontalBar` removed. `BarSeries`/`BarSeriesList` cover both orientations; orientation is the chart-level `BarChartOption.Horizontal` flag. Use `NewSeriesListBar` (or `NewSeriesListGeneric(values, ChartTypeHorizontalBar)` for the generic API).
* `BarChartOption.XAxis` → `CategoryAxis` and `BarChartOption.YAxis` → `ValueAxis`. `CategoryAxisOption` is a type alias for `XAxisOption` and `ValueAxisOption` for `YAxisOption`, so existing values transfer directly. These describe the semantic role of the axis; the `Horizontal` flag decides where each renders.
* The generic `ChartOption` API still uses the unchanged `ChartTypeHorizontalBar` constant, which dispatches to the unified renderer.

**Bar Sizing (now slot ratios):**
* `BarChartOption.BarWidth`, `ChartOption.BarWidth`, and `ChartOption.BarHeight` removed in favor of `BarSize`, which serves both orientations. `BarSize` is now a `float64` ratio of the category slot (0.0–1.0) rather than absolute pixels, so bars scale with chart size (consistent with candlestick `CandleWidth`). `0` keeps the auto-sized default.
* `BarMargin` stays `*float64` but is now a slot ratio (0.0–1.0) rather than pixels; `nil` is the auto default, `0` removes the gap.
* To reproduce an exact pixel size, divide by the rendered slot width: a 20px bar in a 100px slot with two series is `20 / (100/2) = 0.4`.

**Symbols (now shape + size):**
* `Symbol` is now a struct combining shape and size. The former `type Symbol string` (shape only) is renamed `SymbolShape`, and the constants (`SymbolNone`, `SymbolCircle`, `SymbolDot`, `SymbolSquare`, `SymbolDiamond`) are now typed `SymbolShape`. Set shape via `opt.Symbol.Shape = charts.SymbolCircle`, or both at once with `opt.Symbol = charts.Symbol{Shape: charts.SymbolCircle, Size: 4}`.
* `ScatterChartOption.SymbolSize` removed; set the size through `Symbol.Size` instead (now also supports per-series sizing and a line-chart size override). `Symbol.Size` is the dot radius in pixels; `0` selects a chart-type default.
* `LegendOption.Symbol` is now a `SymbolShape` (the legend renders at a fixed size). `SeriesMarkPoint.SymbolSize` is unchanged.

**Other:**
* `SeriesTrendTypeAverage` and `SeriesTrendLine.Window` removed. Use `SeriesTrendTypeSMA` (string `"sma"`, no longer `"average"`) with the `Period` field.
* `painter.Pin` removed. Use `painter.MarkPin` and pass `0` for the new `rotationRadians` argument for byte-identical, downward-pointing output.
* `Default` constants in the `chartdraw` package that were marked for deprecation have been removed.

## `v0.4.X` → `v0.5.X`

* Minimum Go version is now `1.18` to support generics.
* Chart-specific `SeriesList` types have been introduced ([PR #45](https://github.com/go-analyze/charts/pull/45)) to provide a clearer API and better documentation for each chart's capabilities. While this is a significant change, most users leveraging helper functions like `NewSeriesListLine` will see minimal impact. The most common change is the renaming of the `Data` field to `Values` (or `Value` for `Pie` and `Funnel` charts). If you construct series manually, the types now map as follows:
  - `ChartOption` - `GenericSeriesList`
  - `LineChartOption` - `LineSeriesList`
  - `BarChartOption` - `BarSeriesList`
  - `HorizontalBarChartOption` - `HorizontalBarSeriesList`
  - `FunnelChartOption` - `FunnelSeriesList`
  - `PieChartOption` - `PieSeriesList`
  - `RadarChartOption` - `RadarSeriesList`

**Removed Deprecated APIs:**
- `LineChartOption.SymbolShow` replaced with `LineChartOption.Symbol` (now accepting multiple symbol types)
- `XAxisOption.TextRotation` replaced with `XAxisOption.LabelRotation`
- `YAxisOption.AxisColor` has been removed, now configurable through the Theme using `WithYAxisColor` or `WithYAxisSeriesColor` (if you want the axis and text to match a specific series color)
- `LegendOption.Icon` replaced with `LegendOption.Symbol` (now accepting more symbols)
- `LegendOption.Data` replaced with `LegendOption.SeriesNames`
- `XAxisOption.Data` replaced with `XAxisOption.Labels`
- `YAxisOption.Data` replaced with `YAxisOption.Labels`
- `XAxisDataOptionFunc` replaced with `XAxisLabelsOptionFunc`
- `YAxisDataOptionFunc` replaced with `YAxisLabelsOptionFunc`
- `Series.Label.Formatter` replaced with `Series.Label.FormatTemplate`
- `Series.Label.Position` replaced with `SeriesLabelPosition` on the chart Options struct (only bar and horizontal bar use this field)
- `SeriesList.GetMinMax` removed, use the better `Series.Summary()` function.
- `Painter.MarkLine` replaced with `Painter.HorizontalMarkLine`
- `drawing.ColorFromRGB` replaced with `charts.ColorFromRGBA` (supporting both formats now)
- `drawing` package had several functions expected to be unused externally that were removed

**Other API Changes:**
- Helper functions `True()`, `False()`, `BoolPointer(bool)`, and `FloatPointer(float64)` have been replaced by `charts.Ptr`.
- `LineChartOption.FillArea` is now a `*bool`, set with `charts.Ptr(true)`.
- `HorizontalBarChart.YAxis` is now a single struct instead of a slice, as only one y-axis is supported (see [PR #40](https://github.com/go-analyze/charts/pull/40)).

## `v0.3.X` → `v0.4.X`

**Config Changes:**
* `LegendOptions.Vertical` is now a `*bool` instead of a `bool` for consistency and to allow for more flexible defaults.
* `LineChartOption.StrokeWidth` renamed to `LineStrokeWidth` for consistency.
* Removed `OutputFormatOptionFunc`. Use `SVGOutputOptionFunc()` or `PNGOutputOptionFunc()` instead.
* `WidthOptionFunc` and `HeightOptionFunc` were replaced with `DimensionsOptionFunc`. Similarly, `SetDefaultWidth` and `SetDefaultHeight` were replaced with `SetDefaultChartDimensions`.

**Series Changes:**
* `SeriesList` construction is now more consistent, using type-specific functions (`NewSeriesList<Type>`). This removes `NewSeriesListDataFromValues` and `NewSeriesFromValues` from the public API. Instead of passing a chart type, call the specific function for that type. For easier option struct construction, consider using helpers like `New<Type>ChartOptionWithData`.
* The `SeriesData` struct has been removed. `Series` values are now referenced directly via a `float64` slice.

**Painter Changes:**
* All `New<Type>Painter` functions are now private except for `NewPainter`, as they are intended for internal use.
* `NewPainter` no longer returns an error (error case is impossible).
* The `Renderer` type and its `New` constructor functions are now private. To render a chart, invoke the method directly on a `Painter` instance:
   - `NewBarChart` → `Painter.BarChart`
   - `NewHorizontalBarChart` → `Painter.HorizontalBarChart`
   - `NewFunnelChart` → `Painter.FunnelChart`
   - `NewLineChart` → `Painter.LineChart`
   - `NewPieChart` → `Painter.PieChart`
   - `NewRadarChart` → `Painter.RadarChart`
   - `NewTableChart` → `Painter.TableChart`
* The `Painter` API has been streamlined to focus on post-render modifications (e.g., drawing arrows, text, shapes). `ArrowTop` and `ArrowBottom` were renamed to `ArrowUp` and `ArrowDown`. `Painter` methods no longer return a `Painter` instance unless the action applies only to the returned instance.
* `Painter` styling (fill color, stroke width, etc.) is no longer stateful. Style attributes are now passed as arguments to the relevant functions.

Many public functions and structs were made private in [PR #27](https://github.com/go-analyze/charts/pull/27). If you relied on any of this functionality, please open an [issue](https://github.com/go-analyze/charts/issues).

## `v0.2.X` → `v0.3.X`

* Removed `NewLegendOption`, `NewXAxisOption`, and `NewYAxisOptions`. Instantiate these configuration structs directly.
* The `Orient` string configuration was replaced with a `Vertical` boolean.
* Legend and Title `Top` and `Left` configurations were moved into the `Offset` field (which takes an `OffsetStr` struct).
* Where `PositionLeft`, `PositionCenter`, or `Right` were used, you can now use `OffsetLeft`, `OffsetCenter`, or `OffsetRight` to set the `Offset` field.

## `v0.1.X` → `v0.2.X`

* `Font`, `FontSize`, and `FontColor` configurations have been moved into a `FontStyle` struct.

## `v0.0.X` → `v0.1.X`

### General Changes

* `Type` was renamed to `OutputFormat` to better describe the rendered chart format.
* Heavier theme use - color specifications that were already possible to derive from the theme have been removed, instead the theme centralizes the styling.
* `TrueFlag()` and `FalseFlag()` were renamed to `True()` and `False()`.
* `NewFloatPoint(float64)` was renamed to `FloatPointer`.
* Fields named `*Options` or `*Option` have dropped that suffix. E.g., `YAxisOptions` → `YAxis`.
    
### Axis-Specific Changes
    
* `FirstAxis` was renamed to `DataStartIndex`.
* `StrokeColor` and `SplitLineColor` were removed in favor of theme-based colors. Use `WithAxisColor(Color)` to customize the axis color in a theme.
* The y-axis `Color` field was renamed to `AxisColor`. Modifying the theme with `WithAxisColor(Color)` is the preferred approach.
    
### Chart-Specific Changes
    
* Line chart `Opacity` was renamed to `FillOpacity`.
* For Grid and Table charts, `Column` and `Row` were pluralized to `Columns` and `Rows`.
* For Table charts, `Padding` was renamed to `CellPadding`.

### Theme and Font Changes
    
* The theme implementation is now color-only, making the `ColorPalette` immutable. Fonts and font sizes must be configured separately from the theme.
* Theme `ColorPalette` and `Font` are now set directly instead of by name.
* `FontFamily` has been removed (except for ECharts JSON imports). Set the font directly using `GetFont(Family)`.
