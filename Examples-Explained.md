## Examples Overview

Examples are our primary method for demonstrating the starting point our use and configuration. For more advanced configuration review the other fields and descriptions of the structs used in our examples.

Our project currently has two levels of examples:
* [examples](https://github.com/go-analyze/charts/tree/main/examples) in our root of the project are the primary examples. These examples are the best representation of our library and what we are aiming to support and improve.
* [chartdraw/examples](https://github.com/go-analyze/charts/tree/main/chartdraw/examples) are examples using the underline implementation based off [wcharczuk/go-chart](https://github.com/wcharczuk/go-chart). These examples illustrate an alternative styling, which over time we aim to merge and unify with our `charts` package API.

## Specific Advanced Examples

Although we aim for our charts to look beautiful with minimal configuration, there are cases were alternative styling may improve the readability. When we are well aware of these use cases, we try to demonstrate the styling alternatives with an example.

### [line_chart-2](https://github.com/go-analyze/charts/blob/main/examples/line_chart-2/main.go)

This example is a more complicated form compared to [line_chart-1](https://github.com/go-analyze/charts/blob/main/examples/line_chart-1/main.go).  In this example data samples are much denser, resulting in more choices needed for labeling and styling. Some specific examples:
* `Title` and `Legend` [position is adjusted](https://github.com/go-analyze/charts/blob/54244835d5cb94f8316e5d4e19780f0f4b66b793/examples/line_chart-2/main.go#L38-L50) to ensure it's clear of the data. Additionally the Legend is made [vertical and with smaller text](https://github.com/go-analyze/charts/blob/54244835d5cb94f8316e5d4e19780f0f4b66b793/examples/line_chart-2/main.go#L46-L49) to use less space.
* A [custom color theme](https://github.com/go-analyze/charts/blob/54244835d5cb94f8316e5d4e19780f0f4b66b793/examples/line_chart-2/main.go#L35) is used.
* [Y axis labels were changed](https://github.com/go-analyze/charts/blob/54244835d5cb94f8316e5d4e19780f0f4b66b793/examples/line_chart-2/main.go#L62-L63) so that the axis is not too dense.
* Line [thickness and symbols](https://github.com/go-analyze/charts/blob/54244835d5cb94f8316e5d4e19780f0f4b66b793/examples/line_chart-2/main.go#L74-L75) were edited so that the lines look smooth for the data density