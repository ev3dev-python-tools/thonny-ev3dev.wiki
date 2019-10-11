## About versions

Since this plugin is developed we saw new improvements on both the Ev3dev operating system as the Thonny IDE.
This plugin is NOT compatible with the new Thonny IDE version 3 but still needs version 2. To get a good working system install the specific versions of the Ev3dev operating system and Thonny IDE mentioned below in the installation instructions. 

The ev3devcontext package has as dependency on the rpyc package with major version 4. It works with the latest python versions. (python 3.7.x when writing this text)

In the future I will try to improve the plugin so that it works with the eclipse and Intellij Idea IDEs.

## Install Ev3dev operating system on sdcard


The thonny-ev3dev plugin requires an alternative operating system from a microSD card, called ev3dev, which makes it possible to run, a Debian Linux-based operating system. The ev3dev operating system runs from a microSD card and doesn’t ever touch the firmware installed on the EV3. 

The thonny-ev3dev plugin requires a pretty new version called 'stretch' of the ev3dev operating system:

1. download [image here](https://github.com/ev3dev/ev3dev/releases/download/ev3dev-stretch-2019-03-03/ev3dev-stretch-ev3-generic-2019-03-03.zip)

2. install the ev3dev image on the microSD card as described here: http://www.ev3dev.org/docs/getting-started/

Note: thonny-ev3dev requires a least the stretch version of ev3dev because it uses the new brickrun utility to supply starting the program on the ev3 remotely from the Thonny IDE, which then executes in the exact same way on the EV3 as if it was started from the brickman GUI on the EV3 itself.  For details see the [ev3dev-stretch fundamentals page](http://docs.ev3dev.org/en/ev3dev-stretch/programming/fundamentals.html#running-programs). Also only since the stretch version of ev3dev does it [support outputting the stderr to a .err.log file](http://docs.ev3dev.org/en/ev3dev-stretch/programming/fundamentals.html#stderr). 

## Enable usb tethering mode on the EV3

The thonny-ev3dev plugin assumes by default that you use USB tethering mode on the ev3 with the default ev3dev credentials to connect with usb cable to the ev3.

    ip=192.168.0.1
    user=robot
    password=maker

The reason for using usb tethering is the fixed ip=192.168.0.1. Once setup you can allows access the EV3 brick by just connect the usb cable and you can just connect using this ip address.

To enable tethering on the EV3 brick do the following:

* Insert the microSD card into the EV3 brick
* Disconnect USB cable (if connected)
* Start (or reboot) the EV3 brick
* In the menu select:
  * Wireless and Networks > Tethering > Gadget : click ‘enter/OK’ button to enable (if not yet enabled)
  * Note: switching between enable / disable does not work without rebooting
* Then EV3 setups a LAN where the EV3 has IP address 192.168.0.1 and the EV3 brick is also the router of this LAN
* This IP address is shown on top of screen when not connected to notebook/PC via USB – it disappears when connected via USB

For more details see [[Connect with EV3]].




## Install Thonny with ev3dev plugin

Thonny is an Integrated Development Environment (IDE) for Python.  
See the demo video at the website http://thonny.org/ which explains Thonny nicely.
The thonny-ev3dev plugin extends the Thonny IDE to more easily program the EV3. 


* Download and install the Thonny IDE version 2.1.22 from 
https://github.com/thonny/thonny/releases/tag/v2.1.22. Note: that version 3 is not  yet supported by this plugin.
* Start the Thonny IDE
* Within the Thonny IDE install ev3devcontext package
  * Tools > Manage packages
  * In the pop-up window, type om Search box: ev3devcontext
  * Click Search button 
  * Click Install button
  * Note: also installs dependencies 'rpyc', 'python-ev3dev', and 'python-ev3dev2'.


  
* Within the Thonny IDE install the thonny-ev3dev plugin for easy programming the EV3 
  * Tools > Manage plug-ins <br>Notice: not Manage packages, we are now extending the IDE.
  * In the pop-up window, type om Search box: thonny-ev3dev
  * Click Search button – should find https://github.com/harcokuppens/thonny-ev3dev 
  * Click Install button
  * Note: also installs dependencies 'thonny', and 'ev3devcmd'. The 'ev3devcmd' dependency again has as dependencies 'rpyc', 'paramiko', and 'ev3devcontext'.


* Exit Thonny and start it again (plugins are loaded at startup)

* Connect the Thonny IDE to the EV3 brick as described [here](Connect-with-EV3)

* From within the Thonny IDE give the command to install the thonny-ev3dev plugin additions to the ev3dev sdcard 

  * Tools > Install ev3dev additions to the ev3dev sdcard on the EV3 
 
* You are now finished installing.

## Epilogue 

Why are the ev3dev additions needed?

The thonny-ev3dev plugin makes it more easier to program the EV3, however to achieve this 
some small additions to the ev3dev operating system are needed:
* the thonny-ev3dev plugin supports write one program but run in 3 different ways by using the ev3devcontext library. This library needs to be installed on the EV3. 
* the thonny-ev3dev plugin supports running an EV3 program from the pc over a connection remotely steering the EV3. However to supply this mode the ev3dev operating system must run a RPyC server. This service must be installed (rpyc-4.1.2) and configured to automatically run it on the EV3 when the EV3 is started.
* the thonny-ev3dev plugin supports remotely starting an EV3 program on the EV3 from the Thonny IDE. To implement this the ev3dev operating system needs the brickmanrun program installed.

Thus without installing the additions:
* not working 
  * remote control mode to run/debug program on pc but steering the EV3 remotely
  * start command;  starts program on EV3 remotely from pc
  * soft reset of the EV3 
* still working using standard ev3dev library in code
  * upload script to EV3
  * fetch log file from EV3 
  * cleanup EV3 


Note that you can also install the ev3dev additions with the ev3dev command-line tool. The thonny-ev3dev plugin and the ev3dev command-line tool both use the ev3devcmd library to implement this functionality. The thonny-ev3dev plugin just integrates the functionality of the ev3devcmd library into Thonny using nice buttons, menus and magic commands. For details see the [use without IDE](use-without-IDE) page.
 