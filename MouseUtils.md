# KeyboardUtils
The **KeyboardUtils** static class is a utility class used to access the current state of the keyboard.

## Properties
### State
* **Type:** KeyboardState

A read-only value that retrieves the current keyboard state (assigned by the last [UIUtils.UpdateInput()](UIUtils#updateinput) call).

### LastState
* **Type:** KeyboardState

A read-only value that retrieves the last keyboard state (assigned by the last [UIUtils.UpdateInput()](UIUtils#updateinput) call).

## Functions
### JustPressed
* **Return value:** bool
* **Parameters:** Keys key

Returns whether the given key was just pressed based on the last state and current state.

### JustReleased
* **Return value:** bool
* **Parameters:** Keys key

Returns whether the given key was just released based on the last state and current state.

### HeldDown
* **Return value:** bool
* **Parameters:** Keys key

Returns whether the given key has been held down for more than one update cycle.