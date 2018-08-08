The basic functionality is delivered by the ev3devcmd and the ev3devcontext packages. 
* the [ev3devcmd package](ev3devcmd)  delivers 
   * the ev3devcmd library delivering the commands {list,upload,start,download,delete,cleanup,install_additions,softreset,stop}
   * the ev3dev command-line tool wrapping  the ev3devcmd library for easy access on the command-line
* the [ev3devcontext package](ev3devcontext) delivers the ev3devcontext library which enables your EV3 program to run in different contexts without changing a line of code.

The thonny-ev3dev plugin just integrates the  functionality of the ev3devcmd library into Thonny using nice buttons, menus and magic commands. The ev3devcontext library must be used when writing EV3 programs. 

This means that other IDE's can also use the ev3devcmd library to integrate EV3 support into them.

This also means that instead of Thonny you can just use any editor with the ev3dev command line tool delivered by the ev3devcmd package. It delivers exactly the same functionality! However remember to use the ev3devcontext library in your EV3 program to enable the program itself to switch contexts.

However an IDE can be more convenient sometimes. For example it automatically switches running mode for you by just pressing the right button.

## Switch ev3devcontext mode on PC

To run an EV3 program, using the on the PC which remotely steers the EV3 you have to inform the ev3devcontext library to switch to this mode. By default when running an EV3 program on the PC it would use the simulator. To make the ev3devcontext to switch mode to remotely steering you have to set the environment variable **EV3MODE=remote**  when running the program. The ev3devcontext library also needs to know the ip address of the EV3 which it fetches from the **EV3IP** environment variable. 

The thonny-ev3dev plugin automatically internally sets these environment variables when pressing the remote control mode run button, but doesn't set it when pressing the normal run button. 

### on the command-line

Run on PC on simulator:

    python3 ev3program.py

Run on PC remotely steering the EV3:

    EV3MODE=remote EV3IP=192.168.0.1  python3 ev3program.py

Note: when running the program on the EV3 it automatically detects this and the ev3devcontext library just uses the ev3dev library implementation.