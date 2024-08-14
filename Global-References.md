Spark provides a method of creating a global map of object references that can then be accessed from anywhere.

## Define Reference

You can define a global reference using `define(key, object)`.

```javascript
const randomX = new RandomStore(0, 0, window.innerWidth);

spark.define('randomX', randomX);
```

## Get Object Reference

Somewhere else can then get the same object by reference using `ref(key)`.

```javascript
spark.ref('randomX');
```
