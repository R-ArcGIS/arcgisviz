# WebChartRadarChartAxisLabelsOrientation

One of `"radial"`, `"circular"`, `"horizontal"`, `NA`.

## Usage

``` r
WebChartRadarChartAxisLabelsOrientation(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"radial"`, `"circular"`, `"horizontal"`,
  `NA`.

## Value

An object of class `WebChartRadarChartAxisLabelsOrientation`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartRadarChartAxisLabelsOrientation("radial")
#> <arcgisviz::WebChartRadarChartAxisLabelsOrientation>
#>  @ value   : chr "radial"
#>  @ variants: chr [1:3] "radial" "circular" "horizontal"
#>  @ allow_na: logi TRUE
```
