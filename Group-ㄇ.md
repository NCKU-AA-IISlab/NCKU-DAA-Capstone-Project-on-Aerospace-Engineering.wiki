Group ㄇ's report.

----------------------------------------------------------------

20181001

Process of installation

`sudo apt install git`

`git clone https://github.com/ArduPilot/ardupilot`

`cd ardupilot`

`git submodule update --init --recursive`

`Tools/scripts/install-prereqs-ubuntu.sh -y`

`. ~/.profile`

## Remember to logout and login here to make it permanent
## (logout means close your terminal)

After restart your terminal:
 
`cd ardupilot/ArduCopter`

`sim_vehicle.py -w`

## Press Ctrl + C here to kill the sim_vehicle.py

`sim_vehicle.py --console --map`

## Then it should work :)

![](file:///home/leo/Pictures/Capstone%20Project%20on%20Aerospace%20Engineering/1001-1.png)
---------------------------------------------------------------------
