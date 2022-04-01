# 1.2

Includes breaking changes in bold

- Fix bug #1; player hands no longer jitter while moving
- **Drop support for camera based observers (must set a node using vrAppState#setObserver). This was required to support the fix to #1**
- Added respect for seated and standing VR universe (previously seated VR universe was hard coded)

# 1.2.1

- Check that a node is being using an an observer, raise helpful exception if not