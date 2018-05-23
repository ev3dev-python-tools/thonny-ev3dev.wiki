## Install Thonny with ev3dev plugin

Thonny is an Integrated Development Environment (IDE) for Python.  
See the demo video at the website http://thonny.org/ which explains Thonny nicely.
The thonny-ev3dev plugin extends the Thonny IDE to more easily program the EV3. 

* Download and install the Thonny IDE from http://thonny.org/ (see top of main page)
* Start the Thonny IDE
* Within the Thonny IDE install the python-ev3dev package which is the Python API to program EV3 bricks, and the rpyc package which is the Python API which lets you remotely control an API using the RPyC protocol. 
  * Tools > Manage packages
  * In the pop-up window, type om Search box: python-ev3dev
  * Click Search button 
  * Click Install button
  * In the pop-up window, type om Search box: rpyc  
  * Click Search button
  * Click Install button
  * Exit Thonny and start it again
* Within the Thonny IDE install the thonny-ev3dev plugin for easy programming the EV3 
  * Tools > Manage plug-ins <br>Notice: not Manage packages, we are now extending the IDE.
  * In the pop-up window, type om Search box: thonny-ev3dev
  * Click Search button – should find https://github.com/harcokuppens/thonny-ev3dev 
  * Click Install button
  * Exit Thonny and start it again
