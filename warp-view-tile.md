# Tile view

Execute WarpScript against a Warp 10 instance and display result according to a graph type; 

Example :

```html
 <warp-view-tile 
  url="warp 10 url" 
  responsive="true" 
  unit="°C" 
  type="text"
  chart-title="Text">
  { 'data' 42 'globalParams' { 'bgColor' 'darkblue' 'fontColor' 'cyan' } }
</warp-view-tile>
```

## CSS vars
 
- --warp-view-tile-height : Height
- --warp-view-tile-width : Width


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
[See common params](params)

## Specific options and globalParams
[See common options](options)

| Name | Type | Default | Description |
|------|------|---------|-------------|
| autoRefresh | `number` | -1 | Interval in seconds to execute again the WarpScript. Use -1 to disable it |
| showErrors | `boolean` | true | Display error messages |
| showStatus | `boolean` | true | Display execution status |















## Attributes

| Name | Type | Default | Description |
|------|------|---------|-------------|
| options | `object` | | Serialized JSON representation of display options |
| unit | `string` | '' | Unit used |
| unit | `type` | 'line' | Chart type, possible value are are: 'line', 'scatter', 'step', 'area', 'bubble', 'pie', 'gauge', 'doughnut', 'polar', 'radar', 'bar', 'text', 'image', 'plot'  |
| chart-title | `string` | '' | Main title |
| show-legend | `boolean` | true | Shows a legend |
| responsive | `boolean` | false | Fit the parent space |
| gts-filter | `string` | '' | GTS Selector regular expression to filter displayed GTS |
| url | `string` | | URL of the Warp 10 endpoint |

## Data format produced by WarpScript

```json
[{
    "c": "class.name", 
    "l": { "label1": "label value"},  
    "a": { "attribute1": "attribute value"},
    "v" : [[0,0,0,true], [0,"a"]]
}, ... ]
```
or 

```json
{
  "data": [{
    "c": "class.name", 
    "l": { "label1": "label value"},  
    "a": { "attribute1": "attribute value"},
    "v" : [[0,0,0,true], [0,"a"]]
   }]
}
```

or 

```json
{
  "data": [["key", 54], ["key 2", 45]]
}
```

- **data**: data to be displayed as a GTS list.

## Events

### warp-viewSelectedGTS

```json
{
  "selected": true,
  "gts": {
   "c": "class.name", 
   "l": { "label1": "label value"},  
   "a": { "attribute1": "attribute value"},
   "v" : [[0,0,0,true], [0,"a"]]
  },
  "label": "class.name{label1=label value}"
}

``` 