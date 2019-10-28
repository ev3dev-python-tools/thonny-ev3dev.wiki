The basic functionality is delivered by the ev3devcmd and the ev3devcontext packages. 
* the [ev3devcmd package](ev3devcmd.md)  delivers 
   * the ev3devcmd library delivering the commands {list,upload,start,download,delete,cleanup,install_additions,softreset,stop}
   * the ev3dev command-line tool wrapping  the ev3devcmd library for easy access on the command-line
* the [ev3devcontext package](ev3devcontext) delivers the ev3devcontext library which enables your EV3 program to run in different contexts without changing a line of code.

The thonny-ev3dev plugin just integrates the  functionality of the ev3devcmd library into Thonny using nice buttons, menus and magic commands. The ev3devcontext library must be used when writing EV3 programs. 

This means that other IDE's can also use the ev3devcmd library to integrate EV3 support into them.

This also means that instead of Thonny you can just use any editor with the ev3dev command line tool delivered by the ev3devcmd package. It delivers exactly the same functionality! However remember to use the ev3devcontext library in your EV3 program to enable the program itself to switch contexts. For more info see [ev3devcontext mode switching and configuration](ev3devcontext#mode-switching-and-configuration).

However an IDE can be more convenient sometimes. For example it automatically switches running mode for you by just pressing the right button.

