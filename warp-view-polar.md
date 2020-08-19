# Polar chart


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
  "data": [{
    "c": "class.name", 
    "l": { "label1": "label value"},  
    "a": { "attribute1": "attribute value"},
    "v" : [[0,0,0,4], [0,2]]
   }]
}
```
- **data**: data to be displayed as a GTS list.

## Option format

```json
{
  "gridLineColor": "#ffee77"
  }
```

- **gridLineColor**: Grid line color and axis labels color. Default: #8e8e8e