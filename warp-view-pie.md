# Pie, donut

    type = pie

![pie](assets/pie.png)

    type = donut

![donut](assets/donut.png)

## CSS vars

- Tooltip
    - --warp-view-chart-legend-bg
    - --warp-view-chart-legend-color
- Size
    - --warp-view-chart-width
    - --warp-view-chart-height

## Specific attributes
[See common attributes](common-attributes)

## Events
[See common events](common-events)


## Data format

[GTS](gts-format), GTS array, [complex data](complex-data) or specific format for data:

```json
[
    {
        "key":"serie0",
        "value":0.5018233101070095
    },
    {
        "key":"serie1",
        "value":0.3114082214643945
    },
    ...
]
```

## Specific complex data params

| Name | Type | Description |
|------|------|-------------|
| datasetColor | `string` | Color of the trace |

## Specific options and globalParams
[See common options](options)

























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
  "data": [["key", 54], ["key 2", 45]]
}
```

- **data**: data to be displayed as tuples.

## Option format

```json
{
  "type": "pie"
}
```

- **type**: chart type, possible values are 'pie', 'gauge' and 'doughnut'