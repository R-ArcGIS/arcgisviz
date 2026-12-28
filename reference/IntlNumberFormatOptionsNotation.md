# IntlNumberFormatOptionsNotation

One of `"compact"`, `"engineering"`, `"scientific"`, `"standard"`, `NA`.

## Usage

``` r
IntlNumberFormatOptionsNotation(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"compact"`, `"engineering"`,
  `"scientific"`, `"standard"`, `NA`.

## Value

An object of class `IntlNumberFormatOptionsNotation`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlNumberFormatOptionsNotation("compact")
#> <arcgisviz::IntlNumberFormatOptionsNotation>
#>  @ value   : chr "compact"
#>  @ variants: chr [1:4] "compact" "engineering" "scientific" "standard"
#>  @ allow_na: logi TRUE
```
