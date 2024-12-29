This page serves as the migration guide of how to update from [`vicanso/go-charts`](https://github.com/vicanso/go-charts) project to the current version of `go-analyze/charts`. Once complete, future update instructions will be provided in the [`go-analyze/charts` Version Migration Guide](https://github.com/go-analyze/charts/wiki/Version-Migration-Guide)

## Current fork status

Our fork of `vicanso/go-charts` was motivated by wanting to make improvements so that the already beautiful rendered charts could be more flexible and easy to read for a wider range of data sets. This was initially focused on some significant changes for how the [x-axis is rendered](https://github.com/go-analyze/charts/pull/3). Since then we have had a strong focus on expanding the unit test coverage, which has allowed us to find and fix a wide range of bugs, particularly for unusual datasets.

Next steps are going to be continuing to find more use cases, learn more about how our charts are rendering, and try to make future improvements so that graph generation is easy and intuitive.

## Code changes to use our `charts` package

There have been a lot of API changes, however most of them should be very easy to adopt. If you have any questions or need assistance in migrating feel free to open an [Issue](https://github.com/go-analyze/charts/issues) to ask your question.

### General Config Changes

* `Type` has been renamed to `OutputFormat`, this better describes the format that you want the chart rendered to.
* `TrueFlag()` and `FlaseFlag()` have been renamed to just `True()` and `False()`
* `NewFloatPoint(float64)` has been renamed to `FloatPointer`
* Fields with `Option` in their name have had the `Option` removed. This makes names more concise, and for `YAxisOptions` renaming to `YAxis` made it more consistent when compared to `XAxis`.
* Themes no longer have to be registered in a central global registry, instead they are passed in with the chart configuration struct (see PR [#4](https://github.com/go-analyze/charts/pull/4)).
* Configuration `Font` values are no longer top level fields, instead Font configuration is provided using a `FontStyle` struct (see PR [#15](https://github.com/go-analyze/charts/pull/15)).
* The `Top` and `Left` configuration options for a `Legend` or `Title` moved under the `OffsetStr` struct. In cases where only `Left` was being set with `PositionLeft` / `PositionCenter` / `PositionRight`, now `OffsetLeft` / `OffsetCenter` / `OffsetRight` can be used to set the `Offset` field and match the prior behavior. (See PR [#20](https://github.com/go-analyze/charts/pull/20))
* The `Orient` string, which previously could only have values `horizontal` and `vertical` is now a boolean named `Vertical`, resulting in `OrientationHorizontal` and `OrientationVertical` constants being no longer needed and thus removed. (See PR [#20](https://github.com/go-analyze/charts/pull/20))
* Functions `NewLegendOption` `NewXAxisOption` `NewYAxisOptions` were removed.  In general we expect the configuration structs to be made directly by the user. (See PR [#20](https://github.com/go-analyze/charts/pull/20))

### Axis-Specific Changes

* `YAxisOptions` field renamed to `YAxis` as mentioned above.
* `FirstAxis` has been renamed to the more descriptive `DataStartIndex`
* `StrokeColor` and `SplitLineColor` has been removed (as mentioned above, theme is now used). You can use `WithAxisColor(Color)` to easily change an existing theme to a different axis color. We plan to improve this API further.
* YAxis `Color` has been renamed to the more descriptive `AxisColor`. Depending on how easy we can make theme adjustments this field may be deprecated. It is preferred to modify the theme using `WithAxisColor(Color)`.

### Axis Label Configuration

Changes primarily from PR [#3](https://github.com/go-analyze/charts/pull/3):
* `Unit` - Unit specifies the increment at which each label should be shown.  This value is only a recommendation as the start and end of the range will always be displayed.
* `LabelCount` - This directly specifies how many labels should be rendered, and will take precedent if `Unit` is also configured.  Labels will be evenly spaced across the axis range.
* `LabelCountAdjustment` - A negative or positive number provides a relative adjustment to the automatic determination how many labels should be rendered.
* `LabelSkipCount` - A new Y-Axis option to allow horizontal lines without a y-axis label to produce simpler graphs.
* `RangeValuePaddingScale` - If set you can influence how much value padding should be added to the min and max of the y-axis.
* If a `Max` or `Min` value is set on the y-axis, there will not be any automatic padding adjustments (unless necessary to meet the configured Unit). 
* `SplitNumber` - REMOVED, use the values described above.

### Chart-Specific Changes

* Line charts `Opacity` has been renamed to the more descriptive `FillOpacity` (avoid confusion with other shading opacity)
* For Grid and Table charts `Column` and `Row` were made plural into `Columns` and `Rows`
* For Table charts `Padding` was renamed to the more descriptive `CellPadding` (avoid confusion with chart padding).