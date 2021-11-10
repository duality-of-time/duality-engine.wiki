# What are animations?

...you know what animations are. Moving picture thingy.

# Yeah, yeah. How are they stored and read back, though?

If you didn't know, dualityEngine stores sprites and animations in big sheets called spritesheets, stored with the prefix `spsh_` internally. Each possible sprite for an actor is held in one of these. The way dualityEngine reads them is quite straightforward. Each sprite must fit within boxes 128 pixels across and tall. dualityEngine reads them back left to right first, then it goes down a column, like how you're reading this now. Sprites are 0-indexed, and can be referenced with the syntax `spritesheetname.spritenumber`. When this occurs, the engine calls a function that loads the sheet into memory, indexes all sprites on the sheet into an array, and calls the one specified.
# Can't this be used for regular actor sprites too?

Yep! And that's perfectly fine! Actually, in Duality of Time, dualityDev uses spritesheets all the time for static actors, such as projectiles. The way she does this for projectiles is by assigning each actor an ID and assigning each projectile ID a sprite from the projectile sheet. That way, if a projectile actor is created, it is assigned the sprite from the sheet that is assigned to the ID of the actor, and the sprite is displayed!
