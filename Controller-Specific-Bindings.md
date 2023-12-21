Tamarin contains utility methods to get the paths of known devices, but all methods take strings so new controllers can be bound if you know their paths

The paths are intended to be created like `OculusTouchController.pathBuilder().leftHand().thumbStickClick()` which will return "/user/hand/left/input/thumbstick/click"

The currently known controllers are:

* GoogleDaydreamController
* HtcProVive (For buttons on the headset itself)
* HtcViveController
* OculusTouchController
* KhronosSimpleController (example controller from the makers of OpenXR)
* MixedRealityMotionController
* OculusGoController
* OculusTouchController
* ValveIndexController

## Dpads

Tamarin has the bindings for using thumb sticks like dpads (e.g. thumb stick left -> a button click) but this is not yet that well supported by runtimes. A more well supported appproach is to the use Tamarin's SyntheticDPad. This class allows you to update it with the Vector2f of a thumb stick and have it calculate a DPad like response


    SyntheticDPad movementDpad = new SyntheticDPad();

    @Override
    public void update(float tpf){
        movementDpad.updateRawAction(openXrActionState.getVector2fActionState(ActionHandles.MOVEMENT_DPAD));
        BooleanActionState leftAction = movementDpad.east();
        //use leftAction as if it was a normal Action
    }
