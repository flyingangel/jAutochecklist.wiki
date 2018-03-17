Here is the basic setup, which require you to call for the necessary CSS, JS and HTML code

```html
    <link rel="stylesheet" href="jAutochecklist.min.css" />

    <script src="jquery.min.js"></script>
    <script src="jAutochecklist.min.js"></script>
    <script>
        $(function(){
            $("#list").jAutochecklist({ /*some options here*/ });
        });
    </script>

    <select name="aList[]" id="list" multiple>
        <option value="1">Item 1</option>
        <option value="2" selected>Item 2</option>
        <optgroup label="A group">
            <option>A child</option>
        </optgroup>
        <option>Not any child</option>
    </select>
```   

You can also use an UL list, which is convenient if you want to add html elements inside. The following is the equivalence of the list above.

```html
    <ul data-name="aList" id="list">
        <li data-value="1">Item 1</li>
        <li data-value="2" data-selected="1">Item 2</li>
        <li class="group">A group</li>
        <li class="child">A child</li>
        <li>Not any child</li>
    </ul>      
```

***
Check out the [API](https://github.com/flyingangel/jAutochecklist/wiki/API) for more options.

Check out the [Demo page](https://github.com/flyingangel/jAutochecklist/wiki/Demo) for more demos and more explanations.