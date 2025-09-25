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
with the fields being explained at [this 0.20 docs page](https://docs.openspaceproject.com/releases-v0.20/content/session-recording.html#ascii-file-format)


while the `02.00A` version are of the form
```
camera 0.006228199228644371 774974206.5832883 1294645.9902661634 23575893.384243816 12552813.246479854 -0.0018417835 0.51919925 0.8539234 0.03526251 0.0010560331 F Earth
```

The main changes are in the [session recording redesign commit](https://github.com/OpenSpace/OpenSpace/commit/438d6e3dddb856de2d110c0c92abba419db558df) of mid-October 2024.


# New functionality
OpenSpace 0.21 comes with a new `ShowComposer` [feature](https://docs.openspaceproject.com/latest/about/releases/changelogs/0.21.0/index.html) which allows the creation of UIs with lua scripts. This could possibly be used along with api calls to [openspace.keyframeRecording](https://docs.openspaceproject.com/latest/reference/scripting-api/openspace.keyframeRecording.html#keyframerecordingkeyframes-target) or some other api calls to recreate the functionality of OSRECinterp without having to leave OpenSpace.