# Motivation
OpenSpace [session recording](https://docs.openspaceproject.com/en/releases-v0.20.0/content/session-recording.html) needs us to record all the camera movements needed for smooth motion by actually performing the movements in real-time (as of version v0.20.0). The recordings produced in this manner can then be exported by using the "Output frames" option. But making all the camera movements perfectly often requires several tries, and sometimes may not work at all for more complex camera movements, especially for less skilled "OpenSpace pilots". This tool is a stopgap solution to automate the creation of session recording files. In a future release of OpenSpace, a feature for creating recordings from keyframes might be added, in which case this tool would no longer be needed.

### Comparison with OpenSpace's built-in 'Go to Geo' feature
The 'Go to Geo' lacks the following features which are implemented here:
* Maintaining or specifying a particular camera rotation, yaw and pitch
* Interpolating between times - for example, if we wish to move from noon in the USA to noon in India while maintaining shading. 

### References
1. https://github.com/OpenSpace/OpenSpace/discussions/3294
2. https://github.com/hn-88/openspace-scripts/wiki
3. https://docs.openspaceproject.com/releases-v0.20/content/session-recording.html#ascii-file-format

# Usage
0. You can download the Windows exe from the [latest release](https://github.com/hn-88/OSREC-interp/releases), or compile on any platform using the instructions in the [Readme](https://github.com/hn-88/OSREC-interp/blob/main/README.md).
1. Create input 'snapshot' osrectxt files in OpenSpace - make sure that the "Text file format" is checked and create a "snapshot" or "camera keyframe" by pausing all motion at a particular time and place in the scene, adjusting the camera position, and hitting the "Record" button followed immediately by the "Stop recording" button. This initial recording must have all the suitable layers and trails enabled or disabled as required, since only the camera position is picked up from the next "keyframe" osrectxt files.
2. Save several such short session recordings, one for each of the positions you want the camera to move through, noting that the camera would move in a straight line between keyframes. For example, if you want the initial position to be in Europe and the final position to be in India, you would probably need an intermediate keyframe over Africa or the Middle East to prevent the camera from moving "through" the Earth. Please note that only the last camera keyframe in the osrectxt file is considered, all the other lines in the appended osrectxt files are ignored.
3. Run the OSRECinterp.exe (or OSRECinterp.bin on *nix) program which first prompts you to choose a final output file, which would have all the camera positions concatenated. The next few prompts then ask you to choose the "keyframe" osrectxt files, one after the other, with the required run-time between each "keyframe". 

You can find some example "keyframe" osrectxt short session recording files at [this github link](https://github.com/hn-88/openspace-scripts/tree/main/user/recordings/OSREC%20tests).

More examples - of Saturn instead of Earth - including time interpolation with v2.0 are at [this link](https://github.com/hn-88/openspace-scripts/tree/main/user/recordings/OSREC%20Saturn%20tests).

# Capabilities of various versions
[v1.x](https://github.com/hn-88/OSREC-interp/releases/tag/v1.0) - This release can do only the concatenation of position + orientation "keyframes". The time information in subsequent keyframes is ignored.

[v1.1](https://github.com/hn-88/OSREC-interp/releases/tag/v1.1) - code refactoring to use a C++ class for keyframes

[v2.0](https://github.com/hn-88/OSREC-interp/releases/tag/v2.0) - supports simulation time increment from one keyframe to the next.

[v2.1](https://github.com/hn-88/OSREC-interp/releases/tag/v2.1) - adds a ui feature of "do not ask again", also code refactoring to use a ScriptKeyFrame class.

[v2.1](https://github.com/hn-88/OSREC-interp/releases/tag/v2.1) works with OpenSpace osrectxt recordings up to version 0.20.x only. For OpenSpace 0.21.x, please use [OpenSpace-Keyframe-concat](https://github.com/hn-88/openspace-scripts/tree/main/OpenSpace-Keyframe-concat) instead. 

(Upcoming) - v2.2 - option to save or read from an ini file with the sequence of filenames, durations, etc.

[v3.0](https://github.com/hn-88/OSREC-interp/releases/tag/v3.0) - supports interpolation of intermediate positions using spherical co-ordinates instead of cartesian, to mitigate the issue of "moving through" the object in focus. **Unfortunately, this feature introduces discontinuities in the camera position interpolation, hence development on this and the following features has been discontinued.**

(Upcoming) - v4.0 - option to "ease in, ease out" of movements instead of simple linear interpolation using an approximation of a spline.   

v5.0 - support for osrec files (and not just osrectxt files).

