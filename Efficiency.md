
# Ductwork Efficiency

Ductwork is intended to be more space efficient than Hoppers in many situations (but the most efficient systems generally involve a mix of Ductwork blocks and Hoppers).  It is also intended to make it easy to design item movement networks that require less system resources (particularly from the server).  This is in part because the Duct block does not have any item extraction code and also does not have any code for disabling the block with a redstone signal.  Both of these Hopper features are moved into other blocks (the Collector and the Damper, repectively).  Ductwork networks are typically mostly comprised of the Duct block.

You will probably still also use Hoppers!  Not everything is just automatically better with Ductwork:
![furnace implementation](https://github.com/gniftygnome/ductwork/raw/master/images/screenshot_furnace.png)