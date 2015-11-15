Welcome to the text-maze wiki!          
text maze uses various bash scripts to allow the player to solve mazes.         
lookup.sh -used in wall detection logic         
T-IMG.sh -used to display COMPOSITE.TIMG witch is auto-generated from maze data and player and end positions at      start and each time a movement instruction is entered.
play-text-maze.sh -runs the game in the terminal designated in          
`term.config.txt`         
mazesearch.sh is located in the          
`MAZE`          
directory and searches for the main maze files (.MAZE)          
          
each maze is made up of 2 files: where sample is the maze filename          
sample.MAZE -contains all necessary info about the maze.          
sample.MOD.txt -maze data file.          
          
sample.MAZE looks like this:           
`sample maze`      
`sample.MOD.txt`     
`9`     
`9`     
`1`     
`2`     
`9`     
`2`     
explanation:     
name     
.MOD.txt file     
sizey -maze size Y (lines)     
sizex -maze size X (columns)     
starty -player start Y (lines)     
startx -player start X (columns)     
endy -player end goal Y (lines)     
endx -player end goal X (columns)     
     
where Y1 X1 is the number at line 1 column 1     
     
sample.MOD.txt looks like this:     
`101111111`       
`100010011`     
`101110101`     
`101000101`     
`100010001`     
`101110111`     
`101111111`     
`101111111`     
`101111111`     
1=wall     
0=path     
please ensure starting and ending positions are on paths.     
     
note that larger mazes take longer to composite and draw.     
2 mazes are included:     
sample.MAZE -original test maze used during development     
similar.MAZE -maze identical to the one shown in text-maze's icon     
