## Three ways of running EV3 programs

The thonny-ev3dev plugin gives you 3 ways to run an EV3 program ; each has its own time and place which is explained in usage below.

  
1. **run on robot**  (robot may be disconnected)
    * upload program to robot (robot must be connected)
    * from EV3's display start the program (robot doesn't have to be connected)<br>Note: you can also start the program on the EV3 from Thonny. (robot must be connected, but when program is running on EV3 you can disconnect; Thonny only starts the program, but it runs on the EV3)
    * afterwards retrieve log of run in Thonny  (robot must connected to retrieve)
    * the real [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) is used to control the real EV3
    * **ADVANTAGE**: runs in real world on real robot
    * **DISADVANTAGE**: need real robot  ,   NO direct io, but instead log afterwards  + NO debugging

2. **run on simulator** (real robot is not used, but simulated! Default mode on PC)  

    * **in beta phase: BEING IN DEVELOPMENT**
    * see output or errors in python console within Thonny
    * allows debugging of robot program
    * the ev3dev2 library is simulated and talks to the simulator
    * **ADVANTAGE**: don't need real robot  + direct io +  debugging 
    * **DISADVANTAGE**: simulation never represents real world accuratel
   
3. **Special mode: run from pc over a connection** (usb/bluetooth/wifi, needs special activation) 
    * needs special activation by import the ev3devrpyc package at the beginning of the program
    * see output or errors in python console
    * allows debugging of robot program
    * when you import the ev3devrpyc library it will replace the simulated ev3dev library with a proxied ev3dev library which forwards all calls over a network connection  to the real ev3dev library on the real EV3. This library uses the RPyC protocol to forward these calls. 
    * the pc runs the program in which it is remotely controlling/steering the EV3.  
    * the [RPyCd server](https://rpyc.readthedocs.io/en/latest/) needs to be  running on the EV3. The RPyCd server can easily be installed with the ev3devcmd's 'install\_rpyc\_server' command. Within Thonny choose the  'Device > Install rpyc server on the EV3' menu item.
    * With the thonny-ev3dev plugin for thonny you can configure easily in the 'Options menu' a different configuration for username,password and address.  We need to change the default settings for these variables if we would connect the EV3 to the wifi network instead of using tethering mode.
    * **ADVANTAGE**: runs in real world on real robot  + direct io +  debugging
    * **DISADVANTAGE**: need real robot,  and  needs to stay connected!

## Usage

In a classroom with students where have a limited set of robots it is advised:

*  to start programming the robot with 2) the simulator because then you don't need robot. 
*  when your program runs ok in the simulator you could then develop in the real world with 1). 

Method 1) is also the way we run the robot when delivering production code.

Only use the advanced mode in 3) if the program has problems in the real world which cannot be solved in the simulator.

However advanced users, which have a wireless connection setup on their own EV3 robot, could use the special mode in 3) when developing, because then the robot stays connected all the time, with only the advantages and **no disadvantages**! However sometimes running on the simulator may be convenient in that you don't have any of the hardware problems like empty battery, etc..


