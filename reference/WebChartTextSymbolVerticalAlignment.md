# WebChartTextSymbolVerticalAlignment

One of `"baseline"`, `"bottom"`, `"middle"`, `"top"`, `NA`.

## Usage

``` r
WebChartTextSymbolVerticalAlignment(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"baseline"`, `"bottom"`, `"middle"`,
  `"top"`, `NA`.

## Value

An object of class `WebChartTextSymbolVerticalAlignment`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartTextSymbolVerticalAlignment("baseline")
#> <arcgisviz::WebChartTextSymbolVerticalAlignment>
#>  @ value   : chr "baseline"
#>  @ variants: chr [1:4] "baseline" "bottom" "middle" "top"
#>  @ allow_na: logi TRUE
```
