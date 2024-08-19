## Manage Local Storage Item

Spark provides a class for using a local storage value while keeping the value type intact. It also allows for a default value and provides useful methods like `size()` and `empty()`.

**Example:**

```javascript
// Create local storage value object.
const firstLaunch = new LocalStorageValue(key: 'firstLaunch', defaultValue: true);

firstLaunch.get(); // Get local storage value or default value if empty.

firstLaunch.set(newValue); // sets it to new value and preserves value type.

firstLaunch.clear(); // Sets key value to null.

firstLaunch.remove(); // Deletes the local storage item for the key.

firstLaunch.empty(); // Checks if the raw value of the local storage item is empty.

firstLaunch.size(); // Gets the size of the local storage value.

firstLaunch.value(); // Get local storage value with no default value.
```

## Local Storage Store

Spark also provides a `Store` for local storage item values. It uses a `LocalStorageValue` object to get and set the value of the local storage item. Methods `remove()` and `clear()` are passed through.

```javascript
new LocalStorageStore(key, defaultValue);
```