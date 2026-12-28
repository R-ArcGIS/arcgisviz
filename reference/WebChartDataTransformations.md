# WebChartDataTransformations

One of `"none"`, `"logarithmic"`, `"squareRoot"`, `NA`.

## Usage

``` r
WebChartDataTransformations(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"none"`, `"logarithmic"`, `"squareRoot"`,
  `NA`.

## Value

An object of class `WebChartDataTransformations`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartDataTransformations("none")
#> <arcgisviz::WebChartDataTransformations>
#>  @ value   : chr "none"
#>  @ variants: chr [1:3] "none" "logarithmic" "squareRoot"
#>  @ allow_na: logi TRUE
```
