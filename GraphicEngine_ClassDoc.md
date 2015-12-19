CLASS **DrawObject**: Abstract

This class is the basic drawable element of the game. This class contains properties needed for a 2D object to be represented (not drawn,  on screen. It has properties for positioning, visibility, z-axis and height/width.

The DrawObject can have an Ident to be able to tell it from other objects.

It has a pointer to a ClickInfo structure, this pointer is NULL when the sprite is not clicked and if the object has been clicked, it will contain info of the event, namely the click position and what mouse button has been used to click.

**Positioning system**

The positioning system in the game is made of two variables. The X/Y coordinates and the X/Y offset. The basic X/Y coordinate is used to place the object on the screen in absolute coordinates. The offset is used to offset the current position of the object in a way that is easily resettable. Since the X and Y coordinates are not made to be reset, the offset can be used to augment the object's position and then reset it later on to the original position.

To be noted, the offset is NOT considered when doing a GetPos(). To get the total position + offset use GetOffsetPos(). I may end up doing the opposite depending on what makes more sense.

The offset is typically used by a GameActor to bind the movements of the sprite to the movement of the owning actor.

CLASS **BaseSprite** -> *DrawObject* : Abstract

The BaseSprite is the class used to represent graphical 2D sprites. They can have a frame by frame animation and detect collisions with other sprites. The BaseSprite is an extension of the DrawObject in the sense that the BaseSprite can have it's own logic and the DrawObject is just raw properties.

**Texture System**

A sprite contains a texture and can play an animation by switching it every frame. Currently, the sprite does not have support for animations because I'm reworking the animation system. 

CLASS **BaseTexture** : Abstract

BaseTexture is a simple class, you can load an image into a texture and then set the texture on a Sprite. The texture can also be loaded from memory ( will need to be reworked to handle the formats ).

A texture can be created blank, that is without loading a color. You can choose to set it to a full solid color to create a single color texture used to be able to display sprites using color blocks. To do this the texture needs to be initialized with a size and then call SetSolidColor(int32).

CLASS **BaseText** -> *DrawObject* : Abstract

BaseText is the class used to show text on screen.