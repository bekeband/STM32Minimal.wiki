# Use the GDB debugger!
The gdb debugger to run I made a simple script, whitch can run in FirstProject directory. The file is startdebug.sh and its contains:

      #/bin/sh
      arm-none-eabi-gdb -eval-command "target remote localhost:3333" Debug/FirstProject.elf

To run this file we got the next screen:
 ![GDBStart](https://github.com/bekeband/images/blob/master/GDBStart.png?raw=true)