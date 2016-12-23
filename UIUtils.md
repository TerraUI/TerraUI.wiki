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
* **Parameters:** string

Returns a Texture2D with the specified name from the Textures directory.

### NoChildrenIntersect
* **Parameters:** [[UIObject]], Rectangle

Determines whether any children of a given UIObject intersect the given rectangle.

### PlaySound
* **Parameters:** [[Sounds]], (optional) int, (optional) int, (optional) int

A helper function used to call Main.PlaySound with a value from the [[Sounds]] enumeration. You can just call Main.PlaySound manually and cast the sound ID to an integer value.

### UpdateInput
Update the mouse and keyboard states. Call this function after all UIObjects have finished updating.

### GetButtonState
* **Return value:** ButtonState
* **Parameters:** [[MouseButtons]], MouseState

Gets the current state of a chosen mouse button using the [[MouseButtons]] enumeration.

### GetContextTexture
* **Return value:** Texture2D
* **Parameters:** [[Contexts]]

Retrieves an ItemSlot background texture based on the current context from the [[Contexts]] enumeration.

### GetHoverText
* **Return value:** string
* **Parameters:** [[Contexts]]

Gets the hover text of a [[UIItemSlot]] based on its context.

### SwitchItems
* **Parameters:** ref Item, ref Item

Used to switch the mouse item and another given item.

### TranslateChar
* **Return value:** string
* **Parameters:** Keys, bool, bool, bool

Translate a given character based on the current shift, caps lock, or number lock value.

### TranslateAlphabetic
* **Return value:** string
* **Parameters:** char, bool, bool

A helper function used by [TranslateChar](#translatechar) to translate a single character based on the current status of the shift and caps lock keys.