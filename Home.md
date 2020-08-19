# Warp View

This a collection of charting [web components](https://fr.wikipedia.org/wiki/Composants_web) dedicated to [Warp 10™](https://www.warp10.io)

![Warp 10](https://blog.senx.io/wp-content/uploads/2018/10/warp10bySenx.png)

## Getting started

    npm i @senx/warpview --save
    
    yarn add @senx/warpview

## Usage

```html
<html>
<head>
  <title>Test</title>
 
</head>
<body>
  <warp-view-spinner />
  
  <div style="width: 100%; height: 800px;">
    <warp-view-tile url="https:/warp10-backend/api/v0/exec" responsive="true" showLegend="false"
      chart-title="">
    
      // WARPSCRIPT
      
    </warp-view-tile>
  </div>
  <script src="https://unpkg.com/@senx/warpview/dist/warpview/elements/warpview-elements.js"></script>
</body>
</html>
```

## Components

### Utilities

- [spinner](warp-view-spinner)

### Charts types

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


## Integrations

[See here](https://stenciljs.com/docs/framework-integration)

## About

- [Warp 10™](https://www.warp10.io)
- [SenX](https://senx.io)