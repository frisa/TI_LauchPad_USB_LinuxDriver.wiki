# The simple linux USB device driver for TI LauchPad
![The title image](https://github.com/frisa/TI_LauchPad_USB_LinuxDriver/blob/master/TI_LinuxDriver.JPG)

# The linux kernel driver (PC side)
## System Requirements
The prerequisites for the development are listed in following paragraph:
- operation system Linux Debian 8 "Jessie", used kernel version 3.16.0-4-amd64
- integrated development environment Code Composer Studio Version: 6.1.2.00015
  There could be used some other IDE like Eclipse, SlickEdit, CodeBlocks and so on, 
  the decision use the CCS was done because of the free availability and possible usage
  also for the development of the low-level software for the Cortex-M4
- GCC compiler version (Debian 4.9.2.-10) 4.9.2

##System preparation
### Install the Code Composer Studio
The installation of this software package is provided from the company Texas Instruments and in fact it is the extension for the Eclipse IDE, so it makes this environment handy for more kind of development not only for the embedded systems.
The installation work instructions could be found on the following web page: http://www.ti.com/tool/ccstudio

### Download the linux kernel source tree
Command which gets the kernel source tree is following apt-get source linux-image-$(uname -r) , you can also download it directly as package there is more other options. The best way how to get the version controlled source files for the kernel is to clone the git repository https://github.com/torvalds/linux.git and make checkout for the appropriate kernel version.

### Build and install the kernel
For the development purpose could be also helpful to install the pure kernel, which is not affected with some specific distribution extensions and which could be compiled with appropriate compiler switches which allow to debug the kernel modules running in the kernel address space. The work instruction how to do that could be found here: https://www.debian.org/releases/stable/i386/ch08s06.html.en, as the source there can be used the git repository from previous step. The command to install the image of new kernel is following: 
- fakeroot make-kpkg --initrd --revision=1.0.custom kernel_image
- dpkg -i ../linux-image-3.16-subarchitecture_1.0.custom_i386.deb
- shutdown -r now

### Get the kernel header tree
There is also necessary to install the linux kernel header tree, so the compiler can use it like include path. The command to do so is following: apt-get install linux-headers-$(uname -r)

## The Kernel Driver handling the TI device
The device will will control the board in the character device fasion (not the block device) to acces the deivce in the byte-wise. The kernel module, which will be handling the connected hardware device, will contain for simplicity two main logical spaces: 
- driver, to handle the creation of the device according the vendor and product ID.
- device, to handle the commands sent/recive to/from the TI board with the write and read commands.

The commented source code can be seen here: https://github.com/frisa/TI_LauchPad_USB_LinuxDriver/blob/master/TI_LauchPad_USB_LinuxKernelDriver/tikmodule.c  

# The Cortex-M4 embedded software (Board side)
## Use the IDE Eclipse for TI Lauchpad
The board could be also programed with the Eclipse IDE. To make the environment running follow the steps here: http://kernelhacks.blogspot.de/2012/11/the-complete-tutorial-for-stellaris_25.html 

##The working example is shown on the following short movie:
https://www.youtube.com/watch?v=JijeiWcjPs8&feature=youtu.be



