# Radar chart

Draws a line chart on a circular axis, so the first and last `x` values
meet. Aggregates and groups exactly as
[`arc_line()`](https://r.esri.com/arcgisviz/reference/arc_line.md) does.

## Usage

``` r
arc_radar(.data, x, y, area = NULL, point_size = NULL)

set_radar(chart, ..., area = NULL, point_size = NULL)
```

## Arguments

- .data:

  Defines which data frame the chart draws its fields from.

- x, y:

  Defines which columns supply the bar positions and heights.

- area:

  default `NULL`. Defines whether the chart fills each shape with its
  line colour at 25% opacity.

- point_size:

  default `NULL`. Defines the size, in pixels, of the point the chart
  draws at each value. The client draws them at 4 by default.

- chart:

  Defines which chart to modify.

- ...:

  These dots are for future extensions and must be empty.

## Value

An `ArcChart`.

## Details

Use `set_radar()` to set the same options on a chart you started with
[`set_type()`](https://r.esri.com/arcgisviz/reference/set_type.md).

## Examples

``` r
df <- data.frame(month = c("jan", "feb", "mar"), rain = c(1, 5, 3))

arc_radar(df, month, rain)
arc_radar(df, month, rain, area = TRUE, point_size = 8)
```
