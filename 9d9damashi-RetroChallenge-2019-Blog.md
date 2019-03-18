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

# Log
##  2/23/2019
*     Start of project.
*     Reuse g2.a99 utilities.
*     Implement roller.
*     Implement scrolling checkerboard field to test memory bandwidth.
*     Write rororapu routine. Any key to smush hoonos, to test roller.
*     Sketched some hoonos.
##  2/24/2019
![king](https://github.com/olsone/games/blob/master/9d9damashi/king/King.png)
*     Made King in Magellan.
*     Wrote magellan.a99 loader routines
*     found all hoonos in munchg.bin
*     animated munchman, hoono sprites
*     fixed rororapu routine.
##  2/27/19
*     music based on forti
##  2/28/19
*     boring renderer scrolls a checkerboard.
*     rng
##  3/1/19
*     something
##  3/9/19 
*     Simple maze generator.
*     Odd/Even frame to smooth screen updates.
## 3/17/19
*     Add up to 12 hoono sprites spawning in offscreen portion of maze.
*     Rewrite hoono animation routine for new sprites.
