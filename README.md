# Recipe Switcher

A Horizon native mod. When the crafting grid matches more than one recipe, small item buttons
show above the crafting screen, one for each output. Click one and the grid makes that item
instead. The gold-edged button is the one in use. Hover a button to see which recipe it is.

The choice is kept for that set of clashing recipes until you pick another, so the next craft
with the same items makes the same thing. Until you choose, the grid makes what the game would
make on its own (the first recipe that matches).

It works in the inventory grid and on a crafting table: in single player, on a dedicated
server and in a LAN world. On a server each player's choices are their own. The server needs
the mod too; on a server without it the buttons still show, but the grid makes the game's usual
result.

The idea comes from Polymorph by TheIllusiveC4.

## How it works

A small support module beside the game's crafting recipes finds every recipe a grid matches,
not just the first. Hooks where the game makes a crafting result (`Menu::recompute` for menus,
the inventory grid's `craft_recipe`, and a guest's inventory grid) ask the mod which recipe to
make. The buttons are drawn by the mod's `screen_render_post` hook.

On a server the server makes the result. A click sends the choice on the
`recipe_switcher:choose` channel, and the server keeps it for that player and remakes their
grid. A server client also looks up its own grid, only so the buttons show. The crafter block
and mods' recipe lookups always get the game's own pick.

## Building

```
cargo horizon-mod build
```

from `native-sdk/`. MIT licensed.
