# Common Settings
Many tools share common options. They are listed on this page for reference.

<div class="grid cards" markdown>

- [Mask Falloff](#mask-falloff)

- [Selection](#selection)

- [Even Thickness](#even-thickness)

</div>

---

## Mask Falloff
When two sets of data blend together there are often falloff controls. These can be found across normalMagic in tools such as [Normal Transfer](normal_tools/normal_transfer.md), [Surface Insert](mesh_tools/surface_insert.md) and [Surface Project](mesh_tools/surface_project.md).

### Masking Type
#### Boundary Edge Expand
Select vertices on the boundary edge and expand selection inwards with a linear falloff.

- **Expand Iterations:** How many iterations to expand mask inwards. 

![Expand Boundary](./assets/selection/expand_boundary.gif)


#### Boundary Edge Distance
Select vertices based on their distance to a boundary edge with a linear falloff.

- **Start Distance:** Distance at which vertices will get a value of 1.
- **End Distance:** Distance at which vertices will get a value of 0.

![Boundary Distance](./assets/selection/boundary_distance.gif)

#### Surface Distance
Select vertices based on their distance to the target geometry.

- **Start Distance:** Distance at which vertices will get a value of 1.
- **End Distance:** Distance at which vertices will get a value of 0.

![Target Distance](./assets/selection/surface_falloff.gif)

### Base Falloff
The falloff used for values between 0-1. Here it is being used in [Surface Project](./mesh_tools/surface_project.md):

![Base Falloff](./assets/selection/base_falloff.gif)

### Falloff Curve
Bias the selection towards 1. Here it is being used in [Surface Project](./mesh_tools/surface_project.md):

![Falloff Curve](./assets/selection/falloff_curve.gif)

---

## Selection
Often we'll want to limit the effects of modifiers to certain areas. The "Selection" section is the same for many tools. It allows for partial selection and, when normals are stored on face corners, hard boundaries.

- **Vertex Group:** Specify a vertex group to limit modifier's effect.
- **Face Group (Face Corner Selection Only):** Specify a vertex group that will have hard boundaries.
- **Material:** Limit the modifier's effect to a specific material.
- **Invert:** Invert selection.

Here we can see how **Vertex Group** and **Face Group** can be combined:

![Selection Demo](./assets/selection/selection.gif)

---

## Even Thickness
Many operations involve offsetting the surface of a mesh. These settings will determine how the offset is calculated.

<div class="grid cards" markdown>

- ![offset_even](./assets/offset_even/offset_even.gif)

- 
    - **None:**
    Points are offset the same distance regardless of face angles.  
    - **Simple:**
    Distance of offset is limited to attempt even thickness with neighboring faces. Matches Blender's native Solidify "Even Thickness" (since 2.1, see the [changelog](./changelog.md#210)).  
    - **Constraints:**
    Distance of offset is projected to attempt even thickness with neighboring faces.
</div>

### Constraints Options

- **Clamp Distance:** Limit offset distance to a multiple of specified distance. This keeps "explosion error" limited.
- **Boundary:** How to offset points on the mesh boundary:
    - **Normal:** No change in offset direction.
    - **Flat:** Flatten the offset direction at mesh boundaries.
    - **Boundary Angle:** Make offset perpendicular to angle of boundary edges. This exposes a setting for how many edges to check to gain an average boundary angle.

    See the "Constraint Boundary Shape" Solidify Pro example in the [examples file](./examples.md#solidify-pro).
    ![boundary_shape](./assets/offset_even/boundary_shape.png).



