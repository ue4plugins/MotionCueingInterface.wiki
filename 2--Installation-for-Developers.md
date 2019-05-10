To test the MotionCueingInterface plugin, we will use a free demo project called Vehicle Game. From the Epic Launcher, under Learn tab, download the Vehicle Game project:

![image4](https://user-images.githubusercontent.com/50416206/57484993-8a184880-7278-11e9-8352-e6a0f77eab6a.png)

* Under the Vehicle Game project, create a Plugins folder and drag and drop the MotionCueingInterface code in it:

![image7](https://user-images.githubusercontent.com/50416206/57484999-8dabcf80-7278-11e9-8eab-bcd6655aa12d.png)


* Right-click on VehicleGame.uproject and regenerate the VS project files like so:


![image8](https://user-images.githubusercontent.com/50416206/57534376-e5e0e100-730d-11e9-9b61-7081cca3285d.png)
![image5](https://user-images.githubusercontent.com/50416206/57534381-e8433b00-730d-11e9-8454-53d55bfb2944.png)
![image3](https://user-images.githubusercontent.com/50416206/57534386-ea0cfe80-730d-11e9-9df8-1181fca9ee84.png)
![image2](https://user-images.githubusercontent.com/50416206/57534389-ebd6c200-730d-11e9-98c2-a9ff82f85a39.png)

* Open the VS solution VehicleGame.sln
* Make sure to set the VehicleGame as the StartUp project
* Set the solution configuration to “Development Editor” and platform to “Win64”
* Add the plugin name in VehicleGame.uproject
* Build and Run


The project should now open. The plugin will be already loaded and wont do much since its lacking the manufacturer API. Now what you want to do is find the vehicle and add the Motion Probe component to it. At this point you are the end user. Follow the end user journey, using the vehicle blueprint VH_Buggy. 