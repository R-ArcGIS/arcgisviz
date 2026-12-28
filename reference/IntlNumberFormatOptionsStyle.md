# IntlNumberFormatOptionsStyle

One of `"currency"`, `"decimal"`, `"percent"`, `"unit"`, `NA`.

## Usage

``` r
IntlNumberFormatOptionsStyle(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"currency"`, `"decimal"`, `"percent"`,
  `"unit"`, `NA`.

## Value

An object of class `IntlNumberFormatOptionsStyle`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlNumberFormatOptionsStyle("currency")
#> <arcgisviz::IntlNumberFormatOptionsStyle>
#>  @ value   : chr "currency"
#>  @ variants: chr [1:4] "currency" "decimal" "percent" "unit"
#>  @ allow_na: logi TRUE
```
