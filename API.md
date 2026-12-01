# luci-plot API

`luci-plot` currently provides two public interfaces:

1. a declarative JSON-compatible interface
2. an extended JavaScript interface

Both interfaces use the same renderer and support the same basic plotting
features.

## Declarative JSON-compatible interface

This is the preferred interface when plot configuration and data are provided
by a backend, CGI script or API.

The complete plot description can be represented as JSON:

    {
        "plot": {
            "x": {
                "key": "time",
                "type": "time",
                "label": "Time"
            },

            "axes": {
                "temperature": {
                    "position": "left",
                    "unit": "°C"
                }
            },

            "series": [
                {
                    "key": "temperature",
                    "label": "Temperature",
                    "axis": "temperature",
                    "format": "number"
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

Typical browser-side usage:

    const spec = await response.json();
    LuciPlot.render('#plot', spec);

The declarative interface does not contain JavaScript functions and can
therefore be generated and transported as plain JSON.

## Extended JavaScript interface

The original JavaScript interface remains available:

    LuciPlot.render('#plot', data, {
        x: {
            key: 'rpm',
            type: 'number',
            label: 'RPM'
        },

        series: [
            {
                key: 'temperature',
                label: 'Temperature'
            }
        ]
    });

This interface may additionally use JavaScript functions for value accessors or
formatters where required. A `value` function receives the current entry and its
zero-based index as arguments:

    value: (entry, index) => ...

Example:

    LuciPlot.render('#plot', data, {
        x: {
            value: entry => entry.timestamp
        },

        series: [
            {
                value: entry => entry.sensor.value,
                format: value => value.toFixed(2)
            }
        ]
    });

### Vector input

The JavaScript interface can also work directly with separate data vectors.

This is useful when X and Y values already exist as arrays and converting them
into an array of objects would only add unnecessary processing and memory use.

For example:

    const time = [
        1788498000,
        1788498060,
        1788498120,
        1788498180
    ];

    const temperature = [ 20.1, 21.4, 22.0, 22.8 ];

    LuciPlot.render('#plot', time, {
        x: {
            type: 'time',
            value: value => value,
            format: 'time'
        },

        series: [
            {
                label: 'Temperature',
                unit: '°C',
                value: (entry, index) => temperature[index],
                digits: 1
            }
        ]
    });

The array passed as the second argument to `render()` supplies the entries over
which the renderer iterates. In this example the entries are also the X values.

Additional vectors are accessed through the `index` argument passed to a
`value` function:

    value: (entry, index) => vector[index]

Multiple vectors can therefore be plotted without constructing intermediate
objects:

    const x = [ 0, 10, 20, 30, 40 ];
    const voltage = [ 12.1, 12.3, 12.4, 12.2, 12.0 ];
    const current = [ 1.2, 1.5, 1.8, 1.4, 1.1 ];

    LuciPlot.render('#plot', x, {
        x: {
            value: value => value,
            type: 'number'
        },

        series: [
            {
                label: 'Voltage',
                unit: 'V',
                value: (entry, index) => voltage[index]
            },
            {
                label: 'Current',
                unit: 'A',
                value: (entry, index) => current[index]
            }
        ]
    });

The number of processed points is determined by the array passed as the second
argument to `render()`. Missing or non-finite values returned by a series
`value` function are handled in the same way as missing values in object-based
input and create a gap in that series.

## Which interface should be used?

Use the declarative interface when:

- data comes from CGI, REST, ubus or another backend
- the plot description should be transported as JSON
- no custom JavaScript functions are required

Use the extended JavaScript interface when:

- data already exists in application-specific JavaScript structures
- custom accessors are useful
- custom formatter functions are required

The declarative interface is intended to cover the normal application case.
The JavaScript interface remains available for more specialized use cases.

## Common plot configuration

### X axis

Common fields:

    key
    type
    label
    format

Supported X axis types currently include:

    index
    number
    time

### Series

Common fields:

    key
    label
    axis
    format
    digits
    minKey
    maxKey

### Min/max bands

Each series may optionally include a band representing lower and upper
limits around the series values.

The limits are specified independently for each data point.

| Property | Type | Description |
| --- | --- | --- |
| `minKey` | string | Field containing the lower limit |
| `maxKey` | string | Field containing the upper limit |
| `minValue` | function | Custom accessor for the lower limit |
| `maxValue` | function | Custom accessor for the upper limit |

The declarative interface uses `minKey` and `maxKey`.

The extended JavaScript interface may additionally use `minValue` and
`maxValue` accessor functions.

These properties describe per-point values, not fixed limits or Y-axis
ranges.

#### Declarative example

```json
{
    "plot": {
        "x": {
            "key": "time",
            "type": "time"
        },
        "series": [
            {
                "key": "temperature",
                "label": "Temperature",
                "unit": "°C",
                "minKey": "temperature_min",
                "maxKey": "temperature_max"
            }
        ]
    },
    "data": [
        {
            "time": 1788498000,
            "temperature": 21.3,
            "temperature_min": 19.8,
            "temperature_max": 23.1
        },
        {
            "time": 1788498060,
            "temperature": 22.1,
            "temperature_min": 20.4,
            "temperature_max": 24.0
        }
    ]
}
```

#### Extended JavaScript example

```js
series: [
    {
        label: 'Temperature',
        value: entry => entry.temperature.avg,
        minValue: entry => entry.temperature.min,
        maxValue: entry => entry.temperature.max
    }
]
```

#### Rendering behavior

- The band uses the same series color as the corresponding line.
- The band is rendered with reduced opacity.
- Missing or non-finite limits create gaps in the band.
- At least two consecutive points with valid limits are required
  to render a band segment.
- Band rendering is independent of the main series line.

A missing main series value does not necessarily interrupt the band
if both limits remain valid.

### Y axes

Named Y axes are configured using:

    axes: {
        temperature: {
            position: 'left',
            unit: '°C',
            min: 0,
            max: 100
        }
    }

Up to two independent Y axes are currently supported.

`min` and `max` are optional and may be specified independently.

### Named formatters

The declarative interface currently provides:

    number
    integer
    time
    date
    datetime

The extended JavaScript interface may additionally use formatter functions.

## Missing values

Missing or non-finite values are not plotted.

A missing Y value creates a gap in the corresponding series.

A point with an invalid X value is ignored completely.

## Styling

The appearance of the plot is controlled through CSS.

Series colors are defined using the CSS custom property
`--luci-plot-series-color`.

For example:

```css
.luci-plot-series-0 {
    --luci-plot-series-color: #268bd2;
}
```

The default stylesheet provides seven series colors, using the classes
`luci-plot-series-0` through `luci-plot-series-6`.

The same color definition is used by:

- series lines
- min/max bands
- legend markers
- hover points
- tooltip markers

Applications using custom stylesheets should define
`--luci-plot-series-color` instead of assigning the `stroke` property
directly to the series classes.

This ensures consistent colors across all plot elements without
requiring JavaScript to read computed CSS styles.

## Rendering into detached containers

The target element does not need to be attached to the document when
`render()` is called.

For example:

```js
const container = document.createElement('div');

LuciPlot.render(container, spec);

document.getElementById('plot').appendChild(container);
```

Series colors are resolved by CSS rather than by reading computed
styles during rendering.

This allows plots to be constructed before their containers are
inserted into the document, as required by some application frameworks,
including OpenWrt LuCI.

See [examples/detached.html](examples/detached.html) for a working example.
