# GTS Tree view

    type = globe

![globe](assets/globe.png)


## CSS vars
 
- --gts-classname-font-color : Font color for class name
- --gts-labelname-font-color : Font color for label name
- --gts-separator-font-color : Font color for label separator
- --gts-labelvalue-font-color : Font color for label value
- --gts-stack-font-color : Font color for the stack level label
- --gts-tree-expanded-icon : Icon for the expanded state of the stack level
- --gts-tree-collapsed-icon : Icon for the collapsed state of the stack level



## Specific attributes
[See common attributes](common-attributes)

| Name | Type | Default | Description |
|------|------|---------|-------------|

## Events
[See common events](common-events)

| Name | Type | Description |
|------|------|-------------|
| warpViewSelectedGTS | `any` |  Selected chip |

## Data format

[GTS](gts-format), GTS array or [complex data](complex-data).

## Specific complex data params

| Name | Type | Description |
|------|------|-------------|
| datasetColor | `string` | Color of the trace |

## Specific options and globalParams
[See common options](options)


















## Attributes

| Name | Type | Default | Description |
|------|------|---------|-------------|
| data | `object` | | Serialized JSON representation of data to display |

## Data format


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
- **data**: data to be displayed as a GTS list.

## Events

### warp-viewSelectedGTS

Emit selected GTS.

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