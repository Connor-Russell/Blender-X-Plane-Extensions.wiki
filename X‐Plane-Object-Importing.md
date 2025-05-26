# X-Plane Object Importing
The X-Plane Extensions plugin offers the ability to import X-Plane .objs. The import capability is fairly basic - the .obj data is not intended to store data for development. Consider this .obj importer as a last resort if you don't have access to the original blender file.

Please keep in mind, just because you *can* import an object does not mean that copyright does not apply! Consult licenses, and use the importer responsibly!

# Usage
To import an object, simply go to the Blender file menu, choose the import option, then choose "X-Plane Object (.obj)". After importing, you will likely need to reconfigure file paths for the texture, then choose to "Update Material" to show the changes. Some things to keep in mind:
 - Vertices are not deduped (i.e. you will likely want to merge vertices by distance before attempting to move the model
 - Many material parameters are not yet imported
 - The animation hierarchy is incredibly messy, but fairly accurate. This is due to copying the *actions* needed to create the animations into Blender.