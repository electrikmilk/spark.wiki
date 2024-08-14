# Stores

Spark provides a `Store` class for data reactivity.

```javascript
const counter = new Store(initialValue: any)
```

## Set & Update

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

## Modeling the value

The `Store` provides the `model()` method to subscribe to updates to its value. Similar to the `update()` method, it accepts a handler that will be provided the initial value of the store, and then any subsequent updates to its value.

```javascript
counter.model((value) => {
    // ...
});
```

## Misc

```javascript
counter.size(); // Get the length of the value, otherwise returns 0.
```

```javascript
counter.size(); // Get the length of the value, otherwise returns 0.
```

