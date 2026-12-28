# IStatisticDefinitionStatisticParametersOrderBy

One of `"asc"`, `"desc"`, `NA`.

## Usage

``` r
IStatisticDefinitionStatisticParametersOrderBy(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"asc"`, `"desc"`, `NA`.

## Value

An object of class `IStatisticDefinitionStatisticParametersOrderBy`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IStatisticDefinitionStatisticParametersOrderBy("asc")
#> <arcgisviz::IStatisticDefinitionStatisticParametersOrderBy>
#>  @ value   : chr "asc"
#>  @ variants: chr [1:2] "asc" "desc"
#>  @ allow_na: logi TRUE
```
