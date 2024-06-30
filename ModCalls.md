BiomeLava has support for ModCalls. If you don't wish to have this mod be required to load your own you can use modcalls to make your own lavastyle. These lavastyles are created the exact same way as ones used by ModLavaStyle and have the same flexibility. There isn't any downsides or upsides to using these modcalls over using a inherited ModLavaStyle.

BiomeLava currently has 3 modcalls which are all variants of adding a new ModLavaStyle. Each modcall is an overload of the main "ModLavaStyle" call. These calls are:
* Call("ModLavaStyle", mod, name, texture, blocktexture, slopetexture, waterfalltexture, dustID, goreID, lightColor, active)

* Call("ModLavaStyle", mod, name, texture, blocktexture, slopetexture, waterfalltexture, dustID, goreID, lightColor, active, waterfallGlowmask)

* Call("ModLavaStyle", mod, name, texture, blocktexture, slopetexture, waterfalltexture, dustID, goreID, lightColor, active, waterfallGlowmask, buffID, keepOnFire)

Here are each of the parameters and what they require:

``mod (Mod)``: This gets the mod adding the lavastyle, this allows to track which mod added the lavastyle and allows for lavastyles to be named the same but owned by different mods allow for less conficts.

``name (string)``: This gets the name of the lavastyle, this allows to track each lavastyle and what lavastyle adds what. This also allows for more than 1 lavastyle per mod using modcalls (think of this as the class name of the inherited ModLavaStyle as if you were making a Strong Reference ModLavaStyle)

``texture (string)``: This gets the path of the liquid texture for the lavastyle so the lavastyle created knows what texture to use when activated.

``blocktexture (string)``: This gets the path of the block liquid texture for the lavastyle so the lavastyle created knows what block texture to use when activated.

``slopetexture (string)``: This gets the path of the slope liquid texture for the lavastyle so the lavastyle created knows what slope texture to use when activated.

``waterfalltexture (string)``: This gets the path of the waterfall texture for the lavastyle so the lavastyle created knows what waterfall texture to use when activated.

``dustID (Func<int>)``: This uses a Func (delegate) to create a space similar to the GetSplashDust from ModLavaStyle. This is used so the lava knows what dust to use when something collides with the lavastyle.

``goreID (Func<int>)``: This uses a Func (delegate) to create a space similar to the GetDropletGore from ModLavaStyle. This is used so the lava knows what gore to use when lava drips from a droplet tile.

``lightColor (Func<int, int, float, float, float, Vector3>)``: This uses a Func (delegate) to create a space similar to the ModifyLight from ModLavaStyle. This is used so the lava knows what dust to use when something collides with the lavastyle. The first two ints inside the Func are for the x and y position of liquid and waterfall emitting the light. The next 3 floats are used for getting the usual r, g and b values to modify into the liquids own color. The delegate returns Vector3 which is the light color, if you want to modify say just r then use the g and b floats given in the vector3.

``active (Func<bool>)``: This uses a Func (delegate) to create a space similar to the IsLavaActive from ModLavaStyle. This is used so the lava knows when to activate.

``waterfallGlowmask (Func<bool>)``: This uses a Func (delegate) to create a space similar to the LavafallGlowmask from ModLavaStyle. This is used so the lava knows whether or not to allow the waterfalls to have a glowmask or not.

``buffID (Func<Player, NPC, int, Action)``: This uses a Func (delegate) to create a space similar to the InflictDebuff from ModLavaStyle. This is used to inflict debuffs onto players and npcs. The first Player is used to get the instanced player. The second NPC is used to get the instanced npc. The third int is used to get the duration of the OnFire debuff. It is recommended that Player and NPC is checked for if its null first before doing the npc or player code. All code is not ran in multiplayer for NPCs. return null when making the delegate as Action is there as a sort of void for the player to do what they want for the buffs. 

``keepOnFire (Func<bool>)``: This uses a Func (delegate) to create a space similar to the InflictsOnFire from ModLavaStyle. This is used so the lava knows whether or not to allow OnFire to still be inflicted apon entering the lavastyle.