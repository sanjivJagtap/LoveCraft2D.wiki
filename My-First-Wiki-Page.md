sanj: I'm going to try and use this wiki as a place to organize my thoughts, and eventually transform into a documentation or guide to my project.


**Phase 0**
make stage creator.
save each stage in its own folder.
based on grid.
each stage will have maybe 4 colors.  This table may be added to.
color={}
color[1] -- background color / empty space
color[2] -- solid object color
color[3] -- outline color
color[4] -- fluid color

objects={}
object[1] -- solid space
object[2] -- fluid space
object[3] -- platform
object[4] -- ladder

of just try and draw stuff that looks different.  I.e. a zone in which we have streaks moving upwards

location={}
location.grid={}
location.color={}
location.object={}
location.object[1].draw()

It might also be nice to work on a successful zoom function (using mouse).



**Phase 1**
The first goal is to make a platformer.  
Characters:  Mega Man
Draw Method:  a single, colored layer.
Character abilities: run, jump
Collisions: hard surfaces

Special challenges:  animation