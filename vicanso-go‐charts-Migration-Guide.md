This guide explains how to migrate from the archived [`vicanso/go-charts`](https://github.com/vicanso/go-charts) to the latest `go-analyze/charts`. Once migrated, subsequent version-to-version updates are documented in the [`go-analyze/charts` Version Migration Guide](https://github.com/go-analyze/charts/wiki/Version-Migration-Guide).

## Fork Overview

We forked `vicanso/go-charts` to enhance the flexibility and readability of the charts for a wider range of data sets. Initially, we focused on improving [x-axis rendering](https://github.com/go-analyze/charts/pull/3). Since then, we have expanded unit test coverage, which has helped us find and fix numerous bugs, especially for unusual datasets.

We are committed to exploring new use cases and making rendering beautiful graphs in Go easy and intuitive.

---

## Updating Your Code to Use `go-analyze/charts`

Below are the key changes for migrating your code. They are grouped by configuration area to help you find where your code needs changes. If you need deeper technical details, check the corresponding pull request (PR) or open an issue if you’re still unsure.

### Quick Reference: Renamed Fields and Functions

| **Old Name**                          | **New Name**                                     | **Notes**                                                              |
|---------------------------------------|--------------------------------------------------|------------------------------------------------------------------------|
| `Type` (in ChartOption)               | `OutputFormat`                                   | Output format for charts (e.g. `"png"`, `"svg"`)                       |
| `SVGTypeOption()`                     | `SVGOutputOptionFunc()`                          | Renamed for consistency                                                |
| `PNGTypeOption()`                     | `PNGOutputOptionFunc()`                          | Renamed for consistency                                                |
| `TypeOptionFunc`                      | `SVGOutputOptionFunc()`, `PNGOutputOptionFunc()` | Removed in favor of specific types                                     |
| `TrueFlag()`, `FalseFlag()`           | `Ptr(true)` / `Ptr(false)`                       | Replaced with generic pointer helper functions                         |
| `NewFloatPoint(float64)`              | `Ptr(float64)`                                   | New name for float-pointer constructor using generics                  |
| `Font` (option structs), `FontFamily`, `FontOptionFunc` | per-element `FontStyle.Font` / `LabelFontStyle.Font`, or `SetDefaultFont()` | Fonts are set on the element that needs them, or globally |
| `YAxisOptions` (field/struct)         | `YAxis`                                          | Removes “Options” suffix for consistency                               |
| `FirstAxis`                           | *Removed*                                        | Slice labels and series data together (e.g. `allLabels[2:]`, `data[2:]`) |
| `SplitNumber`                         | *Removed*                                        | Replaced by new label config (`Unit`, `LabelCount`, etc.)              |
| `StrokeColor`, `SplitLineColor`       | *Removed*                                        | Use theme modifiers `WithXAxisColor(...)` / `WithYAxisColor(...)`      |
| `YAxisOption.Formatter` (string)      | `YAxisOption.ValueFormatter`                     | A `func(float64) string`; the `{value}` placeholder is gone           |
| Axis `FontSize` / `FontColor` / `Font`| `LabelFontStyle`                                 | Axis label font config moved into a `FontStyle` struct                 |
| `Opacity` (Line charts)               | `FillOpacity`                                    | Clarifies that opacity is for the fill area                            |
| `Orient` (Title/Legend)               | `Vertical` (*bool)                               | The `Orient` field and `OrientHorizontal` / `OrientVertical` constants removed |
| `Title.Top` / `Title.Left`            | `Title.Offset.Top` / `Offset.Left`               | For clearer offset usage. Similar for `Legend.Top`/`Left`              |
| `Box` offsets for labels              | `OffsetInt`                                      | Struct with only `Top` and `Left` is more intuitive                    |
| `WidthOptionFunc`, `HeightOptionFunc` | `DimensionsOptionFunc`                           | Dimensions now set together                                            |
| `SetDefaultWidth`, `SetDefaultHeight` | `SetDefaultChartDimensions`                      | Dimensions now set together                                            |
| `Painter.ArrowTop`                    | `Painter.ArrowUp`                                | Renamed for clarity                                                    |
| `Painter.ArrowBottom`                 | `Painter.ArrowDown`                              | Renamed for clarity                                                    |
| `Painter.Pin`                         | `Painter.MarkPin`                                | Pass `0` for the new `rotationRadians` argument                        |
| `LineChartOption.StrokeWidth`         | `LineStrokeWidth`                                | Renamed for consistency                                                |
| `LineChartOption.SymbolShow`          | `LineChartOption.Symbol`                         | `Symbol` is now a `Symbol{Shape, Size}` struct; use `SymbolNone` shape to hide |
| `XAxisOption.TextRotation`            | `XAxisOption.LabelRotation`                      | Clarifies the labels are being rotated                                 |
| `LegendOption.Icon`                   | `LegendOption.Symbol`                            | Now a `SymbolShape` accepting more symbols                             |
| `LegendOption.Data`                   | `LegendOption.SeriesNames`                       | To clarify this correlates to the names of the series                  |
| `XAxisOption.Data`                    | `XAxisOption.Labels`                             | Clarifies that this represents axis labels rather than series data     |
| `YAxisOption.Data`                    | `YAxisOption.Labels`                             | Clarifies that this represents axis labels rather than series data     |
| `XAxisDataOptionFunc`                 | `XAxisLabelsOptionFunc`                          | Updated to reflect new field name                                      |
| `YAxisDataOptionFunc`                 | `YAxisLabelsOptionFunc`                          | Updated to reflect new field name                                      |
| `SeriesData` struct, `NewSeriesListDataFromValues`, `NewSeriesFromValues` | `[]float64` values, `NewSeriesList<Type>` / `New<Type>ChartOptionWithData` | Type-specific construction |
| `SeriesLabel.Formatter` (string)      | `SeriesLabel.LabelFormatter` / `ValueFormatter`  | Formatter functions; `{b}`/`{c}`/`{d}` placeholders are gone          |
| `Series.Label.Position`               | `SeriesLabelPosition` (on the chart Options)     | Bar and horizontal bar charts                                          |
| `BarChartOption.XAxis`                | `BarChartOption.CategoryAxis`                    | `XAxisOption` is an alias of `CategoryAxisOption`                      |
| `BarChartOption.YAxisOptions`         | `BarChartOption.ValueAxis`                       | `YAxisOption` is an alias of `ValueAxisOption`                         |
| `BarChartOption.BarWidth` (px)        | `BarChartOption.BarSize` (0.0–1.0 slot ratio)    | Scales with chart size; `0` keeps the auto default                     |
| `HorizontalBarChartOption`            | `BarChartOption` with `Horizontal: true`         | Both orientations now share one renderer                              |
| `HorizontalBarChartOption.BarHeight` (px) | `BarChartOption.BarSize` (0.0–1.0 slot ratio) | With `Horizontal: true`                                                |
| `NewHorizontalBarChart(p, opt)`       | `Painter.BarChart` (with `Horizontal: true`)     | Horizontal bars render through `BarChart`                              |

### General Configuration Changes

1. **`Type` → `OutputFormat`**
   - Clarifies that the field sets the output format (e.g., `"png"`, `"svg"`). (see PR [#5](https://github.com/go-analyze/charts/pull/5))
  - `TypeOptionFunc` has been replaced by `SVGOutputOptionFunc()` and `PNGOutputOptionFunc()` for clarity. (see PR [#27](https://github.com/go-analyze/charts/pull/27))

2. **Option Helper Functions Replaced with `charts.Ptr`**
   - More concise API, and allows better struct construction readability (see PR [#44](https://github.com/go-analyze/charts/pull/44)).
   - `TrueFlag()`, `FalseFlag()`, and `NewFloatPoint(float64)` replaced with the generic `charts.Ptr()`.
   - Example: `NewFloatPoint(1.5)` → `Ptr(1.5)`

3. **“Option” Suffix Removed from Field Names**
   - Fields and types ending in `Options` or `Option` have been renamed. For example, `YAxisOptions` is now `YAxis`. (see PR [#5](https://github.com/go-analyze/charts/pull/5))

4. **Fonts and Themes Removed From Global Registry**
   - Themes and Fonts are now set directly on the chart configuration instead of being looked up from a global registry. You can still load built-in themes by name (e.g., `GetTheme(...)`), but it is no longer required. (see PR [#4](https://github.com/go-analyze/charts/pull/4))
   - Many color fields were removed in favor of themes. For specific overrides, use theme modifiers like `WithXAxisColor(...)` / `WithYAxisColor(...)`.

5. **Font Configuration with `FontStyle`**
   - Instead of separate top-level properties like `FontSize` and `FontColor`, each component (title, legend, axis) now has a `FontStyle` struct to configure font properties.
   - The chart-wide `Font` field (on each option struct), `FontFamily`, and `FontOptionFunc` have been removed. Set the font on the element that needs it. For example: `Title.FontStyle.Font`, `Legend.FontStyle.Font`, `XAxis.LabelFontStyle.Font`, `SeriesList[i].Label.FontStyle.Font`, or call `SetDefaultFont(font)` to change the global default.

6. **Dimensions Now Set Together**  
   - `WidthOptionFunc` and `HeightOptionFunc` are now consolidated into `DimensionsOptionFunc`. Similarly, `SetDefaultWidth` and `SetDefaultHeight` are replaced by `SetDefaultChartDimensions`. (see PR [#27](https://github.com/go-analyze/charts/pull/27))

### Axis Configuration

1. **`YAxisOptions` → `YAxis`**
   - Reflects the removal of “Options” suffix (see PR [#5](https://github.com/go-analyze/charts/pull/5)).

2. **Field Renaming**
   - `Data` → `Labels` - Clarifies that this field represents axis labels, not series data (see PR [#44](https://github.com/go-analyze/charts/pull/44)).
   - `TextRotation` → `LabelRotation` - To clarify that the axis labels are being rotated (see PR [#44](https://github.com/go-analyze/charts/pull/44)).
   - `FontSize` / `FontColor` / `Font` → `LabelFontStyle` - Label font properties moved into a `FontStyle` struct.

3. **`FirstAxis` Removed**
   - `FirstAxis` only suppressed leading axis labels/ticks, not series data. Slice your labels and series data together instead (`allLabels[2:]`, `data[2:]`), or set the unwanted leading labels to empty strings to suppress them without shifting data.

4. **Removed Color Fields**
   - `StrokeColor` and `SplitLineColor` have been removed; rely on the theme (see PR [#5](https://github.com/go-analyze/charts/pull/5)).
   - `YAxis.Color` has been removed; use themes to set the y-axis color (see PR [#44](https://github.com/go-analyze/charts/pull/44))

5. **Value Formatting**
   - `Formatter` (a `{value}`-style string) has been removed in favor of `ValueFormatter func(float64) string`. The `{value}` placeholder is no longer supported; format the float directly, e.g. `ValueFormatter: func(f float64) string { return fmt.Sprintf("%.0fml", f) }`.

6. **Axis Label Configuration** (see PR [#3](https://github.com/go-analyze/charts/pull/3))
   - **`Unit`**: Suggests the increment for axis labels. The minimum and maximum values are always shown.
   - **`LabelCount`**: Sets the exact number of labels to render, overriding `Unit` if both are set.
   - **`LabelCountAdjustment`**: Relative tweak to the auto-determined label count (negative yields fewer labels, positive yields more).
   - **`LabelSkipCount`**: Skips rendering every Nth label.
   - **`RangeValuePaddingScale`**: Suggests extra padding for the y-axis range. No padding is added if `Min` or `Max` are set explicitly (unless needed to satisfy `Unit`).
   - **`SplitNumber`**: REMOVED. Use the properties described above instead.

### Legend Configuration

1. **Field Renaming**
   - `Icon` → `Symbol` - For consistency with `LineChartOption`; now a `SymbolShape` accepting more symbol types.
   - `Data` → `SeriesNames` - To clarify this correlates to the names of the series.
   - `FontSize` / `FontColor` → `FontStyle` - Legend text font properties moved into a `FontStyle` struct.

### Positioning of Titles, Legends, and Offsets

1. **Title & Legend** (see PR [#20](https://github.com/go-analyze/charts/pull/20))
   - `Title.Top` / `Title.Left` → `Title.Offset.Top` / `Title.Offset.Left`.
   - `Legend.Top` / `Legend.Left` → `Legend.Offset.Top` / `Legend.Offset.Left`.
   - `Orient` (horizontal/vertical) is replaced by a simple `Vertical` bool.
   - The previous `PositionLeft`, `PositionCenter`, and `PositionRight` are now `OffsetLeft`, `OffsetCenter`, and `OffsetRight`.

2. **LabelOffset**
   - `LabelOffset` was a `Box` that only respected `Top` and `Left`. Now it’s a more intuitive `OffsetInt` struct, reflecting only the fields actually used (`Top`, `Left`) (see PR [#9](https://github.com/go-analyze/charts/pull/9)).

3. **Horizontal Legend Without Title Behavior** (see PR [#25](https://github.com/go-analyze/charts/pull/25))
  - When a legend is present without a title, `vicanso/go‐charts` would overlap the legend with the chart data. We now space the chart below the legend. To restore the old behavior, set `LegendOption.OverlayChart` to `Ptr(true)`.

### Series Changes
1. `SeriesList` construction is now type-specific. `NewSeriesListDataFromValues` and `NewSeriesFromValues` have been removed. Use type-specific constructors like `NewSeriesList<Type>` instead (where `<Type>` is the chart type). Though `Options` structs can be more easily created with helpers like `New<Type>ChartOptionWithData`, reducing the need for manual `SeriesList` construction.

2. The `SeriesData` struct has been removed. `Series` values are now stored directly as a `float64` slice.

3. **Chart-Specific Series Types**
   - The `SeriesList` type is now specific to each chart type (see PR [#44](https://github.com/go-analyze/charts/pull/44)):
     - `ChartOption` → `GenericSeriesList`
     - `LineChartOption` → `LineSeriesList`  
     - `BarChartOption` → `BarSeriesList`
     - `FunnelChartOption` → `FunnelSeriesList`
     - `PieChartOption` → `PieSeriesList`
     - `RadarChartOption` → `RadarSeriesList`
   - Fields have been renamed for consistency:
     - `Data` → `Values` (or `Value` for single-value charts like Pie and Funnel)
   - Example: `NewSeriesListLine` replaces previous generic series list creation (see PR [#45](https://github.com/go-analyze/charts/pull/45)).

4. **Series Labeling**
   - `Formatter` (a string) is replaced by formatter functions. Use `ValueFormatter func(float64) string` for simple number formatting, or `LabelFormatter func(index int, name string, value float64) (string, *LabelStyle)` for full control. The `{b}`/`{c}`/`{d}` placeholders are no longer supported (`name` replaces `{b}`, `value` replaces `{c}`).
   - `Position` → moved to the chart Options struct as `SeriesLabelPosition` for bar and horizontal bar charts.

### Painter Changes

The `Painter` is now more flexible. You can create one with `NewPainter`, build chart configuration structs, and render them to the `Painter`. Public functions are available to add annotations like text, lines, arrows and additional elements to your charts.

1. The `Renderer` type and its `New*` constructor functions have been removed. To render charts, call the corresponding methods on a `Painter` instance:
   - `NewBarChart` -> `Painter.BarChart`
   - `NewHorizontalBarChart` -> `Painter.BarChart` (set `BarChartOption.Horizontal = true`)
   - `NewFunnelChart` -> `Painter.FunnelChart`
   - `NewLineChart` -> `Painter.LineChart`
   - `NewPieChart` -> `Painter.PieChart`
   - `NewRadarChart` -> `Painter.RadarChart`
   - `NewTableChart` -> `Painter.TableChart`

2. The `Painter` is no longer stateful. Style attributes (e.g., fill color, stroke width) are now passed as arguments to its functions. The `Painter` API has been revised to be more user-friendly.

3. `ValueFormatter` has been removed from the `Painter` configuration. It should now be specified on the chart `Options` struct or other relevant configurations, allowing for more precise format control.

### Helper Constructors

- The functions `NewLegendOption`, `NewXAxisOption`, and `NewYAxisOptions` have been removed (see PR [#20](https://github.com/go-analyze/charts/pull/20)). Structs are now created directly:
  ```go
  // Old
  opt.XAxis = NewXAxisOption(data, charts.TrueFlag())

  // New
  opt.XAxis = XAxisOption{
      Labels:      data,
      BoundaryGap: charts.Ptr(true),
  }
  ```

The exception to this is the chart specific configs, which can be constructed using `NewBarChartOptionWithData`, `NewLineChartOptionWithData`, `NewPieChartOptionWithData`, `NewScatterChartOptionWithData`, etc.

### Chart-Specific Tweaks

1. **Line Charts**
   - `Opacity` is now `FillOpacity` to clarify that it applies to the fill area.
   - `FillArea` is now a boolean pointer, set using `charts.Ptr(true)`.
   - `StrokeWidth` is now `LineStrokeWidth`.
   - `ShowSymbol` is replaced with `Symbol`, now a `Symbol{Shape, Size}` struct. To hide symbols, use the `SymbolNone` shape (`opt.Symbol.Shape = charts.SymbolNone`).

2. **Table Charts**
   - A `CellModifier` callback can now be used to override cell styles or content before rendering.
   - `TableChartOption` now uses a `FontStyle` struct for text styling, replacing top-level properties like `FontSize`, `FontColor`, and `FontFamily`.

3. **Bar Charts**
   - `XAxis` → `CategoryAxis` and `YAxisOptions` → `ValueAxis`. `XAxisOption` is a type alias for `CategoryAxisOption` and `YAxisOption` for `ValueAxisOption`, so existing values transfer directly.
   - `BarWidth` (pixels) → `BarSize` (slot ratio, see *Bar Sizing* below).

4. **Horizontal Bar Charts**
   - `HorizontalBarChartOption` has been removed. Horizontal bars now use `BarChartOption` with `Horizontal: true`, rendered through `Painter.BarChart`, gaining `MarkPoint`, `RoundedBarCaps`, and right-side axis support.
   - Category labels go in `CategoryAxis` and value config in `ValueAxis` (the legacy option swapped these into `XAxis`/`YAxis`).
   - `BarHeight` (pixels) → `BarSize` (slot ratio, see *Bar Sizing* below).

5. **Bar Sizing (now slot ratios)**
   - `BarSize` and `BarMargin` are now ratios of the category slot (0.0–1.0) rather than absolute pixels, so bars scale with the chart size and stay consistent with the candlestick `CandleWidth`/`CandleMargin`. `BarSize` of `0` (and a `nil` `BarMargin`) keep the auto-sized default. To reproduce an exact pixel size, divide by the rendered slot width: a 20px bar in a 100px slot with two series is `20 / (100/2) = 0.4`.

6. **Symbols (now shape + size)**
   - `Symbol` is now a `Symbol{Shape SymbolShape, Size float64}` struct. The shape constants (`SymbolNone`, `SymbolCircle`, `SymbolDot`, `SymbolSquare`, `SymbolDiamond`) are typed `SymbolShape`. Set the shape with `opt.Symbol.Shape = charts.SymbolCircle`, or both at once with `opt.Symbol = charts.Symbol{Shape: charts.SymbolCircle, Size: 4}`. A `Size` of `0` selects a chart-type default.

---

### Something Missing or Need Help?

If you rely on functionality that is no longer public or need help migrating, please [open an issue](https://github.com/go-analyze/charts/issues/new). We watch issues closely and welcome your feedback.
