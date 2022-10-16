This page contains details of typical controllers and what bindings are available. Much of it is untested and based on examples of other game's usages so it should be treated with caution (and updated when found to be incorrect). In all cases the left versio

# Options

## Buttons

Buttons can have the activation threshold and deactivation threshold configured

      "/actions/interact" : {
         "sources" : [
            {
               "inputs" : {
                  "click" : {
                     "output" : "/actions/interact/in/openMenu"
                  }
               },
               "mode" : "button",
               "parameters" : {
                  "click_activate_threshold" : "0.75",
                  "click_deactivate_threshold" : "0.72"
               },
               "path" : "/user/hand/left/input/a"
            }
         ]
      }

## Joysticks

Joysticks can be used in dpad mode and have their differing directions mapped to individual boolean actions

      "/actions/interact" : {
         "sources" : [
            {
               "inputs" : {
                  "east" : {
                     "output" : "/actions/move/in/turnRight"
                  },
                  "north" : {
                     "output" : "/actions/move/in/teleport"
                  },
                  "west" : {
                     "output" : "/actions/move/in/turnLeft"
                  }
               },
               "mode" : "dpad",
               "parameters" : {
                  "deadzone_pct" : "75",
                  "overlap_pct" : "0",
                  "sticky" : "true",
                  "sub_mode" : "touch"
               },
               "path" : "/user/hand/left/input/joystick"
            }
         ]
      }

Or as a single Vector2 type action

        {
          "inputs" : {
            "position" : {
              "output" : "/actions/main/in/walk"
            }
          },
          "mode" : "joystick",
          "path" : "/user/hand/right/input/joystick"
        }

## Controllers

### Oculus touch

controller_type : oculus_touch

#### Triggers (mode: "trigger")

* "/user/hand/left/input/trigger"
* "/user/hand/right/input/trigger"
* "/user/hand/left/input/grip"
* "/user/hand/right/input/grip"

#### Buttons (mode: "button")

* "/user/hand/left/input/x"
* "/user/hand/left/input/y"
* "/user/hand/right/input/a"
* "/user/hand/right/input/b"

#### Joysticks

* "/user/hand/left/input/joystick"
* "/user/hand/right/input/joystick"

Note that these joysticks can also be used as a button

`{
               "inputs" : {
                  "click" : {
                     "output" : "/actions/main/in/someAction"
                  }
               },
               "mode" : "joystick",
               "path" : "/user/hand/right/input/joystick"
            }`

### Vive

controller_type : "vive_controller"

#### Triggers (mode: "trigger")

* "/user/hand/left/input/trigger"
* "/user/hand/right/input/trigger"


#### Buttons (mode: "button")

* "/user/hand/left/input/grip"
* "/user/hand/right/input/grip"
* "/user/hand/right/input/application_menu"

#### Joysticks

* "/user/hand/left/input/trackpad"
* "/user/hand/right/input/trackpad"

### Vive cosmos

controller_type" : "vive_cosmos_controller"

#### Triggers (mode: "trigger")

* "/user/hand/left/input/trigger"
* "/user/hand/right/input/trigger"
* "/user/hand/left/input/grip"
* "/user/hand/right/input/grip"

#### Buttons (mode: "button")

* "/user/hand/left/input/x"
* "/user/hand/left/input/y"
* "/user/hand/right/input/a"
* "/user/hand/right/input/b"
* "/user/hand/left/input/bumper"
* "/user/hand/right/input/bumper"

#### Joysticks

* "/user/hand/left/input/joystick"
* "/user/hand/right/input/joystick"

Note that these joysticks can also be used as a button

`{
               "inputs" : {
                  "click" : {
                     "output" : "/actions/main/in/someAction"
                  }
               },
               "mode" : "joystick",
               "path" : "/user/hand/right/input/joystick"
            }`

### Knuckles (Valve index)

controller_type : "knuckles"

#### Triggers (mode: "trigger")

* "/user/hand/left/input/grip"
* "/user/hand/left/input/finger/index"
* "/user/hand/left/input/finger/middle"
* "/user/hand/left/input/finger/ring"
* "/user/hand/left/input/finger/pinky"
* "/user/hand/left/input/trigger"
* "/user/hand/right/input/grip"
* "/user/hand/right/input/finger/index"
* "/user/hand/right/input/finger/middle"
* "/user/hand/right/input/finger/ring"
* "/user/hand/right/input/finger/pinky"
* "/user/hand/right/input/trigger"

#### Buttons (mode: "button")

* "/user/hand/left/input/a"
* "/user/hand/left/input/b"
* "/user/hand/left/input/trackpad"
* "/user/hand/right/input/a"
* "/user/hand/right/input/b"
* "/user/hand/right/input/trackpad"

#### Joysticks

"/user/hand/left/input/thumbstick"
"/user/hand/right/input/thumbstick"

### Holographic 

controller_type : "holographic_controller"

#### Triggers (mode: "trigger")

* "/user/hand/left/input/trigger"
* "/user/hand/right/input/trigger"

#### Buttons (mode: "button")

* "/user/hand/left/input/grip"
* "/user/hand/right/input/grip"
* "/user/hand/left/input/application_menu"
* "/user/hand/right/input/application_menu"
* "/user/hand/left/input/trackpad"
* "/user/hand/right/input/trackpad"

#### Joysticks

* "/user/hand/left/input/joystick"
* "/user/hand/right/input/joystick"
