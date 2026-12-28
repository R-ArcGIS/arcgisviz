# SizePolicyScaleTypes

One of `"linear"`, `"logarithmic"`, `NA`.

## Usage

``` r
SizePolicyScaleTypes(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"linear"`, `"logarithmic"`, `NA`.

## Value

An object of class `SizePolicyScaleTypes`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
SizePolicyScaleTypes("linear")
#> <arcgisviz::SizePolicyScaleTypes>
#>  @ value   : chr "linear"
#>  @ variants: chr [1:2] "linear" "logarithmic"
#>  @ allow_na: logi TRUE
```
