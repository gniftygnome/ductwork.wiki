
# Known Limitations

## Design Decisions
* Dampers only connect to the duct behind them and will only accept items from the block behind or in front of them.  (Connections across this orientation would obstruct the operation of the damper.)
* Ductwork systems do not move items any faster than Item Hopper systems.  This ensures Ductwork interacts reliably and predictably with Hoppers.

## Known Quirks and Defects
* Ductwork blocks only guarantee stable interaction with Minecraft Hoppers and other mods implementing the [Coordinated Cooldown](https://github.com/gniftygnome/cooldown-coordinator) interface.  There is currently no other way to reliably coordinate item movement cooldowns with other mods.
* Related to the previous point, Ductwork Ducts only visibly connect their inputs to [blocks they know about](https://github.com/gniftygnome/ductwork/wiki/Duct-Block-Input-Connections).
* GniftyGnome is not a designer or graphic artist or anything like that by trade.  If you don't like the way the Ductwork blocks look ... maybe you are?
