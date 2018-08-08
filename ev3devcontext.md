## Goal

Normally when you program the EV3 using python you would install the python-ev3dev package which delivers you the  ev3dev library to program EV3 bricks.

However to keep coding the EV3 simple we want to run the **same** program in the following contexts:
  * on Simulator on PC, 
  * on EV3, 
  * on PC remotely steering the EV3

To allow programming the EV3 the same way in the above mentioned contexts the ev3dev plugin uses the ev3devcontext library to automatically switch the implementation for its current context. 
Thus we can state:

> using the ev3devcontext library your EV3 program can run in different contexts **without the need to change a single line of code!** 

## Usage 

Thus instead of using 'import ev3dev.ev3 as ev3' you use

        import ev3devcontext 
        ev3=ev3devcontext.getEV3API()

When not using an IDE but running the programs from a command-line shell then also read [switch ev3devcontext mode on pc](use-without-IDE#switch-ev3devcontext-mode-on-pc).

## Wrapped implementations

The ev3devcontext library wraps 
* on Simulator on PC:  **IN DEVELOPMENT**
* on EV3:  the ev3dev library delivered by the python-ev3dev package
* on PC remotely steering the EV3: the RPyC library which makes a proxy-object on the PC of the ev3dev library on the EV3. RPyC makes use of object-proxying, a technique that employs python’s dynamic nature, to overcome the physical boundaries between processes and computers, so that remote objects can be manipulated as if they were local. 


The ev3devcontext library thus has the dependencies:
* [python-ev3dev package](https://github.com/ev3dev/ev3dev-lang-python): delivers the ev3dev library to program EV3 bricks, and 
* [rpyc package](https://github.com/tomerfiliba/rpyc): delivers the RPyC library which lets you remotely control an EV3 using the RPyC protocol. 
Both dependencies are automatically installed as dependencies when installing the ev3devcontext package using pip. 


## Switch ev3devcontext mode on PC to remote steering

To run an EV3 program, using the on the PC which remotely steers the EV3 you have to inform the ev3devcontext library to switch to this mode. By default when running an EV3 program on the PC it would use the simulator. To make the ev3devcontext to switch mode to remotely steering you have to set the environment variable **EV3MODE=remote**  when running the program. The ev3devcontext library also needs to know the ip address of the EV3 which it fetches from the **EV3IP** environment variable. 

The thonny-ev3dev plugin automatically internally sets these environment variables when pressing the remote control mode run button, but doesn't set it when pressing the normal run button. 

### on the command-line

Run on PC on simulator:

    python3 ev3program.py

Run on PC remotely steering the EV3:

    EV3MODE=remote EV3IP=192.168.0.1  python3 ev3program.py

Note: when running the program on the EV3 it automatically detects this and the ev3devcontext library just uses the ev3dev library implementation.

### Technical note 

When running an EV3 program on your pc the program is either run on the simulator or the program is remotely steering the EV3. The ev3devcontext library uses remote steering when the environment variable EV3MODE is set to 'remote' otherwise it assumes the program is using the simulator. 
The thonny-ev3dev plugin sets EV3MODE='remote' automatically for you when you press the remote run button. It also sets the environment variable EV3IP to the ip adress of the EV3.  You have to set these two environment variables yourself if you want to do the same outside of Thonny, or you could you use the 'steer' command of the ev3dev command-line tool. 

For an example see [switch ev3devcontext mode on pc](use-without-IDE#switch-ev3devcontext-mode-on-pc).