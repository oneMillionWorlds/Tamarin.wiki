# Dependencies

In your project you will need at least the following dependencies

- org.jmonkeyengine:jme3-core
- org.jmonkeyengine:jme3-lwjgl3
- org.jmonkeyengine:jme3-vr

You may optionally want the following (for 3D GUIs)

- com.simsilica:lemur
- com.simsilica:lemur-proto

Tamarin itself is available on [maven central](https://mvnrepository.com/artifact/com.onemillionworlds/tamarin) so can be added as a dependency in gradle, maven or any other compatible build system. For example in gradle it would be includes as:

    dependencies {
        implementation 'com.onemillionworlds:tamarin:1.3'
    }

<sup>Check [maven central](https://mvnrepository.com/artifact/com.onemillionworlds/tamarin) for the most recent version</sub>


# Code

A Tamarin project is based on top of the functionality in jme3-vr so should be booted up as described at [the jmonkey wiki](https://wiki.jmonkeyengine.org/docs/3.4/core/vr/virtualreality.html). 

    /**
    * The observerNode represents the origin of the players environment. It is not "where" the player is (as the player 
    * can physically move in their space), but it is what should be moved if you want to teleport the player or similar.
    */
    Node observerNode = new Node();

    public static void main(String[] args) {
        AppSettings settings = new AppSettings(true);
        settings.put(VRConstants.SETTING_VRAPI, VRConstants.SETTING_VRAPI_OPENVR_LWJGL_VALUE);
        VREnvironment env = new VREnvironment(settings);
        env.initialize();
        if (env.isInitialized()){
            VRAppState vrAppState = new VRAppState(settings, env);

            Main app = new Main(vrAppState);
            app.setLostFocusBehavior(LostFocusBehavior.Disabled);
            app.setSettings(settings);
            app.setShowSettings(false);
            app.start();
        }
    }

At present jme3-vr does not support [Action Based Vr](Action-Based-Vr) (modern VR) but Tamarin patches that functionality into JMonkey when using OpenVr through the LWJGL implementation

    @Override
    public void simpleInitApp(){
        rootNode.attachChild(observerNode);
        observerNode.setLocalTranslation(0,0,10);
        observerNode.lookAt(new Vector3f(0,0,0), Vector3f.UNIT_Y);
        vrAppState.setObserver(observerNode);

        ActionBasedOpenVrState actionBasedOpenVrState = new ActionBasedOpenVrState();
        getStateManager().attach(actionBasedOpenVrState);
        ...
    }

Once that state is bound it can be used to register an [Action manifest](Action-Based-Vr), this will bind the players real controllers (position, and button states) to "actions" within your application

    @Override
    public void simpleInitApp(){
        ...
        actionBasedOpenVrState.registerActionManifest(new File("openVr/actionManifest.json").getAbsolutePath(), "/actions/main" );
        ...
    }

Finally Tamarin provides a mechanism to bind the players hands (as reported via a pose action in the manifest) to a hand model (as well as additional [Grabbing](grabbing) and [Picking](picking) actions)

    @Override
    public void simpleInitApp(){
        ...
        getStateManager().attach( new VRHandsAppState( handSpec() ) );
    }
    private HandSpec handSpec(){
        return HandSpec.builder(
                "/actions/main/in/HandPoseLeft",
                "/actions/main/in/HandSkeletonLeft",
                "/actions/main/in/HandPoseRight",
                "/actions/main/in/HandSkeletonRight")
                .postBindLeft(leftHand ->
                    leftHand.setGrabAction("/actions/main/in/grip", rootNode)
                )
                .postBindRight(rightHand ->
                    rightHand.setGrabAction("/actions/main/in/grip", rootNode)
                )
                .build();
    }

Tamarin/Models/basicHands_left.j3o and Tamarin/Models/basicHands_right.j3o are built in hand models, each with a reference texture. These hand models can be used freely, or you can start with the [blender files](https://github.com/oneMillionWorlds/Tamarin/tree/main/blenderFiles) to create your own

# Complete Example

A complete simple test project can be found at https://github.com/oneMillionWorlds/TamarinTestBed