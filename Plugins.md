Sample plugins can be found [here](https://github.com/highcharts/highcharts-editor/tree/master/plugins).

## Editor Plugins (for doing stuff with chart data)

The editor supports data handling plugins. Plugins are registered using the `highed.plugins.editor.install` function. They must also be activated, either by calling `highed.plugins.editor.use(<plugin name>, <plugin options>)`, or by supplying the name of the plugin in the editor constructor.

**Sample Plugin: JQuery Rest Integration**
    
    highed.plugins.editor.install('jquery-simple-rest', {
    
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

## Data Import Plugins (for importing data)

Data import plugins can be attached using `highed.plugins.import.install(...)`.

These plugins add functionality to the Web Import system. 

**Example: Register a basic CSV plugin**
    
    highed.plugins.import.install('CSV', {
        description: "Standard CSV Import",
        treatAs: 'csv',
        fetchAs: 'text',
        filter: function (data, options, fn) {
            //Validate CSV here... 
            fn(wasInvalid, data);
        }
    });

**Example: Register a Socrata plugin**
    
    highed.plugins.import.install('Socrata', {
            description: 'Socrata is an open data format commonly used for various government sources. <a href="http://www.opendatanetwork.com/" target="_blank">http://www.opendatanetwork.com/</a>',
            treatAs: 'csv',
            fetchAs: 'json',
            defaultURL: 'https://finances.worldbank.org/resource/czdd-amke.json',
            options: {
                includeFields: {
                    type: 'string',
                    label: 'Fields to include, separate by whitespace',
                    default: 'fiscal_year amount_us_millions_'                        
                }
            },
            filter: function (data, options, fn) {
                var csv = [], header = [];

                options.includeFields = highed.arrToObj(options.includeFields.split(' '));

                if (highed.isArr(data)) {

                    //Only include things we're interested in
                    data = data.map(function (d) {
                        var r = {};
                        Object.keys(options.includeFields).forEach(function (c) {
                            r[c] = d[c];
                        });
                        return r;
                    });

                    data.forEach(function (row, i) {
                        var rdata = [];                            
                        
                        Object.keys(row).forEach(function (key) {
                            var col = row[key];

                            if (!options.includeFields[key]) {
                                return;
                            }

                            if (i == 0) {
                                header.push(key);
                            }

                            rdata.push(col);
                            
                        });
                        csv.push(rdata.join(','));
                    });
                }

                fn(false, [header.join(',')].concat(csv).join('\n'));
            }
    );

To enable import plugins, add its name to the `plugins` array supplied when creating either the importer or the editor:
    
    highed.DataImporter(.., {plugins: ['NAME']})
    OR
    highed.Editor(...,{importer: {plugins: ['NAME']}});

## Export plugins

To add export plugins, call `highed.plugins.export.install(<name>, <definition>)`.

**Example**
    
    highed.plugins.export.install('My Plugin', {
        description: 'Description Test',
        //Custom options - will produce a UI
        options: {
            myOption: {
                type: 'string',
                label: 'Custom Option'
            }
        },
        //Function to call when performing an export
        //Chart is an instance of ChartPreview containing the current chart
        export: function (options, chart, fn) {
           //Do stuff, then call fn(). First argument is an error message or false
        }
    });

Similarly to import plugins, plugins must be explicitly enabled when creating the editor:

    highed.Exporter(.., {plugins: ['NAME']})
    OR
    highed.Editor(...,{exporter: {plugins: ['NAME']}});