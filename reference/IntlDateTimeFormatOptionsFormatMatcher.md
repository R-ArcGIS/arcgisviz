# IntlDateTimeFormatOptionsFormatMatcher

One of `"basic"`, `"best fit"`, `NA`.

## Usage

``` r
IntlDateTimeFormatOptionsFormatMatcher(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"basic"`, `"best fit"`, `NA`.

## Value

An object of class `IntlDateTimeFormatOptionsFormatMatcher`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlDateTimeFormatOptionsFormatMatcher("basic")
#> <arcgisviz::IntlDateTimeFormatOptionsFormatMatcher>
#>  @ value   : chr "basic"
#>  @ variants: chr [1:2] "basic" "best fit"
#>  @ allow_na: logi TRUE
```
