# WebChartQuerySpatialRelationship

One of `"contains"`, `"crosses"`, `"disjoint"`, `"envelope-intersects"`,
`"index-intersects"`, `"intersects"`, `"overlaps"`, `"relation"`,
`"touches"`, `"within"`, `NA`.

## Usage

``` r
WebChartQuerySpatialRelationship(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"contains"`, `"crosses"`, `"disjoint"`,
  `"envelope-intersects"`, `"index-intersects"`, `"intersects"`,
  `"overlaps"`, `"relation"`, `"touches"`, `"within"`, `NA`.

## Value

An object of class `WebChartQuerySpatialRelationship`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartQuerySpatialRelationship("contains")
#> <arcgisviz::WebChartQuerySpatialRelationship>
#>  @ value   : chr "contains"
#>  @ variants: chr [1:10] "contains" "crosses" "disjoint" "envelope-intersects" ...
#>  @ allow_na: logi TRUE
```
