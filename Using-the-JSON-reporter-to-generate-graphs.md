The JSON reporter can be used to generate graphs locally rather than using plotly.

### Chart.js

To use [Chart.js](http://www.chartjs.org/) you would need config like the following:

#### config.json
    ....
    "reporters": {
        "console": null,
        "json": {
            "filename": "chart.json",
            "plotListKey": "datasets",
            "plotNameKey": "label",
            "build": "$BUILD_NUMBER"
        }
    }
    ....

And HTML as in [this Gist](https://gist.github.com/hgcummings/637c20d92abf2cfbaed8).

### Chartist

To use [Chartist](http://gionkunz.github.io/chartist-js/), you would need config like the following:

    "reporters": {
        "console": null,
        "json": {
            "filename": "chart.json",
            "plotListKey": "series",
            "plotNameKey": "name",
            "build": "$BUILD_NUMBER"
        }
    }

And HTML something like the 'Line Chart With Tooltips' example on http://gionkunz.github.io/chartist-js/examples.html