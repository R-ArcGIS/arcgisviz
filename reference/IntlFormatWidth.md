# IntlFormatWidth

One of `"long"`, `"narrow"`, `"short"`, `NA`.

## Usage

``` r
IntlFormatWidth(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"long"`, `"narrow"`, `"short"`, `NA`.

## Value

An object of class `IntlFormatWidth`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlFormatWidth("long")
#> <arcgisviz::IntlFormatWidth>
#>  @ value   : chr "long"
#>  @ variants: chr [1:3] "long" "narrow" "short"
#>  @ allow_na: logi TRUE
```
