# WebChartDirectionalDataOrderOrderType

One of `"arcgis-charts-category"`, `"arcgis-charts-mean"`,
`"arcgis-charts-median"`, `"arcgis-charts-y-value"`, `NA`.

## Usage

``` r
WebChartDirectionalDataOrderOrderType(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"arcgis-charts-category"`,
  `"arcgis-charts-mean"`, `"arcgis-charts-median"`,
  `"arcgis-charts-y-value"`, `NA`.

## Value

An object of class `WebChartDirectionalDataOrderOrderType`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartDirectionalDataOrderOrderType("arcgis-charts-category")
#> <arcgisviz::WebChartDirectionalDataOrderOrderType>
#>  @ value   : chr "arcgis-charts-category"
#>  @ variants: chr [1:4] "arcgis-charts-category" "arcgis-charts-mean" ...
#>  @ allow_na: logi TRUE
```
