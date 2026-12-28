# IFontDecoration

One of `"line-through"`, `"none"`, `"underline"`, `NA`.

## Usage

``` r
IFontDecoration(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"line-through"`, `"none"`, `"underline"`,
  `NA`.

## Value

An object of class `IFontDecoration`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IFontDecoration("line-through")
#> <arcgisviz::IFontDecoration>
#>  @ value   : chr "line-through"
#>  @ variants: chr [1:3] "line-through" "none" "underline"
#>  @ allow_na: logi TRUE
```
