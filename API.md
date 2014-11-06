#Options
There are 2 ways to configure jAutochecklist options :

#####Via Javascript
By passing an JSON object to the parameter when initialize.

```javascript
$('.list').jAutochecklist({
	'width': 200,
    'multiple': true,
    ...
});
```

#####Via data-attribute
Data attributes can be used for quick configuration and override the javascript configuration.

```html
<select data-json='{"width":300}' multiple></select>
```


----------


Here is a complete list of options :

###absolutePosition
Convert the list into absolute position list to prevent it from being hidden when the size of the container is limited (such as inside an popup).

* Type: `boolean`
* Default: `false`


###accentInsensitive
Make word search accent insensitive.

* Type: `boolean`
* Default: `true`

###allowDeselectSingleList
Whether to allow deselecting an item or not when the list is a single select list.

* Type: `boolean`
* Default: `true`

###alphabetical
Order the list items alphabetically.

* Type: `boolean`
* Default: `false`

###animation
Show the list and popup with animation.

* Type: `boolean`
* Default: `true`

###arrow
Show / hide the arrow.

* Type: `boolean`
* Default: `true`

###chainable
Enable list chaining. All lists that matched this selector will be chained together.

* Type: `selector`
* Default: `null`
* Example: `.chained-list`

###chainableSource
The data source of the following chainable list will be returned by this function. This function is triggered everytime the current list is updated.

 * Type: `function`
 * Default: `null`
 * Prototype: `function(obj, values, nextObj)`
 
| Variable | Type | Description |
| -------- | ---- | ----------- |
| obj | object | The current list object |
| values | String/String[] |  The value or array of values of the current list (depends whether the list is multiple or not) |
| nextObj| object | The following list object |


* Example

```javascript
chainableSource: function(obj, values, nextObj) {
	//do some filter with "values"
	return someValues;

	//if you use ajax to get data, you should instead call for
	nextObj("buildFromJSON", jsonData);
}
```


###checkbox
Show / hide checkboxes.

* Type: `boolean`
* Default: `false`

###defaultFallbackValue
The default fallback value.

We use fallback value if we want to make sure the existence of some variable instead of the emptiness when the list is empty.

In HTML this can be translate as the following (as example) :

```html
	<input type="hidden" name="toto" value="" />
	<input type="checkbox" name="toto" value="somevalue" />
```

So when submit the form, `$_POST["toto"]` always contains something even if the checkbox is not checked.

* Type: `string`
* Default: `''`

###dynamicPosition
Support dynamic position for list at the bottom corner of the screen. List at corner left and right top is automatically adapt.

* Type: `boolean`
* Default: `false`

###fallback
Support fallback value. Empty data will be send to the server even if an item is not selected. See [defaultFallbackValue](#defaultFallbackValue)

* Type: `boolean`
* Default: `false`

###firstItemSelectAll
Set the **first item** as select all item.

* Type: `boolean`
* Default: `false`

###inline
Using inline style. It can also be enabled by adding the class `inline-style`.
Inline style has the list opened by default.

* Type: `boolean`
* Default: `false`

###labelStyle
Using label style. It can also be enabled by adding the class `label-style`.
Label style will look just as like a simple text, but you can click on it to choose different text!

* Type: `boolean`
* Default: `false`

###listWidth
The size of the list (the one which is opened). If set to null, the list will have the same size as the list box.

* Type: `int`
* Default: `null`
* Example: `200`

###listMaxHeight
The max height of the list (the one which is opened). If set to null, the maxHeight defined by the CSS is used.

* Type: `int`
* Default: `null`
* Example: `500`

###maxSelected
Number of maximum selected item allowed.

* Type: `int`
* Default: `null`

###multiple
Render a list single or multiple. Set the type programmatically, otherwise the plugin will search for the existence of the variable `multiple`

* Type: `boolean`
* Default: `true`

###openOnHover
Open the list on mouse over (as well as for closing).

* Type: `boolean`
* Default: `false`

###rtl
Enable right-to-left text support.

* Type: `boolean`
* Default: `false`

###showValue
Show item values instead of its text.

* Type: `boolean`
* Default: `false`

###theme
Use a theme. First you need to add a line in `theme.css`

`@import url(theme/custom.css)`

Then create a CSS file in the folder `/css/theme/`. You can inpired from the given bootstrap CSS to create your own custom theme.
All themes are deactivated by default for performance reason. You need to activate only the one you need.

* Type: `string`
* Default: `null`
* Example: `bootstrap`

###uniqueValue
Item with the same text cannot be selected more than one. Note that the value depends on the [showValue](#showValue) setting.

* Type: `boolean`
* Default: `false`

###updateOriginal
Whether to update the original list or not when the rendered list changes.

* Type: `boolean`
* Default: `false`

###width
Width of the list box.

* Type: `int`
* Default: `200`

###popup
Show / hide popup.

* Type: `boolean`
* Default: `true`

###popupLogoAsValue
Show logo instead of item value/text. The logo of an item is defined by an image with `.logo` class inside that item.

* Type: `boolean`
* Default: `false`

###popupGroupValue
Whether to group items with the same value/text or not. The value depends on the [showValue](#showValue) setting.

* Type: `boolean`
* Default: `false`

###popupMaxItem
Maximum number of items on popup.

* Type: `int`
* Default: `10`

###popupSizeDelta
The width of the popup will be added by this value.

* Type: `int`
* Default: `100`

###textAllSelected
Text when all items are selected.

* Type: `string`
* Default: `All`

###textCloseMatch
Text when found a close match, `{0}` will be replaced by a word.

* Type: `string`
* Default: `Did you mean "{0}" ?`

###textEmpty
The default text when the list is empty.

* Type: `string`
* Default: `Please select...`

###textMoreItem
Text on popup when there are too much items. `{0}` will be replaced by a number.

* Type: `string`
* Default: `and {0} more...`

###textNoResult
Text when no result found.

* Type: `string`
* Default: `No result found...`

###textSearch
Text inviting to search.

* Type: `string`
* Default: `Type something...`

###collapseGroup
Give the ability to expand / collapse a group. All items will be collapsed at initialization.

* Type: `boolean`
* Default: `false`

###selectorGroup
The class selector of a group.

* Type: `string`
* Default: `group`

###selectorChild
The class selector of a child.

* Type: `string`
* Default: `child`

###groupType
Global setting of type of the groups. The data attribute `data-groupType` can be used to set the type of each group individually The type can take the following values :

| Value | Description |
| ----- | ----------- |
| 0 | The parent item will be selected if all of the children items are selected |
| 1 | The parent item will be selected if at least one child item is selected |
| 2 | The parent item and the children items are independent from each other (exclusive) |
| 3 | A combination of type0 and type2 - The parent item acts independantly but the children will affect the parent |
| 4 | A combination of type1 and type2 - The parent item acts independantly but the children will affect the parent |
| 5 | The parent item will select all the children but the children will not affect the parent |


 - Type: `int`
 - Default: `0`


###autocompleteStyle
Autocomplete style transforms your list into an input field with word autocomplete feature. It contains the following sub-options

```javascript
autocompleteStyle: {
	enable: false,
	separator: ' ;.,?!;/()&<>|',
	minLength: 3
}
```

#####autocomplete.enable
Programmatically enable the autocomplete style. It can also be enabled by adding the class `autocomplete-style`

* Type: `boolean`
* Default: `false`

#####autocomplete.separator
Trigger word search after the user type these characters.

* Type: `string`
* Default: ` ;.,?!;/()&<>|`

#####autocomplete.minLength
The minimum length of the word to trigger autocomplete search.

* Type: `int`
* Default: `3`


###menuStyle
Menu style is to create a menu with search functionality and auto-scroll (scrollSpy). It contains the following sub-options.

```javascript
menuStyle: {
    enable,
    search,
    fixedPosition,
    fixedPositionContainer,
    fixedPositionOffsetTop,
    scrollSpyContainer,
    scrollSpyAnimationDuration,
    scrollSpyOffsetTop,
    onScrollSpyActivate
}
```

#####menuStyle.enable
Programmatically enable the menu style. It can also be enabled by adding the class `menustyle-style`.
Menu style is used to display a menu-like list.

* Type: `boolean`
* Default: `false`

#####menuStyle.search
Display the search zone.

* Type: `boolean`
* Default: `true`

#####menuStyle.fixedPosition
Use fixed position.

* Type: `boolean`
* Default: `false`

#####menuStyle.fixedPositionContainer
The element container used to compare the position of the list.

* Type: `selector`
* Default: `window`

#####menuStyle.fixedPositionOffsetTop
Offset top of a fixed positioned menu when scrolling.

* Type: `int`
* Default: `20`

#####menuStyle.scrollSpyContainer
The element which is scrolled.

* Type: `selector`
* Default: `window`

#####menuStyle.scrollSpyAnimationDuration
The duration of scrolling animation.

* Type: `int`
* Default: `500`

#####menuStyle.scrollSpyOffsetTop
Offset top from which coordinate the element is considered active.

* Type: `int`
* Default: `20`

#####menuStyle.scrollSpyOffsetTop
Item with the same text cannot be selected more than one.

* Type: `int`
* Default: `20`

#####menuStyle.onScrollSpyActivate
Event triggered when scrollspy trigger on an item. Return false prevent the item from being selected.

* Type: `function`
* Default: `null`
* Prototype: `function(element)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| element | object | The triggered list item element |


###remote
This option is used to configure remote data. It contains the following sub-options.

```javascript
remote: {
    cache: true,
    delay: 0,
    loadMoreOnScroll: false,
    minLength: 0,
    source: null,
    fnPredict: null,
    fnQuery: null
}
```

#####cache
Use cache for found data. Should be disabled when [loadMoreOnScroll](#loadMoreOnScroll) is enable.

* Type: `boolean`
* Default: `true`

#####delay
The delay (in ms) to send query to the remote source (after typing a letter). Increase this number will reduce network traffic charge.

* Type: `int`
* Default: `0`

#####loadMoreOnScroll
When scroll down, next data will be loaded dynamically. The remote source has to filter the response data according to the parameter `text` (the search query) and `offset` (the number of items appeared on the list) which are sent with every request (see [fnQuery](#fnQuery))

* Type: `boolean`
* Default: `false`

#####minLength
The minimum length of the text before sending query to the remote source.

* Type: `int`
* Default: `0`

#####source
Source of data to fetch if [fnQuery](#fnQuery) isn't defined. The source must return JSON data. The server must response the following [JSON format](#JSON-format).

* Type: `string`
* Default: `null`
* Example: `urlOfData.json`

#####fnPredict
Custom function that handle word suggestion. By default, suggestion is already handled by the plugin.
For cross-domain, you'll need to use JSONP. If JSONP is not available, you can use a server as a proxy.

* Type: `function`
* Default: `null`
* Prototype: `function(text, input, callback)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| text | string | The typing search text |
| input | object | The search input field object |
| callback | function | Callback function that must be called to trigger the word suggestion |

* Example:

```javascript
fnPredict: function(text, input, callback){
    $.getJSON('myCustomPrediction.php', {
        text: text
    }, function(suggest){
        callback(text, input, suggest);
    });
}                   
```

#####fnQuery
Custom function that handle search query to populate the list. This will override the source option.
The server must response the following [JSON format](#JSON-format).

* Type: `function`
* Default: `null`
* Prototype: `function(obj, text, offset, callback)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| obj | object | The current list object |
| text | string | The typing search text |
| offset | int | The offset position of the result (number items currently on the list) |
| callback | function | Callback function that must be called to trigger the word suggestion |

* Example:

```javascript
fnQuery: function(obj, text, offset, callback){
    $.getJSON('request.php', {
        text: text,
        offset: offset
    }, function(json){
        //the 4th parameter (boolean) indicates that new items should be added instead of replacing the current items
        callback(obj, json, true, offset > 0);
    });
}                      
```

#JSON format


#Events

###onClose
The class selector of a child.

* Type: `function`
* Default: `null`