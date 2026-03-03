This non-exhaustive list demonstrates our chart library's flexibility and feature range. To request a new feature [open an issue](https://github.com/go-analyze/charts/issues/new?template=feature_request.md).

# Output Formats

Charts can be rendered to `png` (default), `jpg`, or `svg` (XML vector image for web). Specify the output type when constructing the `Painter`. For example, to render a `jpg` file:
```go
p := charts.NewPainter(charts.PainterOptions{
	OutputFormat: charts.ChartOutputJPG,
	Width:        800,
	Height:       600,
})
```
# Chart Types

Supported chart types: `line`, `scatter`, `bar`, `horizontal bar`, `pie`, `doughnut`, `radar`, `funnel`, `candlestick`, `violin` and `table`.

## Line Charts

### Basic Line Chart Example

A line chart visualizes data points connected by a continuous line, showing trends over time or another dimension.

[Basic Line Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-1-basic):

![line-chart-1-basic](https://github.com/user-attachments/assets/bbbff35c-9a6c-4518-8b3a-7cdf7ff5920e)

### Line Chart Point Symbols

Point symbols mark data points on the line. Customize shapes (`circle`, `dot`, `square`, `diamond`, `none`) using the `Symbol` field in the series configuration.

[Line Chart Symbol Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-2-symbols):
```go
opt.SeriesList[0].Symbol = charts.SymbolCircle
opt.SeriesList[1].Symbol = charts.SymbolDiamond
opt.SeriesList[2].Symbol = charts.SymbolSquare
opt.SeriesList[3].Symbol = charts.SymbolDot
```

![line-chart-2-symbols](https://github.com/user-attachments/assets/b9e2d0d5-43c4-4c0b-b1f4-5615c21b9207)

#### Smoothed Lines

Lines can be smoothed using `StrokeSmoothingTension` (0-1). Values near 0 create straight lines, values near 1 create heavily smoothed curves.

Adjust line thickness using `LineStrokeWidth`.

[Thick Smooth Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-3-smooth):
```go
opt.Symbol = charts.SymbolNone
opt.LineStrokeWidth = 4.0
opt.StrokeSmoothingTension = 0.9
```
![line-chart-6-smooth](https://github.com/user-attachments/assets/aee03de8-6a0b-49dd-80a9-85167b2b5c04)

### Mark Points and Mark Lines

Mark points highlight specific data points, while mark lines draw horizontal lines at those points. Configure using `MarkPoint` or `MarkLine` on the `LineSeries` struct.

[Mark Point and Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-4-mark):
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

Fill the area under lines for enhanced visual distinction by setting the `FillArea` field. The transparency of the fill can be adjusted with `FillOpacity` (0-255: 0=fully transparent, 255=fully opaque).

[Line Area Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-5-area):
```go
opt.FillArea = charts.Ptr(true)
opt.FillOpacity = 150
```
![line-chart-5-area](https://github.com/user-attachments/assets/4506979a-949d-465a-92d4-7dd6eaa2bf84)

### Stacked Series Line Charts

Stacked series line charts layer multiple datasets, with each subsequent series building on top of the previous one. Enabling `StackSeries` automatically enables area filling to visualize cumulative trends.

Labels show original values, not summed values.

[Line Stacked Series Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-6-stacked):
```go
StackSeries: charts.Ptr(true)
```
![line-chart-6-stacked](https://github.com/user-attachments/assets/2c35a531-e67d-4eed-a3b9-537f315bd19e)

### X-Axis Boundary Gap

The boundary gap controls spacing between data and chart edges. Control using `BoundaryGap`, with `charts.Ptr(true)` enabling padding around data points.

[Line Chart Boundary Gap Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-7-boundary_gap):
```go
opt.XAxis.BoundaryGap = charts.Ptr(false)
```
![line-chart-7-boundary_gap](https://github.com/user-attachments/assets/ccf8dae9-5055-473a-8c71-c47ec3ae590a)

### Dual Y-Axis

Dual y-axes helps in comparing different data scales on the same chart. Configure a second y-axis by specifying two entries on the `YAxis` slice in chart options.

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

A scatter chart displays individual data points to show relationships between variables. Useful for identifying correlations, clusters, and outliers. Scatter charts are the only chart type accepting multiple y-axis points for a single x-axis position.

[Basic Scatter Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/scatter_chart-1-basic):

![scatter-chart-1-basic](https://github.com/user-attachments/assets/edc44b6e-381c-431e-b25d-f74cc1ce3402)


### Scatter Chart Point Symbols

Customize point symbols for improved readability. `Symbol` sets the shape (`circle`, `dot`, `square`, `diamond`), and `SymbolSize` adjusts the size. Use these to ensure chart legibility based on data density.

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

Customize each trend line with different colors, widths, and smoothing levels.

Mark Lines are also supported as shown in `Line Charts` above.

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

A bar chart represents categorical data with rectangular bars. Bar length is proportional to the value it represents.

[Basic Bar Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-1-basic):

![bar-chart-1-basic](https://github.com/user-attachments/assets/6340235b-b685-457a-bc5b-54760dbd1376)

### Bar Width and Margins

Control bar dimensions using `BarWidth` for individual width and `BarMargin` for spacing between bars.

[Bar Size and Margin Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-2-size_margin):
```go
opt.BarWidth = 4
```
```go
opt.BarMargin = charts.Ptr(0.0)
```
![bar-chart-4-size_margin](https://github.com/user-attachments/assets/050d321a-91b3-4ef3-83a2-8d653ac5bcc5)

### Rounded Bar Caps

Style bars with rounded tops using `RoundedBarCaps` for a softer visual appearance.

(see Label Positioning example below)
```go
opt.RoundedBarCaps = charts.Ptr(true)
```

### Label Positioning

Position labels at different locations relative to bars using `SeriesLabelPosition`.

[Bar Chart Series Label Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-3-label_position-round_caps):
```go
opt.SeriesLabelPosition = charts.PositionBottom
```
![bar-chart-3-label_position](https://github.com/user-attachments/assets/ff657d19-dd43-4634-97d0-db21079a4dbb)

### Mark Points and Mark Lines

Configure Mark Points and Mark Lines on bar charts similar to Line and Scatter charts.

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

Stacked bar charts combine multiple series into single bars showing cumulative totals. Enable using `StackSeries`, which layers each series on top of the previous one.

[Bar Chart Stacked Series Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/bar_chart-5-stacked):
```go
opt.StackSeries = charts.Ptr(true)
```
![bar-chart-5-stacked](https://github.com/user-attachments/assets/3572e215-fd42-41e2-b6ab-780979f1e5e5)


## Horizontal Bar Charts

### Basic Horizontal Bar Chart Example

A horizontal bar chart displays categories along the vertical axis with horizontal value extensions.

[Basic Horizontal Bar Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/horizontal_bar_chart-1-basic):

![horizontal-bar-chart-1-basic](https://github.com/user-attachments/assets/cf0100fd-b962-46d9-87fa-ae5c0a6f612e)

### Bar Height and Margins

Control horizontal bar dimensions using `BarHeight` for individual height and `BarMargin` for spacing between bars.

[Horizontal Bar Size and Margin Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/horizontal_bar_chart-2-size_margin):
```go
opt.BarHeight = 4
opt.BarMargin = charts.Ptr(0.0)
```
![horizontal_bar-chart-2-size_margin](https://github.com/user-attachments/assets/4689dd4b-c27e-47b5-ac01-9416972a7535)

### Mark Lines

Mark lines draw lines at specific data points to highlight important values. Configure through `HorizontalBarSeries.MarkLine`.

[Horizontal Bar Chart Mark Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/horizontal_bar_chart-3-mark):
```go
opt.SeriesList[0].MarkLine.AddLines(charts.SeriesMarkTypeMax)
opt.SeriesList[1].MarkLine.AddLines(charts.SeriesMarkTypeMax)
```
![horizontal-bar-chart-3-mark](https://github.com/user-attachments/assets/79279adc-aab3-4532-9a05-d070bf544433)


## Pie Charts

### Basic Pie Chart Example

A pie chart is a circular chart divided into slices, where each slice represents a proportion of the whole. Each section's angle corresponds to its percentage of the total value.

Unlike most charts (funnel being the exception), data series are not sampled. Each series has a single value. This chart highlights relative sizes of different categories within a dataset.

[Basic Pie Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/pie_chart-1-basic):

![pie-chart-1-basic](https://github.com/user-attachments/assets/7dc967a5-90e0-4717-86ce-da990e719785)

### Radius Example

Set the pie chart radius globally with `Radius` in chart options or per-slice with the `PieSeries.Radius` field.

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

Configure gaps between slice segments using the `SegmentGap` field.

[Pie Chart Segment Gap Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/pie_chart-3-gap):
```go
opt.SegmentGap = 16
```
![pie-chart-3-gap](https://github.com/user-attachments/assets/107ca11a-e763-43bc-98a1-bf56578d9652)


## Doughnut Charts

### Basic Doughnut Chart Example

A doughnut chart is a pie chart with the center cut out, displaying series in a ring. For series with few items, it provides a more concise option than pie charts.

[Basic Doughnut Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/doughnut_chart-1-basic):

![doughnut-chart-1-basic](https://github.com/user-attachments/assets/fd238a01-d7ad-4fad-9ab8-2cd121d02580)

### Center Labels

The doughnut center can display labels, allowing for a more compact chart layout.

[Doughnut Chart Styles Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/doughnut_chart-2-styles):
```go
opt.CenterValues = "labels"
```
![doughnut-chart-2-styles-labels](https://github.com/user-attachments/assets/eb45d8ba-3f71-4b88-ac05-c6b49cc91524)

### Segment Gap Example

Configure a gap between segments using the `SegmentGap` field.

[Doughnut Chart Styles Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/doughnut_chart-2-styles):
```go
opt.SegmentGap = 16
```
![doughnut-chart-2-styles-gap](https://github.com/user-attachments/assets/52e47906-5d9a-4c4c-9fb8-0c6a0af77627)


## Radar Charts

### Basic Radar Chart Example

A radar chart (spider or web chart) visualizes multivariate data across multiple dimensions. Each axis represents a variable, and points are connected to form a polygon. Especially useful for comparing entities across common metrics.

[Basic Radar Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/radar_chart-1-basic):

![radar-chart-1-basic](https://github.com/user-attachments/assets/8123c8be-9f27-4802-8d55-ff41463ee381)


## Candlestick Charts

### Basic Candlestick Chart Example

A candlestick chart displays OHLC (Open, High, Low, Close) data to visualize price movements over time. Each candlestick shows the opening and closing prices as a body, with wicks extending to show the high and low prices. Commonly used in financial markets for technical analysis.

[Basic Candlestick Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/candlestick_chart-1-basic):

![candlestick-chart-1-basic](https://github.com/user-attachments/assets/candlestick-chart-basic)

<img width="600" height="400" alt="candlestick_basic" src="https://github.com/user-attachments/assets/9f06adf3-ea7c-49fa-ae9c-422c1bdfdab4" />

### Pattern Detection

Automatic detection of common candlestick patterns helps identify potential market reversals and continuations.

[Pattern Detection Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/candlestick_chart-4-patterns):
```go
opt.SeriesList[0].PatternConfig = (&charts.CandlestickPatternConfig{}).
    WithPatternsCore() // Enable core patterns
// Or use WithPatternsAll() for all patterns
```

### Candlestick Aggregation

Aggregate candlestick data from smaller time periods into larger ones. Useful for viewing different time frames of the same data, such as converting 1-minute candles to 5-minute or hourly candles.

[Aggregation Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/candlestick_chart-5-aggregation):
```go
minuteSeries := charts.CandlestickSeries{Data: minuteData, Name: "1-Minute"}
fiveMinuteSeries := charts.AggregateCandlestick(minuteSeries, 5)
```
<img width="600" height="400" alt="candlestick_aggregation" src="https://github.com/user-attachments/assets/67b766c0-1287-4ca3-a2f9-a9348d139493" />

## Funnel Charts

### Basic Funnel Chart Example

A funnel chart represents data as progressively decreasing segments, often illustrating process flows like sales conversion rates or user drop-offs. The widest part represents the initial stage, with subsequent stages narrowing based on values.

[Basic Funnel Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/funnel_chart-1-basic):

![funnel-chart-1-basic](https://github.com/user-attachments/assets/cc440472-c43a-493f-8b62-e6fc3c834ee8)

## Heat Map Charts

### Basic Heat Map Chart Example

A heat map visualizes data density and patterns using color gradients. Useful for identifying trends, correlations, and outliers in large datasets.

[Basic Heat Map Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/heat_map-1-basic):

![heat-map-chart-1-basic](https://github.com/user-attachments/assets/60337120-dba4-4de9-bf34-793371f6ca2c)

## Violin Charts

### Basic Violin Chart Example

A violin chart allows you to show effectively 4 dimensions. Two halves allow you to show two populations as they fit into given buckets. A common example are population pyramids which show the age of a population for Men and Women.

[Basic Violin Chart Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/violin_chart-1-basic):

![violin-chart-1-basic](https://github.com/user-attachments/assets/39ec522a-ab42-4aa1-a04d-3a1efaee6018)

## Tables

### Basic Table Chart Example

Our go module can also be used to generate tables, which can either be used alone or rendered on the same painter as the chart to help detail your data values.

[Basic Table Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/table-1):

![table-1](https://github.com/user-attachments/assets/75f70b6e-0e09-474f-b1c5-584447609574)


# Common Chart Configuration

## Title

### Basic Title Example

Display chart titles and subtext using the `Title` field in chart options.

```go
opt.Title = charts.TitleOption{
	Text:             "Rainfall vs Evaporation",
	Subtext:          "(Fake Data)",
	FontStyle:        charts.NewFontStyleWithSize(16),
	SubtextFontStyle: charts.NewFontStyleWithSize(10),
}
```

#### Title Positioning

Position titles with the `Offset` field, using percent, pixels, or name.

```go
opt.Title.Offset = charts.OffsetCenter
```


## Legend

### Basic Legend Example

The legend shows series labels, helping users correlate colors to data.

```go
opt.Legend = charts.LegendOption{
	SeriesNames: []string{
		"Search Engine", "Direct", "Email", "Union Ads", "Video Ads",
	},
	FontStyle: charts.NewFontStyleWithSize(10),
}
```

### Vertical Legend Layout and Alignment

Change legend orientation with the `Vertical` field. Particularly useful for long series lists.

```go
opt.Legend.Vertical = charts.Ptr(true)
```

(See above examples: [Scatter](https://github.com/go-analyze/charts/wiki/Feature-Overview#trend-lines-and-mark-lines), [Pie](https://github.com/go-analyze/charts/wiki/Feature-Overview#basic-pie-chart-example))

### Legend Positioning

Position legends with the `Offset` field with standard positions (`left`, `right`, `top`, `bottom`), percentages, or absolute values. Constants like `OffsetCenter` or `OffsetRight` simplify common cases.

```go
opt.Legend.Offset: charts.OffsetStr{
	Left: "80%",
	Top:  charts.PositionBottom,
}
```

(See above examples: [Scatter](https://github.com/go-analyze/charts/wiki/Feature-Overview#trend-lines-and-mark-lines), [Pie](https://github.com/go-analyze/charts/wiki/Feature-Overview#basic-pie-chart-example))

## X-Axis

### X-Axis Title

Optionally specify a title to be rendered below the x-axis.
```go
opt.XAxis.Title = "x-axis"
opt.XAxis.TitleFontStyle.FontColor = ColorNavy
opt.XAxis.TitleFontStyle.FontSize = 18
```
![line-xaxis_title](https://github.com/user-attachments/assets/444dc7b7-1cb6-4e9a-9693-827cf90fed94)

### Label Rotation and Fonts

Rotate x-axis labels using `LabelRotation` (radian value). Useful for long labels that might overlap.

[Custom Line Chart](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-9-custom):
```go
opt.XAxis.LabelRotation = charts.DegreesToRadians(45)
```
![line-chart-9-custom](https://github.com/user-attachments/assets/fdb272ad-c526-4de1-b1ec-343c5c8b6279)


## Y-Axis

### Y-Axis Title

Optionally specify a title rendered left or right of the y-axis.
```go
opt.YAxis[0].Title = "left y-axis"
opt.YAxis[0].TitleFontStyle.FontColor = ColorNavy
opt.YAxis[0].TitleFontStyle.FontSize = 18
opt.YAxis[1].Title = "right y-axis"
opt.YAxis[1].TitleFontStyle = opt.YAxis[0].TitleFontStyle
```
![line-yaxis_titles](https://github.com/user-attachments/assets/709e50d6-49c3-46a3-8bd1-d6e99a7810d1)

### Custom Label Format

Customize axis labels with a `ValueFormatter`.

```go
opt.YAxis[0].ValueFormatter = func(f float64) string {
	return charts.FormatValueHumanizeShort(f, 1, true)
}
```

### Value Range and Label Frequency

Our library selects minimum and maximum values that clearly show the data scale and produce human-friendly units.

Explicitly set y-axis minimum and maximum values using `Min` and `Max` fields for better control. You can also hint to the library how many labels should be rendered.

```go
opt.YAxis[0].Min = charts.Ptr(0.0)
opt.YAxis[0].LabelCount = charts.Ptr(6)
```


## Series Data Labels

Series data labels allow you to display values directly on chart elements, providing immediate context for data points. Labels can be shown or hidden on a per-series basis and support extensive formatting customization through the `LabelFormatter` on the `SeriesLabel` struct.

### Basic Label Control

Control label visibility using the `Show` field in `SeriesLabel`:

```go
opt.SeriesList[0].Label.Show = charts.Ptr(true)  // Show labels
opt.SeriesList[1].Label.Show = charts.Ptr(false) // Hide labels
```

### Label Formatting with LabelFormatter

The `LabelFormatter` provides complete control over label content and per-point styling. It's a function that takes the data point index, series name, and value, returning the label text and optional styling.

```go
opt.SeriesList[0].Label.LabelFormatter = func(index int, name string, val float64) (string, *charts.LabelStyle) {
    return fmt.Sprintf("%.1f", val), &charts.LabelStyle{
        FontStyle: charts.FontStyle{FontColor: charts.ColorRed},
    }
}
```

### Built-in LabelFormatter Helpers

The library provides several pre-built formatters for common use cases:

#### Threshold Filtering
- **`LabelFormatterThresholdMin(threshold)`**: Only shows labels for values above the specified threshold
- **`LabelFormatterThresholdMax(threshold)`**: Only shows labels for values at or below the specified threshold

#### Top N Values
- **`LabelFormatterTopN(values, n)`**: Shows labels only for the top N highest values in the dataset

[Top N Labels Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/scatter_chart-4-top_n_labels):

<img width="640" height="400" alt="scatter-chart-4-top-n-labels" src="https://github.com/user-attachments/assets/b8b1485e-a17a-404a-8884-3456c85ebc25" />

#### Gradient Label Colors
- **`LabelFormatterGradientGreenRed(values)`**: Colors labels from green (minimum) to red (maximum)
- **`LabelFormatterGradientRedGreen(values)`**: Colors labels from red (minimum) to green (maximum)
- **`LabelFormatterGradientColor(values, colors...)`**: Colors labels with a custom gradient between multiple colors

[Gradient Label Colors Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-10-gradient_labels):

<img width="640" height="400" alt="line-chart-10-gradient-labels" src="https://github.com/user-attachments/assets/0ed188d4-7f15-4971-8bf4-478e77d2959c" />

### Advanced Label Styling

Individual labels can override default styling by returning a `LabelStyle` from the `LabelFormatter`. This includes:

- Font properties (color, size, family)
- Background colors with optional corner radius
- Border styling (color and width)

```go
opt.SeriesList[0].Label.LabelFormatter = func(index int, name string, val float64) (string, *charts.LabelStyle) {
    return fmt.Sprintf("%.1f", val), &charts.LabelStyle{
        FontStyle:       charts.FontStyle{FontColor: charts.ColorWhite},
        BackgroundColor: charts.ColorBlue,
        CornerRadius:    4,
        BorderColor:     charts.ColorNavy,
        BorderWidth:     1.0,
    }
}
```

## Layouts for Multiple Charts

When creating dashboards or reports with multiple charts, layout builders eliminate the need for manual coordinate calculations or combining rendered images.

### Grid-Based Layout

The grid-based approach is the easiest way to create aligned, structured layouts. Define a grid with fixed columns and rows, then position cells within that grid.

[Multiple Charts Layout Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/multiple_charts-1):

```go
painters, err := p.LayoutByGrid(2, 2).     // 2 columns, 2 rows
    CellAt("topCenter", 0, 0).Span(2, 1).  // Name cell 0,0 topCenter and span across both columns
    CellAt("bottomLeft", 0, 1).            // Name cell 0,1 bottomLeft
    CellAt("bottomRight", 1, 1).           // Name cell 1,1 bottomRight
    Build()
```

<img width="600" height="450" alt="multiple-charts-1" src="https://github.com/user-attachments/assets/168e38a8-af60-412e-ab0b-fb73977d9fb3" />

### Row-Based Layout

The row-based approach provides more flexibility for progressive layouts, particularly when vertical alignment is not desired.

```go
painters, err := p.LayoutByRows().
    // First row: single column, 300px height
    Height("300").Columns("topCenter").
    // Second row: three equal columns that occupy the remaining vertical space
    Row().Columns("bottomLeft", "bottomCenter", "bottomRight").
    Build()
```

## Themes

Themes offer the ability to configure the color styling across your charts.

### Built-in Light Themes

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

### Built-in Dark Themes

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

Themes are designed for easy customization. For example, the `winter` theme has a light blue background and blue text. To use a `white` background with black text, adjust the theme as follows:

```go
theme := charts.GetTheme(charts.ThemeWinter).
		WithBackgroundColor(charts.ColorWhite).
		WithTextColor(charts.ColorBlack)
```
