# The Mini Simulator

## Validation Efforts

### How was the validation done?

This validation partially relied upon the work done by previous years students and partially on new ways of interpreting the algorithm. One of the issues that occurred initially in the validation efforts was that the output of the Transfer Functions within the algorithm were reporting positions of the base rather that the accelerations that it was trying to produce. This was corrected with updated transfer functions as can be found in the "Washout Algorithm" page. Once the individual transfer functions that represented the high and low pass filters were created it was then possible to combine the two. This meant that the total acceleration of the system was now determined and could be compared to the actual accelerations occurring.

In order to find the actual accelerations that the system was experiencing an Arduino Pro Micro was used in conjunction with an Arduino BNO055, which is an IMU recorder, giving both angular position of the platform as well as the accelerations that it was experiencing. This was a relatively simple task to record the data, and once it was recorded it was then possible to compare it with the expected accelerations.

Below, the validation of the Mini Sim is presented and discussed for the X, Y and Z directions. 

### X Direction Validation

![X Acceleration Validation](https://user-images.githubusercontent.com/98836477/160201611-6aed75ef-cd06-4200-a965-bcd1b390906b.jpg)

One of the main things that can be immediately noted when reviewing the validation efforts is that generally the response time of the sim is not as fast as the washout is expecting it to be. The settling time of the model also appears to be faster than that of the actual system. In order to deal with this it is likely that the models zeta and w_n will be adjusted to try and more accurately represent the response. However, beyond this the system is actually doing quite well when comparing it with the expected accelerations from the washout algorithm. 

### Y Direction Validation

![Y Acceleration Validation](https://user-images.githubusercontent.com/98836477/160201624-c68caa7d-1848-4303-a79a-1843cacf4f16.jpg)

Similar to that in the X direction, the Y direction is struggling to keep up with the speed of the washout algorithm. It appears as though the system is just not able to fully keep up with what the washout algorithm was predicting. Again with this, the hope is that time will allow for adjustments to the washout algorithm that would allow the system to be able to more accurately represent the model. 

### Z Direction Validation

![Z Acceleration Validation](https://user-images.githubusercontent.com/98836477/160202718-2aeb5a7c-c8d9-4dc8-ad05-563375d4f4d1.jpg)

Finally, the Z direction validation is presented above. Here it is obvious that the system is simply not able to keep up at all with the model. In fact, there is almost no response from the system in the Z direction. This is in some ways to be expected as the system is designed using rotational devices to move the system, so their ability to "move" up or down is extremely limited. However, if time permits the algorithm for the Z direction should be reworked to try and optimize what the system is capable of doing. 

## Component List: 
All of these components are 3D printed and the STL files can be found in the Git

Top Platform: This is where the IMU and Arduino holder sits, as well as being the platform that actually moves in response to the servos.

![MiniPlatformBase v8](https://user-images.githubusercontent.com/98836477/160201285-994c8b47-2895-4fe8-99c3-a6e73880effb.png)


IMU/Arduino Holder: This Arduino and IMU are what give off data that explains exactly what the platform is doing. This allows for validation of the platform as there is an expected acceleration and this allows for true accelerations to be known. 

![ArduinoHoldersImage](https://user-images.githubusercontent.com/98836477/160200454-72de9ce3-fc93-4887-94bc-ab6192ef6b97.png)

Servo Holder: This is where the servos actually sit. All of the servos are held to the base with 4 M3 bolts. 

![ServoHoldingBase_stumpy](https://user-images.githubusercontent.com/98836477/160201178-bc23704a-0f66-41be-9b2a-dc504ce3239b.png)


Base: This holds the servos off of the ground to allow for there to be no movement of the base during use. This also holds the Master Arduino where the commands from the user are actually transmitted to the servos. 

![BaseWithArduinoHolderImage](https://user-images.githubusercontent.com/98836477/160200936-ea1d1444-3d06-4387-9523-a3025058f4ff.png)






