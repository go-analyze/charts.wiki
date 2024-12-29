This page serves as the migration guide for updating from [`vicanso/go-charts`](https://github.com/vicanso/go-charts) to the current version of `go-analyze/charts`. Once complete, future update instructions will be provided in the [`go-analyze/charts` Version Migration Guide](https://github.com/go-analyze/charts/wiki/Version-Migration-Guide).

## Current Fork Status

Our fork of `vicanso/go-charts` was motivated by a desire to enhance the flexibility and readability of the already beautiful charts for a wider range of data sets. This initially focused on significant changes to how the [x-axis is rendered](https://github.com/go-analyze/charts/pull/3). Since then, we have focused strongly on expanding the unit test coverage, which has allowed us to identify and correct a wide range of bugs, particularly for unusual datasets.

Our next steps involve continuing to explore more use cases, learning more about how our charts are rendered, and striving to make future improvements so that graph generation is easy and intuitive.

## Code Changes to Use Our `charts` Package

There have been many API changes, however, most of them should be easy to adopt. If you have any questions or need assistance in migrating, feel free to open an [Issue](https://github.com/go-analyze/charts/issues) to ask your question.

### High-Level PR Overview

* **Axis Improvements:** Significant enhancements to axis rendering, data range selection, and configuration simplification were made in PR [#3](https://github.com/go-analyze/charts/pull/3).
* **Theming:** In PR [#4](https://github.com/go-analyze/charts/pull/4) (and some subsequent changes), we introduced `vivid-light` and `vivid-dark` themes for more vibrant visualizations, alongside API changes for greater theme and font control. Long-term, we plan to make themes easier to mutate and define.
* **Configuration Simplification:** PR [#5](https://github.com/go-analyze/charts/pull/5) began our effort to streamline chart configuration, making names more descriptive and specific while focusing on a theme-centric approach. Documentation on configuration and use is also being improved. (See also [#15](https://github.com/go-analyze/charts/pull/15), [#20](https://github.com/go-analyze/charts/pull/20))

### General Config Changes

* `Type` has been renamed to `OutputFormat`, better describing the format you want the chart rendered to.
* `TrueFlag()` and `FalseFlag()` have been renamed to just `True()` and `False()`.
* `NewFloatPoint(float64)` has been renamed to `FloatPointer`.
* Fields with `Option` in their name have had the `Option` removed. This makes names more concise, and renaming `YAxisOptions` to `YAxis` made it more consistent when compared to `XAxis`.
* Themes no longer have to be registered in a central global registry; instead, they are passed in with the chart configuration struct (see PR [#4](https://github.com/go-analyze/charts/pull/4)).
* Configuration `Font` values are no longer top-level fields; instead, Font configuration is provided using a `FontStyle` struct (see PR [#15](https://github.com/go-analyze/charts/pull/15)).
* The `Top` and `Left` configuration options for a `Legend` or `Title` moved under the `OffsetStr` struct. In cases where only `Left` was being set with `PositionLeft` / `PositionCenter` / `PositionRight`, now `OffsetLeft` / `OffsetCenter` / `OffsetRight` can be used to set the `Offset` field and match the prior behavior. (See PR [#20](https://github.com/go-analyze/charts/pull/20))
* The `Orient` string, which previously could only have values `horizontal` and `vertical`, is now a boolean named `Vertical`, resulting in `OrientationHorizontal` and `OrientationVertical` constants being no longer needed and thus removed. (See PR [#20](https://github.com/go-analyze/charts/pull/20))
* Functions `NewLegendOption`, `NewXAxisOption`, and `NewYAxisOptions` were removed. Generally, we expect the configuration structs to be made directly by the user. (See PR [#20](https://github.com/go-analyze/charts/pull/20))

### Axis-Specific Changes

* `YAxisOptions` field renamed to `YAxis` as mentioned above.
* `FirstAxis` has been renamed to the more descriptive `DataStartIndex`.
* `StrokeColor` and `SplitLineColor` have been removed (as mentioned above, the theme is now used). You can use `WithAxisColor(Color)` to easily change an existing theme to a different axis color. We plan to improve this API further.
* YAxis `Color` has been renamed to the more descriptive `AxisColor`. Depending on how easy we make theme adjustments, this field may be deprecated. It is preferred to modify the theme using `WithAxisColor(Color)`.

### Axis Label Configuration

Changes primarily from PR [#3](https://github.com/go-analyze/charts/pull/3):
* `Unit` specifies the increment at which each label should be shown. This value is only a recommendation as the start and end of the range will always be displayed.
* `LabelCount` directly specifies how many labels should be rendered, and will take precedence if `Unit` is also configured. Labels will be evenly spaced across the axis range.
* `LabelCountAdjustment` provides a relative adjustment to the automatic determination of how many labels should be rendered, either negative or positive.
* `LabelSkipCount` is a new Y-Axis option allowing horizontal lines without a y-axis label to produce simpler graphs.
* `RangeValuePaddingScale` allows you to influence how much value padding should be added to the min and max of the y-axis.
* If a `Max` or `Min` value is set on the y-axis, there will not be any automatic padding adjustments (unless necessary to meet the configured Unit).
* `SplitNumber` - REMOVED, use the values described above.

### Chart-Specific Changes

* Line charts `Opacity` has been renamed to the more descriptive `FillOpacity` to avoid confusion with other shading opacity.
* For Grid and Table charts `Column` and `Row` were made plural into `Columns` and `Rows`.
* For Table charts `Padding` was renamed to the more descriptive `CellPadding` to avoid confusion with chart padding.
