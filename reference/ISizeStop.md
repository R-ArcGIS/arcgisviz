# ISizeStop

One stop on a size ramp: the value it sits at, and the symbol size
there. The client interpolates between stops. The spec allows 2 to 6.

## Value

An object of class `ISizeStop`.

## Examples

``` r
ISizeStop(value = 5000, size = 4, label = "5,000")
#> <arcgisviz::ISizeStop>
#>  @ value: num 5000
#>  @ size : num 4
#>  @ label: chr "5,000"
```
