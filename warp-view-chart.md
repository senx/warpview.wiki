# Line chart 


    type = line

![chart1](assets/chart1.png)

    type = area

![chart2](assets/chart2.png)

    type = spline

![chart3](assets/chart3.png)

    type = step

![chart4](assets/chart4.png)

    type = scatter

![chart5](assets/chart5.png)


## CSS vars

- Tooltip
    - --warp-view-chart-legend-bg
    - --warp-view-chart-legend-color
- Size
    - --warp-view-chart-width
    - --warp-view-chart-height
- Colors
    - --warp-view-font-color
    - --warp-view-chart-grid-color


## Specific attributes
[See common attributes](common-attributes)

## Events
[See common events](common-events)

| Name | Type | Description |
|------|------|-------------|
| pointHover | `{ x: number, y: number }` |  Emit mouse position |
| boundsDidChange | `{ bounds: { min: number, max: number }, source: 'chart' }` |  Emit new time range after scroll/zoom in ms if timeMode is 'date', in us if timeMode is timestamp |

## Data format

[GTS](gts-format), GTS array or [complex data](complex-data).

## Specific complex data params
[See common params](common-params)

## Specific options and globalParams
[See common options](common-options)

| Name | Type | Default | Description |
|------|------|---------|-------------|
| showRangeSelector | `boolean` | true | Display a time range selector |
| timeMode | `string` | 'date' | date, timestamp |
| showDots | `boolean` | false | Show dots on traces |
| type | `string` | 'line' | Chart type, could be: 'line', 'spline', 'step', 'step-after', 'step-before', 'area', 'scatter' |

## Sample

```html
<warpview-tile
          url="https://warp.senx.io/api/v0/exec"
          responsive="true"
          type="line">
0 5 <% 'j' STORE
    NEWGTS 'series' $j TOSTRING + RENAME 'gts' STORE
    0 10 <%
        'i' STORE
        $gts NOW $i RAND + STU * - RAND RAND RAND 1000.0 * RAND  ADDVALUE DROP
    %> FOR
    $gts
%> FOR
</warpview-tile>
```
