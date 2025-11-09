I think it would be best if the h1's are folders, so you can close things you don't need, and its less overwhelming to work on
(example)
<img width="481" height="89" alt="image" src="https://github.com/user-attachments/assets/2f861398-a2da-475e-9b76-f53bdb1c8c91" />

# Projects
Project code files
## Project.Editor
Contains the code for the editor, will build a editor.dll to Assets.Editor

## Project.Example
Contains the code for the test project (currently called 'FeatureTestProject') and will build example.dll to Assets.Example

# Assets
Project asset files
## Assets.Editor
Contains all assets for the editor, including icons, presets, and the editor.dll to start from

## Assets.Example 
Contains all assets for an example game, including models, audio, etc, and the example.dll to start from

# Plugins
Anything in this folder should build to both asset project thingies for now, but should eventually be moved somewhere else on disc, where they can be loaded from the editor, if the user needs it for their project, and if so, be copied over and managed automatically.

## Plugin.DearImGui
Contains the DearImGUI plugin, building to both assets folders 

## Plugin.Windows.Audio
Currently 'WindowsNative'

# Engine
## Runtime
The runtime

# Launch Options
Any options we want that you can set as 'Set as default project' to automatically build everything we need 
## Launch.Example
The example project
## Launch.Editor
The editor