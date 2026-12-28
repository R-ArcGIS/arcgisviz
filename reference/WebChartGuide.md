# WebChartGuide

A reference line or band drawn across an axis.

## Usage

``` r
WebChartGuide(
  type = NA_character_,
  start = NA_character_,
  end = NA_character_,
  style = ISimpleLineSymbol(),
  name = NA_character_,
  label = NULL,
  visible = NA,
  above = NA,
  tooltipReverseColor = NA
)
```

## Arguments

- type:

  a scalar character.

- start:

  a character vector or a numeric vector.

- end:

  a character vector or a numeric vector.

- style:

  a `ISimpleLineSymbol` object or a `ISimpleFillSymbol` object.

- name:

  a scalar character.

- label:

  `NULL` or a `WebChartTextSymbol` object.

- visible:

  a scalar logical.

- above:

  a scalar logical.

- tooltipReverseColor:

  a scalar logical.

## Value

An object of class `WebChartGuide`.

## Examples

``` r
WebChartGuide(
  type = "chartGuide",
  start = 4000,
  name = "Target",
  style = ISimpleLineSymbol(
    style = SimpleLineSymbolStyle("esriSLSDash"),
    color = Color(r = 184, g = 40, b = 40, a = 1),
    width = 1
  )
)
#> <arcgisviz::WebChartGuide>
#>  @ type               : chr "chartGuide"
#>  @ start              : num 4000
#>  @ end                : chr NA
#>  @ style              : <arcgisviz::ISimpleLineSymbol>
#>  .. @ type : chr "esriSLS"
#>  .. @ style: <arcgisviz::SimpleLineSymbolStyle>
#>  .. .. @ value   : chr "esriSLSDash"
#>  .. .. @ variants: chr [1:6] "esriSLSDash" "esriSLSDashDot" ...
#>  .. .. @ allow_na: logi TRUE
#>  .. @ color: <arcgisviz::Color>
#>  .. .. @ r: num 184
#>  .. .. @ g: num 40
#>  .. .. @ b: num 40
#>  .. .. @ a: num 1
#>  .. @ width: num 1
#>  @ name               : chr "Target"
#>  @ label              : NULL
#>  @ visible            : logi NA
#>  @ above              : logi NA
#>  @ tooltipReverseColor: logi NA
```
