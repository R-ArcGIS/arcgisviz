# WebChartLabelBehavior

One of `"hide"`, `"rotate"`, `"stagger"`, `"wrap"`, `NA`.

## Usage

``` r
WebChartLabelBehavior(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"hide"`, `"rotate"`, `"stagger"`,
  `"wrap"`, `NA`.

## Value

An object of class `WebChartLabelBehavior`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartLabelBehavior("hide")
#> <arcgisviz::WebChartLabelBehavior>
#>  @ value   : chr "hide"
#>  @ variants: chr [1:4] "hide" "rotate" "stagger" "wrap"
#>  @ allow_na: logi TRUE
```
