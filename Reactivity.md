# Stores

## Standard Data Store

Spark provides a `Store` class for data reactivity.

```javascript
const counter = new Store(initialValue: any)
```

### Set & Update

To modify the value of the store, you can use `set()` to set the value explicitly.

```javascript
counter.set(1);
```

You can also use `update()` to update the `Store` based on the current value. It takes a callback that will be provided with the current value of the `Store` and will set the new value to the value returned from the callback.

```javascript
countUpButton.onclick = () => {
    counter.update((currentCount) => ++currentCount);
};
```

### Modeling the Value

The `Store` provides the `model()` method to subscribe to updates to its value. Similar to the `update()` method, it accepts a handler that will be provided the initial value of the store, and then any subsequent updates to its value.

```javascript
counter.model((value) => {
    // ...
});
```

### Binding Elements

You can subscribe an element to a store. For example, this would automatically model a value to an input and change the value of the store when the value of that input changes.

```javascript
counter.bind(inputElement);
```

You can optionally provide a custom handler for when this element is updated.

```javascript
counter.bind(inputElement, (element, value) {
   element.style.display = value ? 'block' : 'none';
});
```

### Misc

```javascript
counter.size(); // Get the length of the value, otherwise returns 0.
counter.empty(); // Returns a boolean based on if the value is empty.
```

Spark includes additional types of stores that extend the `Store` class but model their value based on handling various input.

## Media Store

Spark provides a `MediaStore` that models its value based on if the provided CSS media query matches.

```javascript
const darkMode = new MediaStore('(prefers-color-scheme: dark)');
```

## Random Store

A `RandomStore` is an extension of `Store` and `RNG`* (*just borrows the `new()` method).

```javascript
const randomY = new RandomStore(0,0,window.innerHeight);

// Subscribe to random value.
randomY.model(() => {
    // ...
});

randomY.new(); // Subscriber gets a new random value based on min and max.
```

## API Store

An `APIStore` extends a store and models its value on the response from the provided URL using the native [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). The initial value is an empty object, but you can optionally specify an object with empty values.

```javascript
const posts = new APIStore("http://example.com/api/v1/posts", initialValue = {});
```

This will fetch the URL provided with `fetch()` and set the value of the store to the JSON response. You can then refresh the value of the store using the `fetch()` method on the `APIStore`.

```javascript
posts.fetch();
```

### Extend API Store

To catch errors and add additional methods for an API endpoint response. Spark sets a method to override called `onError()` that is called when an error is caught when using the Fetch API.

```javascript
class Articles extends APIStore {
    constructor() {
        super('https://example.com/api/v1/articles');
    }

    onError(err) {
        // handle error
    }
}
```