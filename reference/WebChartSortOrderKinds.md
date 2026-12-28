# WebChartSortOrderKinds

One of `"ASC"`, `"DESC"`, `NA`.

## Usage

``` r
WebChartSortOrderKinds(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"ASC"`, `"DESC"`, `NA`.

## Value

An object of class `WebChartSortOrderKinds`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartSortOrderKinds("ASC")
#> <arcgisviz::WebChartSortOrderKinds>
#>  @ value   : chr "ASC"
#>  @ variants: chr [1:2] "ASC" "DESC"
#>  @ allow_na: logi TRUE
```
