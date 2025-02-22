**Under Construction...**

This is a non-exhaustive list demonstrating the flexibility and wide range of features our chart library offers. If you want to see something, or want to ask if something is supported, ask by [opening an issue](https://github.com/go-analyze/charts/issues). 

# Chart Types

## Line Charts

### Basic Line Chart Example

A basic line chart visualizes data points connected by a continuous line, representing trends over time or another dimension.

[Basic Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-1-basic):

![line-chart-1-basic](https://github.com/user-attachments/assets/bbbff35c-9a6c-4518-8b3a-7cdf7ff5920e)

### Line Chart Point Symbols

Point symbols indicate specific data points on the line chart. They can be customized with different shapes such as circles, dots, squares, and diamonds using the `Symbol` field in the series configuration.

[Line Chart Symbol Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-5-symbols):
```go
opt.SeriesList[0].Symbol = charts.SymbolCircle
opt.SeriesList[1].Symbol = charts.SymbolDiamond
opt.SeriesList[2].Symbol = charts.SymbolSquare
opt.SeriesList[3].Symbol = charts.SymbolDot
```

![line-chart-5-symbols](https://github.com/user-attachments/assets/b9e2d0d5-43c4-4c0b-b1f4-5615c21b9207)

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

[Thick Smooth Line Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-7-mar):
```go
for i := range opt.SeriesList {
	opt.SeriesList[i].MarkPoint = charts.NewMarkPoint(charts.SeriesMarkTypeMax)
	opt.SeriesList[i].MarkLine = charts.NewMarkLine(charts.SeriesMarkTypeAverage)
	opt.SeriesList[i].MarkLine.ValueFormatter = func(v float64) string {
		return charts.FormatValueHumanizeShort(v, 1, false)
	}
}
```
![line-chart-7-mark](https://github.com/user-attachments/assets/afaa7a06-44a7-4cba-add9-0ff73bcc073f)

### Line Chart Fill Area

Filling the area under the line enhances visual distinction and can be enabled using `FillArea`. The transparency of the fill can be adjusted using `FillOpacity`, which accepts values from 0 (fully transparent) to 255 (fully opaque).

[Line Area Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-3-area):
```go
opt.FillArea = charts.Ptr(true)
opt.FillOpacity = 150
```
![line-chart-3-area](https://github.com/user-attachments/assets/4506979a-949d-465a-92d4-7dd6eaa2bf84)

### Stacked Series Line Charts

Stacked series line charts layer multiple datasets, with each subsequent series building on the previous one. Enabling `StackSeries` automatically enables area filling to help visualize cumulative trends.

[Line Stacked Series Example](https://github.com/go-analyze/charts/tree/main/examples/1-Painter/line_chart-2-stacked):
```go
StackSeries: charts.Ptr(true)
```
![line-chart-2-stacked](https://github.com/user-attachments/assets/2c35a531-e67d-4eed-a3b9-537f315bd19e)

### X-Axis Boundary Gap

The boundary gap determines if there should be space between the data and the edge of the chart. It can be controlled using `BoundaryGap`, with `charts.Ptr(true)` enabling padding around the data points.

<!-- TODO: Link and demonstrate line chart boundary gap -->

### Dual Y-Axis

Dual y-axis support allows for comparing different scales of data on the same chart. You can configure two separate y-axes using the `YAxis` slice in the chart options.

<!-- TODO: Link and demonstrate line chart with a left and right y-axis -->


## Scatter Charts

### Basic Scatter Chart Example

A scatter chart displays individual data points to show relationships between variables. It is useful for identifying correlations, clusters, and outliers. It is the only chart type which can accept multiple Y-Axis points for a single X-Axis position.

<!-- TODO: Link and demonstrate basic scatter chart example -->

### Scatter Chart Point Symbols

Scatter chart point symbols can be customized to improve readability and convey additional information. The `Symbol` property allows choosing between different shapes (`circle`, `dot`, `square`, `diamond`), while `SymbolSize` adjusts the size of points. These can be used to ensure legibility of your chart in a way that works with your data density.

<!-- TODO: Demonstrate how symbol shape and size can be used depending on the data density -->

### Trend Lines

Trend lines help reveal patterns in scatter plots by fitting a line through the data points. Supported trend line types include:
- "Moving Average": Smooths the data over a window of points
- "Linear": Fits a straight line to the data
- "Cubic": Creates a smooth curve that follows the data trends

Each trend line can be customized with different colors, line widths, and smoothing levels.

<!-- TODO: Link and demonstrate scatter chart trend line examples -->

## Bar Charts

### Basic Bar Chart Example

A basic bar chart represents categorical data with rectangular bars, where the length of each bar is proportional to the value it represents.

<!-- TODO: Link and demonstrate basic bar chart example -->

### Bar Width and Margins

Bar dimensions can be controlled using `BarWidth` for individual bar width and `BarMargin` for spacing between bars.

<!-- TODO: Demonstrate bar charts utilizing different margins -->

### Rounded Bar Caps

Bars can be styled with rounded tops by enabling `RoundedBarCaps`, giving the chart a softer visual appearance.

<!-- TODO: Demonstrate bar charts enabling rounded bar caps -->

### Label Positioning

Labels can be positioned at different locations relative to the bars using `SeriesLabelPosition`.

<!-- TODO: Demonstrate bar charts with different label positioning -->

### Stacked Series Bar Charts

Stacked bar charts combine multiple series into single bars that show cumulative totals. This is enabled using `StackSeries`, which layers each series on top of the previous one.

<!-- TODO: Link and demonstrate stacked series bar chart example -->

### Mark Points and Mark Lines

<!-- TODO: Link and demonstrate bar chart mark line example -->

<!-- TODO: Link and demonstrate bar chart mark point example -->


## Horizontal Bar Charts

### Basic Horizontal Bar Chart Example

A horizontal bar chart displays categories along the vertical axis with values extending horizontally.

<!-- TODO: Link and demonstrate basic horizontal bar chart example -->

### Bar Height and Margins

Horizontal bar dimensions can be controlled using `BarHeight` for individual bar height and `BarMargin` for spacing between bars.

<!-- TODO: Demonstrate horizontal bar charts utilizing different margins -->

### Mark Lines

Mark lines draw horizontal or vertical lines at specific data points, helping to highlight important values. These can be configured by setting the `HorizontalBarSeries.MarkLine` field.

<!-- TODO: Link and demonstrate horizontal bar chart mark line example -->

## Pie Charts

### Basic Pie Chart Example

A pie chart is a circular chart divided into slices, where each slice represents a proportion of the whole. Each section's angle corresponds to its percentage of the total value.

Unlike most charts (funnel being the other exception), the data series is not sampled. Instead each series has a single value. This charge highlights the relative sizes of different categories (ie Series) within a dataset.

<!-- TODO: Link and demonstrate basic pie chart example -->

### Radius Example

The radius of the pie chart can be set globally using `Radius` in the chart options or per-slice by setting the `Radius` field in individual `PieSeries.Radius` field.

<!-- TODO: Demonstrate a graph using different sizes of each slice relative to the slice proportion -->


## Radar Charts

### Basic Radar Chart Example

A radar chart, also known as a spider or web chart, is used to visualize multivariate data across multiple dimensions. Each axis represents a different variable, and data points are connected to form a polygon. This chart type is especially useful for comparing multiple entities across a common set of metrics.

<!-- TODO: Link and demonstrate basic radar chart example -->


## Funnel Charts

### Basic Funnel Chart Example

A funnel chart is used to represent data as progressively decreasing segments, often illustrating a process flow, such as sales conversion rates or user drop-offs. The widest part represents the initial stage, with subsequent stages narrowing down based on their respective values.

<!-- TODO: Link and demonstrate basic funnel chart example -->


## Tables

### Basic Table Chart Example

<!-- TODO: Link and demonstrate basic table example -->


# Common Chart Configuration

## Title

### Basic Title Example

Charts can display a title and subtext using the `Title` field in chart options.

<!-- TODO: Demonstrate basic title example -->

#### Title Positioning

Titles can be positioned anywhere on the chart using the `Offset` field. They support both x and y offsets by percent, pixels, or name.

<!-- TODO: Demonstrate different title positions -->


## Legend

### Basic Legend Example

The legend shows labels for each series, helping users correlate colors to data.

<!-- TODO: Demonstrate basic legend example -->

### Vertical Legend Layout and Alignment

Change the legend orientation using the `Vertical` field. This is particularly useful for long series lists.

<!-- TODO: Demonstrate vertical legend layout -->

### Legend Positioning

Legends can be positioned anywhere on the chart using the `Offset` field, or use standard positions like 'left', 'right', 'top', or 'bottom'.

<!-- TODO: Demonstrate different legend positions -->


## X-Axis

### Basic X-Axis Example

The X-Axis shows the start and end of your data samples.

<!-- TODO: Demonstrate basic x-axis example -->

### Axis Position

Position the x-axis at the top or bottom of the chart using the `Position` field.

<!-- TODO: Demonstrate different x-axis positions -->

### Label Rotation and Fonts

Rotate x-axis labels by a specified radian value using `LabelRotation`. Useful for long labels that might overlap.

<!-- TODO: Demonstrate label rotation example -->

## Y-Axis

### Basic Y-Axis Example

The Y-Axis typically shows the scale of your data.

<!-- TODO: Link and demonstrate basic y-axis example -->

### Custom Label Format

You can change how the axis labels are created using a ValueFormatter.

<!-- TODO: Demonstrate custom y-axis labels example -->

### Axis Position

Position the y-axis on the left or right side of the chart using the `Position` field.

<!-- TODO: Demonstrate different y-axis positions -->

### Value Range and Label Frequency

Our library tries to pick a minimum and maximum value which clearly shows the scale of the data, as well as produces human friendly unit or scale.

You can explicitly set the minimum and maximum values for the y-axis using the `Min` and `Max` fields to better control this. You can also hint to the library how many labels should be rendered.

<!-- TODO: Demonstrate value range example -->

## Themes

Themes offer the ability to configure the color styling across your charts.

### Built In Themes

#### `light`

<!-- TODO: Show theme example -->

#### `dark`

<!-- TODO: Show theme example -->

#### `vivid-light`

<!-- TODO: Show theme example -->

#### `vivid-dark`

<!-- TODO: Show theme example -->

#### `ant`

<!-- TODO: Show theme example -->

#### `grafana`

<!-- TODO: Show theme example -->

#### `nature-light`

<!-- TODO: Show theme example -->

#### `nature-dark`

<!-- TODO: Show theme example -->

#### `retro`

<!-- TODO: Show theme example -->

#### `ocean`

<!-- TODO: Show theme example -->

#### `slate`

<!-- TODO: Show theme example -->

#### `gray`

<!-- TODO: Show theme example -->

#### `winter`

<!-- TODO: Show theme example -->

#### `spring`

<!-- TODO: Show theme example -->

#### `summer`

<!-- TODO: Show theme example -->

#### `fall`

<!-- TODO: Show theme example -->

### Customizing Themes

Themes are designed to allow easy customization of specific features. For example the `winter` theme has a slightly blue background color. If you wanted it with a `white` background color you can easily adjust the theme using the following:

```go
theme := charts.GetTheme(charts.ThemeWinter).
		WithBackgroundColor(charts.ColorWhite)
```