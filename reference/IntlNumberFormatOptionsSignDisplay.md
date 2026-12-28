# IntlNumberFormatOptionsSignDisplay

One of `"always"`, `"auto"`, `"exceptZero"`, `"never"`, `NA`.

## Usage

``` r
IntlNumberFormatOptionsSignDisplay(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"always"`, `"auto"`, `"exceptZero"`,
  `"never"`, `NA`.

## Value

An object of class `IntlNumberFormatOptionsSignDisplay`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlNumberFormatOptionsSignDisplay("always")
#> <arcgisviz::IntlNumberFormatOptionsSignDisplay>
#>  @ value   : chr "always"
#>  @ variants: chr [1:4] "always" "auto" "exceptZero" "never"
#>  @ allow_na: logi TRUE
```
