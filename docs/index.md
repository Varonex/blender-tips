---
hide:
- navigation
---
# Blender Tips

This page features a series of shortcuts and useful elements for blender. It is really a cheatsheet that won't detail much.

!!! tip "Plugins"
	 - `Loop Tools` : Easy & fast clean loops.
	 - `Bool Tool` : Better CSG tools.
	 - `Extra Mesh Object` : More primitives.
	 - `Extra Curve Object` : More curve types.

## Legend

- `A` : Press A
- `A + B` : Combo of A & B
- `{A, B}` : Tuple of possible keys. Use A, B or A + B (= every combinations).
- `A` : Press A
    - `B` : Then in the same mode, press B.
    - `C` : Instead of pressing B (upper line), you can also press C for something else.
- `[A]` : Hold A.
- `A|B` : A or B.

## General purposes

- `T` : Toolbar
- `N` : **Properties** ⭐
- `F2` : Rename active object
- `F3` : Search
- `Ctrl + Tab` : Mode pie menu
- `Z` : Shading pie menu (Solid, Wireframe, Material Preview, Rendered)
- `Shift + R` : **Repeat last action** ⭐
- `Ctrl + Space` : Focus on window
- `Ctrl + S` : **Save** ⭐
- `Ctrl + Z` : **Undo** ⭐
- `Ctrl + Shift + Z` : **Redo** ⭐
- `F9` : **Adjust last operation** ⭐

### Instantiations

- `Shift + A` : **Add object/node** ⭐
- `X`|`Delete` : **Delete** ⭐

### Duplications

- `Shift + D` : **Duplicate** ⭐
- `Alt + D` : **Duplicate linked** ⭐

### Visibility

- `H` : **Hide** ⭐
- `Alt + H` : **Unhide all** ⭐
- `Alt + Z` : **Toggle xray** ⭐

### Annotate

- `D + LMB` : Draw
- `D + RMB` : Erase

## Navigation

- `Numpad /` : **Isolate** ⭐
- `Numpad 0` : Camera
- `Numpad .` : Focus
- `Numpad {1, 3, 7}` : **Front / Right / Top view** ⭐
    - `Ctrl + Numpad {1, 3, 7}` : Opposite views (Back / Left / Bottom)
- `Numpad 5` : **Toggle Perspective / Orthographic** ⭐
- `~` (or `²` on AZERTY) : View pie menu
- `+` : Zoom
- `-` : Dezoom

## Cursor

- `Shift + S` : **Open menu to relocate the cursor** ⭐
- `Shift + RMB` : **Relocate cursor at desired position. Hold `[Ctrl]` if you want it to align to the grid** ⭐

## Selections

- `LMB` : **Select** ⭐
- `A` : **Select all** ⭐
- `Alt + A` : Deselect all
- `[Ctrl + LMB] + Drag` : **Select multiple** ⭐
- `B` : Box select mode
- `C` : Circle select mode
- `[Ctrl + RMB] + Drag` : **Lasso select** ⭐
- `Ctrl + I` : **Invert selection** ⭐

## Transformations

### Tools

- `G` : **Move** ⭐
- `R` : **Rotate** ⭐
    - `R` : Trackball
- `S` : **Scale** ⭐
- `Ctrl + M` : Mirror
- `O` : **Toggle Proportional Editing** ⭐

***

- `[Ctrl]` : **Snapping** ⭐
- `[Shift]` : **Precision** ⭐

### Axes selection

- `{X,Y,Z}` : **On global X,Y,Z axis** ⭐
    - `Repeat upper selection` : **Transformation applies on local axes (press twice to switch to local)** ⭐
- `Shift + {X,Y,Z}` : **On all global axes except X,Y,Z** ⭐
    - `Repeat upper selection` : **Transformation applies on local axes (press twice to switch to local)** ⭐

## Object mode

- `Tab` : **Switch to Edit mode** ⭐

### Parenting

- `Ctrl + P` : Set parent (last selected object becomes the parent of all previously selected ones)
- `Alt + P` : Clear parent

### Clear transformations (:warning: Resets, does not apply !)

- `Alt + G` : Position
- `Alt + R` : Rotation
- `Alt + S` : Scale

### Transformations applications

- `Ctrl + A` : **Applies the desired transformation (:warning: Always apply Scale before beveling, adding modifiers, or exporting to Godot !)** ⭐

### Joining

- `Ctrl + J` : **Joins objects** ⭐

## Edit mode

- `Tab` : **Switch to Object mode** ⭐
- `M` : **Merge menu** ⭐

### Instantiations
- `Ctrl + X` : **Dissolve selected items** ⭐

### Selections

- `1` : **Vertex** ⭐
- `2` : **Edge** ⭐
- `3` : **Face** ⭐

***

- `Alt + LMB` : **Select edge/face loop** ⭐
- `Ctrl + Alt + LMB` : **Select edge/face neighboring ring** ⭐
- `Ctrl + LMB` : **Select shortest path (between active and clicked element)** ⭐
- `Shift + G` : Select similar menu
- `Ctrl + (+)`|`Ctrl + (-)` : **Select more/less** ⭐

***

- `L` : **Select linked geometry** ⭐
- `Ctrl + L` : Select linked menu

### Transformations

- `Alt + S` : **Move along normals** ⭐
- `Alt + Shift + S` : **To sphere** ⭐
- `Ctrl + Alt + Shift + S` : **Shear** ⭐
- `E` : **Extrude** ⭐
- `Ctrl + RMB` : **Extrude to cursor** ⭐
- `Alt + E` : **Extrusion menu** ⭐

***

- `I` : **Inset** ⭐
    - `I` : **On individual selection** ⭐
    - `O` : Outset
    - `Ctrl` : Move along normal

***

- `Ctrl + B` : **Bevel** ⭐
    - `MMB` : **Amount of detail** ⭐
    - `V` : **Vertices (or `Ctrl + Shift + B`)** ⭐
    - `P` : Profiles
    - `C` : **Toggle clamping** ⭐
    - `O` : Change outer mode (arc, patch, sharp)
    - `I` : Change inner mode (arc, sharp)
    - The associated menu is your best friend !

***

- `Ctrl + Shift + R` : Create supporting edges
- `Ctrl + R` : **Create edge loop** ⭐
    - `MMB` : **Amount of loops** ⭐
    - `C`|`Alt` : **Clamping** ⭐

***

- `G, G` : **Edge slide (percentage based by default)** ⭐
    - `C`|`Alt` : **Clamping** ⭐
    - `E` : Toggles even mode, which would be suitable to maintain proper distances (not percentage based)
        - `F` : Changes the reference distance based on an edge, in __even__ mode

***

- `K` : **Knife tool** ⭐
    - `C` : **Cut through** ⭐
    - `A` : Angles constraints
    - `S` : Show measures
    - `V` : Toggles xray

***

- `J` : Vertex connect path (cuts through existing faces, unlike `F`)
- `V` : **Rip** ⭐
- `Alt + V` : Rip fill

***

- `P` : Separate geometry menu

### Menus - Features a lot of useful tools

- `Ctrl + V` : **Vertex menu** ⭐
- `Ctrl + E` : **Edge menu (`Bridge Edge Loops`, `Mark Sharp`, `Mark Seam`, etc.)** ⭐
- `Ctrl + F` : **Face menu** ⭐

### Faces

- `F` : **Create face (or fill corner when one edge is selected)** ⭐
- `Ctrl + T` : Triangulate
- `Alt + J` : **Tris to quads** ⭐

### Normals

- `Shift + N` : **Recalculate normals** ⭐
- `Ctrl + Shift + N` : Recalculate inside normals
- `Alt + N` : Normals menu (`Flip`, etc.)

### UV / Shading (Low Poly & Godot)

- `U` : UV Mapping menu (Unwrap, Smart UV Project, Project from View)
- `Ctrl + E` : `Mark Sharp` / `Clear Sharp` (crisp edges with Shade Smooth)
- `Ctrl + E` : `Mark Seam` / `Clear Seam` (prepare cuts for UV unwrapping)