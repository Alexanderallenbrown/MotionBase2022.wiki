## Why rFactor2
This game was chosen for 2 main reasons. The first is that the game has a plugin that allows for easy memory sharing of the cars telemetry. This means that accessing the cars accelerations and using those accelerations in the simulators code was relatively simple. The second reason for rFactor2 is the hope that in the future another project will be able to add the club's Formula Hybrid chassis into the game. This would enable the game to be used effectively as a driver development tool.

## Memory Sharing Plugin

In order to get the telemetry off of the car from rFactor2, it is important to first download a plugin called rf2SharedMemoryPlugin.plg . There are a few ways to get this plugin in the right place, however the easiest way that this project found to do this was by simply installing simhub and setting simhub up to work with rFactor2. This software is used by hobbists to create custom dashboards, and therefore uses the same plugin to receive data. Once simhub is installed and setup with rF2, the plugin should pop up when you start the game. So by opening the game and navagating to settings from the home screen, there is a plugin selection box in the bottom right, just ensure that the rF2MemoryShare plugin is both there and turned on.

## Getting Data from Plugin

To do this, follow [this link](https://github.com/TheIronWolfModding/rF2SharedMemoryMapPlugin) to download a python interpreter for the shared memory. What this is basically doing is creating a python version of the C code that is used to actually get data from the shared memory. Using this life becomes pretty easy to pull data from the game.

Once this folder is downloaded, the rf2Data.py is the file that is of most interest to this project. Grab this and make sure it is in the same folder as where the platformContorl.py code is. The next step is to create an instance of the rf2Data file in the platformControl.py code. Following this use the example laid out in MaxsCode called "TestingGettingData.py". This example makes it pretty simple to see how you can get the different data that you need for anything in rFactor2.

# Integration with platformControl.py

The final step in this process was to actually add the ability to move the platform along with the read signals from the game. 