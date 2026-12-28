# IntlNumberFormatOptionsCompactDisplay

One of `"long"`, `"short"`, `NA`.

## Usage

``` r
IntlNumberFormatOptionsCompactDisplay(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"long"`, `"short"`, `NA`.

## Value

An object of class `IntlNumberFormatOptionsCompactDisplay`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlNumberFormatOptionsCompactDisplay("long")
#> <arcgisviz::IntlNumberFormatOptionsCompactDisplay>
#>  @ value   : chr "long"
#>  @ variants: chr [1:2] "long" "short"
#>  @ allow_na: logi TRUE
```
