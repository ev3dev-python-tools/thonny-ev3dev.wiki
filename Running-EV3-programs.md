## 3 ways of running EV3 programs

The thonny-ev3dev plugin gives you 3 ways to run an EV3 program ; each has its own time and place which is explained in usage below.
1. **run on simulator** (real robot is not used, but simulated!)  **IN DEVELOPMENT**
    * see output or errors in python console within Thonny
    * allows debugging of robot program
    * the ev3devcontext library will redirect calls to the simulator
    * **ADVANTAGE**: don't need real robot  + direct io +  debugging 
    * **DISADVANTAGE**: simulation never represents real world accurately
  
2. **run on robot**  (robot may be disconnected)
    * upload program to robot (robot must be connected)
    * from EV3's display start the program (robot doesn't have to be connected)<br>Note: you can also start the program on the EV3 from Thonny. (robot must be connected, but when program is running on EV3 you can disconnect; Thonny only starts the program, but it runs on the EV3)
    * afterwards retrieve log of run in Thonny  (robot must connected to retrieve)
    * the ev3devcontext library will redirect calls to the local [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python)
    * **ADVANTAGE**: runs in real world on real robot
    * **DISADVANTAGE**: need real robot  ,   NO direct io, but instead log afterwards  + NO debugging
   
3. **run from pc over a connection** (usb/bluetooth/wifi) 
    * see output or errors in python console
    * allows debugging of robot program
    * the thonny-ev3dev plugin uses the RPyC protocol to remotely control the EV3. When running/debugging a program from Thonny in remote control mode then the program is run locally on the PC, but all the calls to the ev3devcontext library are forwarded to the EV3 using the RPyC protocol, so basically remotely steering the EV3.
    * the thonny-ev3dev plugin internally sets the environment variable EV3MODE=remote to make the ev3devcontext library switch from simulation mode to this remote control mode. It also sets the environment variable EV3IP to the ip adress of the EV3. For more info see [ev3devcontext mode switching and configuration](ev3devcontext#mode-switching-and-configuration).
    * needs [RPyCd server](https://rpyc.readthedocs.io/en/latest/)  running on your EV3, which you can easily install by installing the ev3dev additions to the ev3dev image using the 'Tools > Install ev3dev additions to the ev3dev sdcard' menu item in Thonny
    * **ADVANTAGE**: runs in real world on real robot  + direct io +  debugging
    * **DISADVANTAGE**: need real robot,  and  needs to stay connected!

## Usage

In a classroom with students where have a limited set of robots it is advised to start programming the robot with 1)  because then you don't need robot. When your program runs ok in the simulator you could  then develop in the real world with 2). Only use 3) if the program has problems in the real world which cannot be solved in the simulator. However if you have a convenient connection setup, then you could use 3) instead of 2) when developing. Running via method 3) does start the program faster, because method 2) seems to take a lot of time to initialize the EV3 display for running the program on the EV3. But at the end method 2) is the way we run the robot when delivering production code.