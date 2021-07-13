This guide will teach you how to create new grenades. To begin, you will need to open the config file and find the `grenades` section.

# Default Frag Grenade
The following image shows the default settings for a frag grenade. We will be using these settings as a reference throughout the guide.

![](https://i.imgur.com/15ptKJl.png)

# Grenade ID
The first thing you must do when creating a new grenade is adding a new unique grenade ID. Insert a new grenade ID under the `grenades:` section, as seen in the example below.

![](https://i.imgur.com/mMp6TWB.png)

Make sure the ID does not match any of the IDs that already exist, and make sure the ID does not contain any spaces.

# Grenade Settings
Now that you have created an ID, you can insert and modify grenade settings. Here are all of the required settings:

* `name:`
* `lore:`
* `texture:`
* `bounciness:`
* `air-resistance:`
* `water-resistance:`
* `fuse-time:`
* `despawn-time:`
* `direct-hit-damage:`
* `blast-radius:`
* `smoke-radius:`
* `fire-radius:`
* `destruction-radius:`
* `weight:`
* `gravity:`
* `smoke-trail:`
* `explode-on-contact:`
* `beeps:`
* `recipe:`

The rest of the guide will go through each setting, explaining what it does, and what values it can be set to.

# Name

The `name:` setting will set the display name of the grenade.

The following color codes can be used in order to add color to the grenade's name.
![](https://i.imgur.com/dzMf7D3.png)

# Lore

Set's the grenade's lore.
Each item in the list represents a new line in the lore.

# Texture

Sets the grenade's texture, represented by a long combination of letters.
All Minecraft skins have a value associated with them. To find textures, visit a head database website,
such as [Minecraft Heads](custom-heads/). When you find a texture that you like, locate the "value" setting, seen below,
and paste it into `texture:`
![](https://i.imgur.com/jwUciQP.png)

# Bounciness

Can be set to any decimal from 0.0 to 1.0. 
This represents how much of the grenade's speed is retained when bouncing. If set to 0.0, the grenade will not bounce.

# Air Resistance

Can be set to any decimal from 0.0 to 1.0.
The greater this value is, the less aerodynamic the grenade is. A value of 0.0 means the grenade will not lose any speed due to air resistance.

# Water Resistance

Can be set to any decimal from 0.0 to 1.0.
The greater this value is, the less hydrodynamic the grenade is. A value of 0.0 means the grenade will not lose any speed due to water resistance.

# Fuse Time

Can be set to any integer. The number of seconds it takes for the grenade to explode. If set to -1, the grenade will not explode.

# Despawn Time

Can be set to any integer. The number of seconds it takes for the grenade to despawn if it does not explode.

# Direct Hit Damage

Can be set to any decimal greater than 0. The amount of damage dealt when the grenade directly hits another entity. If set to 0, the grenade
will not deal damage from direct hits.

# Blast Radius

Can be set to any decimal greater than 0. The radius, in blocks, that the grenade will damage entities. If set to 0, the grenade will not damage entities.

# Smoke Radius

Can be set to any decimal greater than 0. The radius, in blocks, that the grenade will spawn smoke. If set to 0, the grenade will not spawn smoke.

# Fire Radius

Can be set to any decimal greater than 0. The radius, in blocks, that the grenade will create fire. If set to 0, the grenade will not create fire.

# Destruction Radius

Can be set to any decimal greater than 0. The radius, in blocks, that the grenade will break blocks. If set to 0, the grenade will not break blocks.

# Weight

Can be set to any decimal greater than 0.0. How heavy the grenade is. A heavier grenade will have a lower velocity when thrown and will deal greater knockback when colliding with other entities. 

# Gravity

Can be set to true/false. Whether or not a grenade will experience gravity.

# Smoke Trail

Can be set to true/false. Whether or not the grenade will have a smoke trail when thrown.

# Explode on Contact

Can be set to true/false. Whether or not the grenade will explode upon colliding with a block or another entity.

# Beeps

Can be set to true/false. Whether or not the grenade will beep as it ticks closer to exploding.

# Recipe

The recipe used to craft the grenade.

### Is Shaped

Can be set to true/false. If shaped, the ingredients must be placed in specific locations on the crafting table. Otherwise, they can be placed anywhere

### Amount

Can be set to an integer equal to or greater than 1. The number of grenades that the recipe crafts.

### 1A, 1B, ... , 3B, 3C

Each value represents a position on the crafting table:

![](https://i.imgur.com/yHVTZMw.png)

For each position, add the name of the ingredient which corresponds with it. If you want a position to remain empty, remove that position from the list.

The list of all item names can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
