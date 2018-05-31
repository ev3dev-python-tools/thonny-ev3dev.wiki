# Thonny-ev3dev: plugin for Thonny for EV3

The thonny-ev3dev plugin makes it easier to program the EV3 programmable LEGO brick using the [Thonny Python IDE for beginners](http://thonny.org/). 


## Requires ev3dev operating system on sdcard

The thonny-ev3dev plugin uses the [python ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) which requires an alternative operating system from a microSD card, called [ev3dev](http://www.ev3dev.org/), which makes it possible to run, a Debian Linux-based operating system. 

Ev3dev is not firmware, but it’s more like dual-boot. The ev3dev operating system runs from a microSD card and doesn’t ever touch the firmware installed on the EV3. To switch back, you just shut down and remove the microSD card - no flashing required.


## Features thonny-ev3dev plugin
* like Thonny the thonny-ev3dev plugin aims to make things as easy as possible for beginning programmers. For example when uploading a script it asks to add a shebang if it is missing, and automatically makes the file executable on the EV3.
* to run your EV3 program **in different contexts without the need to change a single line of code** simply use the [ev3devcontext library](ev3devcontext):
    * instead of `import ev3dev.ev3 as ev3` you use

            import ev3devcontext 
            ev3=ev3devcontext.getEV3API()

    * then your EV3 program can run in different ways **without the need to change a single line of code.** By wrapping the [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) in the [ev3devcontext library](ev3devcontext) then internal the ev3devcontext library can switch the implementation depending on the environmental context the program is run.
    * this allows for support for [3 ways of running](Running-EV3-programs) your ev3 programs: 
      * on Simulator, **IN DEVELOPMENT**
      * on EV3, 
      * on PC remotely steering the EV3  

* support for **logging** and easy retrieval of logs from ev3. For how to do logging see the [Example page](Example).
* the ev3dev plugin by default uses USB tethering but using a dialog lets you configure other ways to [connect with the EV3](Connect-with-EV3)
* uses the [ev3devcmd library](ev3devcmd) which lets you **easily upload/start/download/delete/cleanup programs** on the EV3 using a press of a button within Thonny. 
* the [ev3dev command-line program](ev3devcmd), which also uses the ev3devcmd library, lets you 
   * upload/start/download/delete/cleanup programs on the EV3 using a command-line shell on your PC. 
   * use just any editor together with the ev3dev command-line tool. You don't really need Thonny! All functionality is provided in the [ev3devcmd](ev3devcmd) and [ev3devcontext](ev3devcontext) libraries.  For details see the [use without IDE](use-without-IDE) page.


 
# Installation

For installation of the thonny-ev3dev plugin follow the instruction at the wiki's [Installation](Installation) page.

After the installation try out the [example](Example).