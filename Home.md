# Electronic Compass Wiki
Author: Nicky Nocerino

<img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/Demo%20Pic.jpg" width="500">

# Project Overview
The goal of this project Is to create an programmable electronic compass that will always point at the desired Lattitde/Longitude coordinates. This is done by using the Xilinx PYNQ Board to control the Grove IMU 9DOF v2.0 chip and web scraping freegeoip.net to find the current board's current location based on IP address. The desired direction is then conveyed to the user Via LEDs.

# Why PYYNQ?
The PYNQ board, due to its Python programming and overlay system which gives us access to the MicroBlaze Microprocessors, has an ability to implement higher and lower level processes together. Using the PYNQ board, Webscraping, something usually reserved for higher level boards that can run python like a raspberry pi, and interfacing with the Grove IMU, usually done with lower level boards like the Arduino, can be handled together directly. For this reason the PYNQ board was an ideal choice for this project.


# Necessary Components
* Xilinx PYNQ Board with PMOD Grove Adapter and Shield
 <img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/Picture1.jpg" width="400">

* Grove IMU 9DOF v2.0
 <img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/grove.jpg" width="300">

* 3 LEDS
* A working Ethernet connection

# How it Works
**1. Compass**

The Grove IMU 9DOF v2.0 has a 3 axis magnetometer which in this project we are using for our compass. The Grove IMU uses the I2C communication Protocol which we will use to use to communicate with the board. In order to do this the PMOD Microblaze designed on the Base.bit Overlay for the PYNQ board will be utilized. Once communication is established we are able to determine the strength of magnetic fields on the chips x, y, and z axis. These values can then be used to determine magnetic north relative to whichever axis we choose. For this project we have chosen to determine the heading relative to the x axis.

**2. Webscraping**

Utilizing the PYNQ Board's Python capabilities we are able to utilize  pre-existing Webscraping libraries, in this instance, the Python Library  Beautiful Soup. This library allows us to Download the HTML of a desired website onto our PYNQ board, and then parse the information we want from the HTML. For the purposes of this project we will be using freegeoip.net to acquire the Latitude/Longitude coordinates associated with our IP address. A demo of webscraping in action can be found [here](https://www.youtube.com/watch?v=mDyNd1BParo) 

**3. LEDs**

For this project we are using several LEDs to display to the user the desired output for our user. LEDs will be controlled with the ARDUINO Microblaze designed on the Base.bit Overlay for the PYNQ board and the PYNQ Shield.

# Code:

``` 
from pynq import Overlay
Overlay("base.bit").download()

#Setup code: imports Pynq board functions for use declares LED pins Declares PMOD Control for the Grove IMU

In [2]:

from time import sleep
import math
from pynq.board import Button
from pynq.iop import Arduino_IO
from pynq.iop import ARDUINO
from pynq.iop import PMODA
from pynq.iop import PMOD_GROVE_G4
from pynq.iop import ARDUINO_GROVE_I2C
from pynq.iop import Grove_IMU
sense = Grove_IMU(PMODA, PMOD_GROVE_G4)
led = Arduino_IO(ARDUINO,13,'out')
led1 = Arduino_IO(ARDUINO,12,'out')
led2 = Arduino_IO(ARDUINO,11,'out')
print('start')
btns = [Button(index) for index in range(4)]
led.write(0)
led1.write(0)
led2.write(0)

#Define Fuctions to determine heading and account for small degrees of compass tilt
#getAngleDeg: returns angle between x axis and magnetic north in degrees

#get_tilt_heading: returns angle betwwen the x axis and magnetic north in degrees, adjusted for small amounts of tilt in #the compass

In [3]:

def getAngleDeg(x,y,mod):
    h=math.sqrt(x*x + y*y)
    rawAng=math.asin(y/h) / (2*math.pi) *360
    if (x>=0 and y>=0):
        adjAng = rawAng
    elif (x<0 and y>=0):
        adjAng = 180-rawAng
    elif (x>=0 and y<0):
        adjAng = 360+rawAng
    elif (x<0 and y<0):
        adjAng = 180-rawAng
    else:
        adjAng = rawAng
        print('error in angle calcs')
        return 0;
    finalAng= adjAng + mod;
    return finalAng
    
def get_tilt_heading(data,altdata):
    [ax, ay, _] = altdata[0:3]
    [mx, my, mz] = data[0:3]
    try:
        pitch = math.asin(-ax)
        roll = math.asin(ay / math.cos(pitch))
    except ZeroDivisionError:
        raise RuntimeError("Value out of range or device not connected")

    xh = mx * math.cos(pitch) + mz * math.sin(pitch)
    yh = mx * math.sin(roll) * math.sin(pitch) + \
    my * math.cos(roll) - mz * math.sin(roll) * math.cos(pitch)
    _ = -mx * math.cos(roll) * math.sin(pitch) + \
    my * math.sin(roll) + mz * math.cos(roll) * math.cos(pitch)
    tilt_heading = 180 * math.atan2(yh, xh) / math.pi
    if yh < 0:
        tilt_heading += 360
    return float("{0:.2f}".format(tilt_heading))

#central Loop: will light up the central LED only When pointed at Magnetic North press and hold on board Button 3 to #terminate

In [ ]:

print('start')
sense.reset()
data=sense.get_compass()
heading=sense.get_heading()
altdata=sense.get_accl()
print(data)
while (btns[3].read()==0):
    sense.reset()
    data=sense.get_compass()
    heading=get_tilt_heading(data, altdata)
    print(data)
    print(getAngleDeg(data[0],data[1],0))
    print(heading)
    if (heading < 5 or heading >355):
        led.write(1)
        led1.write(0)
        led2.write(0)
    elif (heading < 30 and heading > 5):
        led1.write(0)
        led.write(0)
        led2.write(1)
    elif (heading < 355 and heading > 330):
        led2.write(0)
        led.write(0)
        led1.write(1)
    else:
        led.write(0)
    #print(altitude(data[0],data[1],data[2]))
    sleep(2)
print('done')
led.write(0)
led1.write(0)
led2.write(0)

```

# How To Use

1. Download this GitHub Repository and upload all files to your PYNQ Board (if you know which .ipynb file you want you can upload only your desired build)

2. if you don't have Beautiful Soup installed on your PYNQ Board, install the Beautiful Soup Python Library, instructions for how to install this Library can be found [here](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

3. Assemble your circuit, images to help with setup can be found [here](https://github.com/NickyNocerino/Electronic_Compass/wiki/Set-up)

4. Run your desired build, being sure to run every cell in order, addition instructions dependent on the build can be found in the Markdown of the NoteBook

5. Enjoy Your Compass!!!

# Current State:
[Midterm Build]
As of 3/13/18 the compass will point to magnetic north when placed flat or tilted slightly. This is represented by 3 LEDs that continously update every 2 seconds. One LED will light up when the X axis of the board is within +or- 10 degrees of magnetic north. the other 2 will light up when the x axis is +5 - +35 and -5 - -35 degrees from magnetic north

# Problems:
* Magnetic Interference
* large degrees of tilt cause gyroscope drift, causing inaccurate readings (greater than 5 degrees)
* magnetic inclination not accounted for 