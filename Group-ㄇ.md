Group ㄇ's report.

----------------------------------------------------------------

# 20181001 Installation of SITL Ardupilot

Code of installation

`sudo apt install git`

`git clone https://github.com/ArduPilot/ardupilot`

`cd ardupilot`

`git submodule update --init --recursive`

`Tools/scripts/install-prereqs-ubuntu.sh -y`

`. ~/.profile`

### Remember to logout and login here to make it permanent
### (logout means close your terminal)

After restart your terminal:
 
`cd ardupilot/ArduCopter`

`sim_vehicle.py -w`

### Press Ctrl + C here to kill the sim_vehicle.py

`sim_vehicle.py --console --map`

### Then it should work :)
![Fig.1](https://i.imgur.com/ViGeTkg.png)
---------------------------------------------------------------------
# 20181010 Using Gazebo Simulator with SITL

### The target this week is to use SITL and gazebo together and make a simulation flight of the drone.

### Follow the steps in this website
[Using Gazebo Simulator with SITL](http://ardupilot.org/dev/docs/using-gazebo-simulator-with-sitl.html)

It tells you how to install gazebo, after that 

### Follow the steps in the website below and do the "Usage" part
[Ardupilot Gazebo Plugin & Models] (https://github.com/swiftgust/ardupilot_gazebo)

when you finish, do the "COPTER (3DR IRIS)" in the "Help" part.

### It needs 2 terminals to open SITL and Gazebo, respectively 

If it works, good :)
But,There would be some unknown problems on setting the path of gazebo world
I came to the TA and got the solution: 

Go to "Home" folder and click "CTRL + H"
that will show the hidden files in it.
Then, open ".bashrc" and go to the bottom of the page
You may find a line of code:
`export GAZEBO_RESOURCE_PATH=~/ardupilot_gazebo/gazebo_worlds:${GAZEBO_RESOURCE_PATH}`
that is the path setting you just did in the "Usage" part
Add `#` before to make it a comment.

Then, the code for terminal that opens gazebo should be changed to
`gazebo --verbose worlds/iris_arducopter_demo.world`

It means you export the path for the  terminal  manually.

If you succeed, the screen will contain two windows
1. Gazebo: 3D world with a drone at the runway.
![Fig.1](https://i.imgur.com/zpNke0c.png)
2. SITL: 2D map view with a drone at the airport(?).
![Fig.2](https://i.imgur.com/7yZPoiZ.png)

Then,  you can type "help" in the terminal that opens SITL to see instructions available. Or you can just follow the steps below:

`mode GUIDED`
`arm throttle`
`takeoff 10` (or any altitude desired) 

### Go to Gazebo window and right-click on "iris_demo" and select "follow" to see your drone fly :)

### Go to SITL window and right-click on desired point on the map and select "fly to" to make it travel to that position.

after enjoying your flight, it's time to go home.

`rtl` return to launch.
# Plane Assembly
------------------------------------------------------------------------------------------
