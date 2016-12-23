# UIItemSlot
The **UIItemSlot** class implements a custom item slot and is derived from [[UIObject]].

## Constructors
```cs
public UIItemSlot(Vector2 position, int size = 52, Contexts context = Contexts.InventoryItem, UIObject parent = null, ConditionHandler conditions = null, DrawHandler drawBackground = null, DrawHandler drawItem = null, DrawHandler postDrawItem = null, bool drawAsNormalItemSlot = false, bool scaleToInventory = false)
```

## Properties
### Conditions
* **Type:** [ConditionHandler](Events#conditionhandler)

Method that checks whether an item can go in the slot.

### DrawBackground
* **Type:** [DrawHandler](Events#drawhandler)

Method that draws the background of the item slot.

### DrawItem
* **Type:** [DrawHandler](Events#drawhandler)

Method that draws the item in the slot.

### PostDrawItem
* **Type:** [DrawHandler](Events#drawhandler)

Method called after the item in the slot is drawn.

### ItemVisible
* **Type:** bool

Whether the item in the slot is visible on the player character.

### DrawAsNormalItemSlot
* **Type:** bool

Whether to draw the slot as a normal item slot.

### Context
* **Type:** [[Contexts]]

The context for the slot.

### ScaleToInventory
* **Type:** bool

Whether to scale the slot with the inventory's scale.

### Item
* **Type:** Item

The item shown in the slot.

### Partner
* **Type:** UIItemSlot

A "partner" slot. Under certain circumstances, when the UIItemSlot is right-clicked, it will swap items with the partner slot.

## Methods
### Swap
* **Parameters:** ref Item, ref Item

Swaps two items, plays the Grab [sound](Sounds), and refreshes recipes.

### ToggleVisibility
Toggles the visibility of the item in the slot, if that item is visible on the player.

### DefaultDrawBackground
* **Parameters:** SpriteBatch

Draws the background of the UIItemSlot like a regular ItemSlot.

### DefaultDrawItem
* **Parameters:** SpriteBatch

Draws the item in the UIItemSlot like in a regular ItemSlot.

### DrawTick
* **Parameters:** SpriteBatch

Draws the visibility tick inside the UIItemSlot if [HasTick()](#hastick) returns true.

### HasTick
Checks whether the UIItemSlot requires a visibility tick depending on its context.