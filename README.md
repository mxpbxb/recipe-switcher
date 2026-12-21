# Recipe Switcher

A Horizon native mod. When the crafting grid matches more than one recipe, small item buttons
show above the crafting screen, one for each output. Click one and the grid makes that item
instead. The gold-edged button is the one in use. Hover a button to see which recipe it is.

The choice is kept for that set of clashing recipes until you pick another, so the next craft
with the same items makes the same thing. Until you choose, the grid makes what the game would
make on its own (the first recipe that matches).

It works in the inventory grid and on a crafting table, in single player and for the host of
a LAN world. Players on a dedicated server, or guests in someone else's LAN world, get the
game's usual result for now.

The idea comes from Polymorph by TheIllusiveC4.

## How it works

Two mixins on `Recipes::find_with_dimensions` (with a small support module beside it) collect every crafting recipe the grid matches
(not just the first) and make the chosen one. The buttons are drawn by the mod's
`screen_render_post` hook.

## Building

```
cargo horizon-mod build
```

from `native-sdk/`. MIT licensed.
