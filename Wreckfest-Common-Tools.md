# Prerequisite
You'll find a wreckfest Panel in the right menu of the 3D View (N shortcut). In this you'll find most of the tools and informations. Before using the exporter its better to check your Wreckfest path in the Addon Setting panel. If not set correctly, all the operator related to wreckfest tools (like build_asset.bat or bagedit) will not work
# Tools
## Wreckfest Wrapper Node
The Wreckfest Wrapper Node is a Shader Node that allow you to set the textures of your materials, with a wreckfest naming display.
It use a Principled BSDF shader in the end for maximum compatibility, and try to show your model in blender as close as it should appear in wreckfest   
**Where to Find :** in the material node graph, do Shift+A -> Wreckfest -> Wreckfest Wrapper  
**OR**   
Add -> Wreckfest -> Wreckfest Wrapper.   

## Wreckfest Custom Data
Set wreckfest custom data, to handle collision models, visibility, and other technical stuff.
An easy to use tool, where you just have to set the custom data to True, False, or select Unset if you want to remove the data.   
**Where to Find :** select an object, Right Click -> Wreckfest -> Manage Custom Data

## Wreckfest Exporter
Export your scene into a .bgo3 file. First, select Set Path & Export, select your file in the export window, when you valid, the addon store the path into your .scene file. And then, you just have to use direct export to export the scene into the previously set path. You can change the path at any moment by using Set Path & Export again.   
**Where to Find :** show your side menu (Shortcut : N) and go into Wreckfest Panel. Into the Export SubMenu

## Wreckfest Physical Material
Rename your material with the selected physical material. Select the physical material you want (the list is created from Wreckfest .suse files), and then press Apply   
**Where to Find :** go into the material menu of the active object, select the material you want to rename, find the "Wreckfest Material Tools" sub menu below. Open the drop down.