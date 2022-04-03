JMonkey accepts either a camera (by default) or a spatial as the observer. Tamarin strongly recommends setting a node (that is attached to the root node directly) as the observer as many functions of Tamarin won't work correctly otherwise. It is also more conceptually clear to make it a node as it isn't used as a camera (i.e. it doesn't film anything).

The observer is set by calling 

        rootNode.attachChild(observerNode);

        observerNode.setLocalTranslation(0,0,10);
        observerNode.lookAt(new Vector3f(0,0,0), Vector3f.UNIT_Y);
        vrAppState.setObserver(observerNode);

# What is the observer

The observer is a reference point in the game that correlates with a point in the real world (typically at your feet in the centre of your real world play area)

![observer explanation point 1](https://github.com/oneMillionWorlds/Tamarin/blob/main/readmeResources/ObserverExplanationPoint1.png?raw=true)

When you teleport the player (or even just walk programmatically) you are not directly moving the player, you are moving the section of the real world that overlaps with the virtual world

![observer explanation point 2](https://github.com/oneMillionWorlds/Tamarin/blob/main/readmeResources/ObserverExplanationPoint2.png?raw=true)

This is expressed by moving (or rotating) the observer. This then indirectly moves the player. This indirection is necessary because the player's position can also be changed by the physical human walking in the real world; as such the game should only change the offset between the real world and the virtual world (by moving the observer) and letting the VR headset tell the game where the player is now as a result.

# What isn't the observer

The observer isn't the player's eyes, or their head position. It is only indirectly related to the player's position in the game; it will in general be within a few meters of the players feet (depending on how much real world walking the player has done).

# Getting more examples

Running the [TamarinTestBed](https://github.com/oneMillionWorlds/TamarinTestBed) and entering the moving and teleporting example can give a better understanding (the observer is physically rendered in the scene in this example)