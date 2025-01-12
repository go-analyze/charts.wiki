This page serves as the migration guide of how to update between `go-analyze/charts` versions. Older versions are at the bottom of the page, follow the steps between each version to get to the currently supported version.

## `v0.3.X` → `v0.4.X`

**Config Changes:**
* `LegendOptions.Vertical` introduced in #20 has been changed from a `bool` to `*bool`.  This makes the field more consistent to other configuration, and provides more future flexibility for dynamic defaults.
* `LineChartOption.StrokeWidth` has been renamed to `LineStrokeWidth` to be more consistent with other configurations.
* Removed `OutputFormatOptionFunc`, instead use `SVGOutputOptionFunc()` or `PNGOutputOptionFunc()`
* Dimensions are now always set together, `WidthOptionFunc` and `HeightOptionFunc` are now set with `DimensionsOptionFunc`.  Similar `SetDefaultWidth` and `SetDefaultHeight` were replaced with `SetDefaultChartDimensions`.

**Series Changes:**
* `SeriesList` are now constructed in a more consistent way with a function specific to the type.  This removes from the public API `NewSeriesListDataFromValues` and `NewSeriesFromValues`.  Instead of optionally passing in a chart type it's now expected to call a function specific to the chart type: `NewSeriesListX` (with X being the chart type).  Though manual SeriesList construction is less needed, in general chart Options structs are easier to construct by using `NewXChartOptionWithData` (for example: `TestNewLineChartOptionWithData`).
* `SeriesData` struct has been removed, instead we just use a `float64` slice in `Series` to reference the values directly.

**Painter Changes:**
* Public `NewXPainter` functions are made private, except for `NewPainter`, these other cases are expected to be used internally.
* When constructing a Painter through `NewPainter` there is now no error return
* `Renderer` type has been made private, and `New` functions to create these structs has been removed.  For rendering charts using the Painter API, these functions are now invoked on a `Painter` instance, for example:
   - `NewBarChart` -> `Painter.BarChart`
   - `NewHorizontalBarChart` -> `Painter.HorizontalBarChart`
   - `NewFunnelChart` -> `Painter.FunnelChart`
   - `NewLineChart` -> `Painter.LineChart`
   - `NewPieChart` -> `Painter.PieChart`
   - `NewRadarChart` -> `Painter.RadarChart`
   - `NewTableChart` -> `Painter.TableChart`
* Functions on `Painter` have been reduced to only post-rendered chart modifications a user may want to do.  For example, drawing arrows, adding text, additional lines, circles or boxes, etc.  As part of this `ArrowTop` and `ArrowBottom` were renamed to `ArrowUp` and `ArrowDown`.  Additionally functions on the `Painter` don't return a `Painter` instance unless the action only applies to the returned instance.
* The style in `Painter` (ie fill color, stroke color, stroke width, etc) is no longer stateful, instead these style attributes are accepted as function arguments.  In general functions have changed on the Painter to make it more obvious what is useful for external users.

A lot of public functions and structs were made private in [PR #27](https://github.com/go-analyze/charts/pull/27). These are not expected to be used, please open an [Issue](https://github.com/go-analyze/charts/issues) if you were making use of this functionality.

## `v0.2.X` → `v0.3.X`

* Removed functions `NewLegendOption` `NewXAxisOption` `NewYAxisOptions`, instead we expect these configuration structs to be instantiated directly.
* Change `Orient` configuration from string to `Vertical` bool for when orientation needs to be configured
* Legend and Title `Top` and `Left` configuration moved under the `Offset` field (taking `OffsetStr` struct).
* In cases where only `Left` was being set with `PositionLeft` / `PositionCenter` / `PositionRight`, now `OffsetLeft` / `OffsetCenter` / `OffsetRight` can be used to set the `Offset` field.
* Legend positioning now uses smarter default logic for determining placement.

## `v0.1.X` → `v0.2.X`

* Configuration of `Font`, `FontSize`, `FontColor` have been moved under a `FontStyle` field and struct.

## `v0.0.X` → `v0.1.X`

### General Changes

* `Type` has been renamed to `OutputFormat`, this better describes the format that you want the chart rendered to.
* Heavier theme use - color specifications that were already possible to derive from the theme have been removed, instead the theme is now just always used. As a future change we will allow easier theme modifications to more easily allow one off customization.
* `TrueFlag()` and `FlaseFlag()` have been renamed to the more concise `True()` and `False()`
* `NewFloatPoint(float64)` has been renamed to `FloatPointer`
* Fields and types named `*Options` or `*Option` have dropped that suffix. E.g., `YAxisOptions` → `YAxis`.
    
### Axis-Specific Changes
    
* YAxisOptions field renamed to `YAxis` as mentioned above.
* `FirstAxis` has been renamed to the more descriptive `DataStartIndex`
* `StrokeColor` and `SplitLineColor` has been removed (as mentioned above, theme is now used). You can use `WithAxisColor(Color)` to easily change an existing theme to a different axis color. We plan to improve this API further.
* YAxis `Color` has been renamed to the more descriptive `AxisColor`. Depending on how easy we can make theme adjustments this field may be deprecated. It is preferred to modify the theme using `WithAxisColor(Color)`.
    
### Chart-Specific Changes
    
* Line charts `Opacity` has been renamed to the more descriptive `FillOpacity`.
* For Grid and Table charts `Column` and `Row` were made plural into `Columns` and `Rows`.
* For Table charts `Padding` was renamed to the more descriptive `CellPadding`.

### Theme and Font Changes
    
* The theme implementation has been updated to be colors only. Fonts and font sizes need to be communicated outside of the theme always. This allows the ColorPalette to be immutable.
* Both the Theme ColorPalette and Font are set directly instead of setting names.
* As part of the above, the FontFamily has been removed (except for echarts where it is taken in from json).  You need to set the font directly using GetFont(Family) instead.
