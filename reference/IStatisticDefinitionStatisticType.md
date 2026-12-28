# IStatisticDefinitionStatisticType

One of `"avg"`, `"centroid-aggregate"`, `"convex-hull-aggregate"`,
`"count"`, `"envelope-aggregate"`, `"max"`, `"min"`,
`"percentile-continuous"`, `"percentile-discrete"`, `"stddev"`, `"sum"`,
`"var"`, `NA`.

## Usage

``` r
IStatisticDefinitionStatisticType(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"avg"`, `"centroid-aggregate"`,
  `"convex-hull-aggregate"`, `"count"`, `"envelope-aggregate"`, `"max"`,
  `"min"`, `"percentile-continuous"`, `"percentile-discrete"`,
  `"stddev"`, `"sum"`, `"var"`, `NA`.

## Value

An object of class `IStatisticDefinitionStatisticType`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IStatisticDefinitionStatisticType("avg")
#> <arcgisviz::IStatisticDefinitionStatisticType>
#>  @ value   : chr "avg"
#>  @ variants: chr [1:12] "avg" "centroid-aggregate" "convex-hull-aggregate" "count" ...
#>  @ allow_na: logi TRUE
```
