Using the ev3devcontext library your EV3 program can run in different contexts **without the need to change a single line of code!** 

## Goal

Normally when you program the EV3 using python you would install the python-ev3dev package which delivers you the  ev3dev library to program EV3 bricks.

However to keep coding the EV3 simple we want to run the **same** program in the following contexts: 

  * on the EV3 
  * on the PC using a Simulator
  * on the PC remotely steering the EV3
     

To allow programming the EV3 the same way in the above mentioned contexts the thonny-ev3dev plugin uses the ev3devcontext library to automatically switch the ev3dev implementation for its current context. 
Thus we can state:

> using the ev3devcontext library your EV3 program can run in different contexts **without the need to change a single line of code!** 


## Usage 

Instead of using 'import ev3dev.ev3 as ev3' you use

        from ev3devcontext import importModule

        ev3=importModule("ev3dev.ev3") 

        mySound = ev3.Sound()  
        motorA = ev3.LargeMotor(ev3.OUTPUT_A)
        touch1 = ev3.TouchSensor(ev3.INPUT_1)

or for ev3dev2

        from ev3devcontext import importModule

        motor=importModule("ev3dev2.motor")        
        sensor=importModule("ev3dev2.sensor") 
        legosensors=importModule("ev3dev2.sensor.lego") 
        sound=importModule("ev3dev2.sound") 

        mySound = sound.Sound()  
        motorA = motor.LargeMotor(motor.OUTPUT_A)
        touch1 = legosensors.TouchSensor(sensor.INPUT_1)
        
Note that the difference is that ev3dev immediately imports everything whereas in ev3dev2 you can also import only pieces of ev3dev2 library. When importing less your program will start faster and requires less memory.
However ev3dev2 also has an auto module which imports everything at once as ev3dev does. So if you don't care about faster starting or requiring less memory you could as well do:

        from ev3devcontext import importModule

        ev3=importModule("ev3dev2.auto") 

        mySound = ev3.Sound()  
        motorA = ev3.LargeMotor(ev3.OUTPUT_A)
        touch1 = ev3.TouchSensor(ev3.INPUT_1)

## Trick to preserve tab-completion in the IDE

When importing ev3dev modules with the importModule function then most IDE's cannot determine what's inside the module at compile time and therefore tab-completion of names won't work anymore. However with a trick we can get tab-completion back: 

         # standard import
         import ev3dev2.auto as ev3

         # overrule with ev3devcontext import which IDE doesn't incorporate                  
         if True:                                                                          
             from ev3devcontext import importModule                                       
             ev3 = importModule("ev3dev2.auto") 

         mySound = ev3.Sound()  
         motorA = ev3.LargeMotor(ev3.OUTPUT_A)
         touch1 = ev3.TouchSensor(ev3.INPUT_1)

The IDE sees the conventional import and is unable to incorporate the changes to the 'ev3' identifier in the if condition causing the IDE to think that the identifier 'ev3' is still the result of the standard import causing tab-completion to still work.

## Mode switching and configuration

When running the program on the EV3 it automatically detects this and the ev3devcontext library then always just uses the ev3dev library implementation.

When running an EV3 program on your pc the program is either run on the simulator or the program is remotely steering the EV3. The ev3devcontext library uses remote steering when the environment variable **EV3MODE** is set to 'remote' otherwise it assumes the program is using the simulator. When using remote steering the ev3devcontext library also needs to know the ip address of the EV3 which it fetches from the **EV3IP** environment variable. 

The thonny-ev3dev plugin just integrates the functionality of the ev3devcmd library into the Thonny IDE using nice buttons, menus and magic commands. The Thonny IDE automatically internally sets these environment variables when pressing the remote control mode run button, but doesn't set it when pressing the normal run button. 

When not using an IDE, such as Thonny, but you are running the programs from a command-line shell then also need to setup the right configuration for each mode yourself.  For more info see [Use without IDE](Use-without-IDE).



### Remotely steering the EV3 via the PC's command-line 

You can set the environment variables yourself:

    EV3MODE=remote EV3IP=192.168.0.1  python3 ev3program.py


The ev3dev command-line tool gives you a 'steer' commando with which you can easily start a program in remote steering mode. The command-line tool set the environment variables for you.


    ev3dev steer ev3program.py

          or 

    ev3dev -a 192.168.0.1  steer ev3program.py
                `-> default ip, but using -a option you can set different address


## Implementation details

The ev3devcontext library wraps 

* on Simulator on PC:  **IN DEVELOPMENT**
* on EV3:  the ev3dev library delivered by the python-ev3dev package
* on PC remotely steering the EV3: the RPyC library which makes a proxy-object on the PC of the ev3dev library on the EV3. RPyC makes use of object-proxying, a technique that employs python’s dynamic nature, to overcome the physical boundaries between processes and computers, so that remote objects can be manipulated as if they were local. 


The ev3devcontext library thus has the dependencies:

* [python-ev3dev package](https://github.com/ev3dev/ev3dev-lang-python): delivers the ev3dev library to program EV3 bricks, and 
* [rpyc package](https://github.com/tomerfiliba/rpyc): delivers the RPyC library which lets you remotely control an EV3 using the RPyC protocol. 
Both dependencies are automatically installed as dependencies when installing the ev3devcontext package using pip. 

