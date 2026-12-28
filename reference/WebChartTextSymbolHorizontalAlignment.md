# WebChartTextSymbolHorizontalAlignment

One of `"center"`, `"justify"`, `"left"`, `"right"`, `NA`.

## Usage

``` r
WebChartTextSymbolHorizontalAlignment(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"center"`, `"justify"`, `"left"`,
  `"right"`, `NA`.

## Value

An object of class `WebChartTextSymbolHorizontalAlignment`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartTextSymbolHorizontalAlignment("center")
#> <arcgisviz::WebChartTextSymbolHorizontalAlignment>
#>  @ value   : chr "center"
#>  @ variants: chr [1:4] "center" "justify" "left" "right"
#>  @ allow_na: logi TRUE
```
