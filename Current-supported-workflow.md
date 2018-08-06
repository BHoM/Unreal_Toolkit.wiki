The visualisation tool for virtual reality in Unreal are for the moment limited to CFD results (The C# objects for this are situated in the CSV_Toolkit).

## Setup
 - Make sure that you have installed Unreal Engine ([Set up Unreal Engine](https://github.com/BuroHappoldEngineering/Unreal_Toolkit/wiki/unreal-engine))

 - Build the [BHoM](https://github.com/BuroHappoldEngineering/BHoM_Documentation/wiki/Installing-BHoM) the [CSV_Toolkit](https://github.com/BuroHappoldEngineering/CSV_Toolkit) and then finally the Unreal_Toolkit. This tutorial will assume that you are working out of Grasshopper. If that's the case the you need to build the [Grasshopper_Toolkit](https://github.com/BuroHappoldEngineering/Grasshopper_Toolkit) (See also [How to use the BHoM in Grasshopper](https://github.com/BuroHappoldEngineering/BHoM_Documentation/wiki/Using-the-BHoM)). 

 - The BHoM Unreal Project is in a zip file under Unreal_Toolkit\Eel\4.13, move it out, unzip it and open the uproject file with Unreal Engine 4.13. 

 - Now either open one of the example files on SharePoint or set up the connection in Grasshopper by dragging out a push node and a Unreal adapter node to the Canvas. You also have to create an Unreal Project BHoMObject in Grasshopper and specify all the relevant parameters. (This is the only type of object that is currently supported by the Unreal adapter.)

 - 


## Data to Unreal
 - An Unreal Project BHoMobject have been set up to hold all the data that is required to visualise a project in the enclosed Unreal Project. 