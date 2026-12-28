# SimpleMarkerSymbolStyle

One of `"esriSMSCircle"`, `"esriSMSCross"`, `"esriSMSDiamond"`,
`"esriSMSSquare"`, `"esriSMSTriangle"`, `"esriSMSX"`, `NA`.

## Usage

``` r
SimpleMarkerSymbolStyle(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"esriSMSCircle"`, `"esriSMSCross"`,
  `"esriSMSDiamond"`, `"esriSMSSquare"`, `"esriSMSTriangle"`,
  `"esriSMSX"`, `NA`.

## Value

An object of class `SimpleMarkerSymbolStyle`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
SimpleMarkerSymbolStyle("esriSMSCircle")
#> <arcgisviz::SimpleMarkerSymbolStyle>
#>  @ value   : chr "esriSMSCircle"
#>  @ variants: chr [1:6] "esriSMSCircle" "esriSMSCross" "esriSMSDiamond" ...
#>  @ allow_na: logi TRUE
```
