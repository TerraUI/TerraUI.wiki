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
Update the UIObject. Call this in some PreUpdate() function.

### Handle
Handle click events on the object. The object is first given [focus](#focus), then a default click function is called.

### DefaultLeftClick
The default left click function.

### DefaultMiddleClick
The default middle click function.

### DefaultRightClick
The default right click function.

### DefaultXButton1Click
The default [XButton1](MouseButtons#xbutton1) click function.

### DefaultXButton2Click
The default [XButton2](MouseButtons#xbutton2) click function.

### DefaultMouseDown
The default [MouseDown](#mousedown) event.

### DefaultMouseUp
The default [MouseUp](#mouseup) event.

### DefaultMouseEnter
The defualt [MouseEnter](#mouseenter) event.

### DefaultMouseLeave
The default [MouseLeave](#mouseleave) event.

### DefaultMouseHover
The default [MouseHover](#mousehover) event.

### Draw
* **Parameters:** SpriteBatch spriteBatch

Draw the UIObject. Call after the interface is drawn, such as in PostDrawInterface().

### Focus
Give the UIObject focus. When an object has focus, it captures keyboard and mouse input.

### Unfocus
Take focus from the UIObject.

## Events
### Click
* **Type:** [MouseClickEventHandler](Events#mouseclickeventhandler)

Fires when the UIObject is clicked.

### MouseDown
* **Type:** [MouseButtonEventHandler](Events#mousebuttoneventhandler)

Fires when any mouse button is pressed over the UIObject.

### MouseUp
* **Type:** [MouseButtonEventHandler](Events#mousebuttoneventhandler)

Fires when any mouse button is released over the UIObject.

### MouseEnter
* **Type:** [MouseEventHandler](Events#mouseeventhandler)

Fires when the mouse enters the UIObject.

### MouseLeave
* **Type:** [MouseEventHandler](Events#mouseeventhandler)

Fires when the mouse leaves the UIObject.

### MouseHover
* **Type:** [MouseEventHandler](Events#mouseeventhandler)

Fires every frame that the mouse is over the UIObject.

### LostFocus
* **Type:** [FocusHandler](Events#focushandler)

Fires when the UIObject is given focus in [Focus()](#focus).

### GotFocus
* **Type:** [FocusHandler](Events#focushandler)

Fires when the UIOjbect loses focus in [Unfocus()](#unfocus).