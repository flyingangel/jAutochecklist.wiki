# Table of contents
* [Config](#config)
* [Options](#options)
* [JSON Format](#json-format)
* [Events](#events)
* [Methods](#methods)
* [Data-attributes](#data-attributes)

# Config
There are 2 ways to configure jAutochecklist.

##### Via Javascript
By passing an JSON object to the parameter when initialize. See list of [Options](#options)

```javascript
$('.list').jAutochecklist({
    'width': 200,
    'multiple': true,
    ...
});
```

##### Via data-attribute
Data attributes can be used for quick configuration and override the javascript configuration. See [Data-attributes](#data-attributes)

```html
<select class="list" data-json='{"width":300}' multiple></select>
```
```javascript
$('.list').jAutochecklist();
```

***

# Options
Here is a complete list of options :

### absolutePosition
Convert the list into absolute position list to prevent it from being hidden when the size of the container is limited (such as inside an popup).

* Type: `boolean`
* Default: `false`

### accessbility
Enable accessibility support.

* Type: `boolean`
* Default: `false`

### accentInsensitive
Make word search accent insensitive.

* Type: `boolean`
* Default: `true`

### allowDeselectSingleList
Whether to allow deselecting an item or not when the list is a single select list.

* Type: `boolean`
* Default: `true`

### alphabetical
Order the list items alphabetically.

* Type: `boolean`
* Default: `false`

### animation
Show the list and popup with animation.

* Type: `boolean`
* Default: `true`

### arrow
Show / hide the arrow.

* Type: `boolean`
* Default: `true`

### chainable
Enable list chaining. All lists that matched this selector will be chained together.

* Type: `selector`
* Default: `null`
* Example: `.chained-list`

### chainableSource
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


### checkbox
Show / hide checkboxes.

* Type: `boolean`
* Default: `false`

### defaultFallbackValue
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

### fallback
Support fallback value. Empty data will be send to the server even if an item is not selected. See [defaultFallbackValue](#defaultfallbackvalue)

* Type: `boolean`
* Default: `false`

### firstItemSelectAll
Set the **first item** as select all item.

* Type: `boolean`
* Default: `false`

### inline
Using inline style. It can also be enabled by adding the class `inline-style`.
Inline style has the list opened by default.

* Type: `boolean`
* Default: `false`

### labelStyle
Using label style. It can also be enabled by adding the class `label-style`.
Label style will look just as like a simple text, but you can click on it to choose different text!

* Type: `boolean`
* Default: `false`

### listWidth
The size of the list (the one which is opened). If set to `null`, the list will have the same size as the list box. If set to `auto`, the width will be stretched according to the size of the content.

* Type: `int`
* Default: `null`
* Example: `200`

### listMaxHeight
The max height of the list (the one which is opened). If set to null, the maxHeight defined by the CSS is used.

* Type: `int`
* Default: `null`
* Example: `500`

### logo
Use logo. The text of the value will be used as logo. If the value begins with **img:** it will show the image instead.

* Type: `boolean`
* Default: `false`

### maxSelected
Number of maximum selected item allowed.

* Type: `int`
* Default: `null`

### multiple
Render a list single or multiple. Set the type programmatically, otherwise the plugin will search for the existence of the variable `multiple`

* Type: `boolean`
* Default: `true`

### openOnHover
Open the list on mouse over (as well as for closing).

* Type: `boolean`
* Default: `false`

### rtl
Enable right-to-left text support.

* Type: `boolean`
* Default: `false`

### search
Enable the search functionality.

* Type: `boolean`
* Default: `true`

### showValue
Show item values instead of its text.

* Type: `boolean`
* Default: `false`

### theme
Use a theme. First you need to add a line in `theme.css`

`@import url(theme/custom.css)`

Then create a CSS file in the folder `/css/theme/`. You can inpired from the given bootstrap CSS to create your own custom theme.
All themes are deactivated by default for performance reason. You need to activate only the one you need.

* Type: `string`
* Default: `null`
* Example: `bootstrap`

### uniqueValue
Item with the same text cannot be selected more than one. Note that the value depends on the [showValue](#showvalue) setting.

* Type: `boolean`
* Default: `false`

### updateOriginal
Whether to update the original list or not when the rendered list changes.

* Type: `boolean`
* Default: `false`

### valueAsHTML
Use value as HTML (the real source instead of just text)

* Type: `boolean`
* Default: `false`

### valueAsLogo
Use value as logo

* Type: `boolean`
* Default: `false`

### width
Width of the list box. If set to `null`, the width will be the same as the original list.

* Type: `int`
* Default: `200`

### popup
Show / hide popup.

* Type: `boolean`
* Default: `true`

### popupLogoAsValue
Show logo instead of item value/text. The logo of an item is defined by an image with `.logo` class inside that item.

* Type: `boolean`
* Default: `false`

### popupGroupValue
Whether to group items with the same value/text or not. The value depends on the [showValue](#showvalue) setting.

* Type: `boolean`
* Default: `false`

### popupMaxItem
Maximum number of items on popup.

* Type: `int`
* Default: `10`

### popupSizeDelta
The width of the popup will be added by this value.

* Type: `int`
* Default: `100`

### textAllSelected
Text when all items are selected.

* Type: `string`
* Default: `All`

### textClose
Text message in mobile-style to close the list.

* Type: `string`
* Default: `Done`

### textCloseMatch
Text when found a close match, `{0}` will be replaced by a word.

* Type: `string`
* Default: `Did you mean "{0}" ?`

### textEmpty
The default text when the list is empty.

* Type: `string`
* Default: `Please select...`

### textMoreItem
Text on popup when there are too much items. `{0}` will be replaced by a number.

* Type: `string`
* Default: `and {0} more...`

### textNoResult
Text when no result found.

* Type: `string`
* Default: `No result found...`

### textSearch
Text inviting to search.

* Type: `string`
* Default: `Type something...`

### autoCollapse
Use in conjunction with collapseGroup to auto collapse items.

* Type: `boolean`
* Default: `false`

### autoExpand
Use in conjunction with collapseGroup to auto expand items.

* Type: `boolean`
* Default: `false`

### collapseGroup
Give the ability to expand / collapse a group. All items will be collapsed at initialization.

* Type: `boolean`
* Default: `false`

### expandOnSearch
When an item is found and is a group item, auto expand this item. This behavior is meant for group item with value. If it's a group item without value, it's activated by default.

* Type: `boolean`
* Default: `false`

### expandSelected
When opening the list, auto expand the ancestors or selected items

* Type: `int` (binary, mode can be combined using | or &)
* Default: `0`

| Value | Description |
| ----- | ----------- |
| 0 | No ancestor will be shown |
| 1 | All ancestors will be shown |
| 2 | The direct parent will be expanded and other ancestors will be shown (but not expanded) |
| 4 | All ancestors will be expanded |
| 8 | Selected item will be expanded if it's a group |


### selectorGroup
The class selector of a group.

* Type: `string`
* Default: `group`

### selectorChild
The class selector of a child.

* Type: `string`
* Default: `child`

### groupType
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


### autocompleteStyle
Autocomplete style transforms your list into an input field with word autocomplete feature. It contains the following sub-options

```javascript
autocompleteStyle: {
	enable: false,
	separator: ' ;.,?!;/()&<>|',
	minLength: 3
}
```

#### autocomplete.enable
Programmatically enable the autocomplete style. It can also be enabled by adding the class `autocomplete-style`

* Type: `boolean`
* Default: `false`

#### autocomplete.separator
Trigger word search after the user type these characters.

* Type: `string`
* Default: ` ;.,?!;/()&<>|`

#### autocomplete.minLength
The minimum length of the word to trigger autocomplete search.

* Type: `int`
* Default: `3`


### menuStyle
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

#### menuStyle.enable
Programmatically enable the menu style. It can also be enabled by adding the class `menustyle-style`.
Menu style is used to display a menu-like list.

* Type: `boolean`
* Default: `false`

#### menuStyle.search
Display the search zone.

* Type: `boolean`
* Default: `true`

#### menuStyle.fixedPosition
Use fixed position.

* Type: `boolean`
* Default: `false`

#### menuStyle.fixedPositionContainer
The element container used to compare the position of the list.

* Type: `selector`
* Default: `window`

#### menuStyle.fixedPositionOffsetTop
Offset top of a fixed positioned menu when scrolling.

* Type: `int`
* Default: `20`

#### menuStyle.scrollSpyContainer
The element which is scrolled.

* Type: `selector`
* Default: `window`

#### menuStyle.scrollSpyAnimationDuration
The duration of scrolling animation.

* Type: `int`
* Default: `500`

#### menuStyle.scrollSpyOffsetTop
Offset top from which coordinate the element is considered active.

* Type: `int`
* Default: `20`

#### menuStyle.scrollSpyOffsetTop
Item with the same text cannot be selected more than one.

* Type: `int`
* Default: `20`

#### menuStyle.onScrollSpyActivate
Event triggered when scrollspy trigger on an item. Return false prevent the item from being selected.

* Type: `function`
* Default: `null`
* Prototype: `function(element)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| element | object | The triggered list item element |


### remote
This option is used to configure remote data. It contains the following sub-options.

```javascript
remote: {
    cache: true,
    data: null,
    delay: 0,
    filter: false,
    forceRefresh: false,
    loadMoreOnScroll: false,
    minLength: 0,
    source: null,
    fnPredict: null,
    fnQuery: null
}
```

#### remote.cache
Use cache for found data. Should be disabled when [loadMoreOnScroll](#remoteloadmoremnmcroll) is enable.

* Type: `boolean`
* Default: `true`

#### remote.data
Additional JSON data to append to the source url when requesting the server.

* Type: `string | function`
* Default: `null`

#### remote.delay
The delay (in ms) to send query to the remote source (after typing a letter). Increase this number will reduce network traffic charge.

* Type: `int`
* Default: `0`


#### remote.filter
Autofilter after fetching data from the remote source, it means that the client side will handle word match.

* Type: `boolean`
* Default: `false`

#### remote.forceRefresh
Force refresh even if the last request is empty. By default, the list will stop trigger searching when the last request returns empty data (no more data to find).

* Type: `boolean`
* Default: `false`

#### remote.loadMoreOnScroll
When scroll down, next data will be loaded dynamically. The remote source has to filter the response data according to the parameter `text` (the search query) and `offset` (the number of items appeared on the list) which are sent with every request (see [fnQuery](#remotefnquery))

* Type: `boolean`
* Default: `false`

#### remote.minLength
The minimum length of the text before sending query to the remote source.

* Type: `int`
* Default: `0`

#### remote.source
Source of data to fetch if [fnQuery](#remotefnquery) isn't defined. The source must return JSON data. The server must response the following [JSON format](#json-format).

* Type: `string`
* Default: `null`
* Example: `urlOfData.json`

#### remote.fnPredict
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

#### remote.fnQuery
Custom function that handle search query to populate the list. This will override the source option.
The server must response the following [JSON format](#json-format).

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


### widget
Widget is used to attach custom HTML into the list, at the bottom of the list.

```javascript
widget: {
    source,
    onInputChange,
    onValidate
}
```

#### widget.source
The HTML source to attach to the list. If function, accept the 1st parameter as the list object

* Type: `selector | DOM | jQuery Object | function`
* Default: `null`
* Example: `#target`, `document.getElementById('target')`, `$('#target')`, `function(){ return ... }`

#### widget.onInputChange
Event triggered when an input inside the widget is changed. Accept the 1st parameter as the list object

* Type: `function`
* Default: `null`
* Prototype: `function(obj)`


#### widget.onValidate
Event triggered when the validate button inside the widget is clicked. Accept the 1st parameter as the list object. If return `false` the list will not be closed. The validate button takes `.trigger-close` as classname.

* Type: `function`
* Default: `null`
* Prototype: `function(obj)`


# JSON format
Here is the structure of JSON that the list can accept.

###### Format 1: json full format (html & val are required, other optional)

```javascript
{
    className: string   //append this classname to the item
    groupType: int      //type of the group
    html: string        //the html content of this item
    isChild: boolean    //is this item a child of a group
    isGroup: boolean    //is this item a group
    level: null | int   //level of group, use to create subgroups
    locked: boolean     //is this item locked
    selected: boolean   //item selected or not
    style: string       //apply an attribute style
    val: string | int   //the value of this item
    json: JSON          //a JSON string or object to pass additional data to each list item
    info: string        //add an info string for this item
    logo: string        //use this string as logo for this item
    index: int          //set the index for this item
}
```

###### Format 2: key-value pair

```javascript
{
    "key1": "value1",
    "key2": "value",
    ...
}
```

###### Format 3: array without value

```javascript
["value1", "value2", ...]
```


***

# Events

The following natif javascript events are ported to the rendered list : `change`, `blur`, `focus`.

Here are jAutochecklist specific events that should be defined in the config :

### onClose
Event triggered when the list is closed. Return `false` will prevent the list from closing.

* Type: `function`
* Default: `null`
* Prototype: `function(vals, valBefore, changed)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| vals | string[] | Array of selected values |
| valBefore | string[] | Array of selected values at opening of the list |
| changed | boolean | True if the list is changed |


### onInit
Event triggered right after initialization of the list.

* Type: `function`
* Default: `null`
* Prototype: `function()`


### onItemClick
Event triggered when an item is clicked. Return `false` prevent that item from being selected.

* Type: `function`
* Default: `null`
* Prototype: `function(value, item, valBefore, valAfter, checked)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| value | string | The selected value |
| item | object | The selected list item object |
| valBefore | string[] | List of values before selection |
| valAfter | string[] | List of values after selection |
| checked | boolean | The current check state |


### onOpen
Event triggered when the list is opened. Return `false` prevent the list from opening.

* Type: `function`
* Default: `null`
* Prototype: `function(values)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| values | string[] | List of selected values |


### onRemoveAll
Event triggered when clicking on the "remove all" button. Return `false` will ignore this operation.

* Type: `function`
* Default: `null`
* Prototype: `function(button, values)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| button | object | The remove all button object |
| values | string[] | List of selected values before removing all |

### onSmartChange
Trigger the same effect as onClose and onRemoveAll. It's a combination of both.

* Type: `function`
* Default: `null`
* Prototype: `function(vals, valBefore, changed)`

| Variable | Type | Description |
| -------- | ---- | ----------- |
| vals | string[] | Array of selected values |
| valBefore | string[] | Array of selected values before list is changed |
| changed | boolean | True if the list is changed |


***

# Methods
Syntax: `list.jAutochecklist(methodName, [param1, param2, ...])`

### buildFromJSON
Build the list from a list of JSON data. See [JSON format](#json-format) for data structure of JSON.

* Example: `list.jAutochecklist('buildFromJSON', json, showNoResult=true, isAdd=false)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| json | object[] | | An array of JSON data |
| showNoResult | boolean | true | Show text "No result found" if nothing found |
| isAdd | boolean | false |  If true, data will be add to the end of the list instead of replacing the current list |

### clearCache
Clear the remote data cache.

### close
Close the list.


### count
Count selected item, can only count one instance.

* Return: `int`


### deselectAll
Deselect all items.


### destroy
Destroy the list to revert back to the original list.

* Example: `list.jAutochecklist('destroy', keepOriginal=false)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| keepOriginal | boolean | false | If set to true, the original list should be keep as is, otherwise it will be updated when the plugin is destroyed |


### disable
Disable the list. If second parameter is set, disable only the list items that match the values.

* Example: `list.jAutochecklist('disable', vals=undefined)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| vals| string[] | undefined | List of values |


### enable
Enable the list. If second parameter is set, enable only the list items that match the values.

* Example: `list.jAutochecklist('enable', vals=undefined)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| vals| string[] | undefined | List of values |

### get
Get selected values, can only get value of one instance. Return a string or array of string depends on the type **multiple** of the list.

* Return: `string | string[]`


### getAll
Get all values (including not selected items).

* Return: `string[]`


### getText
Get selected text, can only get value of one instance. Return a string or array of string depends on the type **multiple** of the list.

* Return: `string | string[]`

### getAllText
Get all the text.

* Return: `string[]`

### getValueAndText
Get both selected values and their text.

* Return: `string[]`

### getSelectedObject
Get selected items as jQuery objects.

* Return: `jQuery[]`

### open
Open the list.

### refresh
Refresh the list in case you add/remove the list item manually using javascript.

* Example: `list.jAutochecklist('refresh', totalRefresh=false)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| totalRefresh | boolean | false | If true, use the original list as reference instead of the rendered list; it's equivalent of destroying then rebuilding the list |

### refreshPosition
Use in conjunction with [absolutePosition](#absoluteposition) to refresh position of the list to prevent some visual bug. By default this refresh functionality is attached to the document when it is scrolled. By if the list is inside a popup for example or the scrolling element is not the document, then you have to manually attach a scroll event and trigger this method.

### select
Select a list item using a given jQuery list item element.

* Example: `list.jAutochecklist('select', element, state, triggerEvent=false)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| element | jQuery |  | The jQuery li element needed to be selected |
| state | boolean |  | True if you want to select this item, false otherwise |
| triggerEvent | boolean | false | Should this selection trigger onClick event |

### selectAll
Select all items.


### set
Select a set of values.

* Example: `list.jAutochecklist('set', values, clearAll=false)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| values | string[] | | Array of values to set |
| clearAll | boolean | false | Whether to deselect all items when set new values or not |


### settings
Change the current settings with an JSON. Some visual settings can't be changed.

* Example: `list.jAutochecklist('settings', json)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| json | object | | An JSON object container new settings |


### trigger
Trigger an internal event (the javascript handler, not the visual effect)

* Example: to trigger onClose `list.jAutochecklist('trigger', 'close')`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| event | string | | The name of the event define in config |


### unset
Deselect a set of values. 

* Example: `list.jAutochecklist('unset', values)`

| Variable | Type | Default | Description |
| -------- | ---- | ------- | ----------- |
| values | string[] | | Array of values to unset |

### update
Assuming you change the state of the hidden checkbox, use this method to update the list and the popup.


### widget
Return object elements that construct the list.


***

# Data-attributes
Some data attributes is useful when you are building the list using an `ul` list (because of HTML content support).

Syntax: `data-attributeName="attributeValue"` _string|0|1_

### data-disabled
`0|1` The disable state of the list. Equivalence of attribute `disabled` of a `select` list.

### data-grouptype
`int` Set the group type for the current group item, override the global group type setting. See [groupType](#grouptype)

### data-info
`string` Use a gray text as a text helper to display info.

### data-json
`JSON` Passing a list of config through data attribute and merge with the global setting.

### data-locked
`0|1` Make the list item "locked". A locked item is almost the same as a disabled item. You can still pre-select it, send it to the server but cannot select/deselect it (prevent user interaction).

### data-logo
`string` Use a text as a special logo.

### data-multiple
`0|1` Set the list as multiple or not. Equivalence of attribute `multiple` of a `select` list.

### data-name
`string` The name of the list. Equivalence of attribute `name` of a `select` list.

### data-selected
`0|1` Set an item selected. Equivalence of attribute `selected` of a `select` list.

### data-value
The value of an item. Equivalence of attribute `value` of an `option`.

### data-orderlocked
Make the order of the list **locked**. Used to lock the position of an item when the list is **ordered alphabetically**.

Why? Because we want to put the option labelled, for example, _**Other**_ at the end of the list.


###### All-in-one example

```html
<ul class="list" data-name="myList" data-json='{"width": 400}'>
    <li data-value="1" data-selected="1">Item</li>
    <li data-value="2" data-locked="1">Item</li>
    <li class="group" data-grouptype="0">Group</li>
    <li class="child">Child</li>
    <li data-info="Some info" data-logo="L">Info</li>
    <li data-orderlocked="1">Other</li>
</ul>
```

_The equivalence_

```html
<select class="list" name="myList" data-json='{"width": 400}' multiple>
    <option value="1" selected>Item</option>
    <option value="2" disabled>Item</option>
    <optgroup label="Group">
        <option>Child</option>
    </optgroup>
    <option data-info="Some info" data-logo="L">Info</option>
    <option data-orderlocked="1">Other</option>
</select>
```