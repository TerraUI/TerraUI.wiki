# Events
TerraUI implements some custom event handler types.

## Delegates
### FocusHandler(UIObject sender)
Fires when a UIObject is given focus.

### ClickHandler(UIObject sender, [ClickEventArgs](#ClickEventArgs) e)
Fires when a UIObject is clicked with any mouse button.

## EventArgs
### ClickEventArgs(Vector2 position)
Used in [ClickHandler](#ClickHandler). "Position" property is set to the mouse position at the time of the click.
