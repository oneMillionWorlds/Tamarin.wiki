# 1.3
- Improvements to grab (Use detection spheres rather than lines
- Added TamarinUtilities with helper methods for moving and rotating the player (a non trivial task as the VR coordinate origin must be moved)
- Bugfix so bound hands can have a click handler detached within that click handler
- Added a debug window state, a movable "screen" that can hold debug information
- Introduce RelativeMovingGrabControl (A grab control that doesn't "snap to hand)
- Rename AutoMovingGrabControl to SnapToHandGrabControl (to disambiguate from RelativeMovingGrabControl)
- Added basic touch based lemur interaction (buttons & Text Fields only) 
- Allow a grab control to move its parent node (For things like handles that move everything, but only the handle can be grabbed)
- Fix bug where lemur picking wouldn't pick things closer than 1 meter
- introduce FunctionRegistrations so that functions (like lemur clicking) can be more precisely removed when several of the same type may be present
- Add IDs to some app states (so they can be efficiently acquired from the state manager
- Support Lemur Dropdowns (point and click only, not finger tip interaction)
- Add a HandRingMenuFunction (menu that opens as a ring round the hand and can be used by sweeping the hand through it

# 1.2.2

- Fix bug where the hand pose velocity and rotational velocity were presented in the OpenVr coordinate system not the requested system
- Provided the hand velocity from within the bound hand
- Added support for climbing

# 1.2.1

- Check that a node is being using an an observer, raise helpful exception if not

# 1.2

Includes breaking changes in bold

- Fix bug #1; player hands no longer jitter while moving
- **Drop support for camera based observers (must set a node using vrAppState#setObserver). This was required to support the fix to #1**
- Added respect for seated and standing VR universe (previously seated VR universe was hard coded)

