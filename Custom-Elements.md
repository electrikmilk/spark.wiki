## Custom Element

```javascript
const myElement = new CustomElement('lazy-image');

myElement.getAttribute('id');
```

### Register Custom Attribute

To use a custom attribute, you'll need to register it with a custom element.

```javascript
myElement.registerAttribute('image', new ImageAttribute);
```

### Attach internals

```javascript
myElement.addInternals();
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

`updated()` is distinct from `changed()` as it is run anytime the attribute is added, changed, or removed.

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

```html
<lazy-image image=""/>
```