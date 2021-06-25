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

