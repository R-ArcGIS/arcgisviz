# ILegendOptionsOrder

One of `"ascendingValues"`, `"descendingValues"`, `NA`.

## Usage

``` r
ILegendOptionsOrder(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"ascendingValues"`, `"descendingValues"`,
  `NA`.

## Value

An object of class `ILegendOptionsOrder`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
ILegendOptionsOrder("ascendingValues")
#> <arcgisviz::ILegendOptionsOrder>
#>  @ value   : chr "ascendingValues"
#>  @ variants: chr [1:2] "ascendingValues" "descendingValues"
#>  @ allow_na: logi TRUE
```
