# ModelTypes

The `@arcgis/charts-components` chart-type strings accepted by
`createModel()`, e.g. `"barChart"`, `"lineChart"`, `"scatterplot"`.

## Usage

``` r
ModelTypes(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"barChart"`, `"lineChart"`,
  `"comboBarLineChart"`, `"boxPlot"`, `"pieChart"`, `"scatterplot"`,
  `"histogram"`, `"gauge"`, `"radarChart"`, `"heatChart"`, `NA`.

## Value

An object of class `ModelTypes`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
ModelTypes("barChart")
#> <arcgisviz::ModelTypes>
#>  @ value   : chr "barChart"
#>  @ variants: chr [1:10] "barChart" "lineChart" "comboBarLineChart" "boxPlot" ...
#>  @ allow_na: logi TRUE
```
