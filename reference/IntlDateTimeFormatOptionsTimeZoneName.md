# IntlDateTimeFormatOptionsTimeZoneName

One of `"long"`, `"longGeneric"`, `"longOffset"`, `"short"`,
`"shortGeneric"`, `"shortOffset"`, `NA`.

## Usage

``` r
IntlDateTimeFormatOptionsTimeZoneName(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"long"`, `"longGeneric"`, `"longOffset"`,
  `"short"`, `"shortGeneric"`, `"shortOffset"`, `NA`.

## Value

An object of class `IntlDateTimeFormatOptionsTimeZoneName`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlDateTimeFormatOptionsTimeZoneName("long")
#> <arcgisviz::IntlDateTimeFormatOptionsTimeZoneName>
#>  @ value   : chr "long"
#>  @ variants: chr [1:6] "long" "longGeneric" "longOffset" "short" "shortGeneric" ...
#>  @ allow_na: logi TRUE
```
