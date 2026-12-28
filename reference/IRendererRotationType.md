# IRendererRotationType

One of `"arithmetic"`, `"geographic"`, `NA`.

## Usage

``` r
IRendererRotationType(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"arithmetic"`, `"geographic"`, `NA`.

## Value

An object of class `IRendererRotationType`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IRendererRotationType("arithmetic")
#> <arcgisviz::IRendererRotationType>
#>  @ value   : chr "arithmetic"
#>  @ variants: chr [1:2] "arithmetic" "geographic"
#>  @ allow_na: logi TRUE
```
