# Warp View

This a collection of charting [web components](https://fr.wikipedia.org/wiki/Composants_web) dedicated to [Warp 10™](https://www.warp10.io)

![WarpView](assets/warpView.png)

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
  <script src="https://unpkg.com/@senx/warpview/warpview/elements/warpview-elements.js"></script>
</body>
</html>
```

## Components

The main component is [tile](warp-view-tile)

### Utilities

- [spinner](warp-view-spinner)
- [toggle](warp-view-toggle) 

### Charts types

<style>
  td img {
    border: solid 1px #c0c0c0;
  }
  td {
    vertical-align: top;
    width: 20%;
  }
</style>

<table>
  <tr>
    <td align="center">
      <img src="assets/mini/3dline.png" width=100px height=100px >
      <br>
      <a href="warp-view-3d-line">3D lines</a>
    </td>
    <td align="center">
      <img src="assets/mini/annotation.png" width=100px height=100px >
      <br>
      <a href="warp-view-annotation">Annotation</a>
    </td>
    <td align="center">
      <img src="assets/mini/bar.png" width=100px height=100px >
      <br>
      <a href="warp-view-bar">Bar (horizontal, vertical, stacked)</a>
    </td>
    <td align="center">
      <img src="assets/mini/box.png" width=100px height=100px >
      <br>
      <a href="warp-view-box">Box</a>
    </td>
    <td align="center">
      <img src="assets/mini/bubble.png" width=100px height=100px >
      <br>
      <a href="warp-view-bubble">Bubble chart</a>
    </td>
   </tr> 
  <tr>
    <td align="center">
      <img src="assets/mini/chart.png" width=100px height=100px >
      <br>
      <a href="warp-view-chart">Charts and area </a>
    </td>
    <td align="center">
      <img src="assets/mini/datagrid.png" width=100px height=100px >
      <br>
      <a href="warp-view-datagrid">Data grid</a>
    </td>
    <td align="center">
      <img src="assets/mini/display.png" width=100px height=100px >
      <br>
      <a href="warp-view-display">Text and date display</a>
    </td>
    <td align="center">
      <img src="assets/mini/drilldown.png" width=100px height=100px >
      <br>
      <a href="warp-view-drilldown">Calendar heatmap</a>
    </td>
    <td align="center">
      <img src="assets/mini/drops.png" width=100px height=100px >
      <br>
      <a href="warp-view-drops">Drops</a>
    </td>
   </tr> 
  <tr>
    <td align="center">
      <img src="assets/mini/gauge.png" width=100px height=100px >
      <br>
      <a href="warp-view-gauge">Gauges</a>
    </td>
    <td align="center">
      <img src="assets/mini/globe.png" width=100px height=100px >
      <br>
      <a href="warp-view-globe">3D globe<a>
    </td>
    <td align="center">
      <img src="assets/mini/gts-tree.png" width=100px height=100px >
      <br>
      <a href="warp-view-gts-tree">GTS tree</a>
    </td>
    <td align="center">
      <img src="assets/mini/image.png" width=100px height=100px >
      <br>
      <a href="warp-view-image">Image</a>
    </td>
    <td align="center">
      <img src="assets/mini/map.png" width=100px height=100px >
      <br>
      <a href="warp-view-map">Map</a>
    </td>
   </tr> 
  <tr>
    <td align="center">
      <img src="assets/mini/pie.png" width=100px height=100px >
      <br>
      <a href="warp-view-pie">Pie and donut</a>
    </td>
    <td align="center">
      <img src="assets/mini/plot.png" width=100px height=100px >
      <br>
      <a href="warp-view-plot">Multi chart plot<a>
    </td>
    <td align="center">
      <img src="assets/mini/polar.png" width=100px height=100px >
      <br>
      <a href="warp-view-polar">polar chart</a>
    </td>
    <td align="center">
      <img src="assets/mini/radar.png" width=100px height=100px >
      <br>
      <a href="warp-view-radar">Radar chart</a>
    </td>
    <td align="center">
      <img src="assets/mini/spectrum.png" width=100px height=100px >
      <br>
      <a href="warp-view-spectrum">Histogram</a>
    </td>
   </tr> 
</table>

## About

- [Warp 10™](https://www.warp10.io)
- [SenX](https://senx.io)