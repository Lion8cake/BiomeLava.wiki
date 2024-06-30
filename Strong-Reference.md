Biome Lava has support for strong referencing the mod. If you wish to force users to require to download the biomelava mod alongside your own you can use biomelava as a library mod.

BiomeLava has its own unique ``ModType`` called: 
```ModLavaStyle```
which can be inherited and be used like any other ``ModType``
``ModLavaStyle`` contains the following overrides:

``Name``: Name of the instance lava (automatically generated based on class name)

``Texture``: The texture of the lava, this is the water texture of the lavastyle (automatically generated based on class name & namespace path)

``BlockTexture``: The texture of both the half slab, blocked up and retro lighting lava of this lavastyle (automatically generated based on class name & namespace path)

``SlopeTexture``: The texture of the slopes of the lavastyle (automatically generated based on class name & namespace path)

``WaterfallTexture``: The texture of the lavafall drawn by the lavastyle (automatically generated based on class name & namespace path)

``SetStaticDefaults()``: The method that runs when initializing the lava. Not necessarily used much for ModLavaStyle

``GetSplashDust()``: The method that gets the Dust ID of what is used when anything collides with the lavastyle, returns int.

``GetDropletGore()``: The method that gets the Gore ID of what is used when a lava droplet falls from the ceiling, returns int.

``ModifyLight(int, int, ref float, ref float, ref float)``: This method allows to manipulate the light given off by the lavastyle. The first two integer parameters are used for the coordinates of the liquid (x and y). The last 3 ref float parameters are for the values R, G, & B. These are used to change the light coloring of the lava. This also modifies the light color given off by Lavafalls.
Note!: ModifyLight's r, g and b values are given the same pulsing effect normal lava uses so its unnecessary to add your own pulsing effect to the R, G and B values. If the R, G and B values are all set to 0f, then the pulsing will be disabled to allow for non-glowing lavastyles.

``IsLavaActive()``: This method allows to give the lavastyle a boolean check for when the lava should be active. returns bool.

``LavafallGlowmask()``: The method that gets the boolean of whether the lavafalls produced by the lavastyle should have a glowmaks or not. Normally lavafalls have a glowmask but its almost impossible to tell due to them emitting so much light. This allows lavastyles that produce not the most light to completely disable the glowmask from lavafalls. returns bool;

``InflictDebuff(Player, NPC, int)``: This method allows the manipulation of what buffs are inflicted apon an entity when they enter lava while this lavastyle is active. This method will only run if the player/server has the ``Lava style debuffs`` enabled in the BiomeLava config. This code will not run on servers for NPCs. It is recommended that the user checks for either Player or NPC is null before doing a player and npc section of the buffcode. The Player parameter is the instanced player getting the debuff/buff. The NPC parameter is the instanced npc getting the debuff/buff. The int parameter gets the OnFire! debuff duration, this can be used to replace On Fire! entirely with another debuff with the help of ``InflictsOnFire`` method.

``InflictsOnFire()``: The method that gets the boolean of whether the lavastyle should inflict the On Fire debuff. This is seperate from ``InflictDebuff`` as users may wish to inflict a new debuff while keeping On Fire! similar to how Crimson or Jungle lavastyles work. returns int;

Examples:
idk 🤷 