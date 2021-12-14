# Summary

This page describes various assets that can be found in all three games. Descriptions could also contain notes about missing asset data, format or their purpose. 

Most of assets from Amiga ABSE and ABHC are compressed using "The Imploder" type of compression. More on that at:
https://www.exotica.org.uk/wiki/Imploder_file_formats

ABTA assets are contained (and mostly compressed) in one EPF archive file. 
After decompressing, most of the file formats are easy to guess.

# Details

## Alien Breed (Special Edition 92) 

*TODO*

## Alien Breed II: Horror continues

### Maps
There are total of 17 maps available in this game:
* MMA3
* MMA2
* MMA1
* LEMA
* LDMA
* LCMA
* LBMA
* LAMA
* L9MA
* L8MA
* L7MA
* L6MA
* L5MA
* L4MA
* L3MA
* L2MA
* L1MA

Map files consists from blocks of data. Data block begins with four letter word, followign with unsigned integer length (4 bytes).

### Music
There seam to be only one music asset here:
* MUSC

Header of this music format start with "P41A". It's The Player 4.1a. Reference:
https://www.exotica.org.uk/wiki/The_Player_4.x

### Images

There are couple of assets which are stricly used as pictues in the game:
* IPIC - Intro picure that shows up when game starts
* HPIC - Highscore background picture
* CHAR - Character selection picture
* LALP - Level A intro picture. **Note: problem with palette interpretation.**
* L6LP - Level 6 intro picture. **Note: problem with palette interpretation.**
* L2LP - Level 2 intro picture. **Note: problem with palette interpretation.**
* L1LP - Level 1 intro picture. **Note: problem with palette interpretation.**
* MPIC - Main menu picture. **Note: lacks palette data, probably can be found somewhere in executable.**
* ETXT - End text picture.  **Note: lacks palette data, probably can be found in executable.**
* ENDP - End animation background picture.
* ENDA - End animation frames. **Note: lacks palette data, probably uses palette from ENDP picture, also missing positions, sizes and timings of frames.**
* CHAD - Character info screens. **Note: lacks palette data, probably somewhere in executable.**

### Sounds

There are two sound file assets for this game:
* L1CS
* L1SP

Problem with those assets is that those are mashups of sounds. There is no data present about beginning and end of each sound as well as sound tempo. Again probably this data is hard-coded somewhere is game executable.

### Sprite sets

Sprite assets for this game are actually sprite galery images. Here are the file names of sprite images:
* HSP2 
* HSP3 
* HSP4 
* LEBO
* LDBO
* LCBO
* LBBO
* LABO
* L9BO
* L8BO
* L7BO
* L6BO
* L5BO
* L4BO
* L3BO
* L2BO
* L1BO

So there is a problem here. In order to have sprite from image, there must be additional information provided as position and size for each sprite. Those are probably stored in game executable. Also there is no palette data attached to any sprite gallery, palette is probably being read from MAP file when game loads: 

## Alien Breed: Tower Assault (PC)

### Maps

There are whopping 55 maps available in this game. In EPF archive, each map is titled MAP.x where x is map number. Map numbers are used inside of map files for pointing the destination map when player will approach to one of map exits.

Here is the list of map files:
* MAP.01 - CRASH LANDING SITE
* MAP.02 - CIVILIAN ZONE 1
* MAP.03 - CIVILIAN ZONE 2
* MAP.04 - CIVILIAN ZONE 3
* MAP.05 - CIVILIAN ZONE 4
* MAP.06 - OUTDOOR SECTOR 2
* MAP.07 - STORES LEVEL 1
* MAP.08 - STORES LEVEL 2
* MAP.09 - STORES SECTOR 3
* MAP.10 - STORES SECTOR 4
* MAP.11 - OUTDOOR SECTOR 3
* MAP.12 - MILITARY SECTOR 1
* MAP.13 - MILITARY SECTOR 2
* MAP.14 - MILITARY SECTOR 3
* MAP.15 - MILITARY SECTOR 4
* MAP.16 - SECURITY ZONE 1
* MAP.17 - SECURITY ZONE 2
* MAP.18 - SECURITY ZONE 3
* MAP.19 - SECURITY ZONE 4
* MAP.20 - COLONY GROUND SECTOR 3
* MAP.21 - SCIENCE SECTOR 1
* MAP.22 - SCIENCE SECTOR 2
* MAP.23 - SCIENCE SECTOR 3
* MAP.24 - SCIENCE SECTOR 4
* MAP.25 - COLONY GROUND SECTOR 4
* MAP.26 - ENGINEERING SECTOR 1
* MAP.27 - ENGINEERING SECTOR 2
* MAP.28 - ENGINEERING SECTOR 3
* MAP.29 - ENGINEERING SECTOR 4
* MAP.30 - CORRIDOR ZONE 1
* MAP.31 - CORRIDOR 2
* MAP.32 - CORRIDOR 3
* MAP.33 - CORRIDOR 4
* MAP.34 - CORRIDOR 5
* MAP.35 - CORRIDOR ZONE 6
* MAP.36 - CORRIDOR ZONE 7
* MAP.37 - CORRIDOR ZONE 8
* MAP.38 - CORRIDOR ZONE 9
* MAP.39 - CORRIDOR ZONE 10
* MAP.40 - CORRIDOR ZONE 11
* MAP.41 - CORRIDOR ZONE 12
* MAP.42 - CORRIDOR ZONE 13
* MAP.43 - CORRIDOR ZONE 14
* MAP.44 - CORRIDOR 15
* MAP.45 - CORRIDOR 16
* MAP.46 - CORRIDOR 17
* MAP.47 - MAIN TOWER LEVEL 1
* MAP.48 - MAIN TOWER LEVEL 2
* MAP.49 - MAIN TOWER LEVEL 3
* MAP.50 - MAIN TOWER LEVEL 4
* MAP.51 - MAIN TOWER LEVEL 5
* MAP.52 - TOWER LEVEL 6
* MAP.53 - TOWER LEVEL 7
* MAP.54 - Mission One (Secret/Unfinished Level)
* MAP.55 - OUTER COLONY SECTOR 5

### Images

All images are stored in IFF format.
Here is the list of image files:
* EPSLOGO1.LBM - East Point Software logo 1 image
* EPSLOGO2.LBM - East Point Software logo 2 image
* OUTRO.LBM - Outro image
* T17LOGO.LBM - Team 17 logo image
* COMPUTER.LBM - Intex network computer screen image
* IPC.LBM - IPC message screen image
* SMARTPIC.LBM - Smart card message screen image
* TITLEBAC.LBM - Title screen background image

### Sounds

### Music

The game offers only one music track (But it's awsome!).
* *TITLE.AMF* - It can be listened at title/menu screen. Its format is *Dual Module Player DSMI*. Little more information with links can be found at:
http://fileformats.archiveteam.org/wiki/Dual_Module_Player_DSMI

### Sprite sets

### Tile sets


