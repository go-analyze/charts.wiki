This page serves as the migration guide of how to update from the archived [`wcharczuk/go-chart`](https://github.com/wcharczuk/go-chart) project to the current version of `go-analyze/charts`. Once complete, future update instructions will be provided in the [go-analyze/charts Version Migration Guide](https://github.com/go-analyze/charts/wiki/Version-Migration-Guide)

## Current fork support status

Users of `wcharczuk/go-chart` can switch to our project with minimal code changes and render their graphs in the same way they have been. The entire contents from `wcharczuk/go-chart` is included under the [`chartdraw`](https://github.com/go-analyze/charts/tree/main/chartdraw) package.

We have been carefully reviewing `wcharczuk/go-chart`, with a focus on adding testing and fixing bugs. We have been focused on the API under the `charts` package, so API changes to our `chartdraw` package have been only as necessary. Eventually we have the goal of unifying the API's, but we want to ensure we have a clear understanding of the advantages `go-chart` provided first.

If you're migrating, we would love to hear from you.  Open an [Issue](https://github.com/go-analyze/charts/issues) and tell us about what you liked about `wcharczuk/go-chart`, and if there is anything you do or do not like about our `charts` configuration, or the styling of our graphs.

## Code changes to use our `chartdraw` package

* `Font` configuration has been moved out as top level fields of `Style`, and instead requires the `FontStyle` struct to be initialized to define Font specifics. (see PR [#15](https://github.com/go-analyze/charts/pull/15))

* `drawing.ColorFromRGB` has been deprecated, use `drawing.ColorFromRGBA` to parse both rgb and rgba strings. A more flexible parsing API is also available from `charts.ParseColor`, accepting rgb, rgba, hex, and common color names. (See [this commit](https://github.com/go-analyze/charts/commit/4f84a1d63ffbac53488ffde8ef701a4fc53ecf2d#diff-f4a08e7168c60513392203fac76f80b8880c661ebed1dfa982f0fa842f38c148))