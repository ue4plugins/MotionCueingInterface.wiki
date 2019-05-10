The end user will download the plugin from the Marketplace, from the Unreal Game Launcher. The user will then:

1- Open Unreal project and load the plugin


2- In a vehicle Blueprint, add a Motion Probe component


3- In a vehicle Blueprint, specify to the Motion Probe which object moves (any mesh component)





4- Set the Motion Probe parameters





Done. Hit Play !

On BeginPlay, the motion interface will connect to the controller and start sending and receiving data to the controller.
On EndPlay, the motion interface will close the connection and perform cleanup if required
