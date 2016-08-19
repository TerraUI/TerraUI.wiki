# UIButton
The **UIButton** class implements a clickable button and is derived from [[UIObject]]. Override the [LeftClick](UIObject#leftclick) event to control what happens when the button is clicked.

## Constructors
```cs
public UIButton(Vector2 position, Vector2 size, SpriteFont font, string text = "", byte borderWidth = 1, Texture2D backTexture = null, UIObject parent = null)
```

## Properties
### Font
* **Type:** SpriteFont

The font used for the text on the button.

### Text
* **Type:** string

The text displayed on the button.

### BackTexture
* **Type:** Texture2D

The texture used for the back of the button. If null, the BackColor value will be used.

### BorderWidth
* **Type:** byte

The width of the button's border.

### BackColor
* **Type:** Color

The normal background color.

### HoverBackColor
* **Type:** Color

The background color when the mouse cursor is over the button.

### ClickBackColor
* **Type:** Color

The background color when the button is clicked.

### BorderColor
* **Type:** Color

The normal border color.

### HoverBorderColor
* **Type:** Color

The border color when the mouse cursor is over the button.

### ClickBorderColor
* **Type:** Color

The border color when the button is clicked.

### TextColor
* **Type:** Color

The normal text color.

### HoverTextColor
* **Type:** Color

The text color when the mouse cursor is over the button.

### ClickTextColor
* **Type:** Color

The text color when the button is clicked.