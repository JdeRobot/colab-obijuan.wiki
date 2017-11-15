# JDERobot-HW: mBot and FPGA

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/fpga-mbot-01.jpg)

## Goal

Replace the electronics of the **mBot** educational robot by an **FPGA**, so that the robot can be controlled by **digital circuits**. Develop all the digital components needed for using the robot in hardware

This is part of the [JDERobot-Kits HW project](http://jderobot.org/JdeRobot-kids)

## Materials

* [mBot](http://store.makeblock.com/product/mbot-robot-kit) educational robot
* [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) open FPGA board

## Log

### Testing the motors

The mBot motors are DC. I need a driver for controlling them from the FPGA.  The prelimimnary test will be done with the [Edubasica board](http://www.practicasconarduino.com/edubasica/), that has the 293 driver for the motors. It is a shield for the Arduino. The Icezum Alhambra board is compatible with arduino

Once the drivers has been tested, I've replaced the Edubasica board with my own **PCB driver board** (taken from an older robot). It only has the 293 chip and connectors.

I built a first mbot prototype with the **FPGA + driver board** and tested with this circuit in **Icestudio** (In the [01-Test-motors-sensors.ice](https://github.com/JdeRobot/colab-obijuan/raw/master/icestudio/01-Test-motors-sensors.ice) file):

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-01.png)

The motors are controlled with **2 buttons**. One is for turning the motors on/off. The other is for changing the direction: back and forward

Playing with the robot I detected **problems with the power supply**. I am not using the lipo battery included with the mbot because I do not have the headers for attaching then. Instead I've **split** the power: **4 AAA batteries for the motors** and **9v battery for the FPGA**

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
The robot comes with the **line follower v2.2 sensor**, which has 2 IR sensors. I did not find low level information about this sensor (schematics, voltages and so on), so I connected them to the MCore board (the ones that comes with the robot) and measured their outputs with the multimeter. The **IR sensor are digital** and their **output voltage is 5v**  

This board have an **RJ11 header** for connecting to the central board... but it also has 4 holes in line with the signals: GND, VCC, S1 and S2. I soldered a **4-pin header** for an easier connection to the FPGA board:

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-06.jpg)

Now the sensor board can be connected to the FPGA board for the tests. This is the **setting**. The two sensors are connected to **D11** and **D10** respectively, along with the VCC and GND signals

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-07.jpg)

For testing the sensors, the circuit [02-Test-sensors.ice](https://github.com/JdeRobot/colab-obijuan/raw/master/icestudio/02-Test-sensors.ice) is used. It connects directly the **IR sensors** to the **LEDs**, for assuring that they can be read from the FPGA

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-02.png)

In this **animation** the test is shown. A piece of **white paper** is used to test the sensor. **Initially** the sensors read **black** (as the distance to the ground is big). When the paper is under one sensor, it **reads 1** and both its **internal blue LED** and the **FPGA green LED** are **turn on**

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-08.gif)

Now it is time to **place the sensors** in the front of the robot, pointing to the floor.

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-09.jpg)

The **caster wheel** is located below the sensor board

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-10.jpg)

### Testing the line follower robot

Now we have all that is needed to start playing with the **line follower robot**. This is the **path** in the ground, made with **black duck tape**

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-11.jpg)

and this is the initial **icestudio circuit** for testing the robot ([03-Test-line-follower.ice](https://github.com/JdeRobot/colab-obijuan/raw/master/icestudio/03-Test-line-follower.ice))

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-12.png)

The motors are always set to **move forward**, by wiring to **1** the Motor_DIR pins. The **Left IR sensor** controls the **right motor**, and the **right IR sensor** controls the **left Motor**. That causes the robot to steer left or right trying to keep both sensor inside the black line.

This test can be seen on the following **youtube video**:

[![Click to see the youtube video](http://img.youtube.com/vi/pXAi8JN-Yng/0.jpg)](https://www.youtube.com/watch?v=pXAi8JN-Yng)

What is amazing about this robot is that... **there is NO software** :-)  No libraries. Only a **wired electronic circuit**, inside the FPGA

### PWM unit

The next step is to change the motor's speed by using a hardware **pwm unit**. There are two parameters that should be set: the frequency and the resolution. After some tests, the candidate is a **25Khz unit**, with a resolucion of 11 (Speeds from 0 (stoped) to 10 (maximum)). The frequency is 25Khz so that it  **cannot be listened by humans** (The human range is from 20Hz to 20Khz aprox)

This is the **test circuit 1** for cheking the **PWM unit** with one motor:

![](https://github.com/JdeRobot/colab-obijuan/raw/master/wiki/images/Test-13.png)

Initially the motor is **disable**. When the **SW2 button** is pressed, it is enabled. The current velocity is determined by the **module 11 counter**. It starts from 0 and is increased by one every time the **button SW1** is cliked. When it reaches ten and the button is clicked, it starts from 0 again

In this **video** a demo is shown:

[![Click to see the youtube video](http://img.youtube.com/vi/R4YVKaTDgS4/0.jpg)](https://www.youtube.com/watch?v=R4YVKaTDgS4)

Only **11 values** for the speed have been implemented: from **0** (motor stopped) to **10** (full speed, no pwm signal). The values from 1 to 6 are not enough for starting the mbot motor (for that reason an external torque with the hand is applied). From 7 to 10 is ok


