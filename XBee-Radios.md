# Overview

Here's a quick explanation of XBee radios, taken from SparkFun's Xbee Buying Guide[1]:  

_"According to Digi “XBee modules are embedded solutions providing wireless end-point connectivity to devices. These modules use the IEEE 802.15.4 networking protocol for fast point-to-multipoint or peer-to-peer networking. They are designed for high-throughput applications requiring low latency and predictable communication timing.“ So basically XBee is Digi’s own Zigbee based protocol. In layman’s term they are wicked cool, and fairly easy to use wireless modules."_

XBees can be used in various configurations with Arduinos. A typical setup is one XBee[5] connected with an XBee shield[4] to an Arduino Uno for the rover side, and an XBee USB Explorer connected to another XBee.

# Software:

### Arduino Side:
* Followed these instructions: [XBee Shield Hookup Guide](https://learn.sparkfun.com/tutorials/xbee-shield-hookup-guide)
* If constantly recieving data through serial monitor, see Troubleshooting
* If using Arduino Uno, unplug, remove XBee Shield, download code, then unplug and re-install XBee Shield before running code.

### Computer Side:
1. Install XCTU Software for Linux ([link](https://www.digi.com/resources/documentation/digidocs/90001526/tasks/t_download_and_install_xctu_linux.htm?tocpath=Set%20up%20%20your%20XBee%20devices%7CDownload%20and%20install%20XCTU%7C_____2))
2. Mark file as executable with command `chmod u+x 40002881_T.run`
3. Run executable with command `./40002881_T.run` (Note: This WILL throw an error! Continue to the next step anyway.)
4. Open application through Desktop with command `sudo ./XCTU.desktop`
* Note: If this does not work for you, cd to `/opt/Digi` and try running the open application command there
5. Follow these instructions: [Exploring XBees and XCTU](https://learn.sparkfun.com/tutorials/exploring-xbees-and-xctu/starting-with-x-ctu)
* Radios on Not-the-Remus set to configuration:
  * Radio 1:
    * PAN ID: E4
    * DT (Destination Address): 1
    * MY (Source Address): 0
  * Radio 2:
    * PAN ID: E4
    * DT (Destination Address): 0
    * MY (Source Address): 1
* To communicate using XBees within Python, use the xbee library
  * Documentation at [pypi.python.org](https://pypi.python.org/pypi/XBee) & [python-xbee.readthedocs.io](https://python-xbee.readthedocs.io/en/latest/)
  * Useful tutorial at [Steven Erdmanczyk Jr's website](http://serdmanczyk.github.io/XBeeAPI-PythonArduino-Tutorial/)
##### Notes:
* When discovering XBee radio, if XCTU says to reset the radio, short pins 10 and 5 on the Adapter board ([source](https://www.digi.com/support/forum/39380/where-is-a-switch-reset-on-xbee-module))
* When submerged in a pelican case, the XBee radio communication depth is approximately 2 feet, based on rudimentary testing

[Documentation](https://www.digi.com/resources/documentation/digidocs/90001458-13/default.htm#concept/c_90001458-13_start.htm%3FTocPath%3D_____1) on XCTU

## Links:
[1]: Sparkfun XBee Buying Guide ([link](https://www.sparkfun.com/pages/xbee_guide))  
[2]: Rob Faludi Programming Arduino Wirelessly ([link](https://www.faludi.com/itp_coursework/meshnetworking/XBee/XBee_program_Arduino_wireless.html))  
[3]: Arduino Wireless Programming w/ XBee Instructable ([link](http://www.instructables.com/id/Arduino-Wireless-Programming-with-XBee-Series-1-or/))  
[4]: Sparkfun XBee Shield ([link](https://www.sparkfun.com/products/12847?gclid=CjwKEAjwh9PGBRCfso2n3ODgvUcSJAAhpW5osXy10xGx8CWdVd5FsGMyRSWp2XkIQlIDqiHFfaVk8xoCTlrw_wcB))  
[5]: Mouser XBee Pro S3B ([link](http://www.mouser.com/ProductDetail/Digi-International/XBP9B-XCWT-002/?qs=bzXpJip73spEyMhmjuoP5w%3D%3D&gclid=CjwKEAjwh9PGBRCfso2n3ODgvUcSJAAhpW5oVDqlDysG84re2l3V9UD49cnvlc904QLzBLGSuZqFGhoC5j7w_wcB))  
[6]: Sparkfun XBee Explorer USB ([link](https://www.sparkfun.com/products/11812))
[7]: XCTU Software Installation ([link](https://www.digi.com/resources/documentation/digidocs/90001526/tasks/t_download_and_install_xctu_linux.htm?tocpath=Set%20up%20%20your%20XBee%20devices%7CDownload%20and%20install%20XCTU%7C_____2))

### Troubleshooting:
* [Common XBee Mistakes](https://www.faludi.com/projects/common-xbee-mistakes/) - A list of possible bugs by some guy named Faludi
* [Topic: XBee Pro Constantly Streaming Data](http://forum.arduino.cc/index.php?topic=239485.15) - A forum topic about an issue with XBee Pros
* [Topic - XBee Pro XSC 53B Unable to Enter API Mode](https://www.digi.com/support/forum/6667/xbee-pro-xsc-s3b-unable-to-enter-api-mode) - An unanswered forum topic about an issue with integrating XBees and Python
  * Per [this forum thread](https://www.digi.com/support/forum/40172/xbee-pro-xsc-s3-900-mhz-api-drivers), XBee PRO S3Bs do not support API mode.

### Vocabulary:
* [UART](https://learn.sparkfun.com/tutorials/serial-communication/uarts): Universal Asynchronous Reciever/Transmitter