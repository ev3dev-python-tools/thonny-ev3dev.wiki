# Thonny-ev3dev: plugin for Thonny for EV3

The thonny-ev3dev plugin makes it easier to program the EV3 programmable LEGO brick using the [Thonny Python IDE for beginners](http://thonny.org/). 


## Requires ev3dev operating system on sdcard

The thonny-ev3dev plugin uses the [python ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) which requires an alternative operating system from a microSD card, called [ev3dev](http://www.ev3dev.org/), which makes it possible to run, a Debian Linux-based operating system. 

Ev3dev is not firmware, but it’s more like dual-boot. The ev3dev operating system runs from a microSD card and doesn’t ever touch the firmware installed on the EV3. To switch back, you just shut down and remove the microSD card - no flashing required.


## Features thonny-ev3dev plugin
* the thonny-ev3dev plugin just like Thonny aims to make things as easy as possible for beginning programmers. For example when uploading a script it asks to add a shebang if it is missing, and automatically makes the file executable on the EV3.
* to run your EV3 program **in different contexts without the need to change a single line of code** simply use the [ev3devcontext library](ev3devcontext):
    * for ev3dev instead of `import ev3dev.ev3 as ev3` you use

            import ev3devcontext 
            ev3=ev3devcontext.importModule("ev3dev.ev3")

      and for the newer ev3dev2

            import ev3devcontext 
            ev3=ev3devcontext.importModule("ev3dev2.auto")

    * the ev3devcontext library automatically switches the implementation for its current context
    * this allows for support for [3 ways of running](Running-EV3-programs) your ev3 programs: 
      * on Simulator, **IN DEVELOPMENT**
      * on EV3, 
      * on PC remotely steering the EV3  
        
* support for **logging** and easy retrieval of logs from the EV3. See the [Example page](Example).
* the thonny-ev3dev plugin by default uses **USB tethering** but using a dialog lets you configure other ways to [connect with the EV3](Connect-with-EV3)

* the thonny-ev3dev plugin just integrates the functionality of the ev3devcmd library into Thonny using nice buttons, menus and magic commands. This allows you to **easily upload/start/download/delete/cleanup programs** on the EV3 using a press of a button within Thonny.

* the thonny-ev3dev plugin gives you **extra magic commands** in its Python Shell:

        >>> %help
        magic commands:
            %Run
            %Reset
            %cd
            %Debug
            %Ev3RemoteRun
            %Ev3RemoteDebug
            %pwd
            %ls
            %help
            %open
            %reload

* the [ev3dev command-line program](ev3devcmd), which also uses the ev3devcmd library, lets you 
   * upload/start/stop/download/delete/cleanup programs on the EV3 using a command-line shell on your PC. 
   * use just any editor together with the ev3dev command-line tool. You don't really need Thonny! All functionality is provided in the [ev3devcmd](ev3devcmd) and [ev3devcontext](ev3devcontext) libraries.  For details see the [use without IDE](use-without-IDE) page.

* the thonny-ev3dev plugin changes the "stop" action into an **universal stop command**. Meaning that independent of what context you EV3 program is running it does it best to stop everything running.  For example when doing a remote control run then the stop command stops the control program running on the PC. But it also does remote calls to the EV3 to stop the motors which could have been left running. So it always does it best to stop everything no matter the context.

* sometimes the EV3 acts strange. The thonny-ev3dev plugin support a menu item "Tools > Soft reset the EV3" to do a quick **soft reset**. This may resolve the problem faster then rebooting the EV3 which takes around a minute.
 
# Installation

For installation of the thonny-ev3dev plugin follow the instruction at the wiki's [Installation](Installation) page.

After the installation try out the [example](Example).