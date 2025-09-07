## Element

```javascript
createElement(...elements);
```

Creates and returns an HTML element. Appends `elements` to the created element.

```javascript
createElement(
    createElement(),
);
```

It can also contain objects for the configuration of the element, either containing attributes or properties.

```javascript
createElement({tag: "button"}, text("Button Text"));
```

## Text Node

Shorthand creates an HTML text node.

```javascript
text(string);
```

## Sanitize HTML

Remove any script tags from an HTML string.

```javascript
sanitizeHTML("<script>console.log(\"hacked!\");</script>")
```

## Unescape HTML

Returns an `HTMLElement` containing unescaped and sanitized HTML (script tags removed).

```javascript
unescapeHTML("<script>console.log(\"hacked!\");</script><div>Just some HTML code. :-)</div>");
```

## Tag Name

Get the element tag name in lowercase.

```javascript
tagName(element);
```

## Is Input Element

Check if an element accepts text input.

```javascript
inputTag(element);
```

## Get element selector

Generate a selector for an element based on ID and class.

```javascript
getSelector(element);
```

## Lazy Image

Create an image element that will lazy load the image when appended. `attrs` is passed to an [`element()`](https://github.com/electrikmilk/spark/wiki/HTML-&-DOM#element) function.

```javascript
lazyImage(src, attrs = {});
```