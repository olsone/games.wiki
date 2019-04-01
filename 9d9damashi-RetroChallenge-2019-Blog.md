![king](https://github.com/olsone/games/blob/master/9d9damashi/king/King.png)
## Introduction

I decided to implement a mashup between the MunchMan game for TI-99/4A (1982) and Katamari Damacy for PS2 (2004).

You are the small green MunchMan, tasked by the King with rolling up all the Hoonos. 

On the TMS9918 video chip (1975), I implement an overhead view scrolling maze, with a rolling cylinder.for the Katamari ball.

When you roll over Hoonos, they "stick" to the rolling cylinder. As the smushed Hoonos go round and round, they are afterwards drawn with foreshortening (texture sampling). 

Music is in 3 voices using the FORTI player. About 30 seconds of the coda from KatamatiOnTheRocks.mid.

Goals are to implement:
* Keyboard/joystick side to side control
* A better maze 
* Hoonos walking the maze
* Maze scrolling left and right.
* A set of bigger monsters that you can't roll up, taken from other TI games.
* A roller that grows in size enabling you to roll up bigger monsters.
* A 2d rotated texture map for the environment.
. 
The game runs on a TI-99/4A with 32k memory expansion.

Screenshot:

![screenshot](https://raw.githubusercontent.com/olsone/games/master/9d9damashi/king/Pinwheels.PNG)

# Log
##  2/23/2019
* Start of project. I will be using the XDT99 cross assembler in Cygwin.
* Import my g2.a99 utilities for VDP (graphics).
* Implement roller. It is 75 pixels "around" the cylinder. The buffer duplicates the first 36 pixels at the end, to make the drawing routine can be more efficient.
* Implement scrolling checkerboard field to test memory bandwidth.
* Write rororapu routine. Any key to smush hoonos, to test roller.
* Searched MunchMan rom. Sketched some hoonos on graph paper.

##  2/24/2019
![king](https://github.com/olsone/games/blob/master/9d9damashi/king/King.png)
* Made King in Magellan, a character and screen editor.
* Wrote magellan.a99 loader routines for the Magellan "source output" data structure.
* Found all 20 hoono sprites in munchg.bin rom. They are 8x8 sprites with 8 animation frames each.
* Animated munchman, hoono sprites. There are 3 munchman animation frames each for up, down etc but I'm only using up.
* Debugged rororapu routine, the code that copies a sprite into the rollup buffer. A register counts up the first row of the rollup buffer that can be seen. When a sprite is rolled up, half the sprite goes into the unseen area. This looks good.

##  2/27/19
* Music added. The FORTI player is a TI FORTH-based music writing system that I had been reviving from Leon Weiss' 1984 product. For 9d9, I took my disassembly of two versions of Leon's ISR, formerly compiled with TI FORTH structured assembler (a very nice assembler) and repurposed it outside of the FORTH environment. Here, it plays 3 voicelines with some volume envelopes I tried. I use MIDI note numbers taken from the internet [KatamariOnTheRocks.mid](https://www.vgmusic.com/file/ab25e55aac5c1828f1aa9434d235dff2.html) . I only used the last 30 seconds of it, because it was easy to adapt and reprises the main themes.

Here is a snippet. Note number-duration pairs. 60 is middle C, 0 is a rest. The duration is based on 192 as a whole note, which divides neatly down to 64ths. The usual quarter note in MIDI is 120. FORTI counts time using a fixed point number for time per tick. So the tempo can be adjusted. Tempo is represented as N/32 time per tick. The tick is 1/60 second.  I am using a tempo of N=48, which makes the eighth note(24) last 16/60 second, for a fast 225 bpm.

`VOICE1`
 `BYTE 59,24`
 `BYTE 0,24`
 `BYTE 59,24`
 `BYTE 0,24`
 `BYTE 59,24`
 `BYTE 61,48`
 `BYTE 63,24`

##  2/28/19
* Boring renderer scrolls by cycling through 8 checkerboard patterns, as another measure of how many bytes can be written per frame (at a goal of 60 frames/sec). 
* rng is a simple LFSR with a seed of 85d4:

`; lfsr rng	   state in r13`
`; r13(15) = r13(0) xor r13(3)`
`rng  mov r13,r0`
 `srl r0,3`
 `xor r13,r0`
 `srl r13,1`
 `andi r0,1`
 `src r0,1`
 `soc r0,r13`
 `rt`
 

##  3/1/19
* I worked on bug fixing. I added a music player feature where duration 255 means add the next word to duration, so tied whole notes of 384 can be played. 

##  3/9/19 
* Simple maze generator.
* Odd/Even frame to smooth screen updates.

## 3/17/19
* Add up to 12 hoono sprites spawning in offscreen portion of maze.
* Rewrite hoono animation routine for new sprites.

## 3/25/19 
* Add the noise channel (and sprite). buggy. 
* call kpax for tempo + - keys.

## 3/27/19 
* Move all the sprites into chardefs.a99. 
* Make hootbl define sprite behavior. New flags for stationary, directional. 
* Added Attack ships, Tombstone city, Amazeing, more.

With the new sprite behavior flags, there can be X frames of animation in 4 directions. The Attack ship is one frame in 4 directions. MunchMan could be implemented this way (3 frames in each of 4 directions.) Cheese is an example of a stationary object. However, some bug can move the cheese.

## 3/30/19 
* add microsurgeon, cars and carcasses, ti invaders, e.t. at sea.
* hoonos not random anymore. They appear in order.
* bugfixes: directional sprite, chomp sound.

I was going to order the sprites from microscopic to huge, but although Microsurgeon sprites look pretty good, they don't make a good opening. MunchMan sprites are still first--they have the most animation.

## 3/31/19 
* Add intro sequence. 
![](https://raw.githubusercontent.com/olsone/games/master/9d9damashi/king/MunkMan.png)
* Delete out of bound sprites. 
* Use PAD for music WS. This gets the framerate back to normal during music.
* Add Zero Zap. 
* Unfinished: roller moves left/right, which would make this interactive.


## 4/1/19
* Added fugue.
* Video here:  https://www.youtube.com/watch?v=writJ0I5fHg
* [Download Here](https://github.com/olsone/games/blob/d59c1f2f6aa6ab08a5d02f9f70c808ffcc078ab5/9d9damashi/k2.dsk)

## To do
* talking king mouth, blinking eyes
* left-right roller moves
* roller sizes: 1x2, 2x4, (3x6), maybe 4x8
* fix maze bugs
* sprites choose new directions at each maze turn.
* load sprite def table only as needed (currently it's full, with 256 8x8 patterns). This will allow double size sprites.
* sprites that are too big will damage you.
* draw some sprites pixel-doubled until you are bigger than they are.
* shrink MunchMan as you go, but show regular size in the corner.
