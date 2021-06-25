Use this page to help you edit the RealisticGrenades config file.

# Calculations per Second

The first item in the config section is `calculations-per-tick`.
This determines how many times, per tick (a tick is 1/20th of a second), the server will make calculations for each grenade. By default, this value is set to 20, but it can be changed to any whole number greater than 0.

Increasing this setting's value will increase the accuracy of grenade physics and collision detection at the cost of greater resource consumption.

# Smoke Thickness

The second item in the config section is `smoke-thickness`. 
This setting multiplies the number of particles created by a smoke explosion. By default, this setting is equal to `1.0`. It can be set to any positive number or decimal, including 0.0. 

Increase this setting to make smoke clouds thicker. Decrease this setting to improve performance by making smoke clouds thinner.

The exact number of particles that a smoke bomb spawns per second equals:

         (0.1) (`smoke-thickness`) (`smoke-radius` * 2) ^ 3 


# Grenades

The third item in the config section is `grenades`. This item lists out all of the grenades currently enabled, along with the specific settings of each grenade. All grenades are fully configurable and can be completely removed if desired. Additionally, there is no limit to how many new grenades can be created.

Visit the [grenade creation](https://github.com/twoodworth/RealisticGrenades/wiki/Grenade-Creation) page to learn what each grenade setting means and how to create/modify grenades.