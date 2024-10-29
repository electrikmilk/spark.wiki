## Busy State

On almost all HTTP objects in Spark, there is a `busy` property with a [`Store`](https://github.com/electrikmilk/spark/wiki/Reactivity#standard-data-store) as the value so that its busy state can be modeled.

## Fetch Store

An `FetchStore` extends a store and models its value on the response from the provided URL using the native [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). The initial value is an empty object, but you can optionally specify an object with empty values.

```javascript
const posts = new FetchStore("http://example.com/api/v1/posts", initialValue = {});
```

This will fetch the URL provided with `fetch()` and set the value of the store to the JSON response. You can then refresh the value of the store using the `fetch()` method on the `APIStore`.

```javascript
posts.fetch();
```

### Extend Fetch Store

To catch errors and add additional methods for an API endpoint response. Spark sets a method to override called `onError()` that is called when an error is caught when using the Fetch API.

```javascript
class Articles extends FetchStore {
    constructor() {
        super('https://example.com/api/v1/articles');
    }

    onError(err) {
        // handle error
    }
}
```