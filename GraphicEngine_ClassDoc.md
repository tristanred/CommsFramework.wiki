CLASS **DrawObject**: Abstract

This class is the basic drawable element of the game. This class contains all the properties needed for a 2D object to be drawn on screen. It has properties for positioning, visibility, z-axis and height/width.

The DrawObject can have an Ident to be able to tell it from other objects.

It has a pointer to a ClickInfo structure, this pointer is NULL when the sprite is not clicked and if the object has been clicked, it will contain info of the event, namely the click position and what mouse button has been used to click.

**Positioning system**

The positioning system in the game is made of two variables. The X/Y coordinates and the X/Y offset. The basic X/Y coordinate is used to place the object on the screen in absolute coordinates. The offset is used to offset the current position of the object in a way that is easily resettable. Since the X and Y coordinates are not made to be reset, the offset can be used to augment the object's position and then reset it later on to the original position.

To be noted, the offset is NOT considered when doing a GetPos(). To get the total position + offset use GetOffsetPos(). I may end up doing the opposite depending on what makes more sense.

The offset is typically used by a GameActor to bind the movements of the sprite to the movement of the owning actor.

CLASS **BaseSprite** -> *DrawObject* : Abstract