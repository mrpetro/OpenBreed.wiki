# Assets analysis

## Summary

Most of assets from Amiga ABSE and ABHC are compressed using "The Imploder" type of compression. More on that at:
https://www.exotica.org.uk/wiki/Imploder_file_formats

After decompressing, most of the files purpose is easy to guess.

## Details

### Alien Breed (Special Edition 92) 

*TODO*

### Alien Breed II: Horror continues

#### Maps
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

#### Music
There seam to be only one music asset here:
* MUSC

Header of this music format start with "P41A". After some googling there is one hit that is some sort of ProTracter Mod packed variation or something, requires more investigation.

#### Pictures

There are couple of assets which are stricly used as pictues in the game:
* IPIC - Excellent
* HPIC - Excellent
* CHAR - Excellent
* LALP - Good, problem with palette interpretation?
* L6LP - Good, problem with palette interpretation?
* L2LP - Good, problem with palette interpretation?
* L1LP - Good, problem with palette interpretation?
* MPIC - Good, lacks palette data, probably somewhere in executable
* ETXT - Good, lacks palette data, probably somewhere in executable
* ENDP - Excellent
* ENDA - Good, probably uses palette from ENDP picture, also missing positions, sizes and timings of frames
* CHAD - Good, lacks palette data, probably somewhere in executable

#### Sounds

There are two sound file assets for this game:
* L1CS
* L1SP

Problem with those assets is that those are mashups of sounds. There is no data present about begining and end of each sound as well as sound tempo. Again probably this data is hardcoded somewhere is game executable.

#### Sprite sets

Sprite assets for this game are actualy sprite galery images. Here are the file names of sprite images:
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

### Alien Breed: Tower Assault

*TODO*



