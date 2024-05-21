The frame display is driven by a list of DMA commands (we'll refer to this as a display list or a dlist for short). These commands are stored in one of 2 static buffers - at any stage one of these buffers is transmitting data to the VIF/GIF whilst the other is being populated for the next frame.

## Main display loop

When running a scene such as the pre-game menus, the following loop is executed:
The first 2 frames are blanked.

start frame
start dlist DMA
read input
call the scene function (populates the next dlist)
deal with CD streaming (async IO)
wait for dlist DMA completion
increment frame number
wait for VBlank
end frame

When running the game itself a similar but more complex loop is executed.

## Start Frame

startFrame() sends a GIF packet via PATH 3 and waits for it to complete sending.
The packet does the following:

* Sets frame buffer 1 to 0xA0000 with width 
1280, pixel format PSMCT16 and implied height 512.
* Sets zBuffer to 0x1E0000, PSMZ16
* Sets the scissor (0 -> 1279), (0 -> 511)
* Sets the XY offset to (1408, 1792) or 1792 if the previous frame was odd.
    * This centers the frame buffer in the primitive coordinate space.
* Enables dither
* Disables alpha blend control
* Sets color clamping
* Sets the RGB color
* Sets Alpha test off
* Clears the screen by using a set of 64 pixel 
* wide sprites
* Sets the FOG color
* Sets the scissorY - possibly applies a letterbox effect

Sends the packet via PATH 3 / GIF

sceGsSyncPath(0, 0)


