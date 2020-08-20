# Complex data JSON format

## Attributes

- `data`: Data array, could be a GTS array or a specific data array depending of the data format expected by the component.
- `params`: Array of parameters. Each parameter applies to the corresponding data item depending of the coponent's options
- `globalParams`: Map of options which applies to the component

## Sample

```json
{
  "data": [{
    "c": "class.name", 
    "l": { "label1": "label value"},  
    "a": { "attribute1": "attribute value"},
    "v" : [[0,0,0,true], [0,"a"]]
   }]
   "globalParams": { 
       "type": "annotation",
       "timeMode": "timestamp"
    }
}
```

## Common global params

Refer to [options](options)

## Common params
