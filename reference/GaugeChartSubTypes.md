# GaugeChartSubTypes

One of `"featureGauge"`, `"statisticGauge"`, `NA`.

## Usage

``` r
GaugeChartSubTypes(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"featureGauge"`, `"statisticGauge"`, `NA`.

## Value

An object of class `GaugeChartSubTypes`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
GaugeChartSubTypes("featureGauge")
#> <arcgisviz::GaugeChartSubTypes>
#>  @ value   : chr "featureGauge"
#>  @ variants: chr [1:2] "featureGauge" "statisticGauge"
#>  @ allow_na: logi TRUE
```
