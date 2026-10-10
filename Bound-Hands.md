Much of Tamarin functionality is exposed through bound hands. A Bound hand is a geometry with an [armature](https://wiki.jmonkeyengine.org/docs/3.4/tutorials/concepts/terminology.html#rigging-and-skinning) which has been persistently bound to a hand pose and skeleton such that the in game hand is constantly updated to match the users hand position. This is implemented as an [app state](https://wiki.jmonkeyengine.org/docs/3.4/core/app/state/application_states.html) so the hands are available from across your application once bound.

    @Override
    public void simpleInitApp(){
       getStateManager().attach(new VRHandsAppState(handSpec()));
    }

    public static HandSpec handSpec(){
        return HandSpec.builder(
                        ActionHandles.HAND_POSE,
                        ActionHandles.HAND_POSE)
                .build();
    }

(ActionHandles.HAND_POSE being a pose action registered in the [action manifest](Action-Based-Vr#action-manifest)). The HandSpec can also be used to set your own hand models and materials, see [Getting started](Getting-started-(Desktop)).

The bound hands can then be obtained from anywhere in your application

    VRHandsAppState vrHandsAppState = getStateManager().getState(VRHandsAppState.ID, VRHandsAppState.class);

    vrHandsAppState.getHandControls().forEach(boundHand -> {
        //set up functionality on each hand
    });

    Optional<BoundHand> leftHand = vrHandsAppState.getHandControl(HandSide.LEFT);

Once the hands are bound that opens up [Picking](Picking) and [Grabbing](Grabbing) functionality

## Hand models

Tamarin/Models/basicHands_left.j3o and Tamarin/Models/basicHands_right.j3o are included within Tamarin so can be used as starter hands, as are the referenceTextures. Alternatively the included [blender files](https://github.com/oneMillionWorlds/Tamarin/tree/main/blenderFiles) can be used as a starting point for your own hand models. 

### Hand models from blender

Starting from the [blender files](https://github.com/oneMillionWorlds/Tamarin/tree/main/blenderFiles) the j3o format hand models were created by exporting from blender in gltf format (aka .glb) with +Y up setting, loading those into an application (requires org.jmonkeyengine:jme3-plugins) and then saving them back out with the BinaryExporter. j3o models load faster and so are better to include in your final project distribution than .glb

## Coordinate systems

### Bulk hand coordinate system

This is the coordinate system that the whole hand is pointing it, its position and axes depend on the type of pose used to create the hand (aim or grip) but +x points "forwards" either along the aim line or along the line of a held sword.

It's node can be obtained as 

    boundHand.getHandNode_xPointing()


### Palm coordinate system

This coordinate system tracks the middle finger metacarpal bone (centre of)

It's node can be obtained as 

    boundHand.getPalmNode()

![palm coordinate system](https://github.com/oneMillionWorlds/Tamarin/blob/main/readmeResources/palmCoordinateSystem.png?raw=true)

