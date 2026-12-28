# WebChartTimeAggregationTypes

One of `"equalIntervalsFromEndTime"`, `"equalIntervalsFromStartTime"`,
`NA`.

## Usage

``` r
WebChartTimeAggregationTypes(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"equalIntervalsFromEndTime"`,
  `"equalIntervalsFromStartTime"`, `NA`.

## Value

An object of class `WebChartTimeAggregationTypes`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartTimeAggregationTypes("equalIntervalsFromEndTime")
#> <arcgisviz::WebChartTimeAggregationTypes>
#>  @ value   : chr "equalIntervalsFromEndTime"
#>  @ variants: chr [1:2] "equalIntervalsFromEndTime" "equalIntervalsFromStartTime"
#>  @ allow_na: logi TRUE
```
