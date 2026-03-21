# GAME CREATION

With the BlockFront asset system, custom matches are separated into two groups:

    games
    maps

The games group deals with the actual playable matches whereas the maps group deals with custom shaders, map names, authors, and fog. If you want to create a full match you will have to create assets off both types and then merge them together.

To start off do:

    /assets create games <mapName> <game type>

Example: /assets create games Indochina dom

This will create a game asset with the name Indochina and the gamemode as Domination.  It is recommended that you name games using the following convention: gamemode_map (e.g: tdm_Indochina).

Valid Game Types:

    dom - Domination
    ttt - Trouble Town
    tdm - Team Death Match
    gg - Gun Game
    ffa - Free For All
    inf - Infected
    boot - Bootcamp
    conq - Conquest

⚠️ Next do:

    /assets edit games <mapName> lobby

This sets the lobby at your current location.
Make sure to set the lobby before anything else! Without the lobby, the game will not properly run. This command will set the match lobby at your currently location

## DOMINATION (dom)

### Capture Points

    /assets edit games <mapName> cpoint add <point>

 Example: /assets edit games Indochina cpoint add A

This will set capture point A at your current location.


    /assets edit games <mapName cpoint clear

This will clear all created capture points

### Ammo Points

    /assets edit games <mapName> apoint add

Example: /assets edit games Indochina apoint add

This will create an ammo point at your current location


    /assets edit  games <mapName> apoint clear

This will clear all created ammo points


### Spawns

    /assets edit games <mapName> spawn add <Axis/Allies>

Example: /assets edit games Indochina spawn add Axis

This will set the Axis spawn at your current location. If you would like to set the allies spawn, replace Axis with Allies in the command above.


    /assets edit games <mapName> spawn clear <Axis/Allies>

This is the same as the spawn creation command except it clears spawns

## TEAM DEATHMATCH (tdm)

### Spawns

    /assets edit games <mapName> spawn add <Axis/Allies>

Example: /assets edit games Indochina spawn add Allies

This will add the Allies spawn at your current location. If you would like to place the Axis spawn, replace the Allies with Axis in the command above


    /assets edit games <mapName> spawn clear <Axis/Allies>

This will clear whatever spawns you have created for the respective team

## FREE FOR ALL (ffa)

### Spawns

    /assets edit games <mapName> spawn add

Example: /assets edit games Indochina spawn add

This will create a random player spawn at your location


    /assets edit games <mapName> spawn clear

This will clear whatever random player spawns you have created

## GUN GAME (gg)

### Spawns

    /assets edit games <mapName> spawn add <Axis/Allies>

Example: /assets edit games Indochina spawn add Allies

This will add the Allies spawn at your current location. If you would like to place the Axis spawn, replace the Allies with Axis in the command above


    /assets edit games <mapName> spawn clear <Axis/Allies>

This will clear whatever spawns you have created for the respective team

## TROUBLE TOWN (ttt)

### Player Spawns

    /assets edit games <mapName> spawn add

Example: /assets edit games Indochina spawn add

This will create a random player spawn at your location


    /assets edit games <mapName> spawn clear

This will clear whatever random player spawns you have created

### Weapon Spawns

    /assets edit games <mapName> wp add

Example: /assets edit games Indochina wp add

This will create a random weapon spawnpoint at your current location


    /assets edit games <mapName> wp clear

This will clear all the weapon spawn points that have been created

## INFECTED (inf)

### Player Spawns

    /assets edit games <mapName> spawn add/clear

This will set a player spawn at your location

### Vendor

    /assets edit games <mapName> vendor add/clear

This will set a vendor spawn at your location (At least 1 vendor spawn is required)

### Zones

Zones are used to unlock different parts of the map. A zone must have a door but a door doesn't always have a zone. A zone will allow new zombies to spawn in that newly unlocked area and the more zones, the more zombies. 

    /assets edit games <mapName> zones will list all the created zones and their triggering doors.

**Important! ⚠️ The starting zone always has to be named "main" otherwise matchmaking will crash.**

### Zone creation and removal

    /assets edit games <mapName> zone add <zoneName>
    /assets edit games <mapName> zone remove <zoneName>

### Zombie spawns

    /assets edit games <mapName> zone edit spawn add/clear <zoneName>

This will add a zombie spawn for that zone. (or clear it) You must have at least one zombie spawn per zone.

### Doors

Creation

    /assets edit games <mapName> door add <doorName> <cost>


Removal

    /assets edit games <mapName> door clear


Add/Remove a Zone trigger to a door

    /assets edit games <mapName> door zone add/remove <doorName> <zoneName>


Remove ALL Zone triggers from a door:

    /assets edit games <mapName> door zone clear <doorName>


List all Doors and Zone triggers:

    /assets edit games <mapName> doors

## CONQUEST (conq)

⚠️ Conquest is no longer officially supported

### Capture Points

    /assets edit games <mapName> cpoint add <point>

Example: /assets edit games Indochina cpoint add A

This will set capture point A at your current location.


    /assets edit games <mapName cpoint clear

This will clear all created capture points

### Ammo Points

    /assets edit games <mapName> apoint add

Example: /assets edit games Indochina apoint add

This will create an ammo point at your current location


    /assets edit  games <mapName> apoint clear

This will clear all created ammo points

### Spawns

    /assets edit games <mapName> spawn add <Axis/Allies>

Example: /assets edit games Indochina spawn add Axis

This will set the Axis spawn at your current location. If you would like to set the allies spawn, replace Axis with Allies in the command above.


    /assets edit games <mapName> spawn clear <Axis/Allies>

This is the same as the spawn creation command except it clears spawns
### Boundary

The boundary is an invisible barrier that if you go past it will render an "Out of Bounds" screen. This is used for creating borders around your map where you would not like players to go.

Adding a vertices:

    /assets edit games <mapName> boundary add

This will create a Vertices at your location. Place down points points and the game will automatically draw a straight line between them. Create points all around your map to make your border. Remember is it not perfect so for very round borders you may want to put a lot of points close together.

    /assets edit games <mapName> boundary reset

This will clear all vertices and wall segments

### Vehicle Spawns

This will add a location where a vehicle will spawn. (You can have one vehicle per vehicle point. A new vehicle will spawn every 30s if a vehicle from the same point does not exist)

    /assets edit games <mapName> vpoint add <Allies/Axis> <tank>

Replace <tank> with any blockfront vehicle (including AA guns)

    /assets edit games Indochina vpoint add allies bf:sherman_tank 

# MAP CREATION

The maps group will control all the custom shaders and fog. You will create this group AND the games group which is displayed above. Once both these groups are set up and configured you can merge the two to create your own playable match with custom fog.

    /assets create maps <mapName> <author>

Example: /assets create maps Indochina Gran_96

This will create a map with the name Indochina and the map creator as Gran_96. Map names will be displayed upon joining a match, or when pressing tab. Remember the map asset can be used multiple times since it only sets the shader and other colors and utillities. So if you have the same map twice with different gamemodes you can use the same map asset twice. Author names may include spaces (e.g: Zheng He).

### Environments

Environments allow you to have different setting presets for the map chosen at random. The "default" environment is created automatically, and cannot be removed.

Create environment:

In order to create a new enviroment use:

    /assets edit maps <mapName> environment add <environmentName>

Remember that any changes made in one enviroment will not affect any other one, so having a list of all changes made can come in handy in the future.

### Shaders

    /assets edit maps <mapName> environment edit <environmentName> shader set <shaderName>

There are currently four shaders available:

    nezhit
    italy
    flashlight
    battlefield

Due to spaghetti code, shader names must be typed in through "bf:shaders/post/(shader name).json".

Shader names:

    bf:shaders/post/battlefield.json
    bf:shaders/post/flashlight.json
    bf:shaders/post/italy.json
    bf:shaders/post/nezhit.json

Example: /assets edit maps Indochina environment edit default shader set bf:shaders/post/nezhit.json

This will set the map named "Indochina" to the Nezhit shaders

### Fog

To change the color of the fog do:

    Fog: /assets edit maps <mapName> environment edit <environmentName> fogColor <hex code>

Example: /assets edit maps Indochina environment edit default fogColor #B5BBBA


To change the fog Density, do:

    /assets edit maps <mapName> environment edit <environmentName> fogDensity set <nearValue> <farValue>

If you want to remove, do:

    /assets edit maps <mapName> environment edit <environmentName> fogDensity clear

Example: /assets edit maps Indochina environment edit default fogDensity set 10 25

This will start the fog 10 blocks around the player, then do a smooth transition on 15 more blocks to be completely opaque.

### Light

To change the color of the light do:

    Light: /assets edit maps <mapName> environment edit <environmentName> lightColor <hex code>

Example: /assets edit maps Indochina environment edit default lightColor #B5BBBA

### Sky

To change the color of the sky do:

    Sky: /assets edit maps <mapName> environment edit <environmentName> skyColor <hex code>

Example: /assets edit maps Indochina environment edit default skyColor #B5BBBA

### Water

To change the color of the water do:

    Water: /assets edit maps <mapName> environment edit <environmentName> waterColor <hex code>

Example: /assets edit maps Indochina environment edit default waterColor #B5BBBA

### Colors

The commands for fog, light, sky and water above will set the color of water/sky/fog in your custom match to the hex code #B5BBBA (Light gray) If you want to have a custom color for water/sky/fog you can just look up a hex color picker and just paste whatever color code you want into the command.

### Skybox and Clouds

To toggle the skybox or clouds use:

    /assets edit maps (map name) enviroment edit (enviroment name) (sky/clouds) (enable/disable)

### Weather effects

To set the wheather effect off an environment use:

    /assets edit maps (map name) enviroment edit (enviroment name) weather add (weather name)

The available wheather effects are as follows

    snow
    light_snow
    falling_leaves
    falling_ash
    city_war
    spuken
    infected_nezhit
    rainstorm

Multiple wheather effects may be used at once. 

### Mobs

To spawn mobs at the start of a match use:

    /assets edit maps (map name) environment edit (enviroment name) entitySpawn add (entity)

the mob will spawn where the player stood when using the command.

### Music

To add music to your map use:

    /assets edit maps (map name) musicset europe

currently only music set europe is available.

### Change author 

If you need to change the author use:

    /assets edit maps author (author name)

Author names may include spaces (e.g: Zheng He).

### Teams

To set the nations and they're uniforms use:

    /assets edit maps <mapName> teams set <Axis/Allies> <nation> <skin>

You can customize the different nations in the game and the armor that they will be wearing. Both the Axis and Allies can be part of the same nation. The uniforms continental for the us and regulars for gb will make players fight each other with nothing but brown bess muskets, just as the founding fathers intended. 

Available nations:

    us - US
    ger - Germany
    it - Italy
    pol - Poland
    fr - France
    ussr - Soviet
    gb - Britain
    jpn - Japan

Available uniforms:

    airborne - US
    marines - US
    infantry - US, POL, USSR, GB, JPN, FR, IT
    wehrmacht - GER
    afrikakorps - GER
    ss - GER
    snow - GER
    panzer - GER
    africa - GB
    parachute - GB
    continental - US
    regulars - GB

Example: /assets edit maps Zemsta teams set Allies pol infantry 

This will change the allies to be polish with the infantry armor
Time

### Time:

You can set the time of your match using the command

    /assets edit maps <mapName> environment edit <environmentName> time set <timeValue>

Day - 1000
Night - 13000
Midnight - 18000
Noon - 6000

# FINAL TOUCHES & COMBINING GROUPS

Now that you have created a match with the games group type and a match with the maps group type, you can merge the two together so that your match can have the custom fog or water that you desire.

### Merging games and maps

To merge your game and map asset use:

    /assets edit games <mapName> map <map>

For the <mapName> variable you want to put the name of the match you created with the games group type. (At the very top of this post). For the <map> you want to put the name of the match that you just created with the maps group type. Remember the map asset can be used multiple times since it only sets the shader and other colors and utillities. So if you have the same map twice with different gamemodes you can use the same map asset.

### IMPORTANT

**⚠️ ALWAYS MAKE SURE TO DO /assets save-all BEFORE YOU CLOSE OR RESTART THE SERVER.**

If you do not save, then all of the matches you have created will be deleted.

**⚠️ Also always run /assets test once you are done. This will inform you of anything you are missing.**

### Tanks & Entities

(You must have Operator Status and be in a custom match while running the following commands for them to function as intended)

If you would like to spawn a tank or any other blockfront asset during your custom match do:

    /bf admin tank bf:sherman_tank

The bf:sherman_tank can be replaced with other vehicles including the Flak guns.

If would you like to summon the obunga nextbot do:

    /bf admin nextbot

Warning: The obunga will have no AI and won't be able to chase you

Pausing & Changing map (You must have Operator Status and be in a custom match while running the following commands for them to function as intended)

    /bf admin pause

This will pause the match timer until the command is run again

    /bf admin changemap <mapName>

This will change the map you are currently playing on to whatever map you specify in the command (Make sure to use the mapName of the match under the games category)
Joining

Now that you've made your match and have both groups combined, its time to actually join your custom match!

    /bf join <mapName>

This will put you into the custom match that you have just created

If you would like to force others into your custom match you can do

    /execute as <player/@a> run bf join <mapName>

If you would like to list out all the matches you have created you can do

    /assets list <maps/games>

By changing out the maps and games part of the command you can list the different types of matches you have made under those two groups.

You can also teleport to your matches by doing

    /assets edit games <mapName> tp

This will teleport you to wherever you have set the lobby for that match.

    /assets test

This will test to make sure all your matches are properly created and it will let you know about anything you've missed while creating your matches. If you receive any errors, please run this command and it will inform you of what you are missing.

Map Rotation (On by default) If you would like to have multiple matches and have a voting screen like in game you can do

    /assets edit games <mapName> rotation <true/false>

and it will add it to the rotation pool. Any map with rotation set to false will NOT appear in the voting pool You must do this to every map that you want in the pool

⚠️ **ALL THE OF THE COMMANDS WILL ONLY WORK ON SERVERS NOT SINGLEPLAYER**