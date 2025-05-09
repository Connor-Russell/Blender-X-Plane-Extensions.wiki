# X-Plane Object Importing
The X-Plane Extensions plugin offers the ability to import X-Plane .objs. The import capability is fairly basic, largely limited to basic material params, geometry, and animations. Cockpit data is not imported, neither are most parameters, or properties such as whether geometry is draped.

Please keep in mind, just because you *can* import an object does not mean that copyright does not apply! Consult licenses, and use the importer responsibly!

# Usage
To import an object, simply go to the Blender file menu, choose the import option, then choose "X-Plane Object (.obj)". After importing, you will likely need to reconfigure file paths for the texture, then choose to "Update Material" to show the changes. Some things to keep in mind:
 - Vertices are not deduped (i.e. you will likely want to merge vertices by distance before attempting to move the model
 - Many material parameters are not yet imported
 - Some animations do not import correctly, I haven't yet fully learned how the XP animation system works