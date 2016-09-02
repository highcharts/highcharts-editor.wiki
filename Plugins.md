The editor supports data handling plugins. Plugins are registered using the `highed.plugins.install` function. They must also be activated, either by calling `highed.plugins.use(<plugin name>, <plugin options>)`, or by supplying the name of the plugin in the editor constructor.

**Sample Plugin: JQuery Rest Integration**
    
    highed.plugins.install('jquery-simple-rest', {
    
        //Contains information about the plugin - optional
        meta: {
            version: '1.0.0',
            author: 'Highsoft',
            homepage: 'https://github.com/highcharts/highcharts-editor/plugins/jquery-simple-rest.js'
        },
        
        //Add additional external dependencies here
        dependencies: [
            'https://code.jquery.com/jquery-3.1.0.min.js'
        ],
    
        //This is the prototype options which the plugin accepts
        options: {
            'url': {
                required: true,
                type: 'string'
            }
        },
    
        //Called when the chart changes
        chartchange: function (chart, options) {
            jQuery.ajax({
                url: options.url,
                data: chart.json,
                dataType: 'json',
                type: 'post',
                success: function () {
                    highed.snackBar('CHART SAVED');
                },
                error: function (xhr, errString) {
                    highed.snackBar('unable to save chart: ' + errString);
                }
            })
        }
    });