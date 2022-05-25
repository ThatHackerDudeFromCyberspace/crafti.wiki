Each block requires a renderer to be set for it, these have to be written on a case-by-case basis for special blocks, however, a number of renderers already exist for regular blocks.

Renderers are selected in [`blockrenderer.cpp`](../blob/master/blockrenderer.cpp#L282)

The format is essentially:
map[YOUR_BLOCK_NAME] = renderer;

All regular block renderers are:
| Renderer Name                     |                                                      Description                                                     |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------|
| null_renderer                     | Not actually used for blocks, basically makes the block nonexistend (like air, it is literally the renderer for air) |
| oriented_renderer                 | The renderer for blocks which need to be oriented with the front towards the player                                  |
| color_renderer                    | The standard renderer for blocks                                                                                     |
| std::make_shared<GlassRenderer>() | A renderer which supports transparency, used with Glass                                                              |

Additionally, YOUR_BLOCK_NAME is the same object that was created with the block's ID