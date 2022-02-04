Grabbing is supported when [hands are bound](Bound-Hands), starting with an already bound hand grabbing can be activated as follows

    boundHandLeft.setGrabAction("/actions/main/in/grip", node);

This takes the name of the action that controlls grabbing (should be set in the [action manifest](Action-Based-Vr#action-manifest)) and a node that has things that has grabbable things attached to it (in a simple example this may be the root node).

Once this is done the hand will automatically respond to grab events. When the grab action is triggered [geometry picking](https://wiki.jmonkeyengine.org/docs/3.4/tutorials/beginner/hello_picking.html) will be used to find objects near the palm of the hand (specific pick points and distances can be configured via methods on the bound hands)

![grab points on hand](https://github.com/oneMillionWorlds/Tamarin/blob/main/readmeResources/grabPickPoints.png?raw=true)

Red line indicates the origin of the palm, the red and pink lines show the lines scanned for geometries for grabbing.

## Grab support

If a spatial has a control of type AbstractGrabControl that control will be informed when a hand grabs it. AutoMovingGrabControl is a concrete implementation of that control which will actually move geometries based on being grabbed (see its javadoc for its requirements)