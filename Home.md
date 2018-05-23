The thonny-ev3dev plugin makes it easier to program the EV3 programmable LEGO brick using the [Thonny Python IDE for beginners](http://thonny.org/).

## Features
* write an ev3 program using the **ev3devcontext API**
* which supports **3 ways of running** your ev3 programs: **on simulator**, on EV3, **on PC remotely steering the EV3**
* your ev3 program can run in 3 different ways **without the need to change a single line of code.** This is possible by wrapping the [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) in the ev3devcontext library which switches implementation details depending on the context how the program is run.
* support for logging and easy retrieval of logs from ev3
* Thonny uses the ev3devcmd library which lets you **easily upload/download/delete/cleanup programs **from the EV3 using a press of a button within Thonny.
* using the ev3dev program, which also uses the ev3devcmd library, you can also  upload/download/delete/cleanup programs from the EV3 using a command shell on your PC.
* Thonny uses the RPyC protocol to remotely control the EV3. When running/debugging a program from thonny in remote control mode then the program is run locally on the PC, but all the calls to the ev3dev API are forwarded to the EV3 using the RPyC protocol, so basicly remotely steering the EV3. 
 

## 3 ways of running

The thonny-ev3dev plugin gives you 3 ways to run an EV3 program ; each has its own time and place which is explained in usage below.
1. **run on simulator** (real robot is not used, but simulated!)  **IN DEVELOPMENT**
    * see output or errors in python console within Thonny
    * allows debugging of robot program
    * the ev3devcontext library will redirect calls to the simulator
    * ADVANTAGE: don't need real robot  + direct io +  debugging 
    * DISADVANTAGE: simulation never represents real world accurately
  
2. **run on robot**  (robot may be disconnected)
    * upload program to robot (robot must be connected)
    * from EV3's display start the program (robot doesn't have to be connected)<br>Note: you can also start the program on the EV3 from Thonny. (robot must be connected, but when program is running on EV3 you can disconnect; thonny only starts the program, but it runs on the EV3)
    * afterwards retrieve log of run in Thonny  (robot must connected to retrieve)
    * the ev3devcontext library will redirect calls to the local [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python)
    * ADVANTAGE: runs in real world on real robot
    * DISADVANTAGE: need real robot  ,   NO direct io, but instead log afterwards  + NO debugging
   
3. **run from pc over a connection** (usb/bluetooth/wifi) 
    * see output or errors in python console
    * allows debugging of robot program
    * needs [RPyCd server](https://rpyc.readthedocs.io/en/latest/)  running on your ev3, which you can easily install by patching your ev3dev image from Thonny
    * the ev3devcontext library will redirect calls using the RPyC protocol to the remote EV3 using the [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) locally.
    * ADVANTAGE: runs in real world on real robot  + direct io +  debugging
    * DISADVANTAGE: need real robot,  and  needs to stay connected!

## Usage

In a classroom with students where have a limited set of robots it is advised to start programming the robot with 1)  because then you don't need robot. When your program runs ok in the simulator you could  then develop in the real world with 2). Only use 3) if the program has problems in the real world which cannot be solved in the simulator. However if you have a convenient connection setup, then you could use 3) instead of 2) when developing. But at the end method 2) is the way we run the robot when delivering production code.