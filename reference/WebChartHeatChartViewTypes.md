# WebChartHeatChartViewTypes

One of `"SingleCalendarView"`, `"SequentialCalendarViews"`, `NA`.

## Usage

``` r
WebChartHeatChartViewTypes(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"SingleCalendarView"`,
  `"SequentialCalendarViews"`, `NA`.

## Value

An object of class `WebChartHeatChartViewTypes`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartHeatChartViewTypes("SingleCalendarView")
#> <arcgisviz::WebChartHeatChartViewTypes>
#>  @ value   : chr "SingleCalendarView"
#>  @ variants: chr [1:2] "SingleCalendarView" "SequentialCalendarViews"
#>  @ allow_na: logi TRUE
```
