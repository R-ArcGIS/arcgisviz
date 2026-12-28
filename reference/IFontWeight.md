# IFontWeight

One of `"bold"`, `"bolder"`, `"lighter"`, `"normal"`, `NA`.

## Usage

``` r
IFontWeight(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"bold"`, `"bolder"`, `"lighter"`,
  `"normal"`, `NA`.

## Value

An object of class `IFontWeight`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IFontWeight("bold")
#> <arcgisviz::IFontWeight>
#>  @ value   : chr "bold"
#>  @ variants: chr [1:4] "bold" "bolder" "lighter" "normal"
#>  @ allow_na: logi TRUE
```
