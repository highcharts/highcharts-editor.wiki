## highed.ChartCustomizer(parent, attributes) - constructor
**UI For customizing a chart**
### Arguments
  * `parent - domnode`: the node to attach the editor to
  * `attributes - object`: the attributes
    * `noAdvanced (bool)` - set to false to force disable the advance view
    * `availableSettings (string|array)` - whitelist of exposed settings

### Methods
  * `resize(w, h)`: Force a resize of the editor
    * `w`: `false`, Argument #1
    * `h`: `false`, Argument #2
  * `init(foptions, coptions)`: Init the customizer
    * `foptions`: `object`, the customized options
    * `coptions`: `object`, the full chart options
  * `focus(thing, x, y)`: Focus a category
    * `thing`: `anything`, the category to focus
    * `x`: `false`, Argument #2
    * `y`: `false`, Argument #3

### Emitted Events
  * `PropertyChange`: when a property changes
    * `{string} (string)` - the path of the change
    * `{anything} (anything)` - the new value
    * `{number} (number)` - the change array index

### Definition

`src/ui/highed.chart.customizer.js:37`:  
`highed.ChartCustomizer = function (parent, attributes) {`

## highed.ChartTemplateSelector(parent) - constructor
**UI for selecting a chart template from the ones defined in meta/highed.meta.charts.js**
### Arguments
  * `parent - domnode`: the parent to attach the selector to

### Emitted Events
  * `Select`: when selecting a template
    * `{object} (object)` - the template definition

### Definition

`src/ui/highed.chart.template.selector.js:34`:  
`highed.ChartTemplateSelector = function (parent) {`

## highed.ChartPreview(parent, attributes) - constructor
**Basic chart preview**

This is just a facade to Highcharts.Chart mostly.
It implements a sliding drawer type widget,
where the initial state can be as part of the main DOM,
and where the expanded state covers most of the screen (90%)

### Arguments
  * `parent - false`: Argument #1
  * `attributes - false`: Argument #2

### Definition

`src/ui/highed.chartpreview.js:33`:  
`highed.ChartPreview = function (parent, attributes) {`

## highed.DataImporter(parent, attributes) - constructor
**Data importer widget**
### Arguments
  * `parent - domnode`: the node to attach the widget to
  * `attributes - object`: the settings
    * `options (string)` - the options to include: &#x60;csv json plugins samples&#x60;
    * `plugins (string)` - the plugins to activate (must have been installed first)

### Methods
  * `resize(w, h)`: Force a resize of the widget
    * `w`: `false`, Argument #1
    * `h`: `false`, Argument #2

### Emitted Events
  * `ImportChartSettings`: when importing chart settings
  * `ImportCSV`: when importing CSV
  * `ImportJSON`: when importing JSON

### Definition

`src/ui/highed.dataimporter.js:77`:  
`highed.DataImporter = function (parent, attributes) {`

## highed.Exporter(parent, attributes) - constructor
**Export widget**
### Arguments
  * `parent - domnode`: the node to attach the widget to
  * `attributes - object`: the options
    * `options (string)` - things to include: &#x60;csv html json plugins&#x60;
    * `plugins (string|array)` - plugins to activate

### Methods
  * `init(chartData, chartHTML, chartSVG, chartPreview)`: Set the export boxes based on chart JSON data (chart.options)
    * `chartData`: `object`, the chart JSON
    * `chartHTML`: `string`, chart HTML
    * `chartSVG`: `string`, chart svg
    * `chartPreview`: `object`, instance of highed.ChartPreview
  * `resize(w, h)`: Force a resize of the UI
    * `w`: `false`, Argument #1
    * `h`: `false`, Argument #2

### Definition

`src/ui/highed.exporter.js:97`:  
`highed.Exporter = function (parent, attributes) {`

## highed.WizardBar(parent, bodyParent, attributes) - constructor
**This is a component that implements a toolbar with wizard steps**
### Arguments
  * `parent - domnode`: the dom node to attach the UI to
  * `bodyParent - domnode`: the dom node to attach the stepper body to
  * `attributes - object`: options for the object

### Emitted Events
  * `Step`: when stepping back or forth
  * `AddStep`: when adding a step to the stepper

### Definition

`src/ui/highed.wizbar.js:34`:  
`highed.WizardBar = function (parent, bodyParent, attributes) {`

## highed.Editor(parent, attributes) - constructor
**The main chart editor object**
### Arguments
  * `parent - false`: Argument #1
  * `attributes - false`: Argument #2

### Methods
  * `resize()`: 

### Emitted Events
  * `ChartChange`: when the chart changes
    * `{object} (object)` - new chart data
  * `ChartChangedLately`: when the chart changes, on a throttle so events are not emitted more frequently than every 100ms
    * `{object} (object)` - new chart data

### Return

`highed.Editor` - A new instance of an editor

### Definition

`src/editors/highed.editor.js:139`:  
`highed.Editor = function (parent, attributes) {`

## highed.ModalEditor(summoner, attributes, fn) - constructor
**A modal editor**
### Arguments
  * `summoner - domnode`: the node which spawns the editor
  * `attributes - object`: properties sent to the editor
  * `fn - function`: function to call when done editing, argument is embeddable HTML

### Methods
  * `attachToSummoner(nn)`: Attach to a new summoner
    * `nn`: `domnode`, the new node to attach to

### Definition

`src/editors/highed.modaleditor.js:32`:  
`highed.ModalEditor = function (summoner, attributes, fn) {`

## highed.SimpleEditor(parent, attributes) - constructor
**Simple one-pane editor**
### Arguments
  * `parent - domnode`: the node to attach to
  * `attributes - object`: the options for the editor
    * `importer (object)` - options passed to the importer widget
        * `options (string|array&lt;string&gt;)` - the options to include
        * `plugins (string|array&lt;sting&gt;)` - the plugins to enable
        * `availableSettings (array&lt;string&gt;)` - the settings to include

### Methods
  * `resize()`: Force a resize of the editor

### Definition

`src/editors/highed.simple.editor.js:36`:  
`highed.SimpleEditor = function (parent, attributes) {`

## highed.plugins.import.install(name, defintion) - function
**Install a data import plugin**
### Arguments
  * `name - string`: the name of the plugin
  * `defintion - object`: the plugin definition
    * `description (string)` - the plugin description
    * `treatAs (string)` - what to treat the import as: &#x60;json|csv&#x60;
    * `fetchAs (string)` - what the expect request return is
    * `defaultURL (string)` - the default URL
    * `depdendencies (array&lt;string&gt;)` - set of additional javascript/css to include
    * `options (object)` - additional user-supplied options
        * `label (string)` - the title of the option
        * `type (string)` - the type of the option
        * `default (string)` - the default value
        * `filter (function)` - function to call when executing the plugin
            * `url (anything)` - request url
            * `options (object)` - contains user-defined options
            * `callback (function)` - function to call when the import is done

### Definition

`src/ui/highed.dataimporter.js:47`:  
`install: function (name, defintion) {`

## highed.plugins.export.install(name, definition) - function
**Install an export plugin**
### Arguments
  * `name - string`: the name of the plugin
  * `definition - object`: the plugin definition

### Definition

`src/ui/highed.exporter.js:34`:  
`install: function (name, definition) {`

## highed.plugins.editor.install(name, definition) - function
**Install an editor plugin**

Note that plugins must be enabled when creating the editor
for it to be active.

### Arguments
  * `name - string`: the name of the plugin
  * `definition - object`: the plugin definition
    * `meta (object)` - 
        * `version (string)` - 
        * `author (string)` - 
        * `homepage (string)` - 
        * `dependencies (array&lt;string&gt;)` - URLs of script dependencies
        * `options (object)` - 
            * `&lt;option_name&gt; (object)` - 
                * `type (string)` - the type of the option
                * `label (string)` - the label
                * `default (anything)` - the default value

### Definition

`src/editors/highed.editor.js:60`:  
`function install(name, definition) {`

