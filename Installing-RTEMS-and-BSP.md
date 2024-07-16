How to install rtems:

Firstly, install tool suite of rtems using rtems source builder, follow quick start (https://docs.rtems.org/branches/master/user/start/index.html) till end of 2.4 (but install arm, not sparc). 

Next get latest rtems sources from rtems github/gitlab or FTP server (https://docs.rtems.org/branches/master/user/start/sources.html). This will have the waf, wscript files and bsp, spec folders along with more folders.
Download the stm32l4 bsp and add folder to bsp/arm/.

From DelfiSpace Github download stm32/4 spec and add to spec/bsp/arm/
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

With successful build and install stm32l4 bsp is now installed. 

Next follow 2.7 (building an application to make the initial rtems project) 
To run on stm32l4 board follow 9.8.2: