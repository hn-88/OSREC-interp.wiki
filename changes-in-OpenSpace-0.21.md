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

# New functionality
OpenSpace 0.21 comes with a new `ShowComposer` [feature](https://docs.openspaceproject.com/latest/about/releases/changelogs/0.21.0/index.html) which allows the creation of UIs with lua scripts. This could possibly be used along with api calls to [openspace.keyframeRecording](https://docs.openspaceproject.com/latest/reference/scripting-api/openspace.keyframeRecording.html#keyframerecordingkeyframes-target) or some other api calls to recreate the functionality of OSRECinterp without having to leave OpenSpace.