# Repository structure

folder | description
--- | ---
doxygen | Contains the generated documents of the source code. Most of all only ECRobot and device drivers are annoted. See ECRobot-C-API how to read it. Generating your own documentation is described later.
ECRobot | Contains the ECRobot-C-API.
example | Contains example projects that use ev3OSEK.
leJOS_EV3 | Contains the ported device drivers. Furthermore the ev3ninja-project code and parts of StarterWare from TexasInstruments are located here.
newlib | Contains the C standard library (libs) for EV3. Additionally libgcc for ARMv5 is located here including the linker script and the make files.
oil-mps | Contains the MPS project. Languages, Solutions and all MPS relevant files are located here.
OSEK_EV3 | Contains the OSEK kernel, that was adjusted for EV3. Also you'll find the system generator from nxtOSEK here.
TexasInstruments | Contains relevant source and header files from TexasInstruments StarterWare.

# Learn about the source code

Sure, read it - it's annotated. Understanding dependencies between source files can be traced easy with doxygen. It shows you include dependency graphs for source files and call graphs for functions. The html version of the generated documentation is probably best suited for this.

# Generate doxygen documentation from source code

This projects uses doxygen. [Here](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) you'll find more information of how to annotate the source code.

How to view documentation is decribed [here](ECRobot-C-API).

To generate the documentation from source code you need to install the following packages:

- doxygen
- graphviz
- texlive-bin
- texlive-core
- texlive-latexextra
- poppler
- poppler-data
- poppler-qt4
- poppler-qt5

Open a shell and change directory to the ev3OSEK root folder. Here you also find the `Doxyfile`. Just run `doxygen` in the shell. The html version within `/doxygen/html` will be regenerated now. To generate the TeX and pdf version afterwards change directory to `/doxygen/latex/` and run `make`.

# Boot process

While building a project a boot.cmd file is created. It contains 2 instructions. The first instructions copies your program/osek binary file to 0xC1000000. The second instructions jumps to this adress and the program starts. mkimage, a tool shipped with uboot converts the boot.cmd file into the boot.scr file. EV3 uses uboot as bootloader, recognizes and executes this boot.scr file automatically.

# Links

Here is a list of the most important references we used to create ev3OSEK.

- [OSEK/VDX](http://portal.osek-vdx.org/index.php): Official OSEK website (which seems to be offline)
- [nxtOSEK](http://lejos-osek.sourceforge.net): We used this to create ev3OSEK.
- [leJOS](http://www.lejos.org/nxj-downloads.php): Provides the device drivers for nxtOSEK. We ported those drivers or created own ones.
- [Manjaro](https://manjaro.github.io): It was our development platform.
- [newLib](https://www.sourceware.org/newlib): We implemented some basic char and string operations to use UART debugging.
- [libgcc.a](https://github.com/xobs/fernly): Compiled version for ARMv5.
- [ev3dev](http://www.ev3dev.org/): Another OS for EV3. Provides helpful information and source code.
- [Offical EV3](https://github.com/mindboards/ev3sources): Offical EV3 source code.
- [ev3ninja web](https://github.com/ev3ninja/ninjastorms) & [ev3ninja doc](https://publishup.uni-potsdam.de/files/7063/tbhpi90.pdf): Another OS for EV3 providing additional helpful information.
- [AM1808 doc](http://www.ti.com/lit/ds/symlink/am1808.pdf): Documentation for the TexasInstruments AM1808 SoC
- [AM1808 reference](http://www.ti.com/lit/ug/spruh82a/spruh82a.pdf): Techinal reference for the TexasInstruments AM1808 SoC
- [ADC doc](http://www.ti.com/lit/ds/symlink/ads7957.pdf): Technical reference for the ADC EV3 uses.
- [uboot](http://git.denx.de/?p=u-boot.git;a=tree;hb=HEAD): The EV3 bootloader