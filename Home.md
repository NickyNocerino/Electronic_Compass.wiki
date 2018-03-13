# Electronic Compass Wiki
Author: Nicky Nocerino

<img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/Demo%20Pic.jpg" width="500">

# Project Overview
The goal of this project Is to create an programmable electronic compass that will always point at the desired Lattitde/Longitude coordinates. This is done by using the Xilinx PYNQ Board to control the Grove IMU 9DOF v2.0 chip and web scraping freegeoip.net to find the current board's current location based on IP address. The desired direction is then conveyed to the user Via LEDs.

# Why PYYNQ?
The PYNQ board, due to its Python programming and overlay system which gives us access to the MicroBlaze Microprocessors, has an ability to implement higher and lower level processes together. Using the PYNQ board, Webscraping, something usually reserved for higher level boards that can run python like a raspberry pi, and interfacing with the Grove IMU, usually done with lower level boards like the Arduino, can be handled together directly. For this reason the PYNQ board was an ideal choice for this project.

# Necessary Components
* Xilinx PYNQ Board with PMOD Grove Adapter and Shield
* Grove IMU 9DOF v2.0
* 3 LEDS

# How it Works
**1. Compass**

The Grove IMU 9DOF v2.0 has a 3 axis magnetometer which in this project we are using for our compass. The Grove IMU uses the I2C communication Protocol which we will use to use to communicate with the board. In order to do this the PMOD Microblaze designed on the Base.bit Overlay for the PYNQ board will be utilized. Once communication is established we are able to determine the strength of magnetic fields on the chips x, y, and z axis. These values can then be used to determine magnetic north relative to whichever axis we choose. For this project we have chosen to determine the heading relative to the x axis.

**2. Webscraping**

Utilizing the PYNQ Board's Python capabilities we are able to utilize  pre-existing Webscraping libraries, in this instance, the Python Library  Beautiful Soup. This library allows us to Download the HTML of a desired website onto our PYNQ board, and then parse the information we want from the HTML. For the purposes of this project we will be using freegeoip.net to acquire the Latitude/Longitude coordinates associated with our IP address.

**3. LEDs**

For this project we are using several LEDs to display to the user the desired output for our user. LEDs will be controlled with the ARDUINO Microblaze designed on the Base.bit Overlay for the PYNQ board and the PYNQ Shield.

# How To Use

1. Download this GitHub Repository and upload all files to your PYNQ Board (if you know which .ipynb file you want you can upload only your desired build)

2. if you don't have Beautiful Soup installed on your PYNQ Board, install the Beautiful Soup Python Library, instructions for how to install this Library can be found [here](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

3. Assemble your circuit, a diagram can be found here

4. Run your desired build, being sure to run every cell in order, addition instructions dependent on the build can be found in the Markdown of the NoteBook

5. Enjoy Your Compass!!!

# Current State:
[Midterm Build]
As of 3/13/18 the compass will point to magnetic north when placed flat or tilted slightly. This is represented by 3 LEDs that continously update every 2 seconds. One LED will light up when the X axis of the board is within +or- 10 degrees of magnetic north. the other 2 will light up when the x axis is +5 - +35 and -5 - -35 degrees from magnetic north