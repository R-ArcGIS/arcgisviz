# RESTUnits

One of `"feet"`, `"kilometers"`, `"meters"`, `"miles"`,
`"nautical-miles"`, `"us-nautical-miles"`, `NA`.

## Usage

``` r
RESTUnits(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"feet"`, `"kilometers"`, `"meters"`,
  `"miles"`, `"nautical-miles"`, `"us-nautical-miles"`, `NA`.

## Value

An object of class `RESTUnits`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
RESTUnits("feet")
#> <arcgisviz::RESTUnits>
#>  @ value   : chr "feet"
#>  @ variants: chr [1:6] "feet" "kilometers" "meters" "miles" "nautical-miles" ...
#>  @ allow_na: logi TRUE
```
