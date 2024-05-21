The frame display is driven by a list of DMA commands (we'll refer to this as a display list or a dlist for short). These commands are stored in one of 2 static buffers - at any stage one of these buffers is transmitting data to the VIF/GIF whilst the other is being populated for the next frame.

## Main display loop

When running a scene such as the pre-game menus, the following loop is executed:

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