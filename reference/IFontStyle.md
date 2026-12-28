# IFontStyle

One of `"italic"`, `"normal"`, `"oblique"`, `NA`.

## Usage

``` r
IFontStyle(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"italic"`, `"normal"`, `"oblique"`, `NA`.

## Value

An object of class `IFontStyle`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IFontStyle("italic")
#> <arcgisviz::IFontStyle>
#>  @ value   : chr "italic"
#>  @ variants: chr [1:3] "italic" "normal" "oblique"
#>  @ allow_na: logi TRUE
```
