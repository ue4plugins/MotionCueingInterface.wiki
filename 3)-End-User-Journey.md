The end user will download the plugin from the Marketplace, from the Unreal Game Launcher. The user will then:

1- Open Unreal project and load the plugin

![image1](https://user-images.githubusercontent.com/50416206/57483908-c26a5780-7275-11e9-8b2f-b35bc9d7451f.png)

2- In a vehicle Blueprint, add a Motion Probe component

![image3](https://user-images.githubusercontent.com/50416206/57534386-ea0cfe80-730d-11e9-9df8-1181fca9ee84.png)


3- In a vehicle Blueprint, specify to the Motion Probe which object moves (any mesh component)



![image14](https://user-images.githubusercontent.com/50416206/57535447-3fe2a600-7310-11e9-8d4a-0d0d2d34826c.png)




4- Set the Motion Probe parameters

![image12](https://user-images.githubusercontent.com/50416206/57484274-97343800-7276-11e9-80a9-0072082444b4.png)

Done. Hit Play !

On BeginPlay, the motion interface will connect to the controller and start sending and receiving data to the controller.
On EndPlay, the motion interface will close the connection and perform cleanup if required


![image10](https://user-images.githubusercontent.com/50416206/57535450-4113d300-7310-11e9-9c8b-85681d6c7322.png)