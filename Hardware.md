
The machine is made up of:

- 1x Raspberry Pi 3
- 1x 3.5 Inch (WaveShare) touchscreen 
- 1x DS18B20 Digital Temperature Sensor
- 1x DS1307 Real Time Clock
- 1x DC Motor with a Gear and Chain
- 1x Custom Designed Vintage Rapid Prototyped Frame (aka. Meccano)
- 3D Printed Enclosure For Electronics 

# Circuit Diagram

Below is a block diagram of the system. The heart of PerfecTea is the Raspberry Pi. This interfaces with a touchscreen to interact with the system, provides power (from a 5V 2A power supply), monitors the temperature of the water for optimal brewing (via T-Point), operates a DC motor to control brewing and keeps track of time via an external real time clock (rtc). The RTC allows the system to be run offline without relying on the internet for time information. 

![PerfecTea System Block Diagram](https://github.com/Charlie1qa/PerfecTea/blob/master/img/SystemBlockDiagram.PNG?raw=true)

Below is the circuit schematic:

![Schematic ](https://github.com/Charlie1qa/PerfecTea/blob/master/img/Schematic.png?raw=true)
# PCB
Pictures of the PCB 
![PCB Side](https://github.com/Charlie1qa/PerfecTea/blob/master/img/PCB_side.jpg?raw=true)

![PCB Isometric](https://github.com/Charlie1qa/PerfecTea/blob/master/img/PCB_isometric.jpg?raw=true)

# Chassis Design
The chassis of PerfecTea can be made out of anything, in our case we chose to use Meccano for the structure. The design closely follows typical filter coffee designs. 
![Meccano Structure](https://camo.githubusercontent.com/c8b21d4816249d13daab67a5dc94724bf8a05328/68747470733a2f2f692e696d6775722e636f6d2f5557566b63584b2e6a7067)

Below are the CAD files of our model, use these as a starting point for building your own:

![Front View](https://github.com/Charlie1qa/PerfecTea/blob/master/cad/Front.PNG?raw=true)
**Front View**

![](https://github.com/Charlie1qa/PerfecTea/blob/master/cad/Side.PNG)
**Side View**

![Top View](https://github.com/Charlie1qa/PerfecTea/blob/master/cad/Top.PNG)
**Top View**

![Back View](https://github.com/Charlie1qa/PerfecTea/blob/master/cad/Back.PNG)
**Back View**


# 3D Printed Enclosure for Electronics:
