# WebChartStackedKinds

One of `"sideBySide"`, `"stacked"`, `"stacked100"`, `NA`.

## Usage

``` r
WebChartStackedKinds(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"sideBySide"`, `"stacked"`,
  `"stacked100"`, `NA`.

## Value

An object of class `WebChartStackedKinds`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartStackedKinds("sideBySide")
#> <arcgisviz::WebChartStackedKinds>
#>  @ value   : chr "sideBySide"
#>  @ variants: chr [1:3] "sideBySide" "stacked" "stacked100"
#>  @ allow_na: logi TRUE
```
