Spark has an abstraction for easily controlled resources designed to:

- Wait to load resources until the page loads.
- Conditionally load resources.
- Load resources later on to squeeze out the best initial page load time.

## Resources

There are 3 built-in types of resources:

- `JavaScriptResource(src, attrs = {})`
- `StylesheetResource(href, attrs = {})`
- `GoogleFontResource(name, weights = [400, 500, 600, 700])`

All of these extend the `Resource` class. Each resource overrides the `load()` method to load its specific type of resource. The `attrs` are passed to an [`element()`](https://github.com/electrikmilk/spark/wiki/HTML-&-DOM#element) function, and a `<head/>` tag is created for the resource.

Resources are never implicitly loaded. To load an individual resource, call its `load()` method.

## Resource Manager

These resources can then be provided to a `ResourceManager` which is given initial resources its then told to load.

```javascript
const resources = new ResourceManager(
    new JavaScriptResource(CDN_URL),
);
resources.load();
```

Or it can then be appended to and then loaded.

```javascript
if(load_THIS_resource) {
    resources.append(new JavaScriptResource(CDN_URL, {
        crossOrigin: 'anonymous'
    }));
}
resources.load();
```

Each resource adds a tag to the document `</head>` using `createResourceTag()` which has a check to ensure that they do not reload the same resource twice.