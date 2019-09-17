<img src="https://cdn-shop.adafruit.com/1200x900/964-00.jpg" width=600>

# Overview

XBee radios are a (relatively) easy way to communicate with your Arduino wirelessly in the same manner that you would through the Serial Monitor. Here's a quick explanation of XBee radios, taken from SparkFun's Xbee Buying Guide ([link](https://www.sparkfun.com/pages/xbee_guide)):  

_"According to Digi “XBee modules are embedded solutions providing wireless end-point connectivity to devices. These modules use the IEEE 802.15.4 networking protocol for fast point-to-multipoint or peer-to-peer networking. They are designed for high-throughput applications requiring low latency and predictable communication timing.“ So basically XBee is Digi’s own Zigbee based protocol. In layman’s term they are wicked cool, and fairly easy to use wireless modules."_

XBees can be used in various configurations with Arduinos. A typical setup is one XBee[5] connected with an XBee shield[4] to an Arduino Uno for the rover side, and an XBee USB Explorer connected to another XBee.

## Basic Setup:

Goal: Send commands from your computer through an XBee connected to an explorer board. The Computer-side XBee will send commands to an XBee attached to the shield on your Arduino and allow you to toggle the onboard LED. To do that, first set up the computer side of the link, then the Arduino side of the link.

### Computer Side:

<img src="https://cdn.sparkfun.com/assets/learn_tutorials/3/5/3/explorer-roundup_new.jpg" height=200>

XCTU software has multiple functions. It's primary function is to allow you to change settings on your XBee radios and update their firmware. These steps are how you ensure that your radios talk to each other and not other radios. The software also acts as a Serial Monitor that tells you what is happening on the 

1. Download XCTU Software for Linux from Digi's Install XCTU - Linux page ([link](https://www.digi.com/resources/documentation/digidocs/90001526/tasks/t_download_and_install_xctu_linux.htm?tocpath=Set%20up%20%20your%20XBee%20devices%7CDownload%20and%20install%20XCTU%7C_____2)). These instructions will place the `40002881_T.run` file in your Downloads folder.

2. Navigate to your Downloads folder via Terminal `cd ~/Downloads and mark the file as executable with command `chmod u+x 40002881_T.run`.

3. Run executable with command `./40002881_T.run` (Note: This might throw an error, continue on to the next step anyway). Running this file will start the XCTU installation.

4. Upon reaching the window that asks you for the install location, choose a location.
  * If this location has special permissions (ex. installing in `/opt`), you will need to do a bit more configuring (see next step).

5. Finish the installation (You can delete the .run file now if you wish). If you installed into a special permissions folder, follow these directions:


6. Open application through Desktop with command `sudo ./XCTU.desktop` while in your install location
* Note: If this does not work for you, cd to `/opt/Digi` and try running the open application command there

6. Follow Sparkfun's Exploring XBees and XCTU Tutorial to set up the XBee network ([link](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/starting-with-x-ctu)).

* When discovering XBee radio, if XCTU says to reset the radio, short pins 10 and 5 on the Adapter board ([source](https://www.digi.com/support/forum/39380/where-is-a-switch-reset-on-xbee-module)).
* XCTU Documentation ([link](https://www.digi.com/resources/documentation/digidocs/90001458-13/default.htm#concept/c_90001458-13_start.htm%3FTocPath%3D_____1))

### Arduino Side:
#### Sparkfun XBee Shield
<img src="https://cdn.sparkfun.com/assets/learn_tutorials/2/3/0/shield-assembled.png" width=300>

##### Arduino Uno
1. Follow Sparkfun's XBee Shield Hookup Guide ([link](https://learn.sparkfun.com/tutorials/xbee-shield-hookup-guide)). This guide provides a walkthrough of the shield and some example code. If you are constantly receiving data through serial monitor, see the Troubleshooting section below.

2. More example code is available at olinrobotics/learning-resources under `/xbee` ([link](https://github.com/olinrobotics/learning-resources)).

##### Arduino Mega

Due to the Mega's configuration of hardware and software serial-available ports, SoftwareSerial on the 2 and 3 pins doesn't work. To use this shield, you need to use different SoftwareSerial pins, and modify the shield electrically. Follow the instructions in the "Software Serial Note" in the step 1 tutorial for Unos (above), and modify the port numbers in the example code to match.

#### Sparkfun Wireless Motor Driver Shield

<img src="https://cdn.sparkfun.com/r/500-500/assets/parts/1/2/2/4/3/14285-01.jpg" width=300>

##### Arduino Uno
1. Follow Sparkfun's Wireless Motor Driver Shield Hookup Guide ([link](https://learn.sparkfun.com/tutorials/wireless-motor-driver-shield-hookup-guide/all)).

2. More example code is available at olinrobotics/learning-resources under `/xbee` ([link](https://github.com/olinrobotics/learning-resources)).

##### Arduino Mega
Due to the Mega's configuration of hardware and software serial-available ports, SoftwareSerial on the A0 and A1 pins doesn't work fully. You can receive data, but not send it from the computer side. To use this shield, you need to use HardwareSerial. Follow the above instructions for Arduino Unos, but use the HardwareSerial example code and switch settings.

## Using XBee with Terminal

For Linux Users, If you want to use the terminal to communicate with the robot rather than XCTU or the Serial monitor through a cable, follow Sparkfun's Serial Terminal Basics Tutorial ([link](https://learn.sparkfun.com/tutorials/terminal-basics/command-line-windows-mac-linux))

## Using XBee with Python
1. To communicate using XBees within Python, use the xbee library
  * Documentation at [pypi.python.org](https://pypi.python.org/pypi/XBee) & [python-xbee.readthedocs.io](https://python-xbee.readthedocs.io/en/latest/)
  * Useful tutorial at [Steven Erdmanczyk Jr's website](http://serdmanczyk.github.io/XBeeAPI-PythonArduino-Tutorial/)
## Using XBee with C++
To communicate using XBees from within a C++ program, you need to be able to read and write from serial ports. One library that enables this functionality is LibSerial.
1. Go to crayzeewulf's GitHub Repository for libserial and follow the instructions in the `README.md` ([link](https://github.com/crayzeewulf/libserial)) to install libserial.
2. Work through the tutorials in the LibSerial documentation ([link](https://media.readthedocs.org/pdf/libserial/latest/libserial.pdf)), or work with the example code in the `examples` directory of the libserial repository ([link](https://github.com/crayzeewulf/libserial/tree/master/examples)).

## Links:
[1]: Sparkfun XBee Buying Guide ([link](https://www.sparkfun.com/pages/xbee_guide))  
[2]: Rob Faludi Programming Arduino Wirelessly ([link](https://www.faludi.com/itp_coursework/meshnetworking/XBee/XBee_program_Arduino_wireless.html))  
[3]: Arduino Wireless Programming w/ XBee Instructable ([link](http://www.instructables.com/id/Arduino-Wireless-Programming-with-XBee-Series-1-or/))  
[4]: Sparkfun XBee Shield ([link](https://www.sparkfun.com/products/12847?gclid=CjwKEAjwh9PGBRCfso2n3ODgvUcSJAAhpW5osXy10xGx8CWdVd5FsGMyRSWp2XkIQlIDqiHFfaVk8xoCTlrw_wcB))  
[5]: Mouser XBee Pro S3B ([link](http://www.mouser.com/ProductDetail/Digi-International/XBP9B-XCWT-002/?qs=bzXpJip73spEyMhmjuoP5w%3D%3D&gclid=CjwKEAjwh9PGBRCfso2n3ODgvUcSJAAhpW5oVDqlDysG84re2l3V9UD49cnvlc904QLzBLGSuZqFGhoC5j7w_wcB))  
[6]: Sparkfun XBee Explorer USB ([link](https://www.sparkfun.com/products/11812))
[7]: XCTU Software Installation ([link](https://www.digi.com/resources/documentation/digidocs/90001526/tasks/t_download_and_install_xctu_linux.htm?tocpath=Set%20up%20%20your%20XBee%20devices%7CDownload%20and%20install%20XCTU%7C_____2))
[8]: Digi Forum PC-XBee c++ Communication Thread ([link](https://www.digi.com/support/forum/39421/pc-xbee-c-communication))
[9]: Arduino Forum XBee Arduino Thread ([link](http://forum.arduino.cc/index.php?topic=383874.0))

## Troubleshooting:
* [Common XBee Mistakes](https://www.faludi.com/projects/common-xbee-mistakes/) - A list of possible bugs by some guy named Faludi
* [Topic: XBee Pro Constantly Streaming Data](http://forum.arduino.cc/index.php?topic=239485.15) - A forum topic about an issue with XBee Pros
* [Topic - XBee Pro XSC 53B Unable to Enter API Mode](https://www.digi.com/support/forum/6667/xbee-pro-xsc-s3b-unable-to-enter-api-mode) - An unanswered forum topic about an issue with integrating XBees and Python
  * Per [this forum thread](https://www.digi.com/support/forum/40172/xbee-pro-xsc-s3-900-mhz-api-drivers), XBee PRO S3Bs do not support API mode.
* XCTU Documentation ([link](https://www.digi.com/resources/documentation/digidocs/90001458-13/default.htm#concept/c_90001458-13_start.htm%3FTocPath%3D_____1))