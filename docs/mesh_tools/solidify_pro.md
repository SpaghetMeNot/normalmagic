# Solidify Pro

![Solidify Pro Icon](../assets/icons/solidify_pro_5.png){ width=128 }

**Solidify Pro** offers several advantages to Blender's [Solidify Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/solidify.html):

1. Custom normal support.
2. Edge loops.
3. Custom profile control.
4. Inset control.
5. More creasing control on the rim.
6. Match Boundary normals.
7. UV settings.
8. Front/Back/Rim exclusion/output attributes.

## Examples
Be sure to check out the [examples file](../examples.md) to see Solidify Pro in action.

![solidify_pro_examples](../assets/examples/solidify_pro.png)

## Current Limitations
Not all the settings of Blender's native "Solidify" modifier have been replicated yet. The notable exclusions are:

- Cannot solidify edges with more than two faces. This is possible with "Complex" mode in the native modifier. ![3faceedge](../assets/solidify_pro/3_face_edge.png)
- Float control of **Bevel Weight** on the solidified edges. Existing bevel weights can be carried over to the rim using the [Bevel Weights](#bevel-weights) panel, or bevel weight can be set on/off by using the output attribute ***Boundary Edges***. This attribute can then be specified in a subsequent bevel modifier.

## Options

- **Thickness:** Thickness of solidify operation.
- **Offset:** Offset the thickness from the center.
- **Direction:** Direction to extrude:
    - **Normal:** Normal stored on geometry. Will use custom normals if they exist.
    - **True Normal:** Geometric normal (ignores custom normals).
    - **Custom:** Custom direction (Specify).
- **Even Thickness:** Method for calculating even thickness. See [even thickness settings](../common_settings.md#even-thickness) for more information.

![even_thickness](../assets/offset_even/offset_even.gif)

### Output Geometry
In this section you can choose which parts of the solidify operation to keep.

!!! tip "Offset Surface"
    If you only plan on keeping the front/back of the solidify operation, consider using [Offset Surface](../mesh_tools/offset_surface.md) as it's much faster.

![groups](../assets/solidify_pro/groups.gif)

### Inset

Inset the front or back faces from their boundary edge.

- **Amount:** Distance to inset faces.
- **Edge Falloff:** Falloff distance from the edge of the inset. Use to smooth errors at the edge of the inset.
- **Scale:** Scale faces around their average position. More stable than insetting but can be harder to control.

### Rim Geometry

Control the shape of the geometry created along the rim.

- **Rim Profile:** Shape of the rim profile:
    - **Linear:** Flat rim with even edge loops.
    - **V-Shape:** Specify an angle for a "v-shape" profile.
    - **Round:** Round profile with even edge loops.
    - **Custom Curve:** Provide a curve object to apply as a rim profile.
- **Invert:** Invert the height of the profile.
- **Reverse:** Reverse the profile curve (swap left/right).

#### Profile Geometry
- **Profile Height:** How height is calculated along the rim profile:
    - **Consistent:** Rim profile is consistent height based on the specified thickness.
    - **Relative:** Rim profile will scale locally based on the distance between points.
    - **Specify:** Specify a value for profile height.

### Crease

Apply crease values to the rim.
- **Front:** Crease value to apply on the front boundary.
- **Back:** Crease value to apply on the back boundary.
- **Rim Crease:** Method for creasing perpendicular rim edges:
    - **Edge Angle:** Apply creases by edge angle.
    - **Signed Edge Angle:** Apply creases by convex/concave angles.
    - **Vertex Crease:** Use vertex crease values for edge creases.
- **Rim:** Crease value to apply to selected rim edges.

### Bevel Weights

Control how existing bevel weights are handled. Bevel weights on the original mesh are kept on the front and back faces.

- **Edge Weight Name:** Name of the edge bevel weight attribute (default `bevel_weight_edge`).
- **Rim Weights:** How to set bevel weights on the rim edges:
    - **None:** No bevel weights on the rim.
    - **Extend:** (Default) Extend bevel weights from the boundary across the rim.
    - **From Vertex Weights:** Use vertex bevel weights to set the rim's edge weights.
- **Vert Weight Name:** Name of the vertex bevel weight attribute (default `bevel_weight_vert`). Used by "From Vertex Weights".

### Normals

Control normals and sharp edges.
- **Mark Sharp:** Mark solidified edges sharp.
- **Profile Angle:** Angle along the profile curve to mark sharp (along the rim).
- **Rim Angle:** Angle to mark sharp across the rim.
- **Extend Sharpness:** Extend sharp edges across the rim.
- **Match Boundary Normals:** Match normals along the rim boundary. Requires at least one edge loop.

### Materials

Set the material of the rim faces.

- **Rim Material:** How to set the rim material:
    - **Transfer:** (Default) Rim faces use the material of the faces they're attached to.
    - **Index:** Set a material index for rim faces.
    - **Specify:** Choose a material for rim faces.

### UVs

Choose whether and how to generate UVs on rim faces.

- **Rim UVs:** How to generate UVs along the rim:
    - **None:** (Default) Don't generate UVs on the rim.
    - **Original:** Keep the UVs from the input mesh.
    - **Ribbon:** Generate ribbon UVs along the rim.
    - **Flat:** Generate flat UVs on the rim.
- **UV Map:** Name of the UV map to store rim UVs in.
- **Scale:** Scale generated UVs.
- **Offset:** Offset generated UVs.

### Selection

Which faces to solidify. See [selection settings](../common_settings.md#selection) for more information.