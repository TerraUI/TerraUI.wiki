# UIUtils
The **UIUtils** static class offers a variety of utility functions and properties for use by TerraUI.

## Properties
### Mod
* **Type:** Mod

The mod that uses TerraUI. Set when the mod is initialized.

### Subdirectory
* **Type:** string

The subdirectory that TerraUI is stored in, if it is not stored in your mod's base folder. Used to determine where the load UI textures from.
_Example:_ Addons/TerraUI

## Functions
### GetTexture
* **Return value:** Texture2D
* **Parameters:** string texture

Returns a Texture2D with the specified name from the Textures directory.

### NoChildrenIntersect
* **Return value:** void
* **Parameters:** [[UIObject]] obj, Rectangle rect

Determines whether any children of a given UIObject intersect the given rectangle.

### PlaySound
* **Return value:** void
* **Parameters:** [[Sounds]] type, (optional) int x, (optional) int y, (optional) int style

A helper function used to call Main.PlaySound with a value from the [[Sounds]] enumeration. You can just call Main.PlaySound manually and cast the sound ID to an integer value.

### UpdateInput
* **Return value:** void

Update the mouse and keyboard states. Call this function after all UIObjects have finished updating.

### GetButtonState
* **Return value:** ButtonState
* **Parameters:** [[MouseButtons]] mouseButton, MouseState mouseState

Gets the current state of a chosen mouse button using the [[MouseButtons]] enumeration.

### GetContextTexture
* **Return value:** Texture2D
* **Parameters:** [[Contexts]] context

Retrieves an ItemSlot background texture based on the current context from the [[Contexts]] enumeration.

### SwitchItems
* **Return value:** void
* **Parameters:** ref Item item1, ref Item item2

Used to switch the mouse item and another given item.

### TranslateChar
* **Return value:** string
* **Parameters:** Keys key, bool shift, bool capsLock, bool numLock

Translate a given character based on the current shift, caps lock, or number lock value.

### TranslateAlphabetic
* **Return value:** string
* **Parameters:** char baseChar, bool shift, bool capsLock

A helper function used by [TranslateChar](#translatechar) to translate a single character based on the current status of the shift and caps lock keys.