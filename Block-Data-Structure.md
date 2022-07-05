![image](https://user-images.githubusercontent.com/69104218/170766239-f22f196a-8c23-4c2f-aa74-5f6bdd4a06c3.png)
  
Blocks are represented by 16-bit integers  
  
Whilst standard blocks are represented by 8-bit integers, when used/placed, they become 16-bit integers anyway  
  
  
The image above shows what each bit does:  
Blocks are split into two bytes, one stores the block ID and the other stores the block data  
  
The key for block data is:  
🟥RED: Is powered by redstone  
🟨YELLOW: Data storage for block (anything you want)  
🟪MAGENTA: Block orientation (only if block isOriented or isFullyOriented is enabled), if the block does not use orientation data, then those bits are also available for data storage  

🟩GREEN: Just a regular bit, not currently used for anything.  
🟦BLUE: The currently used 7-bits for the integer block ID, the green bit could be used in block IDs greater than 127, however, it doesn't represent anything  

Fun Fact: The block ID gap between special and regular blocks is not needed, but allows for additional regular blocks to be added easily

NOTE: The Redstone bit is a legacy thing for compatability with old maps, do not use it for anything, to determine redstone power and related stuff, see the corresponding page in the wiki:
> Every block is stored as 16 bits (`BLOCK_WDATA`), the lower 8 bits are the block number and the higher 8 bits the data, which is specific to each block.
>
> In previous releases, the high bit of the data of every block (independent of the type) determined whether the block was redstone powered, but after the redstone rewrite that is no longer the case. For compatibility with existing maps, this bit is currently ignored for non-redstone blocks.

_Originally posted by @Vogtinator in https://github.com/Vogtinator/crafti/issues/19#issuecomment-1141261263_