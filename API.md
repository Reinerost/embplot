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

This interface may additionally use JavaScript functions for values or
formats where required.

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

## Which interface should be used?

Use the declarative interface when:

- data comes from CGI, REST, ubus or another backend
- the plot description should be transported as JSON
- no custom JavaScript functions are required

Use the extended JavaScript interface when:

- data already exists in application-specific JavaScript structures
- custom value functions are useful
- custom format functions are required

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

### Named formats

The declarative interface currently provides:

    number
    integer
    time
    date
    datetime

The extended JavaScript interface may additionally use functions for `value` and `format`.

## Missing values

Missing or non-finite values are not plotted.

A missing Y value creates a gap in the corresponding series.

A point with an invalid X value is ignored completely.


## Notes on axis limits

`min` and `max` constrain the corresponding Y axis. Either value may be
omitted. An omitted side is derived from the data and receives the normal
automatic padding. If both are supplied, the limits are used exactly.

## Formatter semantics

Named formats are intended for the declarative JSON interface:

- `number` — fixed-point numeric output; `digits` defaults to 1
- `integer` — rounded integer output
- `time` — locale time from a Unix timestamp in seconds
- `date` — locale date from a Unix timestamp in seconds
- `datetime` — locale date and time from a Unix timestamp in seconds

In JavaScript mode, `format` may instead be a function.
