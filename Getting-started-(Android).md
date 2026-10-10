# Dependencies

In your project you will need at least the following dependencies

- org.jmonkeyengine:jme3-core
- org.jmonkeyengine:jme3-android-native
- org.jmonkeyengine:jme3-android
- com.onemillionworlds:tamarin-android

Do not include the jme3-vr dependency, that is an alternative older OpenVR implementation that Tamarin wholly replaces.

Tamarin itself is available on [maven central](https://mvnrepository.com/artifact/com.onemillionworlds/tamarin-android) so can be added as a dependency in gradle, maven or any other compatible build system. For example in gradle it would be included as:

    dependencies {
        implementation 'com.onemillionworlds:tamarin-android:3.?.?'
    }

<sup>Check [maven central](https://mvnrepository.com/artifact/com.onemillionworlds/tamarin-android) for the most recent version</sup>

# Code

    public class AndroidLauncher extends AndroidHarness {
    
        public AndroidLauncher() {
            appClass = MyJmeTamarinApplication.class.getCanonicalName();
            
            // for appSettings like settings set your setting here, e.g. eglSamples is equivalent to settings.setSamples
            eglSamples = 2;
        }
       
        @Override
        protected void onResume() {
            super.onResume();
            ((MyJmeTamarinApplication)getJmeApplication()).setAndroidActivity(this);
        }
    }

    public class MyJmeTamarinApplication extends SimpleApplication {
        boolean initialised = false;
        Activity androidActivity;

        public void setAndroidActivity(Activity androidActivity){
            this.androidActivity = androidActivity;
        }

        @Override
        public void update() {
            super.update();
            if(androidActivity!=null && !initialised) {
                initialised = true;
                getStateManager().attach(new XrAndroidAppState(androidActivity, new XrSettings()));

                //optionally add XrActionAndroidAppState and VRHandsAppState here as well for extended functionality

            }
        }
    }

The XrAndroidAppState is attached in `update()` rather than `simpleInitApp()` because it can't be created until the Android activity is available. The other Tamarin app states can be attached in the same place.

Actions (aka button presses, hand positions and skeletons) can be accessed by attaching the XrActionAndroidAppState (the second parameter is the action set that should start active)

    if(androidActivity!=null && !initialised) {
        ...
        getStateManager().attach(new XrActionAndroidAppState(manifest(), "main"));
        ...
    }

The manifest should be specified in Java to define your actions (button presses etc) and what physical buttons they map to on controllers

    public static ActionManifest manifest(){
        Action handPose = Action.builder()
                .actionHandle(ActionHandles.HAND_POSE)
                .translatedName("Hand Pose")
                .actionType(ActionType.POSE)
                .withSuggestAllKnownAimPoseBindings()
                .build();

        Action openHandMenu = Action.builder()
                .actionHandle(ActionHandles.OPEN_HAND_MENU)
                .translatedName("Open Hand Menu")
                .actionType(ActionType.BOOLEAN)
                .withSuggestedBinding(OculusTouchController.PROFILE, OculusTouchController.pathBuilder().leftHand().thumbStickClick())
                //other suggested bindings
                .build();

        //other actions

        return ActionManifest.builder()
                .withActionSet(ActionSet
                        .builder()
                        .name("main")
                        .translatedName("Main Actions")
                        .priority(1)
                        .withAction(handPose)
                        .withAction(openHandMenu)
                        //other actions
                        .build()
                ).build();
    }

(ActionHandles is a class of constants in your own code, not part of Tamarin, e.g. `public static final ActionHandle HAND_POSE = new ActionHandle("main", "hand_pose");`)

These actions states can later be obtained with methods in the `XrActionAndroidAppState` (or its base class `XrActionBaseAppState`, see [Action Based VR](Action-Based-Vr))

Finally Tamarin provides a mechanism to bind the players hands (as reported via a pose action in the manifest) to a hand model (as well as additional [Grabbing](grabbing) and [Picking](picking) actions)

    if(androidActivity!=null && !initialised) {
        ...
        getStateManager().attach( new VRHandsAppState( handSpec() ) );
        ...
    }

    public static HandSpec handSpec(){
        return HandSpec.builder(
                        ActionHandles.HAND_POSE,
                        ActionHandles.HAND_POSE)
                .build();

    }

Tamarin/Models/basicHands_left.j3o and Tamarin/Models/basicHands_right.j3o are built in hand models, each with a reference texture. These hand models can be used freely, or you can start with the [blender files](https://github.com/oneMillionWorlds/Tamarin/tree/main/blenderFiles) to create your own. If you do create your own you can specify them in the hand spec

    public static HandSpec handSpec(){
        return HandSpec.builder(
                        ActionHandles.HAND_POSE,
                        ActionHandles.HAND_POSE)
                .leftHandModel("pathToLeftHandInResourcesFolder")
                .rightHandModel("pathToRightHandInResourcesFolder")
                .applyMaterialToLeftHand((hand, assetManager) -> {
                    Material mat = new Material(assetManager, "Common/MatDefs/Misc/Unshaded.j3md");
                    mat.setTexture("ColorMap", assetManager.loadTexture("path to your texture"));
                    hand.setMaterial(mat);
                })
                .applyMaterialToRightHand((hand, assetManager) -> {
                    Material mat = new Material(assetManager, "Common/MatDefs/Misc/Unshaded.j3md");
                    mat.setTexture("ColorMap", assetManager.loadTexture("path to your texture"));
                    hand.setMaterial(mat);
                })
                .build();
    }


# Complete Example

A complete simple test project can be found at https://github.com/oneMillionWorlds/TamarinTestBedAndroid
