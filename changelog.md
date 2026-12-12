# 1.0.0-beta.12
- Fix pinching to zoom not working while swipe is toggled
- Fix swiping swapping fingers when not pinching and you tap with another finger
- Fix swipe distance not being checked before placing an object

# 1.0.0-beta.11
- Fixed platformer controls breaking when the camera is rotated during playtest
- Fixed platformer controls not firing event triggers 

# 1.0.0-beta.10
- Make hooks Priority::Replace

# 1.0.0-beta.9
- Fix holding shift not taking precedense over Free Move

# 1.0.0-beta.8
- Fix Free Move not taking precedence over swipe

# 1.0.0-beta.7
- Fix touch not working (lol)

# 1.0.0-beta.6
- Fix a crash

# 1.0.0-beta.5
- Fix free moving on top of other objects selecting the object under where you released

# 1.0.0-beta.4
- Fix MoveTransformControls being registered as MoveSelectionBy
- Rebuild with fixed bindings, shouldn't break on Android anymore. Still crashes on iOS when selectin objects; likely also a wrong binding.

# 1.0.0-beta.3
- Fix free move not working when more than one object is selected
- Add back support for all platforms, though it might break and crash on some.

# 1.0.0-beta.2
- Remove Android support due to broken class members

# 1.0.0-beta.1
- Initial Release.
- Currently iOS is not supported