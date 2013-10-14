**problem statement**
I want to be able to zoom into and out of the screen as I work on level, a map, or just to control the "camera" during a game.

**Relevant functions**
--graphics functions
local lg=love.graphics
lg.push()
lg.pop()
lg.scale()
lg.translate()

--other functions
mx,my = love.mouse.getPosition()
love.keyboard.isDown('')
love.mouse.setPosition( x, y )

--call functions
function love.update(dt) end
function love.mousepressed(x,y, button) end

**features**
button that shows current level of zoom, and allows players to select from pre-sets

anchor={x,y} -- coordinates you want to be able to "snap back to."  0,0 by default, but may be set to something else.

The mouse-coordinates need to adjust to the scale and translation.  So I need two sets of mouse coordinates.
mx_1,my_1 -- actual mouse coordinates (top layer)
mx_2, my_2 -- in-world mouse coordinates. (bottom layer)

to test, I need two separate draw functions for each layer.  Both should be actively drawn on top of each other, even if they have different coordinates.

**inputs**
page up and page down should zoom in and out (not sure about which)
'enter' should take the coordinates back to the anchor.
arrow keys move camera, or central cursor.
Then maybe later I'll try and make zooming in and out readjust the mouse position, to be able to zoom into and out of places determined by the mouse position on screen.

Check the Love2d forums to see if something like this has already been done.


**Objects on screen**
grid.
blocks on grid.
pulsing beacons that activate when blocks are too small to be seen.