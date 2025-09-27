# New format
OpenSpace 0.21 comes with a new format for OpenSpace recording files  - `.osrectxt` files now have a first line
```
OpenSpace_record/playback02.00A
```
as against
```
OpenSpace_record/playback01.00A
```
for earlier releases.

Camera keyframes in the `01.00A` version were of the form
```
camera 322.744 0.0072098 774974206.445 1294645.99026204319670796 23575893.38424732163548470 12552813.24648256041109562 0.00184175372123718 -0.51919925212860107 -0.85392343997955322 -0.03526251018047333 1.05603307019919157e-03 F Earth
```
with the fields being explained at [this 0.20 docs page](https://docs.openspaceproject.com/releases-v0.20/content/session-recording.html#ascii-file-format) - 

```
Below is an explanation of the 14 columns in the example entry:

00 - “camera” this denotes that this row represents a camera keyframe.
01 - “35.6259” - a timestamp representing the number of seconds since openspace has been launched.
02 - “0.125842” - a timestamp representing the number of seconds since the recording has been started.
03 - “624861769.816” - a time stamp representing the simulation time in openspace represented as J2000 seconds.
04 - “14150159.7269534” - the x coordinate of the camera position.
05 - “1447711.8646562” - the y coordinate of the camera position.
06 - “22214479.4404503” - the z coordinate of the camera position.
07 - “-0.2036835” - the x value of the camera’s rotation vector.
08 - “-0.1934829” - the y value of the camera’s rotation vector
09 - “-0.7594912” - the z value of the camera’s rotation vector
10 - “-0.5867287” - the w value of the camera’s rotation vector
11 - “4.0000052e-07” - a scale value (current scaling of the focus node; in this example, the small value means the camera is zoomed far out)
12 - “F” - a value representing (T)rue or (F)alse for whether or not the camera is following the rotation of the focus node (e.g. rotating along with a planet to stay fixed at a spot on its surface)
13 - “Earth” - the openspace identifier of the camera’s focus node
```

while the `02.00A` version are of the form
```
camera 0.006228199228644371 774974206.5832883 1294645.9902661634 23575893.384243816 12552813.246479854 -0.0018417835 0.51919925 0.8539234 0.03526251 0.0010560331 F Earth
```
with explanation from [this function template readCamera()](https://github.com/OpenSpace/OpenSpace/blob/f405efee00bc0df61164c40d5e1592bd1fc01c3b/src/interaction/sessionrecording.cpp#L332) for the camera position, rotation etc, and from [this function template readEntry()](https://github.com/OpenSpace/OpenSpace/blob/f405efee00bc0df61164c40d5e1592bd1fc01c3b/src/interaction/sessionrecording.cpp#L516) as well as the [function template readTimestamps()](https://github.com/OpenSpace/OpenSpace/blob/f405efee00bc0df61164c40d5e1592bd1fc01c3b/src/interaction/sessionrecording.cpp#L272)

```
00 - "camera"
01 - timestamp representing the number of seconds since the recording has been started.
02 - time stamp representing the simulation time in openspace represented as J2000 seconds.
03 - camera.position.x 
04 - camera.position.y 
05 - camera.position.z
06 - camera.rotation.x 
07 - camera.rotation.y
08 - camera.rotation.z 
09 - camera.rotation.w
10 - camera.scale
11 - rotationFollowing (=='F')
12 - camera.focusNode
```

So, the point to note is just that one timestamp (timeOS) is omitted in the new format.

The main changes are in the [session recording redesign commit](https://github.com/OpenSpace/OpenSpace/commit/438d6e3dddb856de2d110c0c92abba419db558df) of mid-October 2024.


# New functionality
OpenSpace 0.21 comes with a new `ShowComposer` [feature](https://docs.openspaceproject.com/latest/about/releases/changelogs/0.21.0/index.html) which allows the creation of UIs with lua scripts. This could possibly be used along with api calls to [openspace.keyframeRecording](https://docs.openspaceproject.com/latest/reference/scripting-api/openspace.keyframeRecording.html#keyframerecordingkeyframes-target) or some other api calls to recreate the functionality of OSRECinterp without having to leave OpenSpace.

Notes about the [addCameraKeyframe](https://docs.openspaceproject.com/latest/reference/scripting-api/openspace.keyframeRecording.html#keyframerecordingaddcamerakeyframe-list) function - 
1. The `sequence-time` parameter taken by this function is the time for which the sequence will play on OpenSpace. So, for the first `addCameraKeyframe` call, this should ideally be `0`. If the next addCameraKeyframe call has `20` as this parameter, on playing back, 20 seconds will elapse between the first keyframe view and the second keyframe view.
2. Simulation time is not automatically interpolated between camera keyframes. We need to calculate the speed at which simulation-time should advance, and set the speed using a `saveScriptKeyframe` call just as was done in the [OSRECinterp C++ code](https://github.com/hn-88/OSREC-interp/blob/4590ea96ac97de98dcee5288f0bc08a9d24aa42d/OSREC-interp.cpp#L676). 

Notes about the [saveSequence](https://docs.openspaceproject.com/latest/reference/scripting-api/openspace.keyframeRecording.html#keyframerecordingsavesequence-target) function - 
1. It will silently fail if a full writable path is not supplied. So, in Linux, it should be somewhere user-writable. Something like `/tmp/myfile.osrectxt` would be fine, or a path like `/home/myusername/myfile.txt` should be fine.
2. On Windows, it will fail if a `\` backslash is used in the path - the path should be like `D:/mysequence.osrectxt`
3. The sequences are actually saved as valid `osrectxt` files. 