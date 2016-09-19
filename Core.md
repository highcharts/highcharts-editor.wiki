##  - data
****

Copyright (c) 2016, Highsoft
Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:
The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### Definition

`src/core/highed.fileupload.js:27`:  
`* @ignore`

## highed.include(what, fn) - function
**Include something**
### Arguments
  * `what - string`: URL to a css or javascript file
  * `fn - function`: function to call when done including the script

### Definition

`src/core/highcharts-editor.js:41`:  
`include: function (what, fn) {`

## highed.clearObj(obj) - function
**Clear an object**

Deletes all the object attributes.
Useful when needing to clear an object without invalidating references to it

### Arguments
  * `obj - object`: the object to clear

### Definition

`src/core/highcharts-editor.js:79`:  
`clearObj: function (obj) {`

## highed.ajax(p) - function
**Preform an AJAX request. Same syntax as jQuery.**
### Arguments
  * `p - object`: options
    * `url (string)` - the URL to call
    * `type (enum)` - the type of request
    * `dataType (enum)` - the type of data expected
    * `success (function)` - function to call on success
    * `error (function)` - function to call on request fail
    * `data (object)` - the payload
    * `autoFire (boolean)` - wether or not to fire the request right away

### Emitted Events
  * `Error`: when there&#x27;s an error
  * `OK`: when the request succeeded

### Return

`object` - interface to the request

### Definition

`src/core/highcharts-editor.js:99`:  
`ajax: function (p) {`

## highed.uuid - function
**Generate a uuid**

Borrowed from http://stackoverflow.com/questions/105034/create-guid-uuid-in-javascript

### Return

`string` - a UUID string

### Definition

`src/core/highcharts-editor.js:178`:  
`uuid: function () {`

## highed.arrToObj(arr) - function
**Map an array to an object**
### Arguments
  * `arr - array`: the array to map

### Return

`object` - an object with the array contents as keys, and their value set to true

### Definition

`src/core/highcharts-editor.js:197`:  
`arrToObj: function (arr) {`

## highed.uncamelize(str) - function
**Make a camel back string pretty**

Transforms e.g. `imACamelBackString` to `Im a camelback string`.

### Arguments
  * `str - string`: the input string

### Return

`string` - the transformed string

### Definition

`src/core/highcharts-editor.js:216`:  
`uncamelize: function (str) {`

## highed.clamp(min, max, value) - function
**Clamp a number between min/max**
### Arguments
  * `min - number`: minimum value
  * `max - number`: maximum value
  * `value - false`: Argument #3

### Return

`number` - the clamped value

### Definition

`src/core/highcharts-editor.js:242`:  
`clamp: function (min, max, value) {`

## highed.hexToRgb(hex) - function
**Convert a hex value to RGB**
### Arguments
  * `hex - string`: the hex string

### Return

`object` - an object with rgb components

### Definition

`src/core/highcharts-editor.js:257`:  
`hexToRgb: function (hex) {`

## highed.invertHexColor(hex) - function
**Invert a color**
### Arguments
  * `hex - string`: the color to invert

### Return

`string` - new hex color

### Definition

`src/core/highcharts-editor.js:272`:  
`invertHexColor: function (hex) {`

## highed.getContrastedColor(hex) - function
**Return #FFF or #000 based on the intensity of a color**
### Arguments
  * `hex - string`: input color

### Return

`string` - the new hex color

### Definition

`src/core/highcharts-editor.js:292`:  
`getContrastedColor: function (hex) {`

## highed.toBool(what) - function
**Convert a string to a bool**
### Arguments
  * `what - string`: the string to convert

### Return

`bool` - the resulting bool

### Definition

`src/core/highcharts-editor.js:307`:  
`toBool: function (what) {`

## highed.setAttr(obj, path, value, index) - function
**Set a property based on -- delimited path**
### Arguments
  * `obj - object`: the object to modify
  * `path - string`: the path to the attribute to change
  * `value - anything`: the value to set
  * `index - false`: Argument #4

### Definition

`src/core/highcharts-editor.js:316`:  
`setAttr: function (obj, path, value, index) {`

## highed.getAttr(obj, path, index) - function
**Get a property based on -- delimited path**
### Arguments
  * `obj - object`: the object to traverse
  * `path - string`: the path to the attribute to get
  * `index - false`: Argument #3

### Return

`anything` - the value or false

### Definition

`src/core/highcharts-editor.js:357`:  
`getAttr: function (obj, path, index) {`

## highed.merge(a, b) - function
**Deep merge two objects.**

Note: this modifies object `a`!

### Arguments
  * `a - object`: the destination object
  * `b - object`: the source object

### Return

`object` - argument a

### Definition

`src/core/highcharts-editor.js:398`:  
`merge: function (a, b) {`

## highed.isNull(what) - function
**Check if something is null or undefined**
### Arguments
  * `what - anything`: the value to check

### Return

`bool` - true if nulll

### Definition

`src/core/highcharts-editor.js:428`:  
`isNull: function (what) {`

## highed.isStr(what) - function
**Check if something is a string**
### Arguments
  * `what - anything`: the value to check

### Return

`bool` - true if string

### Definition

`src/core/highcharts-editor.js:436`:  
`isStr: function (what) {`

## highed.isNum(what) - function
**Check if something is a number**
### Arguments
  * `what - anything`: the value to check

### Return

`bool` - true if number

### Definition

`src/core/highcharts-editor.js:444`:  
`isNum: function(what) {`

## highed.isFn(what) - function
**Check if a value is a function**
### Arguments
  * `what - anything`: the value to check

### Return

`bool` - true if function

### Definition

`src/core/highcharts-editor.js:452`:  
`isFn: function (what) {`

## highed.isArr(what) - function
**Check if a value is an array**
### Arguments
  * `what - anything`: the value to check

### Return

`bool` - true if array

### Definition

`src/core/highcharts-editor.js:460`:  
`isArr: function (what) {`

## highed.isBool(what) - function
**Check if a value is a boolean**
### Arguments
  * `what - anything`: the value to check

### Return

`bool` - true if bool

### Definition

`src/core/highcharts-editor.js:468`:  
`isBool: function (what) {`

## highed.isBasic(what) - function
**Check if a value is a basic type**

A basic type is either a bool, string, or a number

### Arguments
  * `what - anything`: the value to check

### Return

`bool` - true if basic

### Definition

`src/core/highcharts-editor.js:477`:  
`isBasic: function (what) {`

## highed.ready(fn) - function
**Add a function to call when the document is ready**
### Arguments
  * `fn - function`: the function to call

### Definition

`src/core/highcharts-editor.js:524`:  
`highed.ready = function (fn) {`

## highed.log(level) - function
**Set the current log level**
### Arguments
  * `level - number`: the log level 1..4

### Definition

`src/core/highcharts-editor.js:537`:  
`highed.log = function (level) {`

## highed.events - constructor
**Event dispatcher object**

Constructs an instance of an event dispatcher when called.

### Examples


    
    var events = highed.events();
	
	events.on("foobar", function() {
	    console.log("Hello world!");
	});
	
	events.emit("foobar");

### Methods
  * `on(event, callback, context)`: Listen to an event
    * `event`: `string`, the event to listen for
    * `callback`: `function`, the function to call when the event is emitted
    * `context`: `false`, Argument #3
  * `emit(event)`: Emit an event
    * `event`: `string`, the event to emit

### Definition

`src/core/highed.events.js:34`:  
`highed.events = function () {`

## highed.readLocalFile(props) - function
**Upload and parse a local file**

Borrowed from almostvanilla which is licensed under MIT.

### Arguments
  * `props - false`: 
    * `type (string)` - the type of data to load
    * `accept (string)` - the accepted file extensions
    * `multiple (boolean)` - allow multiple files
    * `progress (function)` - progress callback
        * `{number} (number)` - the progress in percent
        * `success (function)` - function called when the file is uploaded
            * `{object} (object)` - the file information
                * `filename (string)` - the name of the file
                * `size (number)` - the size of the file in bytes
                * `data (string)` - the file data

### Definition

`src/core/highed.fileupload.js:58`:  
`highed.readLocalFile = function (props) {`

## highed.dom.ap(target) - function
**Append a set of nodes to another node.**

Arguments supplied after the @param {} target represents the children to append.

### Arguments
  * `target - object`: the node to append to

### Return

`domnode` - the target

### Definition

`src/core/highed.dom.js:35`:  
`ap: function (target) {`

## highed.dom.options(select, options, selected) - function
**Create a set of options for a select**
### Arguments
  * `select - HTMLSelect`: the dropdown to add options to
  * `options - (array|object)`: the options as an array or as an object keyed on ID
  * `selected - false`: Argument #3

### Definition

`src/core/highed.dom.js:64`:  
`options: function (select, options, selected) {`

## highed.dom.showOnHover(parent, child) - function
**Show a node when another is hovered**
### Arguments
  * `parent - object`: the node to listen for the hover on
  * `child - object`: the node to show when the parent is hovered

### Definition

`src/core/highed.dom.js:96`:  
`showOnHover: function (parent, child) {`

## highed.dom.cr(type, cssClass, innerHTML, id) - function
**Create a new HTML node**
### Arguments
  * `type - string`: the type of node to create
  * `cssClass - string`: the css class to use for the node
  * `innerHTML - string`: the inner html of the new node
  * `id - string`: the id of the new node

### Return

`domnode` - the new dom node

### Definition

`src/core/highed.dom.js:132`:  
`cr: function (type, cssClass, innerHTML, id) {`

## highed.dom.style(nodes, style) - function
**Style a node**
### Arguments
  * `nodes - (object|array)`: the node to style. Can also be an array
  * `style - object`: object containing style properties

### Return

`anything` - whatever was supplied to @param {} nodes

### Definition

`src/core/highed.dom.js:163`:  
`style: function (nodes, style) {`

## highed.dom.on(target, event, callback, context) - function
**Attach an event listener to a dom node**
### Arguments
  * `target - object`: the dom node to attach to
  * `event - string`: the event to listen for
  * `callback - function`: the function to call when the event is emitted
  * `context - object`: the context of the callback function

### Return

`function` - a function that can be called to unbind the handler

### Definition

`src/core/highed.dom.js:189`:  
`on: function (target, event, callback, context) {`

## highed.dom.val(node, value) - function
**Get or set the value of a node**
### Arguments
  * `node - object`: the node to get the value of
  * `value - (string|bool|number)`: the value to set

### Return

`anything` - the value

### Definition

`src/core/highed.dom.js:241`:  
`val: function (node, value) {`

## highed.dom.size(node) - function
**Get the size of a node**
### Arguments
  * `node - object`: the node to get the size of

### Return

`object` - the size as an object `{w, h}`

### Definition

`src/core/highed.dom.js:279`:  
`size: function (node) {`

## highed.dom.pos(node) - function
**Get the position of a node**
### Arguments
  * `node - object`: the node to get the position of

### Return

`object` - the position as an object `{x, y}`

### Definition

`src/core/highed.dom.js:290`:  
`pos: function (node) {`

## highed.dom.get(node) - function
**Find a node**
### Arguments
  * `node - object`: the node to find. Either a string or an actual node instance

### Return

`object` - the node or false if the node was not found

### Definition

`src/core/highed.dom.js:301`:  
`get: function (node) {`

