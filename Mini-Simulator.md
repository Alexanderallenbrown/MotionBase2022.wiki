# The Mini Simulator

## Construction of the Mini Sim

### Component List
* 1 Base Piece
* 1 Servo Holder
* 1 Top Platform
* 1 IMU/Arduino Holder
* 1 Aurdino Pro Micro
* 1 Arduino Uno R3
* 1 BNO055 IMU
* 1 Battery Connection
* 1 Mini Stewart Platform PCB Board
* 6 DM996 Servos
* 6 4 pronged 
* 6 1.75 inch threaded M3 Rods
* 12 M3 Mini Plastic Rod Ends (RC4WD)
* 40 M3 Bolts and Nuts
* 1 Arduino Shield

### Construction Steps
1. Begin by Securing the Arduino Uno R3 to the Base Piece. In order to do this it may be required that you remove the PCB Board from the top. Then using the 4 mounting points on the board and the 4 bolt holes on the underside of the base, secure the Uno to the base piece. 

![IMG_8797](https://user-images.githubusercontent.com/98836477/162629312-bbdb5525-e79a-4384-8193-f1f692a25af3.jpg)

2. Place the PCB board onto the UNO, being careful as the pins of the PCB board can easily be bent or damaged.

![IMG_8798](https://user-images.githubusercontent.com/98836477/162634101-d91963f3-adfa-4182-b6dd-fdd2b9fd991b.jpeg)

3. Next is to secure the servos to the servo base. In order to do this begin by placing a servo into one of the slots and then secure them by placing a nut into the slot on the backside of the holder and then working the bolt through the hole. Do this for all 4 holes, on each of the 6 servos. 

![ServoHoldingBase_stumpy with 1 Arduino](https://user-images.githubusercontent.com/98836477/162634412-067b13f2-918b-4b78-9411-0f2afd32223f.png)

4. Once all of the servos are connected the next step is to create the arms that will hold the platform. This is done by taking 2 of the Mini Plastic Rod Ends and 1 of the threaded M3 rods and screwing one of the rod ends into each of the threaded rods. 

![IMG_8808](https://user-images.githubusercontent.com/98836477/162635752-cefde4d7-4b5d-4507-a1cf-0f019e640ea6.jpeg)


5. Next is to secure the horns to the servos. This is done by taking the 4 pronged horns and removing 3 of the prongs. Then secure the rod ends to the last hole on the servo horn. Finally, place the horn onto the servo and then secure it onto the servo with the provided screws. Do this with all of the servos until there is a rod on each of the servos.

![IMG_8801](https://user-images.githubusercontent.com/98836477/162634862-80557879-e513-4e56-8f8c-67e88877f206.jpeg)
![IMG_8803](https://user-images.githubusercontent.com/98836477/162634846-e5f2b926-3ff0-4d01-8c1d-0e5a8b95e834.jpeg)

6. Next is to attach the rods to the platform. To do this place an M3 nut in the slots on top of the platform and then slide the M3 bolts into the rod ends and through the holes and into the nuts. Do this for all of the rods. 

![IMG_8805](https://user-images.githubusercontent.com/98836477/162635068-8cc4fe88-19da-42fe-8e2f-03f34c8a3bc7.jpeg)

7. Next is to assemble the IMU/Arduino Holder. The first step of this is to secure the IMU into its holder. Do this by sliding M3 nuts into the slots on the side and then placing the M3 nuts through the pre drilled holes on the BNO055. 

![Screen Shot 2022-04-10 at 3 00 51 PM](https://user-images.githubusercontent.com/98836477/162635385-b04cfaca-10ea-4c57-9cb4-7317a58c91fc.png)

8. The next step to secure the Arduino holder to the IMU holder is to place an M3 nut in the final hole on the IMU holder and then place an M3 bolt into the hole on the bottom of the Arduino holder and go down into the nut. Securing it firmly before placing the Pro Micro into its holder. 

![ElectronicsHolder2 v16](https://user-images.githubusercontent.com/98836477/162635493-b651d64d-8ace-4269-9b52-59756df41648.png)

9. The final step is simple. Slide the IMU/Arduino Holder onto the platform, and then take the servo holder and place it onto the base. Then using the holes in the base to guide the wires plug in the servos, and the construction of the mini simulator is complete!

![IMG_8806](https://user-images.githubusercontent.com/98836477/162635642-8a90c8e3-e667-4e1f-8b10-3a64d090405a.jpeg)

![IMG_8807](https://user-images.githubusercontent.com/98836477/162635676-8c99ed6a-88f0-41e4-885b-75c3d98f62c0.jpeg)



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






