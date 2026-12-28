# WebChartCalendarDatePartsUnits

One of `"dayOfMonth"`, `"dayOfWeek"`, `"dayOfYear"`, `"hourOfDay"`,
`"monthOfYear"`, `"minuteOfDay"`, `"weekOfYear"`, `"quarterOfYear"`,
`NA`.

## Usage

``` r
WebChartCalendarDatePartsUnits(value = NA_character_)
```

## Arguments

- value:

  a scalar character. One of `"dayOfMonth"`, `"dayOfWeek"`,
  `"dayOfYear"`, `"hourOfDay"`, `"monthOfYear"`, `"minuteOfDay"`,
  `"weekOfYear"`, `"quarterOfYear"`, `NA`.

## Value

An object of class `WebChartCalendarDatePartsUnits`.

## Additional properties

- `@variants`:

  a character vector. The values this enum allows.

- `@allow_na`:

  a scalar logical. Whether the enum allows `NA_character_`.

## Examples

``` r
WebChartCalendarDatePartsUnits("dayOfMonth")
#> <arcgisviz::WebChartCalendarDatePartsUnits>
#>  @ value   : chr "dayOfMonth"
#>  @ variants: chr [1:8] "dayOfMonth" "dayOfWeek" "dayOfYear" "hourOfDay" ...
#>  @ allow_na: logi TRUE
```
