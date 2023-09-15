### `ToolType`
What type(s) of tool this is - if multiple, the user will be able to switch between modes.

Valid values: `Drill` - `Grind` - `GrindDrill` - `Weld` - `WeldDrill` - `WeldGrind` - `Multi`

***
### `EffectShape`
Shape of the area affected by the tool.

Valid values: `Sphere` - `Cylinder` - `Cuboid` - `Line` - `Ray`
* Note: `Line` will hit everything along its path, `Ray` will only hit the first item in its path.