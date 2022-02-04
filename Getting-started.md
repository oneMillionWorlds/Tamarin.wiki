# Dependencies

In your project you will need at least the following dependencies

- org.jmonkeyengine:jme3-core
- org.jmonkeyengine:jme3-lwjgl3
- org.jmonkeyengine:jme3-vr

You may optionally want the following (for 3D GUIs)

- com.simsilica:lemur
- com.simsilica:lemur-proto


A Tamarin project is based on top of the functionality in jme3-vr so should be booted up as described at [the jmonkey wiki](https://wiki.jmonkeyengine.org/docs/3.4/core/vr/virtualreality.html). 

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

At present jme3-vr does not support [Action Based Vr](/wiki/Action-Based-Vr) (modern VR) but Tamarin patches that functionality into JMonkey when using OpenVr through the LWJGL implementation

    @Override
    public void simpleInitApp(){
        ActionBasedOpenVrState actionBasedOpenVrState = new ActionBasedOpenVrState();
        getStateManager().attach(actionBasedOpenVrState);
        ....
    }

