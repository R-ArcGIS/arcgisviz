# Start a map

Creates an empty map to pipe
[`add_layer()`](https://r.esri.com/arcgisviz/reference/add_layer.md) and
the `set_*()` functions into. Printing it renders the widget.

## Usage

``` r
arc_map(basemap = "topo-vector")
```

## Arguments

- basemap:

  default `"topo-vector"`. Defines the basemap the layers draw over. See
  [Basemaps](https://r.esri.com/arcgisviz/reference/Basemaps.md) for the
  full set.

## Value

An [ArcMap](https://r.esri.com/arcgisviz/reference/ArcMap.md).

## Examples

``` r
arc_map("gray-vector")
```
