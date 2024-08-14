## Random Number

```javascript
randomInt(min, max)
```

## Random Boolean

Maybe? Possibly? Ever have something you just want to happen randomly?

```javascript
if(maybe()) { // Returns a random boolean.
    // ...
} else {
    // ...
}
```

## Random Number Generator

Spark provides an `RNG` class for random number generation using the same min and max.

```javascript
new RNG(init, min, max);
```

```javascript
const x = new RNG(0, 0, window.innerWidth);
x.new(); // Creates a new random value and returns it.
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