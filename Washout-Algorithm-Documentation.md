# Washout Algorithm 

## Theory
This filter is comprised of two main parts. The first is a high pass filter, this is what controls the "scoot" that will be referred to throughout this page. The second filter is a low pass filter, and this is what controls the "tilt" of the platform. The combination of these two filters allows the driver to experience an immediate and continued acceleration, unlike what would be possible if only one of these filters was present. Below the two filters are described in greater detail, and diagrams and figures are presented at the bottom of the page to clarify the meaning of these filters. 

### High Pass Filter -"Scoot"

This filter as mentioned before controls the scoot of the platform, but what does that mean. When the platform receives a command to produce an acceleration, let's say in the "x" direction, the first thing that happens is the scoot. So the platform will actually remain basically level with the ground, but it will move in the x direction. This feeling is designed to actually produce a true acceleration in the desired direction. So as the platform moves in that direction an acceleration is experienced, but then the platform is a long way from center, what happens if another acceleration is requested? So, the platform will scoot out to produce the initial acceleration, and then as the "tilt" (discussed more below) kicks in, the platform eases itself back to the center while still producing a tilt. This means that the platform is now back at center and is capable of producing another acceleration should one be requested. 


### Low Pass Filter - "Tilt"

This filter controls the tilt of the platform. So again, under a requested X acceleration, the scoot has moved the platform, produced the required acceleration and is now ready to move back to center. So how does the driver continue feeling some level of acceleration if the it is still required after the scoot runs out of room to move. That is where the tilt comes in. Using gravity, it is possible to simply tilt the driver over, and produce an acceleration on the drivers body. This acceleration is calculated using basic geometry and can be seen clearly in Figure __ below. With this tilt now in place, the driver continues experiencing the acceleration they requested and now the platform can return to center in preparation to begin this process all over again with a scoot. 


## Diagrams and Transfer Functions
### Block Diagram for High and Low Pass Filters
![High and Low Pass Filter Block Diagram](https://user-images.githubusercontent.com/98836477/155891020-8eb5144b-2c53-4bf3-bc45-f3ed325fc4f7.png)

### High Pass Filter Step Response
![ScootStepResponse](https://user-images.githubusercontent.com/98836477/155891681-18c6ec74-5d8e-469b-b521-679b7dcae897.jpg)

- Here the step response for the high pass filter can be seen. It is noted that in this example, that the response time takes almost 2 full seconds to respond to the desired input. It is hoped that with changes in the zeta and omega n variables, this response time will be significantly reduced. In order to have this scoot function work as intended it is important that the response time is significantly reduced. The effects of changing these zeta and omega values will be documented on the validation resources page. 

### Low Pass Filter Step Response
![TiltStepResponse](https://user-images.githubusercontent.com/98836477/155891687-aff04a2e-3a00-410a-8fdc-e2381826e287.png)

- Here the low pass filter response to a step can be seen. Perhaps the most important note on this image is that the response time is actually quite good. It is around .5 of a second, which combined with the scoot filter is pretty close to what would be desired. During the validation process, the omega and zeta values will be adjusted for the Low pass filter in conjunction with the high pass filter. It is hoped that their response times would be relatively similar as this is what would allow the acceleration provided by the platform to "feel" as realistic as possible. 

### Combined Acceleration Step Response
![CombinedStepResponse](https://user-images.githubusercontent.com/98836477/155891692-b1206182-9b6c-4d5b-abfd-a9271b69491e.png)

- Finally, this is the combined step response from the two filters. The yellow line is the most important here as this is the actual acceleration that the platform will experience, as a combination of both the low pass and high pass filters. In a perfect world this line would hit .25 and stay there until the request for acceleration is removed. This is not a perfect world though, so the goal of this project is to get that yellow line to be as close to perfect as possible. This is going to be largely done through changes to the zeta and omega values of both the high and low pass filters. It is likely that there will always be some drop-off in the total acceleration as the "crossover" between the high and low pass filters occurs, however by decreasing the response time of the high pass filter it is likely that it will be possible to minimize any drop-off that does occur. 
