# IntlNumberFormatOptionsCurrencySign

One of `"accounting"`, `"standard"`, `NA`.

## Usage

``` r
IntlNumberFormatOptionsCurrencySign(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"accounting"`, `"standard"`, `NA`.

## Value

An object of class `IntlNumberFormatOptionsCurrencySign`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlNumberFormatOptionsCurrencySign("accounting")
#> <arcgisviz::IntlNumberFormatOptionsCurrencySign>
#>  @ value   : chr "accounting"
#>  @ variants: chr [1:2] "accounting" "standard"
#>  @ allow_na: logi TRUE
```
