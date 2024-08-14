Spark provides general helpful utility functions.

### Next Frame

Wait for the next tick. This can give the microtime needed to ensure all values and states have been applied before proceeding to the next instruction. Useful for animation or reactivity.

```javascript
await nextFrame();
```

---

### Sleep

Sleep for `ms` milliseconds.

```javascript
await sleep(1000);
```

---

### Is Equal

Check if the two values are truly equal. Deep compare for objects and diff calculation for arrays.

```javascript
if(equal(value1,value2)) {
    //
}
```

---

### Is Empty

Check if a value is truly empty.

| Empty  |  Not Empty |
| ------ | ---------- |
| `{}`, `[]`, `null`, `undefined`, `typeof 'undefined'` | `false`, `0` |

```javascript
if(empty(value)) {
    //
}
```

