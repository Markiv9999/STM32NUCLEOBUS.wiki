
***
To use rtems, it is necessary to install the tools needed to build rtems and the relevant board support package onto the stm32nucleoL476RG board.

**It is absolutely necessary to install the rtems toolset using rtems source builder in Linux as my windows installation attempts on Windows 10 Home (Version 10.0.19045 Build 19045) failed at varying points for the rtems versions. I used MSYS2 to install necessary dependencies** 

The rtems installation documentation details the steps to follow. See quickstart in [https://docs.rtems.org/branches/master/user/start/index.html](https://docs.rtems.org/branches/master/user/start/index.html). **Important, the installation documentation is a bit outdated**. Take a look at the host computer page before installing your flavor of linux and make sure rtems has instructions for it. In my experience, I could skip 4.1 after just making sure a version of python3 is installed. 

I personally used Arch Linux because it is minimalistic in nature (and small in size) and installed it as a virtual machine using oracle VM Virtualbox.(before running the archlinux on virtualbox make sure you assign about 30gb of harddisk space, no need to preallocate and select enableEFI(for special oses only)).

It might make sense to use one from Fedora, Raspbian, Linux Mint, NetBSD as they only need to install packages and not have to change anything else before installation because the documentation of rtems seems to be outdated. However, using any of the recommended versions should work with some tinkering.

In case you choose archlinux, once you are in you can either choose to follow the archlinux install wiki ([https://wiki.archlinux.org/title/installation_guide](https://wiki.archlinux.org/title/installation_guide)), which is very interesting as you will get a good understanding of how the system works through the process and you will get a minimal working installation. The wiki instructions were working as of 03/07/2024.

Alternatively, if you are strapped for time, use 
`archinstall`
and select all the options you want. Note, I was not able to select the linux real time kernal in archinstall, but it is an option when manually installing.

Once you are in, install the required packages listed in RTEMS documentation:

>  The following packages are required on a fresh Archlinux 64bit installation:

>  `pacman -S base-devel gdb xz unzip ncurses git zlib`

**The following instructions to change texinfo seem to be outdated, as the AUR does not seem to have texinfo-legacy anymore and pacman does not let us uninstall texinfo without removing base-devel, which depends on it.  The installation proceeded successfully when ignoring this instruction.**

>  Archlinux, by default installs texinfo-5 which is incompatible for building GCC 4.7 tree. You will have to obtain texinfo-legacy from AUR and provide a manual override:

>  ` pacman -R texinfo`
>   `yaourt -S texinfo-legacy`
>   `ln -s /usr/bin/makeinfo-4.13a /usr/bin/makeinfo`


Note, yaourt required package yaourt to be installed (see [https://archlinux.fr/yaourt-en](https://archlinux.fr/yaourt-en))

Next, install tool suite of rtems using rtems source builder, follow quick start (https://docs.rtems.org/branches/master/user/start/index.html) till end of 2.4 (but install arm, not sparc). 

Next get latest rtems sources from rtems github/gitlab or FTP server (see https://docs.rtems.org/branches/master/user/start/sources.html). This will have the waf, wscript files and bsp, spec folders along with more folders.

The following instructions are meant to be followed from inside the downloaded rtems source folder.
From DelfiSpace Github download the stm32l4 bsp and add folder to bsp/arm/.
Download stm32/4 spec and add to spec/bsp/arm/
Open spec/cputoolkits/libdebugger.yml. Comment lines pointing to objdbgarm using # (if in doubt see yml file in rtems_build_patches repository).
The file should be something like:
***
* ` b/spec/build/cpukit/libdebugger.yml`
* `@@ -14,8 +14,8 @@ install-path: ${BSP_LIBDIR}`
*  `links:`
*  `- role: build-dependency`
*    `uid: objdbgaarch64`
* `+  #- role: build-dependency`
* `+    #uid: objdbgarm`
*  `- role: build-dependency`
*    `uid: objdbgi386`
*  `- role: build-dependency`

This will stop a libdebugger error from appearing during build. 

Next follow manual BSP install instructions for rtems (2.5.2).

With successful waf build and install stm32l4 bsp is now installed into the tool suite. 

Next follow 2.7 (building an application to make the initial rtems project) 

To run on stm32l4 board follow 9.8.2 and TBD



