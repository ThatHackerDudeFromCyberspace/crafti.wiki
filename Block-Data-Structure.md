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
  
NOTE: The block ID gap between special and regular blocks is not needed, but allows for additional regular blocks