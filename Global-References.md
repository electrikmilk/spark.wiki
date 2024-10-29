Spark provides a global map of object references that can be accessed anywhere.

## Define Reference

You can define a global reference using `define(key, object)`.

```javascript
const randomX = new RandomStore(0, 0, window.innerWidth);

spark.define('randomX', randomX);
```

## Get Object Reference

In another part of your application, you can then get the exact same object by reference using `ref(key)`.

```javascript
spark.ref('randomX');
```
