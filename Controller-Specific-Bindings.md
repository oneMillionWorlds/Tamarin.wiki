This page contains details of typical controllers and what bindings are available. Much of it is untested and based on examples of other game's usages so it should be treated with caution (and updated when found to be incorrect). In all cases the left versio

# Options

## "button"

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

#### Buttons