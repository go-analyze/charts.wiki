This page serves as a migration guide for updating from the archived [`wcharczuk/go-chart`](https://github.com/wcharczuk/go-chart) project to the current version of `go-analyze/charts`, using the included `chartdraw` package.

## Current Fork Status

Users of `wcharczuk/go-chart` can switch to our project with minimal code changes and continue rendering their graphs in the same way. The entire contents of `wcharczuk/go-chart` are included under the [`chartdraw`](https://github.com/go-analyze/charts/tree/main/chartdraw) package.

We have been carefully reviewing `wcharczuk/go-chart`, focusing on adding testing and fixing bugs. API changes have primarily focused on the root `charts` package. Changes to the `chartdraw` package have been minimal and will likely remain so for a long time as we continue expanding `charts`. Eventually, we aim to unify the APIs, but first, we want to ensure we fully and clearly understand the advantages provided by `go-chart`.

If you're migrating, we'd love to hear from you. Open an [Issue](https://github.com/go-analyze/charts/issues) and let us know what you liked about `wcharczuk/go-chart`, as well as anything you do or do not like about our `charts` configuration or the styling of our graphs.

## Code changes to use our `chartdraw` package

* `RendererProvider` no longer returns an error. Calling `PNG(int, int) Renderer` or `SVG(int, int) Renderer` to construct a Renderer now can be done without needing to check for any errors. There is no risk of panic or unchecked errors in this change.

* `Font` configuration has been moved out as top-level fields of `Style` and instead requires the `FontStyle` struct to be initialized to define font specifics (see PR [#15](https://github.com/go-analyze/charts/pull/15)).

* `drawing.ColorFromRGB` has been removed. Use `drawing.ColorFromRGBA` to parse both RGB and RGBA strings. A more flexible parsing API is also available from `charts.ParseColor`, accepting RGB, RGBA, hex, and common color names. (See [this commit](https://github.com/go-analyze/charts/commit/4f84a1d63ffbac53488ffde8ef701a4fc53ecf2d#diff-f4a08e7168c60513392203fac76f80b8880c661ebed1dfa982f0fa842f38c148))
