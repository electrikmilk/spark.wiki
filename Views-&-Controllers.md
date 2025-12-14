## View Controller

Create a view controller to switch between rendered views.

```javascript
const controller = new ViewController('#selector');

controller.load(view1);

// Animates using fade to transition between the views
controller.load(view2);
```

## Views

Create a view and pass it to a controller. You may want to have a views folder with files that default export a view.

```javascript
export default new View((view, controller) => {
    return createElement(...)
});
```
