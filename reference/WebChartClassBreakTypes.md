# WebChartClassBreakTypes

One of `"equal-interval"`, `"quantile"`, `"natural-breaks"`, `"manual"`,
`NA`.

## Usage

``` r
WebChartClassBreakTypes(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"equal-interval"`, `"quantile"`,
  `"natural-breaks"`, `"manual"`, `NA`.

## Value

An object of class `WebChartClassBreakTypes`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartClassBreakTypes("equal-interval")
#> <arcgisviz::WebChartClassBreakTypes>
#>  @ value   : chr "equal-interval"
#>  @ variants: chr [1:4] "equal-interval" "quantile" "natural-breaks" "manual"
#>  @ allow_na: logi TRUE
```
