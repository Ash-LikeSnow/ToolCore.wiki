For ToolCore to recognise and load your tool definition, you will need to point it at the definition file.
You do this by creating a file called `ToolCoreFiles.txt` in your mod's `Data` folder. In this file, you will want to specify the filenames of the SBC or XML files containing your tool definitions, one per line like so:
```
TestTool1.sbc
TestTool2.sbc
```

Ensure this file and your definition files are all directly in the `Data` folder of your mod.