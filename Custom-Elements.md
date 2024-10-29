## Create a custom element

```javascript
const myElement = new CustomElement('lazy-image);
```

## Add custom attributes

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

Then register it with your custom element.

```
myElement.registerAttribute('image', new ImageAttribute)

```

Then, to use your custom element, use `defineElements()`.

```javascript
spark.defineElements(myElement);
```