# IntlDateTimeFormatLength

One of `"full"`, `"long"`, `"medium"`, `"short"`, `NA`.

## Usage

``` r
IntlDateTimeFormatLength(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"full"`, `"long"`, `"medium"`, `"short"`,
  `NA`.

## Value

An object of class `IntlDateTimeFormatLength`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlDateTimeFormatLength("full")
#> <arcgisviz::IntlDateTimeFormatLength>
#>  @ value   : chr "full"
#>  @ variants: chr [1:4] "full" "long" "medium" "short"
#>  @ allow_na: logi TRUE
```
