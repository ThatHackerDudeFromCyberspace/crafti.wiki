All block textures are defined by [`terrain.png`](../blob/master/textures/terrain.png) which essentially is an atlas for all the textures which Crafti uses to render its blocks and is compatible with all Minecraft texture atlases 1.3+

The actual texture definitions, however, are a little more complicated.
Block texture mappings are defined in [`terrain.cpp`](../blob/master/terrain.cpp#L62)

~~~cpp
//Maps location in texture atlas to block ID
static const BLOCK_TEXTURE texture_atlas[][16] =
{
    { TOP(BLOCK_GRASS), ALL(BLOCK_STONE), ALL(BLOCK_DIRT), SID(BLOCK_GRASS), ALL(BLOCK_PLANKS_NORMAL), NON, NON, ALL(BLOCK_WALL), ALL(BLOCK_TNT), TOP(BLOCK_TNT), BOT(BLOCK_TNT), NON, NON, NON, NON, NON },
    { NON, ALL(BLOCK_BEDROCK), ALL(BLOCK_SAND), ALL(BLOCK_COBBLESTONE), SID(BLOCK_WOOD), TAB(BLOCK_WOOD), ALL(BLOCK_IRON), ALL(BLOCK_GOLD), ALL(BLOCK_DIAMOND), NON, NON, NON, NON, NON, NON, NON },
    { ALL(BLOCK_GOLD_ORE), ALL(BLOCK_IRON_ORE), ALL(BLOCK_COAL_ORE), FRO(BLOCK_BOOKSHELF), NON, NON, NON, NON, NON, NON, NON, TAB(BLOCK_CRAFTING_TABLE), FRO(BLOCK_FURNACE), SWF(BLOCK_FURNACE), NON, NON },
    { ALL(BLOCK_SPONGE), ALL(BLOCK_GLASS), ALL(BLOCK_DIAMOND_ORE), ALL(BLOCK_REDSTONE_ORE), NON, ALL(BLOCK_LEAVES), NON, NON, NON, NON, NON, SID(BLOCK_CRAFTING_TABLE), FRO(BLOCK_CRAFTING_TABLE), NON, TOP(BLOCK_FURNACE), NON },
    { NON, NON, NON, NON, NON, TOP(BLOCK_CACTUS), SID(BLOCK_CACTUS), BOT(BLOCK_CACTUS), NON, NON, NON, NON, NON, NON, NON, NON },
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

The array represents the texture atlas, with blocks in their corresponding locations, you can see how the array has the same size as the texture atlas, for example: Grass is 0,0 in the [terrain.png](../blob/master/textures/terrain.png), therefore, it is in the top-left-hand corner in the array

Now, blocks aren't all single-sided, and many of them have multiple faces with different textures, which is also customizable in Crafti, there are 11 functions that let you do this:
~~~cpp
#define ALL(block) {block, BLOCK_TOP_BIT | BLOCK_BOTTOM_BIT | BLOCK_LEFT_BIT | BLOCK_RIGHT_BIT | BLOCK_FRONT_BIT | BLOCK_BACK_BIT}
#define TOP(block) {block, BLOCK_TOP_BIT}
#define BOT(block) {block, BLOCK_BOTTOM_BIT}
#define LEF(block) {block, BLOCK_LEFT_BIT}
#define RIG(block) {block, BLOCK_RIGHT_BIT}
#define FRO(block) {block, BLOCK_FRONT_BIT}
#define BAC(block) {block, BLOCK_BACK_BIT}
#define TAB(block) {block, BLOCK_TOP_BIT | BLOCK_BOTTOM_BIT}
#define SID(block) {block, BLOCK_FRONT_BIT | BLOCK_BACK_BIT | BLOCK_LEFT_BIT | BLOCK_RIGHT_BIT}
#define SWF(block) {block, BLOCK_BACK_BIT | BLOCK_LEFT_BIT | BLOCK_RIGHT_BIT}
#define AWF(block) {block, BLOCK_TOP_BIT | BLOCK_BOTTOM_BIT | BLOCK_LEFT_BIT | BLOCK_RIGHT_BIT | BLOCK_BACK_BIT}
~~~

They each correspond to the sides shown by this table:
| Function   | Meaning                 | TOP                | BOTOM              | LEFT SIDE          | RIGHT SIDE         | FRONT SIDE         | BACK SIDE          |
|------------|-------------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|
| ALL(block) | ALL Sides               | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| TOP(block) | Top Side                | :heavy_check_mark: |                    |                    |                    |                    |                    |
| BOT(block) | Bottom Side             |                    | :heavy_check_mark: |                    |                    |                    |                    |
| LEF(block) | Left Side               |                    |                    | :heavy_check_mark: |                    |                    |                    |
| RIG(block) | Right Side              |                    |                    |                    | :heavy_check_mark: |                    |                    |
| FRO(block) | Front Side              |                    |                    |                    |                    | :heavy_check_mark: |                    |
| BAC(block) | Back Side               |                    |                    |                    |                    |                    | :heavy_check_mark: |
| TAB(block) | Top And Bottom Sides    | :heavy_check_mark: | :heavy_check_mark: |                    |                    |                    |                    |
| SID(block) | Sides Only              |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| SWF(block) | Sides Without Front     |                    |                    | :heavy_check_mark: | :heavy_check_mark: |                    | :heavy_check_mark: |
| AWF(block) | All Sides Without Front | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |                    | :heavy_check_mark: |

Note: The argument for the function is the Block's name defined in [`terrain.h`](../blob/master/terrain.h#L13)
For example, the grass texture at [0][0] is only for the top, so we write:
~~~cpp
TOP(BLOCK_GRASS)
~~~

And the sides are at [0][3] (x-y coordinates on [`terrain.png`](../blob/master/textures/terrain.png)), so the array looks like:
~~~cpp
{ TOP(BLOCK_GRASS), NON, NON, SID(BLOCK_GRASS), NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON, NON },
~~~

**Important Note: All empty spaces must contain `NON`**