# IFeatureLayerFeatureCollectionType

One of `"markup"`, `"notes"`, `"route"`, `NA`.

## Usage

``` r
IFeatureLayerFeatureCollectionType(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"markup"`, `"notes"`, `"route"`, `NA`.

## Value

An object of class `IFeatureLayerFeatureCollectionType`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IFeatureLayerFeatureCollectionType("markup")
#> <arcgisviz::IFeatureLayerFeatureCollectionType>
#>  @ value   : chr "markup"
#>  @ variants: chr [1:3] "markup" "notes" "route"
#>  @ allow_na: logi TRUE
```
