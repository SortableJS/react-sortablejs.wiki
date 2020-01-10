Migration from v1.x to v.2.x shouldn't be difficult and should take under 10 minutes.

The main difference is where you put your options.

## State

With the old version you used to have to:
+ Get the order of elements from the `onChange` callback.
+ Rearrange your state, usually by calling `[].sort()`.
+ call `setState()` to update the state.

The new way is to:
+ Add `state` as the `list` prop.
+ Add a callback to the `setList` which holds the newly transformed state as an argument.

// example from old — state
// example from new — state

// example from old — options
// example from new — options

// example from old — options
// example from new — options