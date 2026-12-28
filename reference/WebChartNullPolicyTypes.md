# WebChartNullPolicyTypes

One of `"interpolate"`, `"null"`, `"zero"`, `NA`.

## Usage

``` r
WebChartNullPolicyTypes(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"interpolate"`, `"null"`, `"zero"`, `NA`.

## Value

An object of class `WebChartNullPolicyTypes`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartNullPolicyTypes("interpolate")
#> <arcgisviz::WebChartNullPolicyTypes>
#>  @ value   : chr "interpolate"
#>  @ variants: chr [1:3] "interpolate" "null" "zero"
#>  @ allow_na: logi TRUE
```
