**Building application with Qt Creator GUI For CompuLab boards**
***
# 1) First installation and Qt definitions. 
General : The procedure i general is :
* Build the ARM environment on your desktop
* Configure the Qt tool
1. 	Define the tools (compiler, qmake, etc.)
1. 	Define a “Kit” (a collection of tools)
These steps are required only once.

Now you can open any project, and build it, by defining it to use the Kit you defined.
1.1) The first step is to build and install the compuLan-Qt-build environment. Do Installation as defined in :

[Installation instructions](https://github.com/compulab-yokneam/meta-compulab/tree/devel/recipes-bsp/images)


https://github.com/compulab-yokneam/meta-compulab/tree/devel/recipes-bsp/images

The following sections assume the installtion was as described above, and under /opt/fsl-imx-xwayland/4.14-sumo

1.2) Run the script that defines to environment:
 . /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux

2) Running and defining the Qt Creator (Qt’s GUI tool)
Each time before you run the Qt Creator for the compuLab target, you need to setup the environment variables:
2.1) Run :
. /opt/fsl-imx-xwayland/4.14-sumo/environment-setup-aarch64-poky-linux

Note : This script will change your environment variables. Once you run this script, you will not be able to create “Desktop” apps from the same terminal using Qt. You will need to open a new Terminal and Qt tool.
2.2) In the same terminal-shell window run, start the Qt Creator tool by:
qtcreator &

2.2) Define the Compilers

Go to Tools / Options / Kits / Compilers


![Compilers page](https://pages.github.com/images/source-setting@2x.png)


file:///home/eli/Pictures/Screenshot%20Kit.png

https://pages.github.com/images/source-setting@2x.png



- Press Add / Custom / GCC. Choose a name as you wish, and define the path
(For the above installation is should be /opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-g++)


Press Apply


- Press Add / Custom / C (even if no C requires, you will get warning if this is not defined), so define it the same as the GCC


Press Apply

2.3) Add / define Qt Version (qmake):
Press the Qt Version Tab. Add.
Choose the qmake. In the above installation is it should be :
/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/qt5/qmake


2.4) Define the debugger
The debugger is not required unless you are going to use it.
Goto Debuggers tab, press Add. Choose a name, and configure the path. It should be :
/opt/fsl-imx-xwayland/4.14-sumo/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux/aarch64-poky-linux-gdb
