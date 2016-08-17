# Events
TerraUI implements some custom event handler types.

## Delegates
### FocusHandler
* **Parameters:** [[UIObject]] sender

Fires when a UIObject is given focus.

### ClickHandler
* **Parameters:** [[UIObject]] sender, [ClickEventArgs](#clickeventargs) e

Fires when a UIObject is clicked with any mouse button.

## EventArgs
### ClickEventArgs
* **Parameters:** Vector2 position

Used in [ClickHandler](#ClickHandler). "Position" property is set to the mouse position at the time of the click.
