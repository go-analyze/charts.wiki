This is a non-exhaustive list demonstrating the flexibility and wide range of features our chart library offers. If you want to see something, or want to ask if something is supported, ask by [opening an issue](https://github.com/go-analyze/charts/issues).

# Output Formats

We currently can render charts to `png` (default), `jpg`, or `svg` (XML vector image, often used in web). The output type can be specified when constructing the `Painter`. For example to render a `jpg` file, construct the painter as follows:
```go
p := charts.NewPainter(charts.PainterOptions{
	OutputFormat: charts.ChartOutputJPG,
	Width:        800,
	Height:       600,
})
```
# Chart Types

Our currently supported chart types are: `line`, `scatter`, `bar`, `horizontal bar`, `pie`, `doughnut`, `radar`, `funnel` and `table`.

## Line Charts

### Basic Line Chart Example

A basic line chart visualizes data points connected by a continuous line, representing trends over time or another dimension.

[Basic Line Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-1-basic):

![line-chart-1-basic](https://github.com/user-attachments/assets/bbbff35c-9a6c-4518-8b3a-7cdf7ff5920e)

### Line Chart Point Symbols

Point symbols indicate specific data points on the line chart. They can be customized with different shapes such as circles, dots, squares, and diamonds using the `Symbol` field in the series configuration.

[Line Chart Symbol Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-2-symbols):
```go
opt.SeriesList[0].Symbol = charts.SymbolCircle
opt.SeriesList[1].Symbol = charts.SymbolDiamond
opt.SeriesList[2].Symbol = charts.SymbolSquare
opt.SeriesList[3].Symbol = charts.SymbolDot
```

![line-chart-2-symbols](https://github.com/user-attachments/assets/b9e2d0d5-43c4-4c0b-b1f4-5615c21b9207)

#### Smoothed Lines

Lines can be smoothed using `StrokeSmoothingTension`, which controls the curvature of the line between data points. Values closer to 0 produce sharper lines, while values closer to 1 create smoother curves.

The thickness of the line can be adjusted using `LineStrokeWidth`.

[Thick Smooth Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-6-smooth):
```go
opt.Symbol = charts.SymbolNone
opt.LineStrokeWidth = 4.0
opt.StrokeSmoothingTension = 0.9
```
![line-chart-6-smooth](https://github.com/user-attachments/assets/aee03de8-6a0b-49dd-80a9-85167b2b5c04)

### Mark Points and Mark Lines

Mark points highlight specific data points with symbols, while mark lines draw horizontal lines at those points. Configured using the `MarkPoint` or `MarkLine` field on the `LineSeries` struct.

[Thick Smooth Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-4-mark):
```go
for i := range opt.SeriesList {
	opt.SeriesList[i].MarkPoint = charts.NewMarkPoint(charts.SeriesMarkTypeMax)
	opt.SeriesList[i].MarkLine = charts.NewMarkLine(charts.SeriesMarkTypeAverage)
	opt.SeriesList[i].MarkLine.ValueFormatter = func(v float64) string {
		return charts.FormatValueHumanizeShort(v, 1, false)
	}
}
```
![line-chart-4-mark](https://github.com/user-attachments/assets/afaa7a06-44a7-4cba-add9-0ff73bcc073f)

### Line Chart Fill Area

Filling the area under the line enhances visual distinction and can be enabled using `FillArea`. The transparency of the fill can be adjusted using `FillOpacity`, which accepts values from 0 (fully transparent) to 255 (fully opaque).

[Line Area Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-5-area):
```go
opt.FillArea = charts.Ptr(true)
opt.FillOpacity = 150
```
![line-chart-5-area](https://github.com/user-attachments/assets/4506979a-949d-465a-92d4-7dd6eaa2bf84)

### Stacked Series Line Charts

Stacked series line charts layer multiple datasets, with each subsequent series building on the previous one. Enabling `StackSeries` automatically enables area filling to help visualize cumulative trends.

Also shown here are labels on each point, showing that the original value and not the sumed value is what is listed.

[Line Stacked Series Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-6-stacked):
```go
StackSeries: charts.Ptr(true)
```
![line-chart-6-stacked](https://github.com/user-attachments/assets/2c35a531-e67d-4eed-a3b9-537f315bd19e)

### X-Axis Boundary Gap

The boundary gap determines if there should be space between the data and the edge of the chart. It can be controlled using `BoundaryGap`, with `charts.Ptr(true)` enabling padding around the data points.

[Line Chart Boundary Gap Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-7-boundary_gap):
```go
opt.XAxis.BoundaryGap = charts.Ptr(false)
```
![line-chart-7-boundary_gap](https://github.com/user-attachments/assets/ccf8dae9-5055-473a-8c71-c47ec3ae590a)

### Dual Y-Axis

Dual y-axis support allows for comparing different scales of data on the same chart. You can configure two separate y-axes using the `YAxis` slice in the chart options.

[Dual Y-Axis Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-8-dual_y_axis):
```go
opt.SeriesList[1].YAxisIndex = 1
opt.YAxis = append(opt.YAxis, opt.YAxis[0])
opt.YAxis[0].Theme = opt.Theme.WithYAxisSeriesColor(0)
opt.YAxis[1].Theme = opt.Theme.WithYAxisSeriesColor(1)
```
![line-chart-8-dual_y_axis](https://github.com/user-attachments/assets/c2e63ba9-057c-480a-a076-e42d5eb449f8)

## Scatter Charts

### Basic Scatter Chart Example

A scatter chart displays individual data points to show relationships between variables. It is useful for identifying correlations, clusters, and outliers. It is the only chart type which can accept multiple Y-Axis points for a single X-Axis position.

[Basic Scatter Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/scatter_chart-1-basic):

![scatter-chart-1-basic](https://github.com/user-attachments/assets/edc44b6e-381c-431e-b25d-f74cc1ce3402)


### Scatter Chart Point Symbols

Scatter chart point symbols can be customized to improve readability and convey additional information. The `Symbol` property allows choosing between different shapes (`circle`, `dot`, `square`, `diamond`), while `SymbolSize` adjusts the size of points. These can be used to ensure legibility of your chart in a way that works with your data density.


[Series Specific Symbol Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/scatter_chart-2-symbols):
```go
opt.SymbolSize = 4
opt.SeriesList[0].Symbol = charts.SymbolCircle
opt.SeriesList[1].Symbol = charts.SymbolDiamond
opt.SeriesList[2].Symbol = charts.SymbolSquare
opt.SeriesList[3].Symbol = charts.SymbolDot
```
![scatter-chart-2-symbols](https://github.com/user-attachments/assets/6a88efce-0b26-4f95-94cb-478264d49af6)

### Trend Lines and Mark Lines

Trend lines help reveal patterns in scatter plots by fitting a line through the data points. Supported trend line types include:
- "Moving Average": Smooths the data over a window of points
- "Linear": Fits a straight line to the data
- "Cubic": Creates a smooth curve that follows the data trends

Each trend line can be customized with different colors, line widths, and smoothing levels.

Mark Lines are also supported in the same way shown in `Line Charts` above.

[Trend and Mark Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/scatter_chart-3-dense_data):
```go
series := charts.NewSeriesListScatterMultiValue(values, charts.ScatterSeriesOption{
	TrendLine: trend,
	Label: charts.SeriesLabel{
		ValueFormatter: func(f float64) string {
			return charts.FormatValueHumanizeShort(f, 0, false)
		},
	},
})
series[0].MarkLine = charts.NewMarkLine(charts.SeriesMarkTypeMax)
series[1].MarkLine = charts.NewMarkLine(charts.SeriesMarkTypeMax)
```
![scatter-chart-3-dense_data](https://github.com/user-attachments/assets/15e1c6ec-a5a1-46d6-b9a8-9d673455aa94)


## Bar Charts

### Basic Bar Chart Example

A basic bar chart represents categorical data with rectangular bars, where the length of each bar is proportional to the value it represents.

[Basic Bar Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-1-basic):

![bar-chart-1-basic](https://github.com/user-attachments/assets/6340235b-b685-457a-bc5b-54760dbd1376)

### Bar Width and Margins

Bar dimensions can be controlled using `BarWidth` for individual bar width and `BarMargin` for spacing between bars.

[Bar Size and Margin Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-2-size_margin):
```go
opt.BarWidth = 4
```
```go
opt.BarMargin = charts.Ptr(0.0)
```
![bar-chart-4-size_margin](https://github.com/user-attachments/assets/050d321a-91b3-4ef3-83a2-8d653ac5bcc5)

### Rounded Bar Caps

Bars can be styled with rounded tops by enabling `RoundedBarCaps`, giving the chart a softer visual appearance.

(see Label Positioning example below to for example)
```go
opt.RoundedBarCaps = charts.Ptr(true)
```

### Label Positioning

Labels can be positioned at different locations relative to the bars using `SeriesLabelPosition`.

[Bar Chart Series Label Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-3-label_position-round_caps):
```go
opt.SeriesLabelPosition = charts.PositionBottom
```
![bar-chart-3-label_position](https://github.com/user-attachments/assets/ff657d19-dd43-4634-97d0-db21079a4dbb)

### Mark Points and Mark Lines

Mark Points and Mark Line's can be be configured on bar charts similar to Line and Scatter charts above.

[Bar Chart Mark Point and Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-4-mark):
```go
opt.SeriesList[0].MarkLine.AddLines(charts.SeriesMarkTypeAverage)
opt.SeriesList[0].MarkPoint.AddPoints(
	charts.SeriesMarkTypeMax,
	charts.SeriesMarkTypeMin,
)
opt.SeriesList[1].MarkLine.AddLines(charts.SeriesMarkTypeAverage)
opt.SeriesList[1].MarkPoint.AddPoints(
	charts.SeriesMarkTypeMax,
	charts.SeriesMarkTypeMin,
)
```
![bar-chart-4-mark](https://github.com/user-attachments/assets/4bd9c4b1-f50e-45ac-a5e2-f7298975b9b1)

### Stacked Series Bar Charts

Stacked bar charts combine multiple series into single bars that show cumulative totals. This is enabled using `StackSeries`, which layers each series on top of the previous one.

[Bar Chart Stacked Series Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-5-stacked):
```go
opt.StackSeries = charts.Ptr(true)
```
![bar-chart-5-stacked](https://github.com/user-attachments/assets/3572e215-fd42-41e2-b6ab-780979f1e5e5)


## Horizontal Bar Charts

### Basic Horizontal Bar Chart Example

A horizontal bar chart displays categories along the vertical axis with values extending horizontally.

[Basic Horizontal Bar Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/horizontal_bar_chart-1-basic):

![horizontal-bar-chart-1-basic](https://github.com/user-attachments/assets/cf0100fd-b962-46d9-87fa-ae5c0a6f612e)

### Bar Height and Margins

Horizontal bar dimensions can be controlled using `BarHeight` for individual bar height and `BarMargin` for spacing between bars.

[Horizontal Bar Size and Margin Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/horizontal_bar_chart-2-size_margin):
```go
opt.BarHeight = 4
opt.BarMargin = charts.Ptr(0.0)
```
![horizontal_bar-chart-2-size_margin](https://github.com/user-attachments/assets/4689dd4b-c27e-47b5-ac01-9416972a7535)

### Mark Lines

Mark lines draw horizontal or vertical lines at specific data points, helping to highlight important values. These can be configured by setting the `HorizontalBarSeries.MarkLine` field.

[Horizontal Bar Chart Mark Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-3-mark):
```go
opt.SeriesList[0].MarkLine.AddLines(charts.SeriesMarkTypeMax)
opt.SeriesList[1].MarkLine.AddLines(charts.SeriesMarkTypeMax)
```
![horizontal-bar-chart-3-mark](https://github.com/user-attachments/assets/79279adc-aab3-4532-9a05-d070bf544433)


## Pie Charts

### Basic Pie Chart Example

A pie chart is a circular chart divided into slices, where each slice represents a proportion of the whole. Each section's angle corresponds to its percentage of the total value.

Unlike most charts (funnel being the other exception), the data series is not sampled. Instead each series has a single value. This charge highlights the relative sizes of different categories (ie Series) within a dataset.

[Basic Pie Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/pie_chart-1-basic):

![pie-chart-1-basic](https://github.com/user-attachments/assets/7dc967a5-90e0-4717-86ce-da990e719785)

### Radius Example

The radius of the pie chart can be set globally using `Radius` in the chart options or per-slice by setting the `Radius` field in individual `PieSeries.Radius` field.

[Pie Chart Radius Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/pie_chart-2-series_radius):
```go
largestRadius := 120.0
seriesMax := opt.SeriesList.MaxValue()
for i := range opt.SeriesList {
	radiusValue := largestRadius * math.Sqrt(opt.SeriesList[i].Value/seriesMax)
	opt.SeriesList[i].Radius = strconv.Itoa(int(math.Ceil(radiusValue)))
}
```
![pie-chart-2-series_radius](https://github.com/user-attachments/assets/08a8866f-b4dc-4e32-9de2-dce9a1285952)

### Segment Gap Example

You can configure a small gap between slice segments using the `SegmentGap` field.

[Pie Chart Segment Gap Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/pie_chart-3-gap):
```go
opt.SegmentGap = 16
```
![pie-chart-3-gap](https://github.com/user-attachments/assets/107ca11a-e763-43bc-98a1-bf56578d9652)


## Doughnut Charts

### Basic Doughnut Chart Example

A doughnut chart is a pie chart with the center cut out, putting the series in a circle or ring. In cases where there are few items in the series, it can provide a more concise option compared to a pie chart.

[Basic Doughnut Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/doughnut_chart-1-basic):

![doughnut-chart-1-basic](https://github.com/user-attachments/assets/fd238a01-d7ad-4fad-9ab8-2cd121d02580)

### Center Labels

The center of the doughnut can be used to place the labels, allowing for a more square and tight chart layout.

[Doughnut Chart Styles Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/doughnut_chart-2-styles):
```go
opt.CenterValues = "labels"
```
![doughnut-chart-2-styles-labels](https://github.com/user-attachments/assets/eb45d8ba-3f71-4b88-ac05-c6b49cc91524)

### Segment Gap Example

You can configure a small gap between slice segments using the `SegmentGap` field.

[Doughnut Chart Styles Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/doughnut_chart-2-styles):
```go
opt.SegmentGap = 16
```
![doughnut-chart-2-styles-gap](https://github.com/user-attachments/assets/52e47906-5d9a-4c4c-9fb8-0c6a0af77627)


## Radar Charts

### Basic Radar Chart Example

A radar chart, also known as a spider or web chart, is used to visualize multivariate data across multiple dimensions. Each axis represents a different variable, and data points are connected to form a polygon. This chart type is especially useful for comparing multiple entities across a common set of metrics.

[Basic Radar Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/radar_chart-1-basic):

![radar-chart-1-basic](https://github.com/user-attachments/assets/8123c8be-9f27-4802-8d55-ff41463ee381)


## Funnel Charts

### Basic Funnel Chart Example

A funnel chart is used to represent data as progressively decreasing segments, often illustrating a process flow, such as sales conversion rates or user drop-offs. The widest part represents the initial stage, with subsequent stages narrowing down based on their respective values.

[Basic Funnel Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/funnel_chart-1-basic):

![funnel-chart-1-basic](https://github.com/user-attachments/assets/cc440472-c43a-493f-8b62-e6fc3c834ee8)

## Heat Map Charts

### Basic Heat Map Chart Example

A heat map chart visualizes data density and patterns using color gradients, making it useful for identifying trends, correlations, and outliers in large datasets.

[Basic Heat Map Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/heat_map-1-basic):

![heat-map-chart-1-basic](https://github.com/user-attachments/assets/60337120-dba4-4de9-bf34-793371f6ca2c)


## Tables

### Basic Table Chart Example

Our go module can also be used to generate tables, which can either be used alone or rendered on the same painter as the chart to help detail your data values.

[Basic Table Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/table-1):

![table-1](https://github.com/user-attachments/assets/75f70b6e-0e09-474f-b1c5-584447609574)


# Common Chart Configuration

## Title

### Basic Title Example

Charts can display a title and subtext using the `Title` field in chart options.

```go
opt.Title = charts.TitleOption{
	Text:             "Rainfall vs Evaporation",
	Subtext:          "(Fake Data)",
	FontStyle:        charts.NewFontStyleWithSize(16),
	SubtextFontStyle: charts.NewFontStyleWithSize(10),
}
```

#### Title Positioning

Titles can be positioned anywhere on the chart using the `Offset` field. They support both x and y offsets by percent, pixels, or name.

```go
opt.Title.Offset = charts.OffsetCenter
```


## Legend

### Basic Legend Example

The legend shows labels for each series, helping users correlate colors to data.

```go
opt.Legend = charts.LegendOption{
	SeriesNames: []string{
		"Search Engine", "Direct", "Email", "Union Ads", "Video Ads",
	},
	FontStyle: charts.NewFontStyleWithSize(10),
}
```

### Vertical Legend Layout and Alignment

Change the legend orientation using the `Vertical` field. This is particularly useful for long series lists.

```go
opt.Legend.Vertical = charts.Ptr(true)
```

(See above examples [Scatter](https://github.com/go-analyze/charts/wiki/Feature-Overview#trend-lines-and-mark-lines), [Pie](https://github.com/go-analyze/charts/wiki/Feature-Overview#basic-pie-chart-example))

### Legend Positioning

Legends can be positioned anywhere on the chart using the `Offset` field, or use standard positions like 'left', 'right', 'top', or 'bottom', percentages, or absolute positions. The constants `OffsetCenter`, `OffsetRight`, etc, help make it easier to reference common cases

```go
opt.Legend.Offset: charts.OffsetStr{
	Left: "80%",
	Top:  charts.PositionBottom,
}
```

(See above examples [Scatter](https://github.com/go-analyze/charts/wiki/Feature-Overview#trend-lines-and-mark-lines), [Pie](https://github.com/go-analyze/charts/wiki/Feature-Overview#basic-pie-chart-example))

## X-Axis

### X-Axis Title

You can optionally specify a title which will be rendered below the x-axis.
```go
opt.XAxis.Title = "x-axis"
opt.XAxis.TitleFontStyle.FontColor = ColorNavy
opt.XAxis.TitleFontStyle.FontSize = 18
```
![line-xaxis_title](https://github.com/user-attachments/assets/444dc7b7-1cb6-4e9a-9693-827cf90fed94)

### Label Rotation and Fonts

Rotate x-axis labels by a specified radian value using `LabelRotation`. Useful for long labels that might overlap.

[Custom Line Chart](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-9-custom):
```go
opt.XAxis.LabelRotation = charts.DegreesToRadians(45)
```
![line-chart-9-custom](https://github.com/user-attachments/assets/fdb272ad-c526-4de1-b1ec-343c5c8b6279)


## Y-Axis

### Y-Axis Title

You can optionally specify a title which will be rendered left or right of the axis (as appropriate).
```go
opt.YAxis[0].Title = "left y-axis"
opt.YAxis[0].TitleFontStyle.FontColor = ColorNavy
opt.YAxis[0].TitleFontStyle.FontSize = 18
opt.YAxis[1].Title = "right y-axis"
opt.YAxis[1].TitleFontStyle = opt.YAxis[0].TitleFontStyle
```
![line-yaxis_titles](https://github.com/user-attachments/assets/709e50d6-49c3-46a3-8bd1-d6e99a7810d1)

### Custom Label Format

You can change how the axis labels are created using a ValueFormatter.

```go
opt.YAxis[0].ValueFormatter = func(f float64) string {
	return charts.FormatValueHumanizeShort(f, 1, true)
}
```

### Value Range and Label Frequency

Our library tries to pick a minimum and maximum value which clearly shows the scale of the data, as well as produces human friendly unit or scale.

You can explicitly set the minimum and maximum values for the y-axis using the `Min` and `Max` fields to better control this. You can also hint to the library how many labels should be rendered.

```go
opt.YAxis[0].Min = charts.Ptr(0.0)
opt.YAxis[0].LabelCount = charts.Ptr(6)
```


## Themes

Themes offer the ability to configure the color styling across your charts.

### Built In Light Themes

#### `light`

![theme-light-light](https://github.com/user-attachments/assets/5e3266b4-5d12-4d92-ae48-082d77fd041c)

#### `vivid-light`

![theme-light-vivid-light](https://github.com/user-attachments/assets/0e562c85-4ec0-4902-99d4-f80258693960)

#### `ant`

![theme-light-ant](https://github.com/user-attachments/assets/26f8a953-51d6-4006-b7ea-0fbee7f82ee1)

#### `nature-light`

![theme-light-nature-light](https://github.com/user-attachments/assets/735b5fe9-fe2e-4983-92e6-48914811e328)

#### `retro`

![theme-light-retro](https://github.com/user-attachments/assets/c34d0b26-4ddc-41bd-90b2-c028ba8ee7f7)

#### `ocean`

![theme-light-ocean](https://github.com/user-attachments/assets/f4233b34-161a-4111-952a-926b5e8aa82b)

#### `gray`

![theme-light-gray](https://github.com/user-attachments/assets/3307581e-4907-4d45-af72-4025142c9275)

#### `winter`

![theme-light-winter](https://github.com/user-attachments/assets/777c1de3-76a9-4a85-9062-7e40426dafb0)

#### `spring`

![theme-light-spring](https://github.com/user-attachments/assets/af7ee750-3c64-40ff-a4b4-21591624e490)

#### `summer`

![theme-light-summer](https://github.com/user-attachments/assets/7488c92b-b8d4-483f-9a2c-1639489251e4)

### Built In Dark Themes

#### `dark`

![theme-dark-dark](https://github.com/user-attachments/assets/4876c88e-101e-4e79-8985-7a1f16ad1a74)

#### `vivid-dark`

![theme-dark-vivid-dark](https://github.com/user-attachments/assets/527ec3ed-8f71-4b63-8a4d-a825ad1053dd)

#### `grafana`

![theme-dark-grafana](https://github.com/user-attachments/assets/be225979-531e-41cb-8183-0ef538c86923)

#### `nature-dark`

![theme-dark-nature-dark](https://github.com/user-attachments/assets/d29370f9-c057-4267-89ec-1319261c2362)

#### `slate`

![theme-dark-slate](https://github.com/user-attachments/assets/d9c67d53-5be5-4242-a21c-f64deb91e1de)

#### `fall`

![theme-dark-fall](https://github.com/user-attachments/assets/6e010a1d-aafb-455f-997e-0cbfbd9bf196)

### Customizing Themes

Themes are designed to allow easy customization of specific features. For example the `winter` theme has a slightly blue background color and blue text. If you wanted it with a `white` background color and simpler black text you can easily adjust the theme using the following:

```go
theme := charts.GetTheme(charts.ThemeWinter).
		WithBackgroundColor(charts.ColorWhite).
		WithTextColor(charts.ColorBlack)
```