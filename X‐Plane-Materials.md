# Overview

X-Plane Materials use a PBR Metallic Roughness format. The Blender X-Plane Extensions addon allows you to configure materials for X-Plane assets in the material properties, and provides a near-WYSIWYG preview of these materials.

# Modes

Materials can operate in one of three modes:
- **Legacy:** The **metalness input** is unused. This is what was used in X-Plane 10 and is used by some legacy assets
- **Normal Metalness:** The **metalness input** control controls metalness
- **Normal Translucency:** The **metalness input** controls the translucency of the texture. Translucency means it will be illuminated by light sources behind it, like a leaf. This is similar to Blender 5.2's thin wall shader.

# Textures

X-Plane Materials can have the following textures
- **Albedo:** The base color and opacity.
- **Normal/Material:** X-Plane supports **combined** normal and material maps *or* **separate** normal and material maps.
    - Normal maps are always tangent space, using the OpenGL convention. The Z component is not used.
    - **Combined Normal/Material Maps:**
        - Supported on all assets
        - A single normal texture is used for normals and materials. R and G are used as normals, B is used as the **metalness input**, alpha is used as **glossyness** (that is, 1-roughness).
    - **Separate Normal/Material Maps:**
        - Supported only on .objs
        - The normal texture is used for normals. Only it's R and G channels are used
        - The material texture is used for roughness and metalness inputs. The R channel is used as the **metalness input**, the G channel is used as **glossyness** (that is, 1-roughness)
- **LIT:** This is the emissive texture (note it does not illuminate it's surroundings). Note: Due to X-Plane 12.4.4's sparse virtual textures, thtere is no need to downscale these vs the albedo
- **Control:** This is used to control the usage of decals (using their modulator key specifically). R controls decal 1, G controls decal 2 (specific to that channel, i.e. G controls the 2nd albedo and 2nd normal, not just the 2nd albedo)
- **Weather:** This controls how weather effects are applied on the texture. R controls wetness, G controls standing water, and B controls snow. The alpha is unused and may be omitted.

# Weather

X-Plane materials can operate in one of four modes for weather:
- **Weather Default:** X-Plane automatically applies weather effects. Snow will be added based on normal and albedo color, wetness/standing water is skipped.
- **Weather Texture:** The weather texture is used to control weather effects. R controls wetness, G controls standing water, and B controls snow. The alpha is unused and may be omitted.
- **Weather Transparent:** The weather effects of whatever is behind it is used. **Important:** This is done in SCREENSPACE! So using it on 3D assets will result in the weather effects SHIFTING independant of the assets as the camera moves due to perspective! Use only on draped assets.
- **Weather None:** Disables all weather effects on the asset (similar to weather texture with a black texture, but on draped elements, this applies at full strength when the albedo is > 0, whereas the weather texture's strength is tied to the albedo opacity)

# Decals

X-Plane materials may have decals. The name is misleading as a decal implies something like a sticker - X-Plane decals are instead more like a detail texture (and this is how LR has started referring to them).

X-Plane materials can have 2 albedo decals, and 2 normal decals. Each albedo decal can have an RGB component and Alpha component. The alpha component may also be used to modulate the alpha of the base. The blending uses a proprietary formula, but generally, lower values lower the value of that channel, while higher values raise the value of that channel.

Where decals are applied are controlled by keying. Keying can apply the decal based on the albedo color or alpha, the modulator's value for this slot (R channel controls albedo and normal 1, G channel controls 2), or by a constant value. These keys can be intermixed, however the result can quickly become complex. Note all key values are normalized based on the highest value. Keying these properties requires testing in sim as decal blending is not WYSIWYG due to the proprietary nature of their blending

**Example:** If you have a decal with a constant key of 2, and a red key of -1, it will be fully applied to pixels with no red, and 1/2 applied to pixels with a red value of 255.

Each albedo decal has the following properties:
- **Projected:** Whether to project at a fixed scale, or simply tile based on UVs. Keep this off for 3D assets. When projected, the UVs are shared among all assets, making it good for aligning. **Note:** Projected decals currently suffer from bitrot artifacts near the edges of DSF tiles.
- **Tile Ratio:** If projected is off, how many times this decal repeats relative to the base texture
- **Scale X/Y:** If projected is on, this is the scale in meters of the decal. 
- **Dither Ratio:** How much influence this albedo's alpha has on the base albedo's alpha. **Note:** This cannot be keyed, it is applied to the whole texture
- **R Key 1:** How strongly the decal is brought in by red in the albedo
- **G Key 1:** How strongly the decal is brought in by green in the albedo
- **B Key 1:** How strongly the decal is brought in by blue in the albedo
- **A Key 1:** How strongly the decal is brought in by alpha in the albedo
- **Modulator Key 1:** How strongly the decal is brought in by the modulator
- **Constant Key 1:** How strongly the decal is brought in as a baseline
- **RGBA, Modulator, Constant 2:** The same keys as 1, but apply to the albedo alpha

**Normal Decals**: Normal decals are controlled identically to albedo controls HOWEVER they do not have a dither ratio, and they do not have a 2nd set of keys (since they don't have an alpha channel to control)

# Alpha Blending and Layer Groups

X-Plane materials can operate in one of three blend modes:
- **Alpha Blend:** The alpha is blended. Can lead to draw order artifacts, hiding elements behind it. Generally, reflections are also displayed wrong. Generally only good of draped elements.
- **Alpha Clip:** The alpha edge is hard, good for hard edges in a texture (think a chainlink fence). Does not suffer from draw order artifacts. On ground textures, can lead to excessive aliasing due to the hard edge
- **Alpha Hashed:** Individual *screen* pixels are either fully opaque or transparent, based on the alpha and a dither pattern. Current effect looks grainy, when DLSS is added in sim, this will allow for an appearance of blending, without the risk of layer group artifacts. Generally used for trees and other patterns where the change between solid and transparent is too high freqency to portray on screen (think how MSFS trees are faded around the edges).

For alpha clipped, you can control the level at which alpha is clipped. If a pixel's alpha is above this value, it is fully opaque, if it is below this value, it is fully transparent.

X-Plane materials can control the order they are drawn. Layer groups are ordered in the UI. Valid layer groups are:

Anything drawn *behind* and *after* something partly transparent (aka alpha blended) will be occluded, this is a longstanding issue with all rendering engines. This can be fixed with the "blended" layer group, which causes X-Plane to sort the geometry based on distance to render without artifacts. Additionally the blended layer group causes X-Plane to render reflections correctly.

For draped elements, this is simply the order elements are layed on the ground. i.e. you would want markings drawn above (or, on top of) pavement.

# Lighting Controls

Beyond simply applying a lit texture, you can control the brightness of the whole lit texture, and on objects, of individual parts. The brightness parameter controls how bright pure white in the lit texture is, in candelas.

On objects, while only one set of texture's is allowed per object, different materials with different local brightnesses can be applied to different blender mesh objects. For example, on a vehicle, you may want headlights that are brighter than dashboard lights. You can apply different materials and change the "Local Max Brightness" property on the material. This simply sets the local light level, if desired, you can control this local light level with a dataref. It's controls are:
- **Dataref:** The dataref that controls brightness
- **V1:** The value of the dataref when the texture is fully **dark**
- **V2:** The value of the dataref when the texture is fully **bright**
- **Brightness:** How bright the texture is when it is fully bright, in candelas

# Other Settings

X-Plane materials have some additional properties that do not fit cleanly in any of these categories, including:

- **Casts Shadows:** Whether this asset casts shadows. 
- **Surface Type:** Controls the surface type for collision (i.e. concrete, dirt, etc). If none, this asset will not affect phsyics.
- **Surface Is Deck:** If this is an object with a non-none surface, whether it is slightly thick so aircraft can land on, but also fly under, it
- **Polygon Offset:** A hacky way to control draw order. Don't use this. **TODO:** Why is this still exposed in the UI?

The Blender X-Plane Extensions addon also has properties that do not directly translate to X-Plane:

- **Preview Image:** Allows you to set a custom image, such as a color grid, for previewing in Blender. This does not affect export, it is simply for convenience.
- **Decals Linked:** Often times an albedo decal and normal decal will share keying and scale. This setting makes the corresponding decal slots (albedo 1 and normal 1, or albedo 2 and normal 2), sync their keying and scale values, and keep them synced when you change them. 

# Unsupported X-Plane Material Settings

- **Hard camera:** Configure in X-Plane2Blender's settings
- **BUMP_LEVEL:** Coming soon
- **TEXTURE_DETAIL:** Largely replaced by decals, behavior does not match LR docs
- **Tiling shader:** Only applies to polygon, is controlled there, and too complex to preview
- **Runway noise/markings:** Only applies to polygon, is controlled there, and too complex to preview