## Media Store

Spark provides a `MediaStore` that models its value based on if the provided CSS media query matches.

```javascript
const darkMode = new MediaStore('(prefers-color-scheme: dark)');
```