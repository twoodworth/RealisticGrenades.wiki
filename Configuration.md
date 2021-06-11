Use this page to help you edit the RealisticGrenades config file.

# Calculations per Second

The first item in the config section is `calculations-per-second`.
This determines how many times, per second, the server will make calculations for each grenade. By default, this value is set to 20, but it can be changed to any whole number greater than 0.

Increasing this setting's value will increase the accuracy of grenade physics and collision detection at the cost of greater resource consumption.

# Grenades

The second item in the config section is `grenades`. This item lists out all of the grenades currently enabled, along with the specific settings of each grenade. All grenades are fully configurable and can be completely removed if desired. Additionally, there is no limit to how many new grenades can be created.

There are many different settings to change, and this page will guide you through each one.

### Grenade ID
The grenade ID is the value used to identify the grenade. This value must be unique, as it is what is used to set apart each type of grenade from the others.

In the default config where the settings for a frag grenade are listed, `frag_grenade` is the ID.

### Name
Name is the name that will be displayed by the grenade.
For example, `name: "&eFrag Grenade"` will be displayed ![like this](https://imgur.com/a/AcuWUnM).

Name
Lore
fuse-time
despawn-time
bounciness
defies-gravity
fire
explode-on-contact
blast-radius
smoke-radius
hit-damage
breaks-blocks
weight
smoke-trail
recipe
flags
defuse-time
