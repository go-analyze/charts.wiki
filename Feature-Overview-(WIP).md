**Under Construction...**

This is a non-exhaustive list demonstrating the flexibility and wide range of features our chart library offers. If you want to see something, or want to ask if something is supported, ask by [opening an issue](https://github.com/go-analyze/charts/issues). 

# Chart Types

## Line Charts

### Basic Line Chart Example

A basic line chart visualizes data points connected by a continuous line, representing trends over time or another dimension.

<!-- TODO: Link and demonstrate basic line chart example -->

### Line Chart Point Symbols

Point symbols indicate specific data points on the line chart. They can be customized with different shapes such as circles, dots, squares, and diamonds.

<!-- TODO: Demonstrate different symbols -->

### Line Chart Line Configuration

Line configuration options allow customization of the chart's appearance, including thickness and smoothness.

#### Line Thickness

The width of the line can be adjusted using `LineStrokeWidth` to emphasize or de-emphasize trends.

<!-- TODO: Demonstrate line thickness -->

#### Smoothed Lines

Lines can be smoothed using `StrokeSmoothingTension`, which controls the curvature of the line between data points.

<!-- TODO: Demonstrate smoothed lines -->

### Line Chart Fill Area

Filling the area under the line enhances visual distinction and can be enabled using `FillArea` with adjustable opacity via `FillOpacity`.

<!-- TODO: Link and demonstrate line chart fill area example -->

### Stacked Series Line Charts

Stacked series line charts layer multiple datasets, with each subsequent series building on the previous one. Enabling `StackSeries` automatically enables area filling, helping to visualize cumulative trends.

<!-- TODO: Link and demonstrate stacked series line chart example -->

### Mark Points and Mark Lines

<!-- TODO: Link and demonstrate line chart mark line example -->

<!-- TODO: Link and demonstrate line chart mark point example -->

### X-Axis Boundary Gap

<!-- TODO: Link and demonstrate line chart boundary gap -->

### Dual Y-Axis

<!-- TODO: Link and demonstrate line chart with a left and right y-axis -->


## Scatter Charts

### Basic Scatter Chart Example

A scatter chart displays individual data points to show relationships between variables. It is useful for identifying correlations, clusters, and outliers. It is the only chart type which can accept multiple Y-Axis points for a single X-Axis position.

<!-- TODO: Link and demonstrate basic scatter chart example -->

### Scatter Chart Point Symbols

Scatter chart point symbols can be customized to improve readability and convey additional information. The `Symbol` property allows choosing between different shapes (`circle`, `dot`, `square`, `diamond`), while `SymbolSize` adjusts the size of points. These can be used to ensure legibility of your chart in a way that works with your data density.

<!-- TODO: Demonstrate how symbol shape and size can be used depending on the data density -->

### Trend Lines

Trend lines help reveal patterns in scatter plots by fitting a line through the data points. We support "Moving Average", "Linear" and "Cubic" trend lines as a way to help improve the legibility of your data.

<!-- TODO: Link and demonstrate scatter chart trend line examples -->


## Bar Charts

### Basic Bar Chart Example

A basic bar chart represents categorical data with rectangular bars, where the length of each bar is proportional to the value it represents.

<!-- TODO: Link and demonstrate basic bar chart example -->

### Bar Width and Margins

Bar width and spacing between bars can be adjusted using `BarWidth` and `BarMargin` to control visual density and readability.

<!-- TODO: Demonstrate bar charts utilizing different margins -->

### Rounded Bar Caps

Bars can be styled with rounded tops by enabling `RoundedBarCaps`, giving the chart a softer visual appearance.

<!-- TODO: Demonstrate bar charts enabling rounded bar caps -->

### Label Positioning

Labels can be positioned at different locations relative to the bars using `SeriesLabelPosition`.

<!-- TODO: Demonstrate bar charts with different label positioning -->

### Stacked Series Bar Charts

Stacked bar charts allow multiple series to be layered on top of each other, visually representing cumulative totals. Enabling `StackSeries` merges series into a single stacked bar.

<!-- TODO: Link and demonstrate stacked series bar chart example -->

### Mark Points and Mark Lines

<!-- TODO: Link and demonstrate bar chart mark line example -->

<!-- TODO: Link and demonstrate bar chart mark point example -->


## Horizontal Bar Charts

### Basic Horizontal Bar Chart Example

A horizontal bar chart is a variation of the standard bar chart where categories are displayed along the vertical axis and values extend horizontally. 

<!-- TODO: Link and demonstrate basic horizontal bar chart example -->

### Bar Height and Margins

Bar height and spacing between bars can be adjusted using `BarHeight` and `BarMargin` to control visual density and readability.

<!-- TODO: Demonstrate horizontal bar charts utilizing different margins -->

### Mark Lines

<!-- TODO: Link and demonstrate horizontal bar chart mark line example -->


## Pie Charts

### Basic Pie Chart Example

A pie chart is a circular chart divided into slices, where each slice represents a proportion of the whole. It is commonly used to show percentage distributions and highlight the relative sizes of different categories within a dataset.

<!-- TODO: Link and demonstrate basic pie chart example -->

### Radius Example

<!-- TODO: Describe how the global radius can be set using the `Radius` field -->

<!-- TODO: Describe how the radius can be set per value -->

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

<!-- TODO: expand title options -->

## Legend

<!-- TODO: expand legend options -->

## X-Axis

<!-- TODO: expand x-axis options -->

## Y-Axis

<!-- TODO: expend y-axis options -->


# Themes

Themes offer the ability to configure the color styling across your charts.

## Built In Themes

Our built in themes are: `light`, `dark`, `vivid-light`, `vivid-dark`, `ant`, `grafana`

<!-- TODO: Show theme examples -->

## Customizing Themes

<!-- TODO: Describe how to customize themes -->

<!-- TODO: Code example of theme customization -->