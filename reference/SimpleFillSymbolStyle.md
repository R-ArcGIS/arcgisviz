# SimpleFillSymbolStyle

One of `"esriSFSBackwardDiagonal"`, `"esriSFSCross"`,
`"esriSFSDiagonalCross"`, `"esriSFSForwardDiagonal"`,
`"esriSFSHorizontal"`, `"esriSFSNull"`, `"esriSFSSolid"`,
`"esriSFSVertical"`, `NA`.

## Usage

``` r
SimpleFillSymbolStyle(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"esriSFSBackwardDiagonal"`,
  `"esriSFSCross"`, `"esriSFSDiagonalCross"`,
  `"esriSFSForwardDiagonal"`, `"esriSFSHorizontal"`, `"esriSFSNull"`,
  `"esriSFSSolid"`, `"esriSFSVertical"`, `NA`.

## Value

An object of class `SimpleFillSymbolStyle`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
SimpleFillSymbolStyle("esriSFSBackwardDiagonal")
#> <arcgisviz::SimpleFillSymbolStyle>
#>  @ value   : chr "esriSFSBackwardDiagonal"
#>  @ variants: chr [1:8] "esriSFSBackwardDiagonal" "esriSFSCross" ...
#>  @ allow_na: logi TRUE
```
