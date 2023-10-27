### Trigger  
(Attribute) Event to trigger the specified effects on.  
Valid values:  
`Functional` - tool becomes functional  
`Powered` - tool becomes powered  
`Enabled` - tool is enabled  
`Activated` - tool function is activated via terminal or hotbar  
`LeftClick` - tool function is activated by player left click  
`RightClick` - tool function is activated by player right click  
`Click` - tool function is activated by either player click  
`Firing` - tool function is activated by any method  
`Hit` - tool is working on something somewhere in its effect volume  
`RayHit` - tool raycast hit something directly in front of the tool  

***
## Animation  
(Optional) Specifies an animation to trigger on a subpart. Any number of these can be specified.  
### Subpart  
(Required) Name of the subpart to apply the animation to. (Do not include the `subpart_`.)  
### Type  
(Required) Type of animation to apply.  
Valid values: `Rotate` - `Linear` - `Hide` - `Unhide`  
### Direction  
(Required for `Rotate` and `Linear`) A 3D vector defining the axis to move the subpart along or rotate it around.  
### Speed  
(Optional) Speed in metres/s (to move) or degrees/s (to rotate) the subpart.  
### WindupTime  
(Optional) Time in ticks to accelerate into the movement at the start of the animation (and out of it at the end).