When installing the thonny-ev3dev python package in your local python3 installation it will also install
and "ev3dev" cmdline program. 

The ev3dev cmdline program uses the ev3devcmd library to make it possible to upload/start/download/delete/cleanup programs from the EV3 using a command shell on your PC.

The ev3dev cmdline programs support for each action of upload/start/download/delete a subcommand.
To list all subcommands run:

    $ ev3dev --help
    usage: ev3dev [-h] [-a ADDRESS] [-u USERNAME] [-p PASSWORD]
                  {list,upload,start,download,delete,cleanup,install_additions} ...

    positional arguments:
      {list,upload,start,download,delete,cleanup,install_additions}
        list                list all files in home folder on ev3
        upload              upload file to ev3
        start               start file on ev3; must already be on ev3
        download            download file from ev3
        delete              delete a file in home folder on ev3
        cleanup             delete all files in home folder on ev3
        install_additions   install additions on the ev3 for thonny-ev3dev when
                            just having installed a newly installed ev3dev image

    optional arguments:
      -h, --help            show this help message and exit
      -a ADDRESS, --address ADDRESS
                            network address of ev3. Can also be set with EV3IP
                            environment variable.
      -u USERNAME, --username USERNAME
                            username used to login with ssh on ev3. Can also be
                            set with EV3USERNAME environment variable.
      -p PASSWORD, --password PASSWORD
                            password used to login with ssh on ev3. Can also be
                            set with EV3PASSWORD environment variable.

To list help for a specific subcommand use the '--help' option after the subcommand. Eg.

    $ ev3dev upload --help
    usage: ev3dev upload [-h] [-f] file

    positional arguments:
      file

    optional arguments:
      -h, --help   show this help message and exit
      -f, --force  overwrite file if already exist