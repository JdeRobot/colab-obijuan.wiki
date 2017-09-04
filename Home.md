# mBot and FPGA

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/fpga-mbot-01.jpg)

## Goal

Replace the electronics of the **mBot** educational robot by an **FPGA**, so that the robot can be controlled by **digital circuits**. Develop all the digital components needed for using the robot in hardware

## Materials

* [mBot](http://store.makeblock.com/product/mbot-robot-kit) educational robot
* [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) open FPGA board

## 2017-Sep-03

### Testing the motors

The mBot motors are DC. I need a driver for controlling them from the FPGA.  The prelimimnary test will be done with the [Edubasica board](http://www.practicasconarduino.com/edubasica/), that has the 293 driver for the motors. It a shield for the Arduino. The Icezum Alhambra board is compatible with arduino

Once the drivers has been tested, I've replaced the Edubasica board with my own **PCB driver board** (taken from an older robot). It only has the 293 chip and connectors.

I built a first mbot prototype with the **FPGA + driver board** and tested with this circuit in **Icestudio** (In the [01-Test-motors-sensors.ice](https://github.com/JdeRobot/colab-obijuan/raw/master/icestudio/01-Test-motors-sensors.ice) file):

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-01.png)

The motors are controlled with **2 buttons**. One is for turning the motors on/off. The other is for changing the direction: back and forward

Playing with the robot i detected **problems with the power supply**. I am not using the lipo battery included with the mbot because I do not have the headers for attaching then. Instead I've **split** the power: **4 AAA batteries for the motors** and **9v battery for the FPGA**

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-04.jpg)

The components in the "**ground floor**" are: 9v battery for the electronics, 4 AAA batteries for the motores, and the PCB with the motor drivers. The **FPGA board** is placed in the "**first floor**", as seen in the picture (The eyes on the FPGA chip are mandatory)

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-05.jpg)

There are **6 wires** for connecting the driver and the **FPGA**:
* **+5v**
* **GND**
* **Motor 1 Enable** (1 makes the motor turn, 0 stops it)
* **Motor 2 Enable**
* **Motor 1 direction** (It determines the motor rotation: clockwise or anticlockwise)
* **Motor 2 direction**

Now the motors are **working ok**, although they are **moving very fast**. A **PWM circuit** is needed (it will be designed later)

### Testing the sensors
