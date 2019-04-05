### Installation instructions
* Clone, download and compile in the following order these BHoM repositories: BHoM, BHoM_Engine, BHoM_Adapter, BHoM_UI, CSV_Toolkit, Rhinoceros_Toolkit, Grasshopper_Toolkit.
* Install Unreal Engine v.4.19.2 via the Epic Games Launcher.
* Compile the repositories in this order: Unreal_Toolkit, Grasshopper and Rhino toolkits, in this order.

### Grasshopper-Unreal connection example

* Open the sample Grasshopper file and set up the Grasshopper definition:
      - Change the `Filepath` panel content to point to the downloaded folder
      - Some components may need to be re-instantiated depending on your version of the BHoM
      - Set all Boolean toggles to false
* Open the Unreal project ("VRtoolkit.uproject")
* Press the "Play" button in Unreal. You should see some red text in the upper right corner confirming that the socket has been created and ready to receive data.
* Turn on the GH toggles (called "Steps" 1, 2 and 3 in the GH script). Step 2 might take a bit of time. Step 3 actually sends the data.
* Geometry should show in Unreal. Unreal "play" can be stopped at this point.
* If the geometry is not showing, refresh the streamers:
     - Click on one of the assets representing the imported geometry. 
     - Under `Details` --> `Default`, click Refresh.


### Additional instructions
* [Setting up Unreal Engine](https://github.com/BuroHappoldEngineering/Unreal_Toolkit/wiki/unreal-engine)
* [Setting up a custom Unreal project](https://github.com/BuroHappoldEngineering/Unreal_Toolkit/wiki/Custom-Unreal-Project)
* [Illustration of the currently supported workflow](https://github.com/BuroHappoldEngineering/Unreal_Toolkit/wiki/Current-supported-workflow)
