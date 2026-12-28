# WebChartLegendPositions

One of `"bottom"`, `"left"`, `"right"`, `"top"`, `NA`.

## Usage

``` r
WebChartLegendPositions(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"bottom"`, `"left"`, `"right"`, `"top"`,
  `NA`.

## Value

An object of class `WebChartLegendPositions`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartLegendPositions("bottom")
#> <arcgisviz::WebChartLegendPositions>
#>  @ value   : chr "bottom"
#>  @ variants: chr [1:4] "bottom" "left" "right" "top"
#>  @ allow_na: logi TRUE
```
