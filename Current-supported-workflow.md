The visualisation tool for virtual reality in Unreal are for the moment limited to Nodes, Splines and Meshes.

## Setup
 - Make sure that you have installed Unreal Engine ([Set up Unreal Engine](https://github.com/BuroHappoldEngineering/Unreal_Toolkit/wiki/unreal-engine))

 - Build the [BHoM](https://github.com/BuroHappoldEngineering/BHoM_Documentation/wiki/Installing-BHoM) and the Unreal_Toolkit. This tutorial will assume that you are working out of Grasshopper. If that's the case the you need to build the [Grasshopper_Toolkit](https://github.com/BuroHappoldEngineering/Grasshopper_Toolkit) (See also [How to use the BHoM in Grasshopper](https://github.com/BuroHappoldEngineering/BHoM_Documentation/wiki/Using-the-BHoM)). 

 - The Unreal Project that is built for the BHoM is in a zip file under Unreal_Toolkit\Eel\4.13, move it out, unzip it and open the uproject file with Unreal Engine 4.13. 

 - Now either open one of the example files on SharePoint or set up the connection in Grasshopper by dragging out a push node and a Unreal adapter node to the Canvas. You also have to create an Unreal Project BHoMObject in Grasshopper and specify all the relevant parameters. The geometry inputs splines, meshes and nodes are specific Unreal BHoMObjects. 

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Unreal%20Wiki/Unreal_Adapter_Push_Grasshopper.PNG)

 - Then open the Unreal Project in the Unreal Engine, import the geometry that you want for your project. Recommend to use the .obj format if exporting from Rhino. Set the material of the geometry in Unreal to the M_BaseMaterial and place an instance of the geometry in the world centred on the Viewing table (Set location to (0,0,110). If you now name the Geometry Actor in Unreal the same name as the project in Grasshopper it will automatically follow your rotation and scaling. 

 - Now start playing in Unreal and you can send the information over from Grasshopper by activating the push component. The Project will automatically be put in to a save in Unreal. 

 - You can now load the project in to the world. Either by finding it in the list through the arrow keys on the keyboard or the left VR control. to load the project you simply press right on the left controller or the "spacebar" on the keyboard. The the project will build when you leave the Menu and go in to the Viewing mode. You do this either by pressing the right controller shoulder button or "M" on the keyboard. 

 - Now activate keyboard movement in the world by pressing "K" or teleport around using the left controller. If you're in VR you can rotate the model by going up to the table, hold your right controller over the table, press the trigger button and move your hand left or right. You can also scale the model between 1:1 and the Table scale by pressing the Left controller shoulder button or "G" on the keyboard before initiating the "K" keyboard movement.