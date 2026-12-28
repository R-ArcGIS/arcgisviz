# IntlDateTimeFormatOptionsMonth

One of `"2-digit"`, `"long"`, `"narrow"`, `"numeric"`, `"short"`, `NA`.

## Usage

``` r
IntlDateTimeFormatOptionsMonth(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"2-digit"`, `"long"`, `"narrow"`,
  `"numeric"`, `"short"`, `NA`.

## Value

An object of class `IntlDateTimeFormatOptionsMonth`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlDateTimeFormatOptionsMonth("2-digit")
#> <arcgisviz::IntlDateTimeFormatOptionsMonth>
#>  @ value   : chr "2-digit"
#>  @ variants: chr [1:5] "2-digit" "long" "narrow" "numeric" "short"
#>  @ allow_na: logi TRUE
```
