BiomeLava has support for ModCalls. If you don't wish to have this mod be required to load your own you can use modcalls to make your own lavastyle. These lavastyles are created the exact same way as ones used by ModLavaStyle and have the same flexibility. There isn't any downsides or upsides to using these modcalls over using a inherited ModLavaStyle.

# ModCalls

BiomeLava currently has 7 modcalls, 3 of which are all variants of adding a new ModLavaStyle. Each of these ModCalls MUST be put into a Load override method otherwise it will load too late and won't be added. The rest of the modcalls are used in getting and setting some variables/info.

### Modcalls available 
Each modcall is an overload of the main "ModLavaStyle" call. These calls are:
* Call("ModLavaStyle", mod, name, texture, blocktexture, slopetexture, waterfalltexture, dustID, goreID, lightColor, active)

* Call("ModLavaStyle", mod, name, texture, blocktexture, slopetexture, waterfalltexture, dustID, goreID, lightColor, active, waterfallGlowmask)

* Call("ModLavaStyle", mod, name, texture, blocktexture, slopetexture, waterfalltexture, dustID, goreID, lightColor, active, waterfallGlowmask, buffID, keepOnFire)

* Call("GetActiveLavaFountainColor")

* Call("SetActiveLavaFountainColor", lavastyleindex)

* Call("SetActiveLavaFountainColor", mod, name)

* Call("GetModLavaStyle", mod, name)

## Parameters

### "ModLavaStyle"
This call MUST be called in the Load hook

``mod (Mod)``: This gets the mod adding the lavastyle, this allows to track which mod added the lavastyle and allows for lavastyles of the same name by different mods without conflicts.

``name (string)``: This gets the name of the lavastyle, this allows to track each lavastyle and what lavastyle adds what. This also allows for more than 1 lavastyle per mod using modcalls (think of this as the class name of the inherited ModLavaStyle as if you were making a Strong Reference ModLavaStyle)

``texture (string)``: This gets the path of the liquid texture for the lavastyle so the lavastyle created knows what texture to use when activated.

``blocktexture (string)``: This gets the path of the block liquid texture for the lavastyle so the lavastyle created knows what block texture to use when activated.

``slopetexture (string)``: This gets the path of the slope liquid texture for the lavastyle so the lavastyle created knows what slope texture to use when activated.

``waterfalltexture (string)``: This gets the path of the waterfall texture for the lavastyle so the lavastyle created knows what waterfall texture to use when activated.

The rest uses a Func (delegate) to create a space similar to any of the override-able hooks given by ModLavaStyle to allow ModCall users to still have the same ability as those using ModLavaStyle.

``dustID (Func<int>)``: 
* This is used so the lava knows what dust to use when something collides with the lavastyle.
* Returns ``int``
* Runs on content initialization

``goreID (Func<int>)``: 
* This is used so the lava knows what gore to use when lava drips from a droplet tile.
* Returns ``int``
* Runs on content initialization

``lightColor (Func<int, int, float, float, float, Vector3>)``: 
* This is used so the lava knows what color to produce when emitting light. The first two ints inside the Func are for the x and y position of liquid and waterfall. The next 3 floats are used for getting the usual r, g and b values to modify into the liquids own color. 
* Returns ``Vector3``, which is the light color. If you want to modify say just r then use the g and b floats given in the vector3.
* Runs every frame when liquids are given light

``active (Func<bool>)``: 
* This is used so the lava knows when to activate.
* Returns ``bool``
* Runs every frame when drawing the liquids

``waterfallGlowmask (Func<bool>)``: 
* This is used so the lava knows whether or not to allow the waterfalls to have a glowmask or not.
* Returns ``bool``
* Runs on content initialization

``buffID (Action<Player, NPC, int>)``: 
* This is used to inflict debuffs onto players and npcs. The Player is used to get the instanced player. The NPC is used to get the instanced npc. The int is used to get the duration of the OnFire debuff. It is recommended that Player and NPC is checked for if it's null first before doing the npc or player code. All code is not ran in multiplayer for NPCs. 
* Runs Every time a player or NPC is given the On Fire! debuff when colliding with lava.
* Is NOT called when the config ``Lava style debuffs`` is disabled

``keepOnFire (Func<bool>)``: 
* This is used so the lava knows whether or not to allow ``On Fire!`` to still be inflicted apon entering the lavastyle.
* Returns ``bool``
* Runs on content initialization
* Is NOT called when the config ``Lava style debuffs`` is disabled

### "GetActiveLavaFountainColor"
This call is used to get the current lava index of the fountain color obtained

Returns:
``lavaStyleIndex (int)``: This is the index of the lavastyle gotten through this mod call

### "SetActiveLavaFountainColor"
This call is used to set the current lava fountain style, there are 2 overloads (ones using just the lava index, and other that uses mod + lava style name)

``lavaStyleIndex (int)``: This is the lava style index used to set the lava fountain style

OR

``mod (Mod)``: This gets the mod of the lavastyle

``name (string)``: This uses the name of the lavastyle that you want to set as the lava fountain style, if the name is incorrect then the call will return false

### "GetModLavaStyle"
This call is used to get the lava style index of any modded lavastyle

``mod (Mod)``: This gets the mod of the lavastyle

``name (string)``: This uses the name of the lavastyle that you want to set as the lava fountain style, if the name is incorrect then this will throw an exception

# Usage/Tutorial/Example walk-through
For those who haven't used or have barely used modcalls before this following section is to help setup and give a guide on how modcalls work and how to set up BiomeLava's modcalls and delegates.

## Setup
For Biomelava's modcalls you need to setup before you can run Mod.Call() so we'll walkthrough what is needed to setup before calling.

Firstly it is _recommended_ that a new ModSystem is created to put your ModLavaStyle in to keep track of what ModLavaStyles your mod has although it isn't explicitly required to be put into a ModSystem, all it **requires** is to be in a class that has a Load() override. 

For the sake of this tutorial we will be putting our own ModLavaStyle in its own ModSystem. We'll name this ModSystem ``ExampleModLavaStyle``

```
using Terraria.ModLoader;
using Terraria;
using System;
using Microsoft.Xna.Framework;

namespace ExampleMod.Content.Biomes
{
	public class ExampleModLavaStyle : ModSystem
	{
	}
}
```

Inside this new class we then have to get the BiomeLava mod. If you plan on adding multiple ModLavaStyles or have a more organised file for finding mods I would recommend putting the following there. For this example we will put the field inside of this class instead of its own dedicated class.

Tmodloader gives us a very simple and easy to use tool to find mods that we don't have to reference in our mod by getting its class name as a string but first we should create a field to store the biomelava mod. We create a new field thats public, static and readonly and its type is ``Mod`` that is also nullable (the ``?`` after the keyword ``Mod``):

``public static readonly Mod? BiomeLavaMod``

We then set this field to the BiomeLava mod by using ``ModLoader.TryGetMod``. This method will output either the ``true`` or ``false`` depending on whether the mod is enabled or not. In TryGetMod's first parameter we should put the string ``"BiomeLava"`` as this is biomelava's internal name that it's identified by in tmodloader. With the second and last parameter we then out a new Mod variable that we set the field with. If the ``ModLoader.TryGetMod`` is false then we equate the field to null to signify that the mod (biomelava) isn't enabled. This should look something like:

``ModLoader.TryGetMod("BiomeLava", out Mod obtainedMod) ? obtainedMod : null``

After creating this new field (for this example called ``BiomeLavaMod``) we then should create a load hook to put the modcalls into. We can do this by using Visual Studio's IDE auto-fill to get our ``Override void Load() { }``. Inside this hook we then should check for if biomelava is loaded or not, this prevents trying to modcall on a null mod and throwing an expectation. We can do this by creating an if statement, check if ``BiomeLavaMod`` is equal to null, and if it is, return. (alternatively we can create an if statement, check if ``BiomeLavaMod`` is NOT null and then run the modcall code inside that if statement).

***

After all of the following we should now have a file that looks like the following:

```
using Terraria.ModLoader;
using Terraria;
using System;
using Microsoft.Xna.Framework;

namespace ExampleMod.Content.Biomes
{
	public class ExampleModLavaStyle : ModSystem
	{
		public static readonly Mod? BiomeLavaMod = ModLoader.TryGetMod("BiomeLava", out Mod obtainedMod) ? obtainedMod : null;

		public override void Load()
		{
			if (BiomeLavaMod == null)
			{
				return;
			}
			//Code here

			//Or
			if (BiomeLavaMod != null)
			{
				//Code here
			}
		}
	}
}
```

Using the now setup ModSystem we can now use this to call biomelava's ModLavaStyle. The following is how to use a modcall:

## Using Mod.Call in practice

Using the setup ModSystem in the previous section or to be put in its own area in your own mod we then have to call the code to create our ModLavaStyle and have it register to the LavaStyleLoader inside the biomelava. 
This section is for users who haven't ever or have rarely made a modcall before.

Mod calls are a way of calling a chunk of code setup by a mod. This wiki won't show how to create your own modcall but you can find examples of how to make your own modcall inside of [ExampleMod](https://github.com/tModLoader/tModLoader/blob/2f6c9a25a3ac178af30f8bd58e1c411b77ab006d/ExampleMod/ExampleMod.ModCalls.cs). Modcalls can have a near infinite number of different parameters to use, to call each chunk of code setup by a mod. If a mod doesn't have a modcall setup, the modcall will throw an exception, this is the same for biomelava. Putting in the wrong amount, or incorrect parameters for the modcall will result in an expectation being thrown. 

Modcalls can be called by using the following code:
```
Mod.Call(/*parameters here*/);
//Mod is also instanced, this is used to get the mod that has the appropriate modcall 
```

Coming back to the topic of BiomeLava, our modcall will follow the same structure calling ``Mod.Call`` both our instanced Mod that got the BiomeLava mod and using the parameters set up by biomelava.

As stated in the start biomelava has 3 modcalls that the user can call apon. These can be found [here](https://github.com/Lion8cake/BiomeLava/wiki/ModCalls#modcalls-available). For the sake of this tutorial we will be using the longest one (last one) that includes both lavafallGlowmasks and the lava buffs with our created Mod instance containing BiomeLava called ``BiomeLavaMod`` from previously. 

We'll create unfilled local variables for almost ever parameter to make sure we are using the correct parameter type. The first parameter will be just the string ``"ModlavaStyle"`` to indicate that we want to create our own ModLavaStyle. It should all look like this:

```
			Mod mod = null; //variables
			string name = null;
			string texture = null;
			string block = null;
			string slope = null;
			string waterfall = null;

			Func<int> dust = null; //Funcs/delegates
			Func<int> gore = null;
			Func<int, int, float, float, float, Vector3> color = null;
			Func<bool> lavaCheck = null;

			Func<bool> lavafallGlow = null; //overload 1 Func

			Func<Player, NPC, int, Action> buff = null; //overload 2 Funcs
			Func<bool> keepFire = null;

			BiomeLavaMod.Call("ModLavaStyle", mod, name, texture, block, slope, waterfall, dust, gore, color, lavaCheck, lavafallGlow, buff, keepFire);
```

As you can see the modcall starts with "ModLavaStyle" and then has the following parameters in that order. KEEP IN MIND, the parameters MUST be in that order otherwise the modcall will be unable to find you creating your ModLavaStyle and will throw an exception. Since each local variable is null this code wont run. Lets fix that...

## Starting Variables

This section will walkthrough the first 6 parameters of the modcall, namely: 
* The mod instance
* ModlavaStyle name
* liquid texture
* block texture
* slope texture
* waterfall texture


Firstly, mod:

The first parameter here is for a ``Mod``, this is for your mod's instanced mod. This can be gotten either by using the keyword ``this`` in your inherited mod class auto generated with your mod's name as the class name or in any other class can be gotten either with the keyword ``Mod``.

For our example it should look like:

``Mod mod = Mod;``


Secondly, name:

The second parameter here is for a ``string``, this is for your liquid's name. This is what the lavastyleloader uses to identify the lavastyle as. This can be set to anything but remember that no two ModLavaStyles can have the same name. Here we'll set it to what we want our ModLavaStyle to be known by which we will use ``"ExampleModLavaStyle"``

For our example it should look like:

``string name = "ExampleModLavaStyle";``


Thirdly, Fourthly, Fifthly and lastly, texture/block/slope/waterfall:

The third, fourth, fifth and sixth parameter here is for another ``string``, this is for the path to your liquid's texture, liquid's block texture, liquid's slope texture and the liquid's waterfall texture. This should include the Modname + the folders between + Asset name.

For our example it should look like (also what the asset should look like):
```
string texture = Mod.Name + "/Content/Biomes/ExampleModLavaStyle";
string block = Mod.Name + "/Content/Biomes/ExampleModLavaStyle_Block";
string slope = Mod.Name + "/Content/Biomes/ExampleModLavaStyle_Slope";
string waterfall = Mod.Name + "/Content/Biomes/ExampleModLavaStyle_Waterfall";
```
![ExampleLavaStyle](https://github.com/Lion8cake/BiomeLava/assets/69915693/904f9251-c8e1-421d-8183-eb25c2cc5d08)
![ExampleLavaStyle_Block](https://github.com/Lion8cake/BiomeLava/assets/69915693/b7237275-89ae-4dd4-aaf6-681647d25c2a)
![ExampleLavaStyle_Slope](https://github.com/Lion8cake/BiomeLava/assets/69915693/e9e6c017-185b-4e13-871b-43c668a4bd71)
![ExampleLavaStyle_Waterfall](https://github.com/Lion8cake/BiomeLava/assets/69915693/b256c271-b112-442a-b15b-ac2ceebe7c5b)

## Funcs and delegates

This section will walkthrough the last few variables that use funcs/delegates, namely: 
* Dust ID
* Gore ID
* Light Color/ModifyLight
* Active
* Glowmask bool
* Buff void
* Onfire bool

Firstly, how do I use ``Func<T>/Func<T, T>``?

Funcs/delegates are a Type that safely contains a method. Each delegate requires a method and for biomelava each parameter should have its own method. The Func determines what parameters the method can have and what the method must return. The last type in the Func is what the method must return and the others are parameters. All code inside each method will be ran when the parameter is called.

Heres an example of a Func/delegate in the context of our ExampleModLavaStyle.

```
Public override void Load() {
    Func<int> dust = GetSplashDust;
}

static int GetSplashDust() {
    return DustID.Confetti;
}
```

Each delegate parameter will use a new method that returns a value.


Firstly, dust:

The seventh parameter here has the type ``Func<int>``. The method created must return ``int`` and has no parameters. This gets the Dust ID for the splash dusts for your lavastyle. Return DustID.Lava if you want the normal lava dust bubbles.

For our example it should look like:
```
Func<int> dust = GetSplashDust; 
//Rest of Load()

static int GetSplashDust() {
    return DustID.Honey;
}
```


Secondly, gore:

The eighth parameter here has the type ``Func<int>``. The method created must return ``int`` and has no parameters. This gets the Gore ID for the lava droplet gore for your lavastyle. Return GoreID.LavaDrip if you want the normal lava gore droplet.

For our example it should look like:
```
Func<int> gore = GetDropletGore; 
//Rest of Load()

static int GetDropletGore() {
    return GoreID.HoneyDrip;
}
```


Thirdly, color:

The nineth parameter here has the type ``Func<int, int, float, float, float, Vector3>``. The method created must return ``Vector3`` and has two int parameters and 3 float parameters (x, y, r, g, b). This gets the Light color for the lavastyle. Return ``new Vector3(r, g, b)`` if you want to keep the classic orange light color. The provided x and y parameters can be used to modify at what position does the lava glow a different color.

For our example it should look like:
```
Func<int, int, float, float, float, Vector3> color = ModifyLight; 
//Rest of Load()

static Vector3 ModifyLight(int x, int y, float r, float g, float b) {
    return new Vector3(1f, 1f, 1f);
}
```


Fourthly, lavaCheck:

The tenth parameter here has the type ``Func<bool>``. The method created must return ``bool`` and has no parameters. This gets the boolean for when the lavastyle should be active. The vanilla LavaStyles use the ``Main.waterStyle`` and ``Main.LocalPlayer.ZoneUnderworldHeight`` to activate each of their lavastyles. We'll do the same for this lavastyle to show that it should register only when ExampleWaterStyle is active and when the player isn't in the underworld.

For our example it should look like:
```
Func<bool> lavaCheck = IsLavaActive; 
//Rest of Load()

static bool IsLavaActive() {
    return !Main.LocalPlayer.ZoneUnderworldHeight && Main.waterStyle == ModContent.GetInstance(ExampleWaterStyle).Slot;
}
```


For the first overload, lavafallGlow:

The eleventh parameter here has the type ``Func<bool>``. The method created must return ``bool`` and has no parameters. This gets the boolean for whether the lavastyle should has its lavafalls have a glowmask or not. Some lavastyles might glow very faintly and the glowmask on the lavafalls can be a bit intense and out of place. This boolean allows for users to disable the glowmask for their style.

For our example it should look like:
```
Func<bool> lavafallGlow = lavafallGlowmask; 
//Rest of Load()

static bool lavafallGlowmask() {
    return true;
}
```


For the second overload, buff:

The twelfth parameter here has the type ``Func<Player, NPC, int, Action>``. The method created must return ``Action`` and has a Player parameter, NPC parameter and a int parameter (player, npc, onfireDuration). This allows to insert our own buff code where the ``On fire!`` buff would usually/is given. Return ``null`` as this is more or less a void like method required to have a return type that isn't a void. It is recommended that the user checks if Player and NPC is null before doing a section of code for each one of them.

For our example it should look like:
```
Func<Player, NPC, int, Action> buff = InflictDebuff; 
//Rest of Load()

static Action InflictDebuff(Player player, NPC npc, int onfireDuration) {
int buffID = BuffID.Ironskin;
if (player != null)
{
	player.AddBuff(buffID, (int)(onfireDuration * 1.5));
}
if (npc != null)
{
	npc.AddBuff(buffID, (int)(onfireDuration * 1.5));
}
    return null;
}
```


Lastly, keepFire:

The thirteenth parameter here has the type ``Func<bool>``. The method created must return ``bool`` and has no parameters. This gets the boolean for whether the lavastyle should keep the On Fire! debuff. Some lavastyles don't mess with buffs or provide another buff alongside ``On Fire!``.
For our example it should look like:
```
Func<bool> keepFire = InflictsOnFire; 
//Rest of Load()

static bool InflictsOnFire() {
    return false;
}
```

All of these delegates allow code to be ran like as if we were overriding a hook and each delegate will be ran at the same point in time as each of the ModLavaStyle override hooks explained in the [Strong Reference](https://github.com/Lion8cake/BiomeLava/wiki/Strong-Reference) section. 

That is all you need to know when making your own ModLavaStyle, the example below shows a full example of what all of this combined looks like.
# Example
```
using Terraria.ModLoader;
using Terraria;
using System;
using Microsoft.Xna.Framework;
using Terraria.ID;

namespace ExampleMod.Content.Biomes
{
	public class ExampleModLavaStyle : ModSystem
	{
		public static readonly Mod? BiomeLavaMod = ModLoader.TryGetMod("BiomeLava", out Mod obtainedMod) ? obtainedMod : null;

		public override void Load()
		{
			if (BiomeLavaMod == null)
			{
				return;
			}

			Mod mod = Mod; //variables
			string name = "ExampleModLavaStyle";
			string texture = Mod.Name + "/Content/Biomes/ExampleModLavaStyle";
			string block = Mod.Name + "/Content/Biomes/ExampleModLavaStyle_Block";
			string slope = Mod.Name + "/Content/Biomes/ExampleModLavaStyle_Slope";
			string waterfall = Mod.Name + "/Content/Biomes/ExampleModLavaStyle_Waterfall";

			Func<int> dust = GetSplashDust; //Funcs/delegates
			Func<int> gore = GetDropletGore;
			Func<int, int, float, float, float, Vector3> color = ModifyLight;
			Func<bool> lavaCheck = IsLavaActive;

			Func<bool> lavafallGlow = lavafallGlowmask; //overload 1 Func

			Func<Player, NPC, int, Action> buff = InflictDebuff; //overload 2 Funcs
			Func<bool> keepFire = InflictsOnFire;

			BiomeLavaMod.Call("ModLavaStyle", mod, name, texture, block, slope, waterfall, dust, gore, color, lavaCheck, lavafallGlow, buff, keepFire);
		}

		static int GetSplashDust()
		{
			return DustID.Honey;
		}

		static int GetDropletGore()
		{
			return GoreID.HoneyDrip;
		}

		static Vector3 ModifyLight(int x, int y, float r, float g, float b)
		{
			return new Vector3(1f, 1f, 1f);
		}

		static bool IsLavaActive()
		{
			return !Main.LocalPlayer.ZoneUnderworldHeight && Main.waterStyle == ModContent.GetInstance<ExampleWaterStyle>().Slot;
		}

		static bool lavafallGlowmask()
		{
			return true;
		}

		static Action InflictDebuff(Player player, NPC npc, int onfireDuration)
		{
			int buffID = BuffID.Ironskin;
			if (player != null)
			{
				player.AddBuff(buffID, (int)(onfireDuration * 1.5));
			}
			if (npc != null)
			{
				npc.AddBuff(buffID, (int)(onfireDuration * 1.5));
			}
			return null;
		}

		static bool InflictsOnFire()
		{
			return false;
		}
	}
}
```

# Lava Fountain Example
Lava fountains now have mod call support as of the 1.1.2 update which allows modders to add them without having to hard reference biome lava

They are much larger to implement while simple in mod call (a singular line to modify the lava style provided by the fountain) in which below will link to an in use example of a lava fountain being added by a mod via mod call support

Item Code:
https://github.com/Lion8cake/ConfectionREBAKED/blob/main/ModSupport/BiomeLava/Items/ConfectionLavaFountain.cs

Item Texture:
https://github.com/Lion8cake/ConfectionREBAKED/blob/main/ModSupport/BiomeLava/Items/ConfectionLavaFountain.png

Tile Code:
https://github.com/Lion8cake/ConfectionREBAKED/blob/main/ModSupport/BiomeLava/Tiles/ConfectionLavaFountain.cs

Tile Texture:
https://github.com/Lion8cake/ConfectionREBAKED/blob/main/ModSupport/BiomeLava/Tiles/ConfectionLavaFountain.png

Tile Highlight Texture: 
https://github.com/Lion8cake/ConfectionREBAKED/blob/main/ModSupport/BiomeLava/Tiles/ConfectionLavaFountain_Highlight.png

NPC Shop Code:
https://github.com/Lion8cake/ConfectionREBAKED/blob/main/ModSupport/BiomeLava/NPCs/BiomeLavaShopEditor.cs