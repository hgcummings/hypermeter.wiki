The JSON reporter can be used to generate graphs locally rather than using plotly.

### Chart.js

For example, using [Chart.js](http://www.chartjs.org/) as follows:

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

#### results.html
    <!DOCTYPE html>
    <html>
    <head>
        <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/1.0.1/Chart.min.js"></script>
        <style>
            body {
                font-family: 'Helvetica Neue', 'Helvetica', 'Arial', sans-serif;
            }
            #legend li {
                list-style-type: none;
            }
            #legend li span {
                width: 2em;
                height: 0.2em;
                border-radius: 0.1em;
                display: inline-block;
                margin-bottom: 0.2em;
                margin-right: 0.5em;
            }
        </style>
    </head>
    <body>
        <canvas id="chart" width="1200" height="640"></canvas>
        <div id="legend"></div>
        <script type="text/javascript">
            var req = new XMLHttpRequest();
            req.onload = function() {
                var data = JSON.parse(req.responseText);
                data.datasets.forEach(function(dataset, index) {
                    var hue = (360*(index+0.5) / data.datasets.length);
                    dataset.strokeColor = dataset.pointColor = "hsl(" + hue + ", 50%, 50%)";
                });

                var ctx = document.getElementById("chart").getContext("2d");
                var lineChart = new Chart(ctx).Line(data, {
                    datasetFill : false
                });
                document.getElementById("legend").innerHTML = lineChart.generateLegend();
            }
            req.open('GET', '/chart.json', true);
            req.send();
        </script>
    </body>
    </html>

### Other graphing libraries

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