<p align="center"><img src="https://github.com/FilRip/FireDepartment/blob/master/docs/editor_logo.png"></p>

-----------
# Scripting
[Link to script functions](https://github.com/FilRip/FireDepartment/blob/master/docs/SCRIPT_COMMANDS.md)

------
# Keys
Press Escape key to see/modify global properties of mission (name, title, position of sun, ...)

When drag'n drop 3D object on scene, press arrow key to rotate it before release left button

-------------------------
# Import/Export 3D models
The editor now support import and export 3D models in .OBJ format.

Be careful, in naming convention. To be fully compatible with the Fire Department Engine, some conventions must be respected

In particulary in wall/roof, see below.

------
# Roof
You see that the engine auto remove roof, for example, when we enter in a building.

Note : When import 3D models, the Editor will ask you if it must auto generate theses roof, black rectangle, for you. If you don't have make it yourself in the model, say YES.

There is 2 ways to do this :

1. NOT recommanded, but some missions do like that : (for example, roof of shed in Mriyat mission) Remove objets by scripting. Simply put a black rectangle as object 3D in the scene. And so, in scripting, when a firefighter enter the shed, ask in scripting, to remove this 3D object (black rectangle) to see under.
2. Respect the names :

<u>ROOF</u>

The rectangle in the model that will be removed when firefighters enter, must be named like "MyObject_ROOF".

So the name contain <b>"_ROOF"</b> at the end.

<u>ROOMS</u>

For rooms. If you have, for example a house with 2 rooms. walls and ground must have it's own name. 

So for example of 2 rooms : one called "MyHouse_ROOM1" and the other : "MyHouse_ROOM2" (<b>_ROOMX</b>)

Each room have it's own ground, and so, it's own roof. So, add the black rectangle of each room, called "MyHouse_ROOM1_MASK" and "MyHouse_ROOM2_MASK" (<b>_ROOMX_MASK</b>)

<u>FACADE</u>

At the end : the facade of house.

To have the special fire of facade. Call them "MyHouse_fasad" for the engine recognize it. So end name by <b>_fasad</b>