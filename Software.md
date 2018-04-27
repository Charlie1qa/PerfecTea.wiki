# Flow Diagram

![alt text](https://i.imgur.com/Fow0LjU.png)

The Flow diagram shows the overall structure of the code used and the interface paths which the user would follow as well as all of the Logic checks carried out by the system while it is in operation. The left of the Flow diagram describes the main operation of the system concerned with making a your perfect cup of tea. The right of the flow diagram is related to the ancillary operations of the PerfecTea system which include instructions and if you ever get lost while making your perfect cup of tea.

In order to keep the date and time  settings as accurate as possible a real time clock is included in the system which will maintain timer continuity even if the PerfecTea system is disconnected from its main power source.The clock used is the DS1307  circuit. The instructions for integrating the real time clock can be found at: https://www.raspberrypi.org/forums/viewtopic.php?t=85683

## Building the code

Once all the Software has been writen there are still a few things which have to be done. To build the software make sure you have build-essentials and qmake installed. If not on Linux systems, run sudo apt-get install qt5-qmake build-essential After that you can just build the software with:
```
qmake
make
sudo ./PerfecTea_GUI
```
sudo command when launching is needed because of the program needing elevated privileges to set the date and time at the initial startup.

To compile the motor scripts please install wiring pi and use the following command:
```
gcc -o NAME MOTORSCRIPTNAME.c -lwiringPi -lpthread
```

where NAME corresponds to either "up", "down", "zero" and MOTORSCRIPTNAME.c corresponds to either uppwm.c, downpwm.c, zeropwm.c respectively in PerfecTea/perfectea_gui/. Make sure the compiled scripts are in the same folder as the GUI.  
