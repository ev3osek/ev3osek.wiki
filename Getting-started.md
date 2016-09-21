This guide helps you compiling and running example programs as well as creating own programs. It isn't bound to any specific IDE, of course you can use one. Beside the standard developing method that is described in this document, we're going to offer another method in the future. It will follow the language workbench approach by using mbeddr. Even then its good to read this guide first.

# Prerequisites
- Knowledge about OSEK (tasks, oil files, alarms etc.)
- Lego Mindstroms EV3 (no need to flash any firmware/bios etc.)
- micro SD card (FAT32) + reader (EV3 starts your program from the micro SD card out of the box)
- Linux (we used Manjaro 15 or Debian 8. Windows + cygwin might work too?)
- EV3console adapter (optional, for debugging purposes)

# Setting up the toolchain for compiling and running programs

First of all you need to install the following packages (in brackets the corresponding package in Debian)
- make
- arm-none-eabi-binutils (binutils-arm-none-eabi)
- arm-none-eabi-gcc (gcc-arm-none-eabi)
- arm-none-eabi-newlib (libnewlib-arm-none-eabi)
- uboot-tools (u-boot-tools)
- wine
- wine-mono (not installed)
- wine-staging (not installed)
- picocom - optional, useful for debugging

`apt-get install make binutils-arm-none-eabi gcc-arm-none-eabi libnewlib-arm-none-eabi u-boot-tools wine`

If you are running a 64 bit Debian, you also need to run `dpkg --add-architecture i386 && apt-get update && apt-get install wine32`.

Now you should download ev3OSEK. Clone it with git or download it with your browser by using the files provided in the releases tab.

## Installing mbeddr

You can also use the IDE mbeddr IDE. Follow the instructions for install at [http://mbeddr.com/download.html](http://mbeddr.com/download.html). You also need the tools mentioned above.

# Build and run programs (using example projects first)

Now you need at least a micro SD card.

Open a shell. Chane directory to `../newlib`. Run `make`. This steps needs to be done only once.

[1] I've got 2 servo motors, 1 light sensor and 1 touch sensor handy. Fine you're able to build and run the linefollower example program. You will see your EV3 following dark thick lines on a brighter backround (the edge of a carpet may be sufficient). Run a shell and change the directory to `../example/linefollower`.
[2] If you haven't got those sensors, you won't see if the programm is running properly. In that case, if you have an EV3console adapter (sensor port to usb connector) follow the instructions as explained in the debugging section below first. After that open your shell and browse to `../example/AlarmTwoTasksResource` instead.
[3] If you don't have any of these items, just continue with any example. However you won't see anything happen after running the example programs.

Now continue reading and skip [ ]-paragraphs that don't have the number you've choosen.

Within an example project folder all you have to do now is running `make`. If the build process was successfully the boot.scr file and *.bin file will be created (+ some others u don't need to care about). Now copy both (!) files to a micro SD card. Possibly override exising files. Make sure that the card uses the FAT32 file system.

Turn off your EV3.

[1]
Prepare your linefollower. [Here](Example projects) is described how.
[/1]

[2]
Connect the EV3console as described in the debugging section and start picocom.
[/2]

Insert the micro SD card into the EV3.

Turn on the brick. Your program will be started.

[1] Press the touch button (don't press too short). See what happens. [/1]

[2] Picocom should print some "starting task" and "terminating task" messages. [/2]

[3] You probably won't see anything happen. [/3]

Press the top left button to turn off the brick.

Now you're ready for your first own ev3OSEK programm. Even if you didn't use the linefollower example or the debugging features yet. Your own program might use sensors you own. If not done yet, continue with the debugging section.

# Debugging

For debugging you need the picocom tool and the EV3console adapter. This allows you to send messages to your development system. Within ev3OSEK programms one can call `printf("my debug message\n\r")`. This message will be shown within the picocom shell.

Preferably you should connect the EV3console adapter with the port 1 (!) of the EV3 and a USB port of your development system before you start your application.

After that run the following command within a shell `sudo picocom --databits 8 --stopbits 1 --baud 115200 --parity n --f n /dev/ttyUSB0`. Maybe you have to adjust the last parameter.

Now you can run your program as described above.

# Build your own program

Firstly create a new folder for your project within the examples folder or duplicate an example project folder and adjust it according to your wishes.

You as a developer come in contact with these artifacts within an project:
- oil file
- c files
- ECRobot-C-API
- makefile

Within the oil file you specify every relevant information like the existing tasks, resources, alarms and so on. Those information are used to create the underlying rtos (especially the scheduling algorithm).

Within the c-files you're implementing your tasks and using the things you specified in the oil file. Including `ecrobot_interface.h` into your source files gives you access to the [ECRobot-C-API](ECRobot-C-API). This offers you the ability to interact with sensors and the servo motors.

Within the makefile you need to make changes before your run make. Correct the name of your project, the names of your source files and the name of the oil file.

Now it's your turn. Develop your programs source code.

After that, building your own project is as easy as building example projects. Just run `make` within your project.

Currently only one program can be stored on a SD card at once.

# Life hack

Manually copying the *.scr and *.bin file on the sd card is really annoying, isn't it? Create a folder called `sd` withing `/mnt/`. Then the makefile is trying to save both files directly to your micro SD card. Root access is needed. Existing *.scr and *.bin files will be deleted.

# Build and run programs using mbeddr

## Using example projects

Check out the whole project and open the solution under the oil-mps directory with mbeddr. Open the BuildConfiguration of the model you want to create and adjust the path to your ev3osek-directory. This is important for the generated project's makefile to find the EV3OSEK-makefile. Then right-click on the model and select [Rebuild Model]. The project will then be generated, output to [git-directory]/oil-mps/solutions/[solution name - oil.sandbox in our case]/source_gen/[project - oil/Sandbox/[project] in our case]/, made, and also copied to an inserted sd-card as described in the life hack. Now insert the SD-card into your EV3 and have fun!

## Create new projects

1. Check out the whole GitHub-project and open the solution under the oil-mps directory with mbeddr.
2. Right-click on the solution and create a new Model.
3. In the Model properties dialog under Used Languages add `com.mbeddr.core` and `de.whz.osek`and `de.whz.osek.mindstorms`.
4. Right-click on the new Model and add minimum the three New Roots `Implementation Module`, `OilFile` and `BuildConfiguration`.
5. In the OilFile you will have to declare your system environment.
6. In the Implementation Module(s) you write your code. Add the OilFile in the Imports-section to access the declared Tasks, Events, Resources and Counters. Simply use them. You don't need the declaration stuff of normal OSEK-C-Code, the Generator will insert it for you. 
7. In the BuildConfiguration add `EV3` as platform and `OsekExecutable` as Binary. Add the OilFile and the Implementation Module as well as all used External Modules to the OsekExecutable's modules.
8. Right-click on the Model and select [Rebuild Model]. The output will be stored under the solution's directory in the source_gen folder. and copied to an inserted SD-card.