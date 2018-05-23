# Thonny-ev3dev: plugin for Thonny for EV3

The thonny-ev3dev plugin makes it easier to program the EV3 programmable LEGO brick using the [Thonny Python IDE for beginners](http://thonny.org/). 


## Requires ev3dev operating system on sdcard

The thonny-ev3dev plugin uses the [python ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) which requires an alternative operating system from a microSD card, called [ev3dev](http://www.ev3dev.org/), which makes it possible to run, a Debian Linux-based operating system. 

Ev3dev is not firmware, but it’s more like dual-boot. The ev3dev operating system runs from a microSD card and doesn’t ever touch the firmware installed on the EV3. To switch back, you just shut down and remove the microSD card - no flashing required.


## Features ev3dev plugin
* write an EV3 program using the **ev3devcontext API**
* then your EV3 program can run in different ways **without the need to change a single line of code.** This is possible by wrapping the [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) in the ev3devcontext library which switches implementation details depending on the context how the program is run.
* support for [3 ways of running](Running-EV3-programs) your ev3 programs: 
  * on simulator, 
  * on EV3, 
  * on PC remotely steering the EV3
* support for **logging** and easy retrieval of logs from ev3
* uses the ev3devcmd library which lets you **easily upload/start/download/delete/cleanup programs** from the EV3 using a press of a button within Thonny. 
* the **ev3dev cmdline program**, which also uses the ev3devcmd library, making possible upload/start/download/delete/cleanup programs from the EV3 using a command shell on your PC.
* Thonny uses the RPyC protocol to remotely control the EV3. When running/debugging a program from thonny in remote control mode then the program is run locally on the PC, but all the calls to the ev3dev API are forwarded to the EV3 using the RPyC protocol, so basicly remotely steering the EV3. 