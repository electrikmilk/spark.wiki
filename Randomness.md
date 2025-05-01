## Random Number

```javascript
spark.randomInt(min, max);
```

## Random Boolean

Maybe? Possibly? Ever have something you just want to happen randomly?

```javascript
if(spark.maybe()) { // Returns a random boolean.
    // ...
}
```

## Random Value

Return a random value from a set of values or an array.

```javascript
spark.randomValue(1,2,3);
spark.randomValue(...[1,2,3]);
```

## Random Hash

Generates a random alphanumeric hash.

```javascript
spark.hash(length = 6);
```

## Random ID

Create a random ID string with a prefix and appended alphanumeric hash.

```javascript
spark.randomID(prefix = 'id-', length = 6) // e.g. "id-2wvRjo"
```

## Random Number Generator

Spark provides an `RNG` class for random number generation using the same min and max.

```javascript
new RNG(init, min, max);
```

```javascript
const x = new RNG(0, 0, window.innerWidth);
x.new(); // Creates a new random value and returns it.
let currentValue = x.value;
x.min = 5;
x.max = 10;
```

## Random Store

A `RandomStore` is an extension of [`Store`](https://github.com/electrikmilk/spark/wiki/Reactivity#standard-data-store) and `RNG` (passes it to an internal instance `rng`).

```javascript
const randomY = new RandomStore(0,0,window.innerHeight);
randomY.rng.min = 5;
randomY.rng.max = 10;

// Subscribe to random value.
randomY.model(() => {
    // ...
});

randomY.new(); // Subscriber gets a new random value based on min and max.
```