# Options

## Attributes

| Name | Type | Default | Description |
|------|------|---------|-------------|
| type | `string` | 'plot' | Chart type |
| timeMode | `string` | 'date' | date, timestamp or custom |
| timeZone | `string` | 'UTC' | Timezone |
| timeUnit | `string` | 'us' | Warp 10 time unit (us, ms, ns) |
| scheme | `string` | 'WARP10' | Color scheme (COHESIVE, COHESIVE_2, BELIZE, VIRIDIS, MAGMA, INFERNO, PLASMA, YL_OR_RD, YL_GN_BU, BU_GN, WARP10, NINETEEN_EIGHTY_FOUR, ATLANTIS, DO_ANDROIDS_DREAM, DELOREAN, CTHULHU, ECTOPLASM, T_MAX_400_FILM ) |
| showLegend | `boolean` | false | Display the chart legend |
| unit | `string` | | Unit to be displayed |


## Charts types

- [line3d](warp-view-3d-line)
- [spectrum](warp-view-spectrum)
    - histogram2dcontour
    - histogram2d
- [chart](warp-view-chart)
    - line
    - spline
    - step
    - step-after
    - step-before
    - area
    - scatter
- [pie](warp-view-pie)
    - pie
    - donut
- [polar](warp-view-polar)
- [radar](warp-view-radar)
- [bar](warp-view-bar)
- [bubble](warp-view-bubble)
- [annotation](warp-view-annotation)
- [gts-tree](warp-view-gts-tree)
- [datagrid](warp-view-datagrid)
- [display](warp-view-display)
- [drilldown](warp-view-drilldown)
- [image](warp-view-image)
- [map](warp-view-map)
- [gauge](warp-view-gauge)
    - gauge
    - bullet
- [plot](warp-view-plot)
- [box](warp-view-box)
    - box
    - box-date
- [globe](warp-view-event-globe)
- [drops](warp-view-event-drops)