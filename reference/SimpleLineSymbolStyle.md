# SimpleLineSymbolStyle

One of `"esriSLSDash"`, `"esriSLSDashDot"`, `"esriSLSDashDotDot"`,
`"esriSLSDot"`, `"esriSLSNull"`, `"esriSLSSolid"`, `NA`.

## Usage

``` r
SimpleLineSymbolStyle(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"esriSLSDash"`, `"esriSLSDashDot"`,
  `"esriSLSDashDotDot"`, `"esriSLSDot"`, `"esriSLSNull"`,
  `"esriSLSSolid"`, `NA`.

## Value

An object of class `SimpleLineSymbolStyle`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
SimpleLineSymbolStyle("esriSLSDash")
#> <arcgisviz::SimpleLineSymbolStyle>
#>  @ value   : chr "esriSLSDash"
#>  @ variants: chr [1:6] "esriSLSDash" "esriSLSDashDot" "esriSLSDashDotDot" ...
#>  @ allow_na: logi TRUE
```
