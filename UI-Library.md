The Highcharts Editor is built on a custom UI library.

The library includes the following generic components/widgets:
  * Color Picker
  * Dimmer
  * Font Picker
  * Horizontal Splitter
  * Inspector Field
  * List
  * Overlay Modal
  * Push Button
  * Snackbar
  * Tab Control
  * Toolbar
  * Tooltip
  * Tree
  * Wizard Stepper


## Color Picker

The color picker is a global function - `highed.pickColor(x, y, currentColor, callback`. 

When called, it will show the color picker, and call `callback` each time the color is updated. The `x` and `y` arguments are the position to display the picker at, and the `currentColor` argument is the currently selected color.

## Dimmer

The dimmer creates an overlay over the page. It's implemented as a global function - `highed.showDimmer(callback, autohide [optional], transparent [optional], zIndexOffset [optional])`.

The `callback` argument is the function to call when the dimmer is clicked. 

## Font Picker

Constructor `highed.FontPicker(callback, style)`. `callback` is the function to call when the selection changes. `style` is an object of CSS attributes representing the currently selected styling options. 

**Usage example**
    
    var picker = highed.FontPicker(...);

## Horizontal Splitter

The horizontal splitter implements a view consisting of two panes align horizontally.
    
    var splitter = highed.HSplitter(parentNode, {
        //Set the width of the left side in percent (do not include the percentage sign)
        leftWidth: <number>,
        //If true, no scrollbars.
        noOverflow: <bool>
    });

## Inspector Field

The inspector field object will create a table row consisting of a label, a widget, and a help icon. 

Constructor: `highed.InspectorField(type, value, properties, callback)`. The return is a table row `<tr>` node.

`type` is the type of widget to create. One of `string number range boolean color font cssobject options array`.
`value` is the current value to display in the widget.
`properties` is an object containing extended properties.
`callback` is the function to call when the value is updated by the user.

## List

The list widgets creates a standard list view. Constructor: `highed.List(parentNode)`.

**Public Functions**
  * `on(event, callback)`: Listen to an event. Possible events: `Select`.
  * `addItem(definition)`: Add an item to the list. Definition is an object containing a `title` string, and a `click` function which will be called when the item is selected
  * `addItems(array)`: Add multiple items. Array of the object described above.
  * `clear()`: Clear the list
  * `resize()`: Force a resize of the list to fit its parent
  * `selectFirst()`: Select the first element in the list

## Overlay Modal

The overlay modal object implements a simple pop-up modal. Constructor: `highed.OverlayModal(contents, attributes)`. `contents` is a DOM node which will be appended to the modal body. `attributes` is an object as such: 
    
     {
            width: 200,
            height: 200,
            minWidth: 690,
            minHeight: 0,
            showOnInit: true
    }

**Public Functions**
  * `on(event, callback)`: Listen to an event. Possible events: `Hide`, `Show`.
  * `show()`: Show the overlay
  * `hide()`: Hide the overlay
  * `body`: the body DOM node

## Push Button

The push button implements a simple toggle switch with an on/off state.

Constructor: `highed.PushButton(parent, icon, state)`. 
`parent` is the node to append the button to
`icon` is the FontAwsome icon (without the `fa-` part)
`state` is the initial state

**Public Functions**
  * `set(state)`: Set the state (bool)
  * `button`: The button node
  * `on(event, callback)`: Listen to an event. Possible events: `Toggle`

## Snackbar

The snackbar function displays a snack bar at the bottom left of the screen.
Call `highed.snackBar(title, action, actionCallback)`.
`title` is the main text.
`action` is the (optional) action text.
`actionCallback` is the (optional) function to call when the user clicks the action text.

## Tab Control
