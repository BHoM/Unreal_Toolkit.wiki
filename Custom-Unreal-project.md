
* Sockets are used to communicate with Unreal projects during run time. The type of BHoMObjects that are currently supported is very limited. You have to understand the Toolkit and write some code to make this work for a new type of project. 

### Instructions to set up custom Unreal project with sockets
* Launch the Unreal Engine and create a new project. Place an empty actor on the viewport and hit the blue "Edit Blueprint" button on the right hand side.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Unreal%20Wiki/Unreal%20Place%20Actor.PNG)


* A Blueprint screen will pop up. Now place the following components on the event graph. Make sure to create BHoM Socket variable and the port input must be larger than 8000 and equal to the port you have set in the UnrealAdapter in for example Grasshopper.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Unreal%20Wiki/Spawn%20Actor%20BHoM%20Socket.PNG)

* Once the socket is set, you can start getting the value of it. Populate your blueprint canvas with the following to extract the socket message.

![](https://github.com/BuroHappoldEngineering/BHoM_Documentation/blob/master/Images/Unreal%20Wiki/Get%20Socket%20Value.PNG)

