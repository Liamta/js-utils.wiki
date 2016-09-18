# API Documentation
Methods provided for general Javascript usage as well as DOM Manipulation


## General API

`.each` - Iterate over an array, html collection, node list etc.
```Javascript
    var array = [1, 2, 3];
    Utils.each(array, function(arrayItem, index) {
        console.log(arrayItem, index);
    });
```
<br>
`.forEach` -Iterate over an objects keys to retrieve their values.
```Javascript
    var object = {
        prop1: 'property 1',
        prop2: 'property 2',
        prop3: 'property 3'
    };

    Utils.forEach(object, function(key, value) {
        console.log(key, value);
    });
```
<br>
`.distanceBetween` - Find the distance between two x & y objects.
```Javascript
    var objA = {
        x: 10,
        y: 10
    };
    var objB = {
        x: 20,
        y: 20
    };

    var theDistance = Utils.distanceBetween(objA, objB);
    console.log(theDistance);

```

## DOM Manipulation API

`.getElement` -
Get valid DOM Element or element collections. You can pass the method a class name, id, data attribute or string to retrieve elements;
```Javascript
    var element = Utils.getElement('.main');
    console.log(element);
    // returns <div class="main"></div>
    
    var element = Utils.getElement('[data-element="main"]');
    console.log(element);
    // returns <div data-element="main"></div>
```
<br>
`.createElement` -
Create valid DOM Element and optionally pass it an object of attributes (styles, src's etc).
```Javascript
    var element = Utils.createElement('div', {
        class: 'main',
        style: 'height: 100px, width: 100px',
    });
    console.log(element);
    // returns <div class="main" style="height: 100px, width: 100px"></div>
```
<br>
`.removeElement` -
Create valid DOM Element and optionally pass it an object of attributes (styles, src's etc).
```Javascript
    Utils.removeElement('div');
    // returns removed element as reference
```
<br>
`.html` -
Add HTML to DOM Element
```Javascript
    Utils.html(element, 'This is the new HTML!');
```
<br>
`.style` -
Add HTML to DOM Element
```Javascript
    Utils.style(element, {
        height: '100px',
        width: '100px'
    });
```
<br>
`.addClass` -
Add class to DOM Element
```Javascript
    Utils.addClass(element, 'main');
```
<br>
`.removeClass` -
Add class to DOM Element
```Javascript
    Utils.removeClass(element, 'main');
```
<br>
`.toggleClass` -
Add class to DOM Element
```Javascript
    Utils.toggleClass(element, 'main');
```
<br>
`.containsClass` -
Add class to DOM Element
```Javascript
    if(Utils.contains(element, 'main')) {
        console.log(element);
        // returns <div class="main"></div>
    };
```
<br>
`.isNode` -
Checks if DOM Element is node.
```Javascript
    Utils.isNode(element);
    // returns bool
```
<br>
`.isNodeList` -
Checks if DOM Element(s) is node list.
```Javascript
    Utils.isNodeList(element);
    // returns bool
```
<br>
`.isCollection` -
Checks if DOM Element(s) is HTML Collection.
```Javascript
    Utils.isCollection(element);
    // returns bool
```