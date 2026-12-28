# Package index

## Charts

Start a chart. Each shortcut is the equivalent pipeline of `set_*()`
calls, ready to pipe further. Chart types with their own options
document them alongside the shortcut, as
[`set_histogram()`](https://r.esri.com/arcgisviz/reference/arc_histogram.md)
and
[`set_boxplot()`](https://r.esri.com/arcgisviz/reference/arc_boxplot.md).

- [`arc_chart()`](https://r.esri.com/arcgisviz/reference/arc_chart.md) :
  Start a chart
- [`arc_bar()`](https://r.esri.com/arcgisviz/reference/arc_bar.md) : Bar
  chart
- [`arc_col()`](https://r.esri.com/arcgisviz/reference/arc_col.md) :
  Column chart
- [`arc_scatter()`](https://r.esri.com/arcgisviz/reference/arc_scatter.md)
  : Scatterplot
- [`arc_line()`](https://r.esri.com/arcgisviz/reference/arc_line.md) :
  Line chart
- [`arc_histogram()`](https://r.esri.com/arcgisviz/reference/arc_histogram.md)
  [`set_histogram()`](https://r.esri.com/arcgisviz/reference/arc_histogram.md)
  : Histogram
- [`arc_boxplot()`](https://r.esri.com/arcgisviz/reference/arc_boxplot.md)
  [`set_boxplot()`](https://r.esri.com/arcgisviz/reference/arc_boxplot.md)
  : Box plot
- [`arc_heat()`](https://r.esri.com/arcgisviz/reference/arc_heat.md) :
  Heat chart
- [`arc_pie()`](https://r.esri.com/arcgisviz/reference/arc_pie.md)
  [`set_pie()`](https://r.esri.com/arcgisviz/reference/arc_pie.md) : Pie
  chart
- [`arc_radar()`](https://r.esri.com/arcgisviz/reference/arc_radar.md)
  [`set_radar()`](https://r.esri.com/arcgisviz/reference/arc_radar.md) :
  Radar chart
- [`arc_gauge()`](https://r.esri.com/arcgisviz/reference/arc_gauge.md)
  [`set_gauge()`](https://r.esri.com/arcgisviz/reference/arc_gauge.md) :
  Gauge
- [`ArcChart()`](https://r.esri.com/arcgisviz/reference/ArcChart.md) : A
  chart specification

## Aesthetics

Bind columns and text to a chart.

- [`set_type()`](https://r.esri.com/arcgisviz/reference/set_type.md) :
  Set a chart's type
- [`set_x()`](https://r.esri.com/arcgisviz/reference/set_x.md)
  [`set_y()`](https://r.esri.com/arcgisviz/reference/set_x.md) : Map a
  column to a chart's x or y field
- [`set_stat()`](https://r.esri.com/arcgisviz/reference/set_stat.md) :
  Set a chart's statistical transformation
- [`set_color()`](https://r.esri.com/arcgisviz/reference/set_color.md) :
  Map a column to colour
- [`set_size()`](https://r.esri.com/arcgisviz/reference/set_size.md) :
  Map a column to marker size
- [`set_labs()`](https://r.esri.com/arcgisviz/reference/set_labs.md) :
  Set a chart's labels
- [`set_tooltip()`](https://r.esri.com/arcgisviz/reference/set_tooltip.md)
  : Add columns to a chart's tooltip

## Scales and orientation

How the axes are scaled, which way the chart is drawn, and how its
groups are keyed.

- [`set_axis()`](https://r.esri.com/arcgisviz/reference/set_axis.md) :
  Set an axis
- [`set_flipped()`](https://r.esri.com/arcgisviz/reference/set_flipped.md)
  : Swap a chart's axes
- [`set_position()`](https://r.esri.com/arcgisviz/reference/set_position.md)
  : Arrange grouped bars and lines
- [`set_legend()`](https://r.esri.com/arcgisviz/reference/set_legend.md)
  : Position or hide a chart's legend

## Maps

Draw an `sf` object as a client side feature layer. The data travels as
a feature collection, so no feature service is involved.

- [`arc_map()`](https://r.esri.com/arcgisviz/reference/arc_map.md) :
  Start a map
- [`add_layer()`](https://r.esri.com/arcgisviz/reference/add_layer.md) :
  Add a layer to a map
- [`add_renderer()`](https://r.esri.com/arcgisviz/reference/add_renderer.md)
  : Set a layer's renderer
- [`new_renderer()`](https://r.esri.com/arcgisviz/reference/new_renderer.md)
  : Create a renderer
- [`new_symbol()`](https://r.esri.com/arcgisviz/reference/new_symbol.md)
  : Create a symbol
- [`new_legend_options()`](https://r.esri.com/arcgisviz/reference/new_legend_options.md)
  : Describe a renderer in the legend
- [`set_basemap()`](https://r.esri.com/arcgisviz/reference/set_basemap.md)
  : Set the basemap
- [`set_view()`](https://r.esri.com/arcgisviz/reference/set_view.md) :
  Set the initial view
- [`set_highlight()`](https://r.esri.com/arcgisviz/reference/set_highlight.md)
  : Style the selection highlight
- [`ArcMap`](https://r.esri.com/arcgisviz/reference/ArcMap.md) : A map
- [`MapLayer`](https://r.esri.com/arcgisviz/reference/MapLayer.md) : A
  layer on a map

## Map widgets

The Maps SDK’s own components, drawn over the map. Each is a real web
component that finds the map itself.
[`add_widget()`](https://r.esri.com/arcgisviz/reference/add_widget.md)
is the mechanism the rest are sugar for, and reaches components without
a wrapper.

- [`add_legend()`](https://r.esri.com/arcgisviz/reference/add_legend.md)
  : Add a legend
- [`add_layer_list()`](https://r.esri.com/arcgisviz/reference/add_layer_list.md)
  : Add a layer list
- [`add_basemap_gallery()`](https://r.esri.com/arcgisviz/reference/add_basemap_gallery.md)
  [`add_basemap_toggle()`](https://r.esri.com/arcgisviz/reference/add_basemap_gallery.md)
  : Add a basemap gallery
- [`add_search()`](https://r.esri.com/arcgisviz/reference/add_search.md)
  : Add a search box
- [`add_bookmarks()`](https://r.esri.com/arcgisviz/reference/add_bookmarks.md)
  : Add a bookmark list
- [`add_scale_bar()`](https://r.esri.com/arcgisviz/reference/add_scale_bar.md)
  : Add a scale bar
- [`add_coordinate_conversion()`](https://r.esri.com/arcgisviz/reference/add_coordinate_conversion.md)
  : Add a coordinate readout
- [`add_zoom()`](https://r.esri.com/arcgisviz/reference/add_zoom.md)
  [`add_home()`](https://r.esri.com/arcgisviz/reference/add_zoom.md)
  [`add_compass()`](https://r.esri.com/arcgisviz/reference/add_zoom.md)
  [`add_fullscreen()`](https://r.esri.com/arcgisviz/reference/add_zoom.md)
  [`add_locate()`](https://r.esri.com/arcgisviz/reference/add_zoom.md)
  [`add_track()`](https://r.esri.com/arcgisviz/reference/add_zoom.md) :
  Add a navigation control
- [`add_sketch()`](https://r.esri.com/arcgisviz/reference/add_sketch.md)
  : Add a drawing tool
- [`add_editor()`](https://r.esri.com/arcgisviz/reference/add_editor.md)
  : Add an editor
- [`add_measurement()`](https://r.esri.com/arcgisviz/reference/add_measurement.md)
  : Add a measurement tool
- [`add_widget()`](https://r.esri.com/arcgisviz/reference/add_widget.md)
  [`remove_widget()`](https://r.esri.com/arcgisviz/reference/add_widget.md)
  : Add a widget to a map
- [`map_widgets()`](https://r.esri.com/arcgisviz/reference/map_widgets.md)
  : Every widget a map can carry
- [`MapWidget`](https://r.esri.com/arcgisviz/reference/MapWidget.md) : A
  widget on a map

## Palettes

Every colour ramp
[`set_color()`](https://r.esri.com/arcgisviz/reference/set_color.md)
accepts by name, searchable by the tags the ArcGIS SDK ships alongside
them.

- [`esri_palettes()`](https://r.esri.com/arcgisviz/reference/esri_palettes.md)
  : Browse the Esri colour ramps
- [`palette_tags()`](https://r.esri.com/arcgisviz/reference/palette_tags.md)
  : The tags the Esri ramps are labelled with

## Rendering

Turn a chart into an htmlwidget, in a document or in Shiny.

- [`as_widget()`](https://r.esri.com/arcgisviz/reference/as_widget.md) :
  Convert a chart or map to an htmlwidget
- [`as_feature_layer()`](https://r.esri.com/arcgisviz/reference/as_feature_layer.md)
  : Build a feature layer from a data frame
- [`IFeatureLayer`](https://r.esri.com/arcgisviz/reference/IFeatureLayer.md)
  : IFeatureLayer
- [`arcgis_chart()`](https://r.esri.com/arcgisviz/reference/arcgis_chart.md)
  : Render an ArcGIS chart
- [`arcgisChartOutput()`](https://r.esri.com/arcgisviz/reference/arcgisChartOutput.md)
  [`renderArcgisChart()`](https://r.esri.com/arcgisviz/reference/arcgisChartOutput.md)
  : Shiny bindings for arcgis_chart
- [`arcgis_map()`](https://r.esri.com/arcgisviz/reference/arcgis_map.md)
  : Render an ArcGIS map
- [`arcgisMapOutput()`](https://r.esri.com/arcgisviz/reference/arcgisMapOutput.md)
  [`renderArcgisMap()`](https://r.esri.com/arcgisviz/reference/arcgisMapOutput.md)
  : Shiny bindings for arcgis_map

## Shiny

Update a chart or map that is already on screen without resending its
data, and read back what the reader did to it.

- [`ArcProxy()`](https://r.esri.com/arcgisviz/reference/ArcProxy.md)
  [`arc_proxy()`](https://r.esri.com/arcgisviz/reference/ArcProxy.md) :
  Update a rendered chart from the Shiny server
- [`ArcMapProxy()`](https://r.esri.com/arcgisviz/reference/ArcMapProxy.md)
  [`arc_map_proxy()`](https://r.esri.com/arcgisviz/reference/ArcMapProxy.md)
  : Update a rendered map from the Shiny server
- [`arc_update()`](https://r.esri.com/arcgisviz/reference/arc_update.md)
  : Send a proxy's changes to the browser
- [`set_filter()`](https://r.esri.com/arcgisviz/reference/set_filter.md)
  : Filter a rendered chart or map in the browser
- [`set_selection()`](https://r.esri.com/arcgisviz/reference/set_selection.md)
  : Select features on a rendered chart or map
- [`arc_draw_selection()`](https://r.esri.com/arcgisviz/reference/arc_draw_selection.md)
  : Select features by drawing on the map
- [`arc_selected()`](https://r.esri.com/arcgisviz/reference/arc_selected.md)
  : Read a map selection
- [`arc_sf()`](https://r.esri.com/arcgisviz/reference/arc_sf.md) : Read
  what was drawn or edited on a map
- [`set_layer()`](https://r.esri.com/arcgisviz/reference/set_layer.md)
  [`remove_layer()`](https://r.esri.com/arcgisviz/reference/set_layer.md)
  : Show, hide, or fade a layer that is already drawn
- [`arc_goto()`](https://r.esri.com/arcgisviz/reference/arc_goto.md)
  [`arc_screenshot()`](https://r.esri.com/arcgisviz/reference/arc_goto.md)
  : Move a rendered map's view
- [`arc_refresh()`](https://r.esri.com/arcgisviz/reference/arc_refresh.md)
  [`arc_reset_zoom()`](https://r.esri.com/arcgisviz/reference/arc_refresh.md)
  [`arc_clear_selection()`](https://r.esri.com/arcgisviz/reference/arc_refresh.md)
  [`arc_export_image()`](https://r.esri.com/arcgisviz/reference/arc_refresh.md)
  [`arc_export_csv()`](https://r.esri.com/arcgisviz/reference/arc_refresh.md)
  [`arc_notify()`](https://r.esri.com/arcgisviz/reference/arc_refresh.md)
  : Invoke a rendered chart's own methods

## Chart configuration

S7 classes mirroring the `WebChart` JSON the Maps SDK consumes. Built
for you by the functions above.

- [`WebChart()`](https://r.esri.com/arcgisviz/reference/WebChart.md) :
  WebChart
- [`WebBoxPlot`](https://r.esri.com/arcgisviz/reference/WebBoxPlot.md) :
  WebBoxPlot
- [`WebHeatChart`](https://r.esri.com/arcgisviz/reference/WebHeatChart.md)
  : WebHeatChart
- [`WebGaugeChart`](https://r.esri.com/arcgisviz/reference/WebGaugeChart.md)
  : WebGaugeChart
- [`WebRadarChart`](https://r.esri.com/arcgisviz/reference/WebRadarChart.md)
  : WebRadarChart
- [`WebChartAxis()`](https://r.esri.com/arcgisviz/reference/WebChartAxis.md)
  : WebChartAxis
- [`WebChartGaugeAxis`](https://r.esri.com/arcgisviz/reference/WebChartGaugeAxis.md)
  : WebChartGaugeAxis
- [`WebChartRadarChartAxis`](https://r.esri.com/arcgisviz/reference/WebChartRadarChartAxis.md)
  : WebChartRadarChartAxis
- [`WebChartAxisScrollBar()`](https://r.esri.com/arcgisviz/reference/WebChartAxisScrollBar.md)
  : WebChartAxisScrollBar
- [`WebChartCursorCrosshair()`](https://r.esri.com/arcgisviz/reference/WebChartCursorCrosshair.md)
  : WebChartCursorCrosshair
- [`WebChartDataFilters()`](https://r.esri.com/arcgisviz/reference/WebChartDataFilters.md)
  : WebChartDataFilters
- [`WebChartGuide()`](https://r.esri.com/arcgisviz/reference/WebChartGuide.md)
  : WebChartGuide
- [`WebChartLegend()`](https://r.esri.com/arcgisviz/reference/WebChartLegend.md)
  : WebChartLegend
- [`WebChartPieChartLegend`](https://r.esri.com/arcgisviz/reference/WebChartPieChartLegend.md)
  : WebChartPieChartLegend
- [`WebChartNullCategory()`](https://r.esri.com/arcgisviz/reference/WebChartNullCategory.md)
  : WebChartNullCategory
- [`WebChartOverlay()`](https://r.esri.com/arcgisviz/reference/WebChartOverlay.md)
  : WebChartOverlay
- [`WebChartText()`](https://r.esri.com/arcgisviz/reference/WebChartText.md)
  : WebChartText
- [`WebChartTextSymbol()`](https://r.esri.com/arcgisviz/reference/WebChartTextSymbol.md)
  : WebChartTextSymbol

## Ordering

How a chart sorts its data and its series.

- [`WebChartOrderOptions()`](https://r.esri.com/arcgisviz/reference/WebChartOrderOptions.md)
  : WebChartOrderOptions
- [`WebChartDirectionalDataOrder()`](https://r.esri.com/arcgisviz/reference/WebChartDirectionalDataOrder.md)
  : WebChartDirectionalDataOrder
- [`WebChartMultiAxesDataOrder()`](https://r.esri.com/arcgisviz/reference/WebChartMultiAxesDataOrder.md)
  : WebChartMultiAxesDataOrder
- [`WebChartPredefinedLabelsDataOrder()`](https://r.esri.com/arcgisviz/reference/WebChartPredefinedLabelsDataOrder.md)
  : WebChartPredefinedLabelsDataOrder
- [`WebChartOrderSeriesBy()`](https://r.esri.com/arcgisviz/reference/WebChartOrderSeriesBy.md)
  : WebChartOrderSeriesBy

## Series

One class per chart type, plus the query that feeds it.

- [`WebChartBarChartSeries()`](https://r.esri.com/arcgisviz/reference/WebChartBarChartSeries.md)
  : WebChartBarChartSeries
- [`WebChartLineChartSeries()`](https://r.esri.com/arcgisviz/reference/WebChartLineChartSeries.md)
  : WebChartLineChartSeries
- [`WebChartScatterplotSeries()`](https://r.esri.com/arcgisviz/reference/WebChartScatterplotSeries.md)
  : WebChartScatterplotSeries
- [`WebChartHistogramSeries`](https://r.esri.com/arcgisviz/reference/WebChartHistogramSeries.md)
  : WebChartHistogramSeries
- [`WebChartBoxPlotSeries`](https://r.esri.com/arcgisviz/reference/WebChartBoxPlotSeries.md)
  : WebChartBoxPlotSeries
- [`WebChartHeatChartSeries`](https://r.esri.com/arcgisviz/reference/WebChartHeatChartSeries.md)
  : WebChartHeatChartSeries
- [`WebChartPieChartSeries`](https://r.esri.com/arcgisviz/reference/WebChartPieChartSeries.md)
  : WebChartPieChartSeries
- [`WebChartGaugeSeries`](https://r.esri.com/arcgisviz/reference/WebChartGaugeSeries.md)
  : WebChartGaugeSeries
- [`WebChartSeriesQuery()`](https://r.esri.com/arcgisviz/reference/WebChartSeriesQuery.md)
  : WebChartSeriesQuery
- [`WebChartTemporalBinning()`](https://r.esri.com/arcgisviz/reference/WebChartTemporalBinning.md)
  : WebChartTemporalBinning
- [`WebChartTemporalBinningOffset()`](https://r.esri.com/arcgisviz/reference/WebChartTemporalBinningOffset.md)
  : WebChartTemporalBinningOffset
- [`WebChartCalendarDatePartsBinning`](https://r.esri.com/arcgisviz/reference/WebChartCalendarDatePartsBinning.md)
  : WebChartCalendarDatePartsBinning
- [`ScatterplotOverlays()`](https://r.esri.com/arcgisviz/reference/ScatterplotOverlays.md)
  : ScatterplotOverlays
- [`HistogramOverlays`](https://r.esri.com/arcgisviz/reference/HistogramOverlays.md)
  : HistogramOverlays
- [`SizePolicy()`](https://r.esri.com/arcgisviz/reference/SizePolicy.md)
  : SizePolicy

## Heat rules

How heat chart cells are shaded and how empty ones are drawn.

- [`WebChartHeatChartGradient`](https://r.esri.com/arcgisviz/reference/WebChartHeatChartGradient.md)
  : WebChartHeatChartGradient
- [`WebChartHeatChartHeatClassBreaks`](https://r.esri.com/arcgisviz/reference/WebChartHeatChartHeatClassBreaks.md)
  : WebChartHeatChartHeatClassBreaks
- [`WebChartHeatChartHeatClassBreaksColorRampInfo`](https://r.esri.com/arcgisviz/reference/WebChartHeatChartHeatClassBreaksColorRampInfo.md)
  : WebChartHeatChartHeatClassBreaksColorRampInfo
- [`WebChartHeatChartEmptyCell`](https://r.esri.com/arcgisviz/reference/WebChartHeatChartEmptyCell.md)
  : WebChartHeatChartEmptyCell

## Renderers

Data driven styling. A simple renderer carries visual variables for
continuous colour and a unique value renderer covers categories.

- [`ISimpleRenderer`](https://r.esri.com/arcgisviz/reference/ISimpleRenderer.md)
  : ISimpleRenderer
- [`IColorVisualVariable`](https://r.esri.com/arcgisviz/reference/IColorVisualVariable.md)
  : IColorVisualVariable
- [`IColorStop`](https://r.esri.com/arcgisviz/reference/IColorStop.md) :
  IColorStop
- [`ISizeVisualVariable`](https://r.esri.com/arcgisviz/reference/ISizeVisualVariable.md)
  : ISizeVisualVariable
- [`ISizeStop`](https://r.esri.com/arcgisviz/reference/ISizeStop.md) :
  ISizeStop
- [`IUniqueValueRenderer`](https://r.esri.com/arcgisviz/reference/IUniqueValueRenderer.md)
  : IUniqueValueRenderer
- [`IUniqueValueInfo`](https://r.esri.com/arcgisviz/reference/IUniqueValueInfo.md)
  : IUniqueValueInfo
- [`ILegendOptions`](https://r.esri.com/arcgisviz/reference/ILegendOptions.md)
  : ILegendOptions

## Pie slices and gauge dials

The parts only these two types have: a pie’s slices and their ticks, a
gauge’s needle and its progress bands.

- [`WebChartPieChartSlice`](https://r.esri.com/arcgisviz/reference/WebChartPieChartSlice.md)
  : WebChartPieChartSlice
- [`WebChartPieChartGroupSlice`](https://r.esri.com/arcgisviz/reference/WebChartPieChartGroupSlice.md)
  : WebChartPieChartGroupSlice
- [`WebChartPieChartTick`](https://r.esri.com/arcgisviz/reference/WebChartPieChartTick.md)
  : WebChartPieChartTick
- [`WebChartNeedle`](https://r.esri.com/arcgisviz/reference/WebChartNeedle.md)
  : WebChartNeedle
- [`WebChartGaugeAxisTick`](https://r.esri.com/arcgisviz/reference/WebChartGaugeAxisTick.md)
  : WebChartGaugeAxisTick
- [`WebChartGaugeFixedProgressBands`](https://r.esri.com/arcgisviz/reference/WebChartGaugeFixedProgressBands.md)
  : WebChartGaugeFixedProgressBands
- [`WebChartGaugeFixedProgressBandsBands`](https://r.esri.com/arcgisviz/reference/WebChartGaugeFixedProgressBandsBands.md)
  : WebChartGaugeFixedProgressBandsBands
- [`ValueConversion`](https://r.esri.com/arcgisviz/reference/ValueConversion.md)
  : ValueConversion

## Symbols and colour

How individual marks are drawn.

- [`Color()`](https://r.esri.com/arcgisviz/reference/Color.md) : An RGBA
  colour
- [`ISimpleFillSymbol()`](https://r.esri.com/arcgisviz/reference/ISimpleFillSymbol.md)
  : ISimpleFillSymbol
- [`ISimpleLineSymbol()`](https://r.esri.com/arcgisviz/reference/ISimpleLineSymbol.md)
  : ISimpleLineSymbol
- [`ISimpleMarkerSymbol()`](https://r.esri.com/arcgisviz/reference/ISimpleMarkerSymbol.md)
  : ISimpleMarkerSymbol
- [`IFont()`](https://r.esri.com/arcgisviz/reference/IFont.md) : IFont

## Value formatting

How numbers, dates, and categories are rendered as text.

- [`NumberFormatOptions()`](https://r.esri.com/arcgisviz/reference/NumberFormatOptions.md)
  : NumberFormatOptions
- [`DateTimeFormatOptions()`](https://r.esri.com/arcgisviz/reference/DateTimeFormatOptions.md)
  : DateTimeFormatOptions
- [`CategoryFormatOptions()`](https://r.esri.com/arcgisviz/reference/CategoryFormatOptions.md)
  : CategoryFormatOptions
- [`WebChartDateTimeUnitFormatOptions()`](https://r.esri.com/arcgisviz/reference/WebChartDateTimeUnitFormatOptions.md)
  : WebChartDateTimeUnitFormatOptions
- [`IntlDateTimeFormatOptions()`](https://r.esri.com/arcgisviz/reference/IntlDateTimeFormatOptions.md)
  : IntlDateTimeFormatOptions
- [`IntlNumberFormatOptions()`](https://r.esri.com/arcgisviz/reference/IntlNumberFormatOptions.md)
  : IntlNumberFormatOptions
- [`TimeIntervalInfo()`](https://r.esri.com/arcgisviz/reference/TimeIntervalInfo.md)
  : TimeIntervalInfo

## Statistics

Server side aggregation applied before the chart is drawn.

- [`IStatisticDefinition()`](https://r.esri.com/arcgisviz/reference/IStatisticDefinition.md)
  : IStatisticDefinition
- [`IStatisticDefinitionStatisticParameters()`](https://r.esri.com/arcgisviz/reference/IStatisticDefinitionStatisticParameters.md)
  : IStatisticDefinitionStatisticParameters

## Enumerations

Scalar values drawn from a fixed set of variants. Each one validates a
single property of the classes above.

- [`ModelTypes()`](https://r.esri.com/arcgisviz/reference/ModelTypes.md)
  : ModelTypes
- [`GaugeChartSubTypes()`](https://r.esri.com/arcgisviz/reference/GaugeChartSubTypes.md)
  : GaugeChartSubTypes
- [`IFeatureLayerFeatureCollectionType()`](https://r.esri.com/arcgisviz/reference/IFeatureLayerFeatureCollectionType.md)
  : IFeatureLayerFeatureCollectionType
- [`Basemaps()`](https://r.esri.com/arcgisviz/reference/Basemaps.md) :
  Basemaps
- [`RESTUnits()`](https://r.esri.com/arcgisviz/reference/RESTUnits.md) :
  RESTUnits
- [`IFontDecoration()`](https://r.esri.com/arcgisviz/reference/IFontDecoration.md)
  : IFontDecoration
- [`IFontStyle()`](https://r.esri.com/arcgisviz/reference/IFontStyle.md)
  : IFontStyle
- [`IFontWeight()`](https://r.esri.com/arcgisviz/reference/IFontWeight.md)
  : IFontWeight
- [`IRendererRotationType()`](https://r.esri.com/arcgisviz/reference/IRendererRotationType.md)
  : IRendererRotationType
- [`ILegendOptionsOrder()`](https://r.esri.com/arcgisviz/reference/ILegendOptionsOrder.md)
  : ILegendOptionsOrder
- [`IStatisticDefinitionStatisticType()`](https://r.esri.com/arcgisviz/reference/IStatisticDefinitionStatisticType.md)
  : IStatisticDefinitionStatisticType
- [`IStatisticDefinitionStatisticParametersOrderBy()`](https://r.esri.com/arcgisviz/reference/IStatisticDefinitionStatisticParametersOrderBy.md)
  : IStatisticDefinitionStatisticParametersOrderBy
- [`SimpleFillSymbolStyle()`](https://r.esri.com/arcgisviz/reference/SimpleFillSymbolStyle.md)
  : SimpleFillSymbolStyle
- [`SimpleLineSymbolStyle()`](https://r.esri.com/arcgisviz/reference/SimpleLineSymbolStyle.md)
  : SimpleLineSymbolStyle
- [`SimpleMarkerSymbolStyle()`](https://r.esri.com/arcgisviz/reference/SimpleMarkerSymbolStyle.md)
  : SimpleMarkerSymbolStyle
- [`SizePolicyScaleTypes()`](https://r.esri.com/arcgisviz/reference/SizePolicyScaleTypes.md)
  : SizePolicyScaleTypes
- [`WebChartDirectionalDataOrderOrderType()`](https://r.esri.com/arcgisviz/reference/WebChartDirectionalDataOrderOrderType.md)
  : WebChartDirectionalDataOrderOrderType
- [`WebChartLabelBehavior()`](https://r.esri.com/arcgisviz/reference/WebChartLabelBehavior.md)
  : WebChartLabelBehavior
- [`WebChartLegendPositions()`](https://r.esri.com/arcgisviz/reference/WebChartLegendPositions.md)
  : WebChartLegendPositions
- [`WebChartNullPolicyTypes()`](https://r.esri.com/arcgisviz/reference/WebChartNullPolicyTypes.md)
  : WebChartNullPolicyTypes
- [`WebChartRadarChartAxisLabelsOrientation()`](https://r.esri.com/arcgisviz/reference/WebChartRadarChartAxisLabelsOrientation.md)
  : WebChartRadarChartAxisLabelsOrientation
- [`WebChartQuerySpatialRelationship()`](https://r.esri.com/arcgisviz/reference/WebChartQuerySpatialRelationship.md)
  : WebChartQuerySpatialRelationship
- [`WebChartSortOrderKinds()`](https://r.esri.com/arcgisviz/reference/WebChartSortOrderKinds.md)
  : WebChartSortOrderKinds
- [`WebChartStackedKinds()`](https://r.esri.com/arcgisviz/reference/WebChartStackedKinds.md)
  : WebChartStackedKinds
- [`WebChartDataTransformations()`](https://r.esri.com/arcgisviz/reference/WebChartDataTransformations.md)
  : WebChartDataTransformations
- [`WebChartClassBreakTypes()`](https://r.esri.com/arcgisviz/reference/WebChartClassBreakTypes.md)
  : WebChartClassBreakTypes
- [`WebChartHeatChartHeatRulesTypes()`](https://r.esri.com/arcgisviz/reference/WebChartHeatChartHeatRulesTypes.md)
  : WebChartHeatChartHeatRulesTypes
- [`WebChartHeatChartViewTypes()`](https://r.esri.com/arcgisviz/reference/WebChartHeatChartViewTypes.md)
  : WebChartHeatChartViewTypes
- [`WebChartCalendarDatePartsUnits()`](https://r.esri.com/arcgisviz/reference/WebChartCalendarDatePartsUnits.md)
  : WebChartCalendarDatePartsUnits
- [`WebChartTemporalBinningUnits()`](https://r.esri.com/arcgisviz/reference/WebChartTemporalBinningUnits.md)
  : WebChartTemporalBinningUnits
- [`WebChartTextSymbolHorizontalAlignment()`](https://r.esri.com/arcgisviz/reference/WebChartTextSymbolHorizontalAlignment.md)
  : WebChartTextSymbolHorizontalAlignment
- [`WebChartTextSymbolVerticalAlignment()`](https://r.esri.com/arcgisviz/reference/WebChartTextSymbolVerticalAlignment.md)
  : WebChartTextSymbolVerticalAlignment
- [`WebChartTimeAggregationTypes()`](https://r.esri.com/arcgisviz/reference/WebChartTimeAggregationTypes.md)
  : WebChartTimeAggregationTypes
- [`IntlDateTimeDigitStyle()`](https://r.esri.com/arcgisviz/reference/IntlDateTimeDigitStyle.md)
  : IntlDateTimeDigitStyle
- [`IntlDateTimeFormatLength()`](https://r.esri.com/arcgisviz/reference/IntlDateTimeFormatLength.md)
  : IntlDateTimeFormatLength
- [`IntlFormatWidth()`](https://r.esri.com/arcgisviz/reference/IntlFormatWidth.md)
  : IntlFormatWidth
- [`IntlLocaleMatcher()`](https://r.esri.com/arcgisviz/reference/IntlLocaleMatcher.md)
  : IntlLocaleMatcher
- [`IntlDateTimeFormatOptionsFormatMatcher()`](https://r.esri.com/arcgisviz/reference/IntlDateTimeFormatOptionsFormatMatcher.md)
  : IntlDateTimeFormatOptionsFormatMatcher
- [`IntlDateTimeFormatOptionsHourCycle()`](https://r.esri.com/arcgisviz/reference/IntlDateTimeFormatOptionsHourCycle.md)
  : IntlDateTimeFormatOptionsHourCycle
- [`IntlDateTimeFormatOptionsMonth()`](https://r.esri.com/arcgisviz/reference/IntlDateTimeFormatOptionsMonth.md)
  : IntlDateTimeFormatOptionsMonth
- [`IntlDateTimeFormatOptionsTimeZoneName()`](https://r.esri.com/arcgisviz/reference/IntlDateTimeFormatOptionsTimeZoneName.md)
  : IntlDateTimeFormatOptionsTimeZoneName
- [`IntlNumberFormatOptionsCompactDisplay()`](https://r.esri.com/arcgisviz/reference/IntlNumberFormatOptionsCompactDisplay.md)
  : IntlNumberFormatOptionsCompactDisplay
- [`IntlNumberFormatOptionsCurrencyDisplay()`](https://r.esri.com/arcgisviz/reference/IntlNumberFormatOptionsCurrencyDisplay.md)
  : IntlNumberFormatOptionsCurrencyDisplay
- [`IntlNumberFormatOptionsCurrencySign()`](https://r.esri.com/arcgisviz/reference/IntlNumberFormatOptionsCurrencySign.md)
  : IntlNumberFormatOptionsCurrencySign
- [`IntlNumberFormatOptionsNotation()`](https://r.esri.com/arcgisviz/reference/IntlNumberFormatOptionsNotation.md)
  : IntlNumberFormatOptionsNotation
- [`IntlNumberFormatOptionsSignDisplay()`](https://r.esri.com/arcgisviz/reference/IntlNumberFormatOptionsSignDisplay.md)
  : IntlNumberFormatOptionsSignDisplay
- [`IntlNumberFormatOptionsStyle()`](https://r.esri.com/arcgisviz/reference/IntlNumberFormatOptionsStyle.md)
  : IntlNumberFormatOptionsStyle
