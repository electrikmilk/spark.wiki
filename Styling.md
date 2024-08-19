## Convert object to CSS

Spark provides a function that will turn an object of CSS rules, where the key is the selector and the value is an object containing properties with values, into a CSS string.

```javascript
obj2CSS({"input":{"color":"green"}}); // Result: input{color:green;}
```

## Media Store

Spark provides a `MediaStore` that models its value based on if the provided CSS media query matches.

```javascript
const darkMode = new MediaStore('(prefers-color-scheme: dark)');
```