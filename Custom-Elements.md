## Custom elements

```javascript
const myElement = new CustomElement('lazy-image);
```

## Custom attributes

Extend the `CustomElementAttribute` class.

```javascript
class ImageAttribute extends CustomElementAttribute {
    name = 'image';
    value;

    // The attribute was updated on the element.
    updated(oldValue, newValue) {
        //
    }

    // The attribute was added to the element.
    added(value) {
        //
    }

    // The value of the attribute has changed.
    changed(oldValue, newValue) {
        //
    }

    // The attribute was removed from the element.
    removed(oldValue) {
        //
    }
}
```

Then, to use your custom attribute, you'll need to register it with your custom element.

```javascript
myElement.registerAttribute('lazy-image', new ImageAttribute)
```

Get the value of an attribute.

```javascript
myElement.getAttribute('image');
```

## Register Elements

To use your custom element, use `defineElements()`.

```javascript
spark.defineElements(myElement);
```

Then include it in the HTML DOM.

```javascript
<lazy-image image=""/>
```