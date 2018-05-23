# thonny-ev3dev: plugin for Thonny for EV3

The thonny-ev3dev plugin makes it easier to program the EV3 programmable LEGO brick using the [Thonny Python IDE for beginners](http://thonny.org/). 

The plugin uses the [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) which requires an alternative operating system from a microSD card, which makes it possible to run [ev3dev](http://www.ev3dev.org/), a Debian Linux-based operating system.
It’s not firmware

It’s more like dual-boot. ev3dev runs from a microSD card and doesn’t ever touch the firmware installed on the EV3. To switch back, you just shut down and remove the microSD card - no flashing required.

[test](https://github.com/harcokuppens/thonny-ev3dev/wiki/Running-EV3-programs)

[test2](Running-EV3-programs)

## Features
* write an ev3 program using the **ev3devcontext API**
* which supports [3 ways of running](Running-EV3-programs) your ev3 programs: **on simulator**, on EV3, **on PC remotely steering the EV3**
* your ev3 program can run in 3 different ways **without the need to change a single line of code.** This is possible by wrapping the [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) in the ev3devcontext library which switches implementation details depending on the context how the program is run.
* support for logging and easy retrieval of logs from ev3
* Thonny uses the ev3devcmd library which lets you **easily upload/download/delete/cleanup programs** from the EV3 using a press of a button within Thonny.
* using the ev3dev program, which also uses the ev3devcmd library, you can also  upload/download/delete/cleanup programs from the EV3 using a command shell on your PC.
* Thonny uses the RPyC protocol to remotely control the EV3. When running/debugging a program from thonny in remote control mode then the program is run locally on the PC, but all the calls to the ev3dev API are forwarded to the EV3 using the RPyC protocol, so basicly remotely steering the EV3. 