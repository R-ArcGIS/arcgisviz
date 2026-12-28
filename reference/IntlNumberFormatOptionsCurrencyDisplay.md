# IntlNumberFormatOptionsCurrencyDisplay

One of `"code"`, `"name"`, `"narrowSymbol"`, `"symbol"`, `NA`.

## Usage

``` r
IntlNumberFormatOptionsCurrencyDisplay(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"code"`, `"name"`, `"narrowSymbol"`,
  `"symbol"`, `NA`.

## Value

An object of class `IntlNumberFormatOptionsCurrencyDisplay`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlNumberFormatOptionsCurrencyDisplay("code")
#> <arcgisviz::IntlNumberFormatOptionsCurrencyDisplay>
#>  @ value   : chr "code"
#>  @ variants: chr [1:4] "code" "name" "narrowSymbol" "symbol"
#>  @ allow_na: logi TRUE
```
