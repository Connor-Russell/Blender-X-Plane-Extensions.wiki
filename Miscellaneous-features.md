# Overview
The Blender X-Plane Extensions includes various miscellaneous features to improve development. These features can be found in the Sidebar (also known as N Panel) in the X-Plane Extensions tab. Additional feature requests are always welcome!

### Update All Materials
This reloads all materials and their images.

### Auto Low Poly Baker
This allows you to quickly bake high poly meshes to a texture on a low poly mesh. See [documentation](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/High-Poly-to-Low-Poly-Baker) for details.

### Update X-Plane Export Texture Settings
This updates the X-Plane export settings for each collection (textures, decals, etc) based on the materials used by objects in the collection.

### LOD Preview
This allows you to specify a distance in meters, and hide all objects that would not be visible at that distance in sim (not counting factors like user settings and screen resolution).

### Auto-Animation Utilities
These tools allow you to set up animations faster. There are two tools here: Generate Flipbook Animation, and Auto Keyframe Animation. Both operations are similar and share the same most of the same parameters.

##### Generate Flipbook Animations
X-Plane does not have a skinned animation capability as of this writing. It does however have show/hide animations. With a series of rapidly series of show/hide animations progressing through variants of an object that have deformations applied, you can create the visual illusion of skinned animations (like flipping through a book where each page has the next "frame" creating the illusion of motion). The Generate Flipbook Animation Operator allows you to do just this. It iterates through the frames, and for each frame it duplicates the object, applies the deformation, and configures the appropriate show/hide animations so this "frame" only shows at the appropriate time.

##### Auto Keyframe Animation
This operator simply iterates over the frames, and for each frame, keyframes the X-Plane animation, based on the given parameters.

##### Parameters
- **Autodetect:** Auto detects the frame range, and auto-sets the dataref values based on 0 being the starting frame, and `end frame / autodetect_fps`
being the dataref value for the final keyframe.
- **Autodetect FPS:** The frame rate used to calculate dataref values when using autodetect mode.
- **Start Frame:** This is the frame to start animating at.
- **End Frame:** This is the frame to end animating at.
- **Start Dataref Value:** This is the value of the dataref at the start frame.
- **End Dataref Value:** This is the value of the dataref at the end frame (dataref values are interpolated from start/end based on progress from start frame to end frame).
- **Loop Dataref Value:** This is the value used for looping the animation. Typically the same as End Dataref Value.
- **Keyframe Interval:** A keyframe (or flipbook animation "frame") will be added at this interval.
- **Apply Parent Transform:** This parameter applies only to Flipbook Animations. When apply the deformation, the parent will also be cleared and it's transformation applied. This is useful for situations such as Mixamo when the entire armature is.
