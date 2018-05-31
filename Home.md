# Thonny-ev3dev: plugin for Thonny for EV3

The thonny-ev3dev plugin makes it easier to program the EV3 programmable LEGO brick using the [Thonny Python IDE for beginners](http://thonny.org/). 


## Requires ev3dev operating system on sdcard

The thonny-ev3dev plugin uses the [python ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) which requires an alternative operating system from a microSD card, called [ev3dev](http://www.ev3dev.org/), which makes it possible to run, a Debian Linux-based operating system. 

Ev3dev is not firmware, but it’s more like dual-boot. The ev3dev operating system runs from a microSD card and doesn’t ever touch the firmware installed on the EV3. To switch back, you just shut down and remove the microSD card - no flashing required.


## Features ev3dev plugin
* Like Thonny the ev3dev plugin aims to make things as easy as possible for beginning programmers. For example when uploading a script it asks to add a shebang if it is missing, and automatically makes the file executable on the EV3.
* To keep coding simple the thonny-ev3dev plugin uses the **ev3devcontext API**.<br> Thus instead of `import ev3dev.ev3 as ev3` you use

        import ev3devcontext 
        ev3=ev3devcontext.getEV3API()

* then your EV3 program can run in different ways **without the need to change a single line of code.** By wrapping the [ev3dev library](https://github.com/ev3dev/ev3dev-lang-python) in the ev3devcontext library then internal the ev3devcontext library can switch the implementation depending on the environmental context the program is run.
* this allows for support for [3 ways of running](Running-EV3-programs) your ev3 programs: 
  * on Simulator, **IN DEVELOPMENT**
  * on EV3, 
  * on PC remotely steering the EV3
* support for **logging** and easy retrieval of logs from ev3
* uses the ev3devcmd library which lets you **easily upload/start/download/delete/cleanup programs** on the EV3 using a press of a button within Thonny. 
* the **ev3dev cmdline program**, which also uses the ev3devcmd library, lets you upload/start/download/delete/cleanup programs on the EV3 using a command shell on your PC.
* the ev3dev plugin by default uses USB tethering but using a dialog lets you configure other ways to [connect with the EV3](Connect-with-EV3)

# without IDE plugin 

The basic functionality is delivered by the ev3devcmd and the ev3devcontext packages. 
* the ev3devcmd package delivers 
   * the ev3devcmd library delivering the commands {list,upload,start,download,delete,cleanup,install_additions,softreset,stop}
   * the ev3dev commandline tool wrapping  the ev3devcmd library for easy access on the commandline
* the ev3devcontext package delivers the ev3devcontext library which enables your EV3 program to run in different contexts without changing a line of code.

The thonny-ev3dev plugin just integrates the  functionality of the ev3devcmd library into Thonny using nice buttons, menus and magic commands. The ev3devcontext library must be used when writing EV3 programs. 

This means that instead of Thonny you can just use any editor with the ev3dev command line tool delivered by the ev3devcmd package. It delivers exactly the same functionality! However remember to use the ev3devcontext library in your EV3 program to enable the program itself to switch contexts.

However an IDE can be more convenient sometimes. For example to run an EV3 program, using the on the PC which remotely steers the EV3 you have to inform the ev3devcontext to switch to this mode. By default when running an EV3 program on the PC it would use the simulator. To make the ev3devcontext to switch mode to remotely steering you have to set the 
 
# Installation

For installation of the thonny-ev3dev plugin follow the instruction at the wiki's [Installation](Installation) page.

After the installation try out the [example](Example).