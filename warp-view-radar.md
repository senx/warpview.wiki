# Radar chart

    type = radar

![radar](assets/radar.png)

## CSS vars

- Tooltip
    - --warp-view-chart-legend-bg
    - --warp-view-chart-legend-color
- Size
    - --warp-view-chart-width
    - --warp-view-chart-height
- Colors
    - --warp-view-chart-grid-color
    - --warp-view-font-color

## Specific attributes
[See common attributes](common-attributes)

## Events
[See common events](common-events)

## Data format

[GTS](gts-format), GTS array or [complex data](complex-data).

## Specific complex data params

| Name | Type | Description |
|------|------|-------------|
| datasetColor | `string` | Color of the trace |

## Specific options and globalParams
[See common options](options)

| Name | Type | Default | Description |
|------|------|---------|-------------|
| timeMode | `string` | 'date' | date, timestamp |


## Sample

```html
<warpview-tile
          url="https://warp.senx.io/api/v0/exec"
          responsive="true"
          type="polar">
0 2 <% 'j' STORE
    NEWGTS 'series' $j TOSTRING + RENAME 'gts' STORE
    0 10 <%
        'i' STORE
        $gts NOW $i RAND + STU * - NaN NaN NaN $i RAND +  ADDVALUE DROP
    %> FOR
    $gts
%> FOR
</warpview-tile>
```


## CSS vars

- --warp-view-chart-width : Width
- --warp-view-chart-height : Height
- --warp-view-font-color : Title font color

## Specific attributes
[See common attributes](common-attributes)

| Name | Type | Default | Description |
|------|------|---------|-------------|

## Events
[See common events](common-events)

| Name | Type | Description |
|------|------|-------------|

## Data format

[GTS](gts-format), GTS array or [complex data](complex-data).

## Specific complex data params

| Name | Type | Description |
|------|------|-------------|
| datasetColor | `string` | Color of the trace |

## Specific options and globalParams
[See common options](options)

| Name | Type | Default | Description |
|------|------|---------|-------------|
| timeMode | `string` | 'date' | date, timestamp |























## Attributes

| Name | Type | Default | Description |
|------|------|---------|-------------|
| showLegend | `boolean` | true | Shows a legend |
| responsive | `boolean` | false | Fit the parent space |
| width | `string` | '' | Fixed width |
| height | `string` | '' | Fixed height |
| options | `object` | | Serialized JSON representation of display options |
| data | `object` | | Serialized JSON representation of data to display |

## Data format


```json
{
  "data":[
    { "data A":[{"a":0},{"b":3},{"c":0},{"d":1},{"e":4}] },
    { "data B":[{"a":1},{"b":1},{"c":4},{"d":2},{"e":3}] }
  ]
}
```
- **data**: data to be displayed

## Option format

```json
{
  "gridLineColor": "#ffee77"
}
```

- **gridLineColor**: Grid line color and axis labels color. Default: #8e8e8e