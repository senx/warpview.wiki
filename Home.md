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
<script src="https://cdn.jsdelivr.net/npm/@senx/warpview/elements/warpview-elements.js"></script>
</head>
<body>
  
  <div style="width: 100%; height: 800px;">
    <warp-view-tile 
      url="https:/warp10-backend/api/v0/exec"
      options='{"showDots":false,"scheme":"WARP10"}' 
      type="line"
      responsive="true" 
      chart-title="Sample"
    >NEWGTS 'g' STORE
      0 9 <% 'ts' STORE $g $ts STU * NOW + NaN NaN NaN RAND ADDVALUE DROP %> FOR
      $g 
    </warp-view-tile>
  </div>
</body>
</html>
```

## Components

The main component is [tile](warp-view-tile)

### Utilities

- [spinner](warp-view-spinner)
- [toggle](warp-view-toggle) 

### Charts types



<table>
  <tr>
    <td align="center">
      <img src="assets/pictos_warpview_200-01.png" width=100px height=100px >
      <br>
      <a href="warp-view-3d-line">3D lines</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-20.png" width=100px height=100px >
      <br>
      <a href="warp-view-annotation">Annotation</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-02.png" width=100px height=100px >
      <br>
      <a href="warp-view-bar">Bar (horizontal, vertical, stacked)</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-03.png" width=100px height=100px >
      <br>
      <a href="warp-view-box">Box</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-04.png" width=100px height=100px >
      <br>
      <a href="warp-view-bubble">Bubble chart</a>
    </td>
   </tr> 
  <tr>
    <td align="center">
      <img src="assets/pictos_warpview_200-05.png" width=100px height=100px >
      <br>
      <a href="warp-view-chart">Charts and area </a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-07.png" width=100px height=100px >
      <br>
      <a href="warp-view-datagrid">Data grid</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-08.png" width=100px height=100px >
      <br>
      <a href="warp-view-display">Text and date display</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-09.png" width=100px height=100px >
      <br>
      <a href="warp-view-drilldown">Calendar heatmap</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-10.png" width=100px height=100px >
      <br>
      <a href="warp-view-drops">Drops</a>
    </td>
   </tr> 
  <tr>
    <td align="center">
      <img src="assets/pictos_warpview_200-11.png" width=100px height=100px >
      <br>
      <a href="warp-view-gauge">Gauges</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-13.png" width=100px height=100px >
      <br>
      <a href="warp-view-globe">3D globe<a>
    </td>
    <td align="center">
      <img src="assets/mini/gts-tree.png" width=100px height=100px >
      <br>
      <a href="warp-view-gts-tree">GTS tree</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-14.png" width=100px height=100px >
      <br>
      <a href="warp-view-image">Image</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-15.png" width=100px height=100px >
      <br>
      <a href="warp-view-map">Map</a>
    </td>
   </tr> 
  <tr>
    <td align="center">
      <img src="assets/pictos_warpview_200-16.png" width=100px height=100px >
      <br>
      <a href="warp-view-pie">Pie and donut</a>
    </td>
    <td align="center">
      <img src="assets/mini/plot.png" width=100px height=100px >
      <br>
      <a href="warp-view-plot">Multi chart plot<a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-17.png" width=100px height=100px >
      <br>
      <a href="warp-view-polar">Polar chart</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-18.png" width=100px height=100px >
      <br>
      <a href="warp-view-radar">Radar chart</a>
    </td>
    <td align="center">
      <img src="assets/pictos_warpview_200-19.png" width=100px height=100px >
      <br>
      <a href="warp-view-spectrum">Spectrum</a>
    </td>
   </tr> 
</table>

## About

- [Warp 10™](https://www.warp10.io)
- [SenX](https://senx.io)
