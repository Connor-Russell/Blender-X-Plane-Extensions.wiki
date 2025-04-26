# Overview
X-Plane lines are primarily made of several S_OFFSET commands, and START/END_CAP commands, and material commands. S_OFFSET commands define layer position, left/right coordinates for the line sides, and a center texture coordinate allowing you to offset the line laterally. START/END_CAP commands are similar, but they also define top and bottom texture coordinates for the cap.

When working with lines, it is important to remember that you are not creating geometry, rather you are selecting a *part* of the texture for the line. As such, all segments and caps must have a uniform texture scale, and cannot be rotated (geometery, or UVs)

To implement S_OFFSET and START/END_CAP commands, planes are used. We consider S_OFFSET commands (those that define the core geometry) **Segments** and START/END_CAP commands **caps**.
# Segments
Segments are created with a plane object. The effective scale of UVs must be uniform. The left side should be on the negative X, and top on the positive Y. Their layer is determined with their Z position. As you would expect, segments are higher than other segments if their Z position is higher. 
# Caps
Caps are nearly identical to **Segments**, with three primary exceptions.

First, the top and bottom UV coordinates of the plane are used for the top and bottom the cap.

Second, caps are "children" of segments. There can only be one type of cap per segment. To become properly "parented", simply place them at roughly the same Z position. This is done simply for simplicity vs having to deal with a parenting hierarchy.

Third, as children of segments, caps share the same *width* as their cap parent. Because the width is inherited from the parent, your UV X scale *can* be different than that of the other segments, though this is strongly discouraged in case behavior changes in the future.
# Materials
Of course, lines are just geometry without materials. The material for each line is defined by the [X-Plane Material Properties](https://github.com/Connor-Russell/Blender-X-Plane-Extensions/wiki/X%E2%80%90Plane-Materials) contained in the material that is assigned to the segments.
# Export Config:
In the Scene tab of Blender, under the X-Plane Line Settings, you can enable or disable exporting a collection as a line. You can also set the following properties:

**Name:** This is the name of the line. This is a path that is relative to the Blender file, so paths such as ../MyLine.lin are valid.

**Mirror:** Whether to mirror the line. This removes texture stretching distortions, but if your line has text, it may be reversed

**Segment Count:** Whether to subdivide this line into segments (and how many). If cut into segments, the textures will be stretched so that the end of a line is always on a segment edge.
# Tips
- Keeping the same UV scale can be difficult. I personally add a plane at the scale I need, then use [Blender's Vertex Slide](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/vertex/slide_vertices.html) to move the plane's edges where I need them, without accidentally changing the UV scale.