# Add a layer to a map

Draws a data frame or `sf` object as a client side feature layer. Colour
takes a bare column name, the same as
[`set_color()`](https://r.esri.com/arcgisviz/reference/set_color.md)
does on a chart, and so does `size`: a bare column scales each marker by
its value, one number sizes them all the same. `size_range` sets the
smallest and largest, and the value rides the marker's *area*, so a
skewed column stays readable.

## Usage

``` r
add_layer(map, .data, ...)
```

## Arguments

- map:

  Defines which map to modify.

- .data:

  Defines which `sf` object supplies the features.

- ...:

  Passed to the
  [ArcMap](https://r.esri.com/arcgisviz/reference/ArcMap.md) or
  [IFeatureLayer](https://r.esri.com/arcgisviz/reference/IFeatureLayer.md)
  method.

## Value

`map`, with the layer appended.

## Details

`.data` is either a data frame to build a layer from, or an
[IFeatureLayer](https://r.esri.com/arcgisviz/reference/IFeatureLayer.md)
you built yourself. The second form is the escape hatch: anything this
function does not expose is done by constructing the layer and modifying
it, usually with
[`add_renderer()`](https://r.esri.com/arcgisviz/reference/add_renderer.md).

    nc |>
      as_feature_layer() |>
      add_renderer(ISimpleRenderer(symbol = my_symbol)) |>
      (\(lyr) add_layer(arc_map(), lyr))()

`format = "parquet"` sends the features as a GeoParquet file instead of
Esri JSON, which is much faster for large layers. `.data` can then be
any data frame with one geometry column wk can read, such as a
`geoarrow_vctr`, and a geometry with no CRS is taken as longitude and
latitude. It needs the nanoparquet and wk packages, and is not yet
available on an
[`arc_map_proxy()`](https://r.esri.com/arcgisviz/reference/ArcMapProxy.md).

## Examples

``` r
nc <- sf::st_read(system.file("shape/nc.shp", package = "sf"), quiet = TRUE)

arc_map("gray-vector") |>
  add_layer(nc, color = BIR74, palette = "Orange 5", name = "Counties")

# A fixed colour needs no mapping, since a layer has one symbol either way.
arc_map() |>
  add_layer(nc, palette = "grey30", opacity = 0.6) |>
  add_layer(sf::st_centroid(nc), color = SID74, size = 8)
#> Warning: st_centroid assumes attributes are constant over geometries

# A bare column scales the markers instead, between size_range.
arc_map() |>
  add_layer(sf::st_centroid(nc), size = BIR74, size_range = c(4, 30))
#> Warning: st_centroid assumes attributes are constant over geometries
```
