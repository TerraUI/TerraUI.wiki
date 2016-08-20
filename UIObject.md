# UIObject
The **UIObject** class is the base class that all UI elements are derived from.

## Constructors
```cs
public UIObject(Vector2 position, Vector2 size, UIObject parent = null, bool allowFocus = false, bool acceptsKeyboardInput = false)
```

## Properties
### Position
* **Type:** Vector2

Represents the X and Y position of the object.

### RelativePosition
* **Type:** Vector2

Represents the X and Y position of the object relative to its parent.

### ScreenPosition
* **Type:** Vector2

Represents the X and Y position of the object on the screen, accounting for all its parent objects.

### Size
* **Type:** Vector2

The width and height of the UIObject.

### Rectangle
* **Type:** Rectangle

A read-only value representing the rectangle the UIObject occupies.

### Focused
* **Type:** bool

A read-only value representing whether the UIObject has focus. When a UIObject is focused, it captures keyboard and mouse input.

### Children
* **Type:** List<UIObject>

Represents the list of children that are positioned relative to the UIObject. Children are automatically added to the parent when they are created and the [constructor](#constructors) is given a non-null "parent" argument.

### Parent
* **Type:** UIObject

Represents the parent UIObject of the current UIObject. Parents are passed as an argument in the [constructor](#constructors). When the Parent property is assigned, its children are automatically updated.

## Methods
### Update
* **Return type:** void

Update the UIObject. Call this in some PreUpdate() function.

### Handle
* **Return type:** void

Handle click events on the object. The object is first given [focus](#focus), then a default click function is called.

### DefaultLeftClick
* **Return type:** void

The default left click function.

### DefaultMiddleClick
* **Return type:** void

The default middle click function.

### DefaultRightClick
* **Return type:** void

The default right click function.

### DefaultXButton1Click
* **Return type:** void

The default [XButton1](MouseButtons#xbutton1) click function.

### DefaultXButton2Click
* **Return type:** void

The default [XButton2](MouseButtons#xbutton2) click function.

### Draw
* **Return type:** void
* **Parameters:** SpriteBatch spriteBatch

Draw the UIObject. Call after the interface is drawn, such as in PostDrawInterface().

### Focus
* **Return type:** void

Give the UIObject focus. When an object has focus, it captures keyboard and mouse input.

### Unfocus
* **Return type:** void

Take focus from the UIObject.

## Events
### LeftClick
* **Type:** [ClickHandler](Events#clickhandler)

Fires when the UIObject is clicked with the left mouse button.

### MiddleClick
* **Type:** [ClickHandler](Events#clickhandler)

Fires when the UIObject is clicked with the middle mouse button.

### RightClick
* **Type:** [ClickHandler](Events#clickhandler)

Fires when the UIObject is clicked with the right mouse button.

### XButton1Click
* **Type:** [ClickHandler](Events#clickhandler)

Fires when the UIObject is clicked with [XButton1](MouseButtons#xbutton1).

### XButton2Click
* **Type:** [ClickHandler](Events#clickhandler)

Fires when the UIObject is clicked with [XButton2](MouseButtons#xbutton2).

### LostFocus
* **Type:** [FocusHandler](Events#focushandler)

Fires when the UIObject is given focus in [Focus()](#focus).

### GotFocus
* **Type:** [FocusHandler](Events#focushandler)

Fires when the UIOjbect loses focus in [Unfocus()](#unfocus).