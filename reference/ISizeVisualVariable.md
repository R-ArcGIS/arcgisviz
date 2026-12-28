# ISizeVisualVariable

A continuous size mapping carried on a renderer. This is what
[`add_layer()`](https://r.esri.com/arcgisviz/reference/add_layer.md)
builds for a numeric `size` column.

## Value

An object of class `ISizeVisualVariable`.

## Examples

``` r
ISizeVisualVariable(
  field = "POPULATION",
  stops = list(
    ISizeStop(value = 1e5, size = 6),
    ISizeStop(value = 9e6, size = 36)
  ),
  legendOptions = ILegendOptions(title = "Population")
)
#> <arcgisviz::ISizeVisualVariable>
#>  @ type                : chr "sizeInfo"
#>  @ field               : chr "POPULATION"
#>  @ stops               : List of 2
#>  .. $ : <arcgisviz::ISizeStop>
#>  ..  ..@ value: num 1e+05
#>  ..  ..@ size : num 6
#>  ..  ..@ label: chr NA
#>  .. $ : <arcgisviz::ISizeStop>
#>  ..  ..@ value: num 9e+06
#>  ..  ..@ size : num 36
#>  ..  ..@ label: chr NA
#>  @ minSize             : num NA
#>  @ maxSize             : num NA
#>  @ minDataValue        : num NA
#>  @ maxDataValue        : num NA
#>  @ valueExpression     : chr NA
#>  @ valueExpressionTitle: chr NA
#>  @ normalizationField  : chr NA
#>  @ legendOptions       : <arcgisviz::ILegendOptions>
#>  .. @ title     : chr "Population"
#>  .. @ showLegend: logi NA
#>  .. @ order     : <arcgisviz::ILegendOptionsOrder>
#>  .. .. @ value   : chr NA
#>  .. .. @ variants: chr [1:2] "ascendingValues" "descendingValues"
#>  .. .. @ allow_na: logi TRUE
```
