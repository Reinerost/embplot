# luci-plot

`luci-plot` is a small, dependency-free SVG plotting library intended for
OpenWrt LuCI and other lightweight embedded web interfaces.

It renders numeric or time-based data directly in the browser and does not
require a JavaScript charting framework.

## Features

- dependency-free SVG rendering
- numeric, index and Unix timestamp X axes
- one or two independent Y axes
- automatic or fixed Y-axis limits
- multiple data series
- missing values create gaps instead of false connecting lines
- optional min/max bands around a series
- hover values and legend
- declarative JSON-compatible configuration
- CSS-based series colors using custom properties
- rendering into detached DOM containers
- extended JavaScript configuration with custom value and format functions

## Minimal example

```html
<link rel="stylesheet" href="luci-plot.css">
<script src="luci-plot.js"></script>

<div id="plot"></div>

<script>
const data = [
    { time: 1788498000, temperature: 20.1 },
    { time: 1788498060, temperature: 21.4 },
    { time: 1788498120, temperature: 22.0 }
];

LuciPlot.render('#plot', data, {
    x: {
        key: 'time',
        type: 'time'
    },
    series: [
        {
            key: 'temperature',
            label: 'Temperature',
            unit: '°C',
            digits: 1
        }
    ]
});
</script>
```

## Declarative JSON form

A complete plot description may also be supplied as a JSON-compatible object:

```json
{
    "plot": {
        "x": {
            "key": "time",
            "type": "time",
            "format": "datetime"
        },
        "series": [
            {
                "key": "temperature",
                "label": "Temperature",
                "format": "number",
                "digits": 1,
                "unit": "°C"
            }
        ]
    },
    "data": [
        {
            "time": 1788498000,
            "temperature": 21.3
        }
    ]
}
```

Render it with:

```js
LuciPlot.render('#plot', spec);
```

The declarative form contains no JavaScript functions and can therefore be
created by a CGI program, ubus handler or another backend and transferred as
plain JSON.

## Two Y axes

Series can be assigned to named axes:

```js
axes: {
    temperature: {
        position: 'left',
        unit: '°C'
    },
    humidity: {
        position: 'right',
        unit: '%',
        min: 0,
        max: 100
    }
},
series: [
    {
        key: 'temperature',
        axis: 'temperature'
    },
    {
        key: 'humidity',
        axis: 'humidity'
    }
]
```

`min` and `max` are optional and may be specified independently. An omitted
limit is derived from the data.

## Min/max bands

Each series may optionally include a min/max band defined by lower and
upper limits for each data point.

The declarative interface uses `minKey` and `maxKey` to retrieve these
limits from the data entries. The extended JavaScript interface may
alternatively use accessor functions.

This is particularly useful for visualizing aggregated measurement data
containing average, minimum and maximum values.

See [API.md](API.md) for configuration details and examples.

## Named formats

The JSON-compatible interface provides these named formats:

- `number` — fixed-point number; `digits` defaults to 1
- `integer` — rounded integer
- `time` — locale time from a Unix timestamp in seconds
- `date` — locale date from a Unix timestamp in seconds
- `datetime` — locale date and time from a Unix timestamp in seconds

The JavaScript interface may use a function instead:

```js
series: [{
    value: entry => entry.sensor.temperature,
    format: value => value.toFixed(2) + ' °C'
}]
```

## Missing values

Missing or non-finite Y values are not plotted and break the corresponding
line. Invalid X values cause the complete data point to be ignored.

## Styling

Series colors are defined using the CSS custom property
`--luci-plot-series-color`:

```css
.luci-plot-series-0 {
    --luci-plot-series-color: #268bd2;
}
```

The default stylesheet provides seven series colors.

Each color definition is shared by the series line, min/max band,
legend marker, hover point and tooltip marker.

No JavaScript changes are required to customize series colors.

## Examples

See [examples/index.html](examples/index.html) for a complete example.

See [examples/detached.html](examples/detached.html) for an example
demonstrating min/max bands and rendering into a detached DOM container.

## API

See [`API.md`](API.md) for the complete configuration reference.

## License

Apache License 2.0.
