This tutorial assumes that you have read all the other standard block wiki sections, if you haven't, please do so now as it contains information which is extremely important in understanding this tutorial:  
  
[Regular Blocks](Regular-Blocks), which are broken-down into 4 main sections:
1. Their [definition](Block-Definitions)
2. Their [textures](Block-Textures)
3. Their [renderer](Block-Renderers)
4. And lastly, their [name](Block-Name)
<br>
In this tutorial, we will be creating a standard block called a `Front Furnace` which is a standard block called a `Front Furnace` and with all the textures being the front of a furnace (that is active/lit, as the standard furnace texture is in use).

## Defining the block
So, first, we need to define the block in the [`terrain.h`](../blob/main/terrain.h#L13) file:
~~~cpp
constexpr BLOCK BLOCK_GOLD = 27;
constexpr BLOCK BLOCK_DIAMOND = 28;
constexpr BLOCK BLOCK_NETHERRACK = 29;
constexpr BLOCK BLOCK_CACTUS = 30;
constexpr BLOCK BLOCK_FRONT_FURNACE = 31; // New block to set the front of the furnace

// Regular blocks end here
constexpr BLOCK BLOCK_NORMAL_LAST = BLOCK_FRONT_FURNACE; // Make sure to update the last block
~~~

as you can see above, we have added the two following lines:
~~~cpp
constexpr BLOCK BLOCK_FRONT_FURNACE = 31; // New block to set the front of the furnace

// Regular blocks end here
constexpr BLOCK BLOCK_NORMAL_LAST = BLOCK_FRONT_FURNACE; // Make sure to update the last block
~~~
to give our block a definition and ID of `31`, and also updating `BLOCK_NORMAL_LAST` to `BLOCK_FRONT_FURNACE`.

## Giving the block a texture
In order to give our block a texture, we simply need to update the [`terrain.cpp`](../blob/main/terrain.cpp#L61) file as so:
~~~cpp
//Maps location in texture atlas to block ID
static const BLOCK_TEXTURE texture_atlas[][16] =
{
    { TOP(BLOCK_GRASS), ALL(BLOCK_STONE), ALL(BLOCK_DIRT), SID(BLOCK_GRASS), ALL(BLOCK_PLANKS_NORMAL), NON, NON, ALL(BLOCK_WALL), ALL(BLOCK_TNT), TOP(BLOCK_TNT), BOT(BLOCK_TNT), NON, NON, NON, NON, NON },
    { ALL(BLOCK_COBBLESTONE), ALL(BLOCK_BEDROCK), ALL(BLOCK_SAND), NON, SID(BLOCK_WOOD), TAB(BLOCK_WOOD), ALL(BLOCK_IRON), ALL(BLOCK_GOLD), ALL(BLOCK_DIAMOND), NON, NON, NON, NON, NON, NON, NON },
    { ALL(BLOCK_GOLD_ORE), ALL(BLOCK_IRON_ORE), ALL(BLOCK_COAL_ORE), FRO(BLOCK_BOOKSHELF), NON, NON, NON, NON, NON, NON, NON, TAB(BLOCK_CRAFTING_TABLE), FRO(BLOCK_FURNACE), SWF(BLOCK_FURNACE), NON, NON },
    { ALL(BLOCK_SPONGE), ALL(BLOCK_GLASS), ALL(BLOCK_DIAMOND_ORE), ALL(BLOCK_REDSTONE_ORE), NON, ALL(BLOCK_LEAVES), NON, NON, NON, NON, NON, SID(BLOCK_CRAFTING_TABLE), FRO(BLOCK_CRAFTING_TABLE), ALL(BLOCK_FRONT_FURNACE), TOP(BLOCK_FURNACE), NON }, // Here you can see where we put our FRONT_FURNACE texture
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, TAB(BLOCK_PUMPKIN), ALL(BLOCK_NETHERRACK), NON, ALL(BLOCK_GLOWSTONE), NON, NON, NON, NON, NON, NON},
    { NON, NON, NON, NON, NON, NON, SWF(BLOCK_PUMPKIN), FRO(BLOCK_PUMPKIN), NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, ALL(BLOCK_PLANKS_DARK), AWF(BLOCK_BOOKSHELF), NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, ALL(BLOCK_PLANKS_BRIGHT), NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON }
};
~~~

You can see that the 4th row has our FRONT_FURNACE texture which we have now set to the texture for all the sides:
~~~cpp
    { ALL(BLOCK_SPONGE), ALL(BLOCK_GLASS), ALL(BLOCK_DIAMOND_ORE), ALL(BLOCK_REDSTONE_ORE), NON, ALL(BLOCK_LEAVES), NON, NON, NON, NON, NON, SID(BLOCK_CRAFTING_TABLE), FRO(BLOCK_CRAFTING_TABLE), ALL(BLOCK_FRONT_FURNACE), TOP(BLOCK_FURNACE), NON }, // Here you can see where we put our FRONT_FURNACE texture
    { NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
~~~

## Giving the block a renderer
Now comes one of the last steps, giving the block a renderer, in order to do this, we need to edit the [`blockrenderer.cpp`](../blob/main/blockrenderer.cpp#L363) as so:
~~~cpp
map[BLOCK_AIR] = null_renderer;
map[BLOCK_BOOKSHELF] = oriented_renderer;
map[BLOCK_CAKE] = std::make_shared<CakeRenderer>();
map[BLOCK_CRAFTING_TABLE] = oriented_renderer;
map[BLOCK_DIRT] = color_renderer;
map[BLOCK_DOOR] = std::make_shared<DoorRenderer>();
map[BLOCK_FURNACE] = oriented_renderer;
map[BLOCK_GLASS] = opacity_renderer;
map[BLOCK_GRASS] = color_renderer;
map[BLOCK_LEAVES] = std::make_shared<LeavesRenderer>();
map[BLOCK_TNT] = std::make_shared<TNTRenderer>();
map[BLOCK_PLANKS_NORMAL] = color_renderer;
map[BLOCK_PUMPKIN] = oriented_renderer;
map[BLOCK_REDSTONE_LAMP] = std::make_shared<LampRenderer>();
map[BLOCK_REDSTONE_SWITCH] = std::make_shared<SwitchRenderer>();
map[BLOCK_REDSTONE_WIRE] = std::make_shared<WireRenderer>();
map[BLOCK_REDSTONE_TORCH] = std::make_shared<RedstoneTorchRenderer>();
map[BLOCK_PRESSURE_PLATE] = std::make_shared<PressurePlateRenderer>();
map[BLOCK_SAND] = color_renderer;
map[BLOCK_STONE] = color_renderer;
map[BLOCK_TORCH] = std::make_shared<TorchRenderer>();
map[BLOCK_WATER] = std::make_shared<FluidRenderer>(13, 12, "Water");
map[BLOCK_LAVA] = std::make_shared<FluidRenderer>(13, 14, "Lava");
map[BLOCK_WHEAT] = std::make_shared<WheatRenderer>();
map[BLOCK_WOOD] = color_renderer;
map[BLOCK_WOOL] = std::make_shared<WoolRenderer>();
map[BLOCK_SLAB] = std::make_shared<SlabRenderer>();
map[BLOCK_CACTUS] = std::make_shared<CactusRenderer>();
map[BLOCK_CARPET] = std::make_shared<CarpetRenderer>();
map[BLOCK_FRONT_FURNACE] = color_renderer;
~~~

So essentially, we've added the following line under the `BLOCK_CARPET`'s renderer definition:
~~~cpp
map[BLOCK_FRONT_FURNACE] = color_renderer;
~~~
This makes the `BLOCK_FRONT_FURNACE` to use the `color_renderer`, which is the default for most blocks.

## Giving the block a name
To give our block a name, we just need to change the [`terrain.cpp`](../blob/main/terrain.cpp#L8) as such:
~~~cpp
const char *block_names[BLOCK_NORMAL_LAST + 1] =
{
    "Air",
    "Stone",
    "Dirt",
    "Sand",
    "Wood",
    "Leaves",
    "Normal Planks",
    "Wall",
    "Coal Ore",
    "Gold Ore",
    "Iron Ore",
    "Diamond Ore",
    "Redstone Ore",
    "TNT",
    "Sponge",
    "Dark Planks",
    "Bright Planks",
    "Furnace",
    "Crafting Table",
    "Bookshelf",
    "Grass",
    "Pumpkin",
    "Bedrock",
    "Glass",
    "Cobblestone",
    "Glowstone",
    "Iron block",
    "Gold block",
    "Diamond block",
    "Netherrack",
    "Front Furnace" // Add our new block from the tutorial
};
~~~

As our new "front furnace" is the last block, we simply need to have to add its name to the end of the list as we did:

~~~cpp
    "Gold block",
    "Diamond block",
    "Netherrack",
    "Front Furnace" // Add our new block from the tutorial
};
~~~

## Adding the block to the inventory
The last step is to add the block to the inventory, in order to do this, we will edit the [`blocklisttask.cpp`](../blob/main/blocklisttask.cpp#L16) as so:
~~~cpp
    getBLOCKWDATA(BLOCK_CARPET, 8),
    getBLOCKWDATA(BLOCK_CARPET, 9),
    getBLOCKWDATA(BLOCK_CARPET, 10),
    getBLOCKWDATA(BLOCK_CARPET, 11),
    getBLOCKWDATA(BLOCK_CARPET, 12),
    getBLOCKWDATA(BLOCK_CARPET, 13),
    getBLOCKWDATA(BLOCK_CARPET, 14),
    getBLOCKWDATA(BLOCK_CARPET, 15),

    BLOCK_FRONT_FURNACE // Add our new block
};
~~~
This essentially adds our new block to the array containing the items in the inventory which is shown to the user

## Building Crafti
So, now we have completed the block, all we have to do is build Crafti:
~~~bash
make all
~~~

And now, we simply need to copy the crafti.tns file which can be located in the `release` folder