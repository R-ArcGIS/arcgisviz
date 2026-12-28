# IntlLocaleMatcher

One of `"best fit"`, `"lookup"`, `NA`.

## Usage

``` r
IntlLocaleMatcher(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"best fit"`, `"lookup"`, `NA`.

## Value

An object of class `IntlLocaleMatcher`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
IntlLocaleMatcher("best fit")
#> <arcgisviz::IntlLocaleMatcher>
#>  @ value   : chr "best fit"
#>  @ variants: chr [1:2] "best fit" "lookup"
#>  @ allow_na: logi TRUE
```
