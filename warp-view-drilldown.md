# Drilldown

    type = drilldown

![drilldown](assets/drilldown.png)

Displays a calendar heat map

## CSS vars

- Size
    - --warp-view-chart-width
    - --warp-view-chart-height
- Colors
    - --warp-view-font-color
    - --gts-classname-font-color
    - --gts-labelname-font-color
    - --gts-attrname-font-color
    - --gts-separator-font-color
    - --gts-labelvalue-font-color
    - --gts-attrvalue-font-color


## Specific attributes
[See common attributes](common-attributes)

## Events
[See common events](common-events)

## Data format

[GTS](gts-format), GTS array or [complex data](complex-data).

## Specific complex data params

| Name | Type | Description |
|------|------|-------------|
| minColor | `string` | Minimum color |
| maxColor | `string` | Maximum color |

## Specific options and globalParams
[See common options](common-options)

| Name | Type | Default | Description |
|------|------|---------|-------------|
| minColor | `string` | '#ffffff' | Minimum color |
| maxColor | `string` | '#333333' | Maximum color |
