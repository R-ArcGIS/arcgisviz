# IntlDateTimeDigitStyle

One of `"2-digit"`, `"numeric"`, `NA`.

## Usage

``` r
IntlDateTimeDigitStyle(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"2-digit"`, `"numeric"`, `NA`.

## Value

An object of class `IntlDateTimeDigitStyle`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlDateTimeDigitStyle("2-digit")
#> <arcgisviz::IntlDateTimeDigitStyle>
#>  @ value   : chr "2-digit"
#>  @ variants: chr [1:2] "2-digit" "numeric"
#>  @ allow_na: logi TRUE
```
