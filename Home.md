Welcome to the ToolCore wiki!

This is a framework that reimplements and extends the functions of tools in the game Space Engineers. This allows for several improvements over vanilla:
* Improved performance with large numbers of tools running simultaneously
* Options for different shaped tool effect areas (cylinder, beam, etc.)
* More options for animations and particle effects

Tool properties are defined in the sbc files, no C# required. Block tools should be of __Conveyor Sorter__ type, to avoid vanilla tool code still running in the background.