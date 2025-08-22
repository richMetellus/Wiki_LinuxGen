#################################################
Linux Useful Commands
#################################################

********************
Description
********************

This is a collection of a lot of useful command I find to be handy in linux.
It is a collection of how to.


********************************
File Search And Manipulation
********************************

How to find file location given a name but exclude some folder
===============================================================

1. Using find and grep -v
   
   find </path/to/directory> -iname "<string to search>" | grep -v <path/to/dir/to/exclude> 
 
   .. code-block:: bash
      :caption: Examples
      
      # This will exclude anything that match build
      $ find  . -iname "linux-yoto*" | grep -v ./build
      
      #Similar way we can exclude multiple directories also
      find -iname findme | egrep -v "bit|cry"
    
    - This is very slow for large directory


- The ``-iname`` flag will cause to be case insensitive search
- grep ``-v`` flag <argument> will exclude the anything from the after the flag from output

How to find all files containing specific text
====================================================

* `Stack overflow link <https://stackoverflow.com/questions/16956810/how-to-find-all-files-containing-specific-text-string-on-linux>`_

.. code-block:: bash

    grep -rnw '/path/to/somewhere/' -e 'pattern'

- ``-r`` or ``-R`` is recursive,
- ``-n`` is line number, and
- ``-w`` stands for match the whole word.
- ``-l`` (lower-case L) can be added to just give the file name of matching files.
- ``-e`` is the pattern used during the search

You can also pass the ``-i`` flag to ignore case.

Along with these, --exclude, --include, --exclude-dir flags could be used for efficient searching:

- This will only search through those files which have .c or .h extensions:

    - ``grep --include=\*.{c,h} -rnw '/path/to/somewhere/' -e "pattern"``

- This will exclude searching all the files ending with .o extension:

    - ``grep --exclude=\*.o -rnw '/path/to/somewhere/' -e "pattern"``

- For directories it's possible to exclude one or more directories using the ``--exclude-dir``
  parameter. For example, this will exclude the dirs dir1/, dir2/ and all of them matching *.dst/:

    - grep --exclude-dir={dir1,dir2,*.dst} -rnw '/path/to/somewhere/' -e "pattern"

***********************************************
Kernel Driver and Kernel Parameters 
***********************************************

How to pass u-boot parameters to kernel
==========================================

* `NXP Community Source <https://community.nxp.com/t5/i-MX-Processors/Passing-u-boot-parameters-to-kernel/m-p/493097>`_
* `Dave change Linux command line param <https://wiki.dave.eu/index.php/Change_Linux_Command_Line_Parameter_from_U-boot>`_

You can pass the u-boot parameters by command ``setenv bootargs <your arguments>`` from u-boot terminal. 
After boot the kernel you can read it by ``cat /proc/cmdline``

.. code-block:: bash
   
   Hit any key to stop autoboot:  0
   ZynqMP> setenv bootargs uio_pdrv_genirq.of_id=generic-uio
   ZynqMP> saveenv
   Saving Environment to FAT... OK
   ZynqMP> boot


How to list kernel modules or linux-kernel drivers
=====================================================

Sources

* https://www.xmodulo.com/find-information-builtin-kernel-modules-linux.html#:~:text=The%20Linux%20kernel%20shipped%20with,statically%20compiled%20into%20the%20kernel.
* https://www.cyberciti.biz/faq/howto-display-list-of-modules-or-device-drivers-in-the-linux-kernel/

On a terminal you can list the modules as such
``less /proc/modules`` or through the list module command ``lsmod``

.. code-block:: bash 

    root@tob-t1:~# less /proc/modules
    dmaproxy 16384 0 - Live 0xffff800008db5000 (O)
    mali 233472 0 - Live 0xffff800008df1000 (O)
    zynqmp_r5_remoteproc 16384 0 - Live 0xffff800008de8000
    uio_pdrv_genirq 16384 0 - Live 0xffff800008db0000

    root@tob-t1:~# lsmod
    Module                  Size  Used by
    dmaproxy               16384  0
    mali                  233472  0
    zynqmp_r5_remoteproc    16384  0
    uio_pdrv_genirq        16384  0

in ``lsmod`` 

First column 

 - is Module name 

and second column

- is the size of the modules i..e the output format is module name, size, use count, list of referring modules.

To find more info about any module or driver, type the following command::
    
    modinfo <driver-name-here>

.. code-block:: bash

    root@tob-t1:~# modinfo uio_pdrv_genirq
    filename:       /lib/modules/5.10.0-xilinx-v2021.2/kernel/drivers/uio/uio_pdrv_genirq.ko
    alias:          platform:uio_pdrv_genirq
    license:        GPL v2
    description:    Userspace I/O platform driver with generic IRQ handling
    author:         Magnus Damm
    alias:          of:N*T*C*
    alias:          of:N*T*
    depends:
    intree:         Y
    name:           uio_pdrv_genirq
    vermagic:       5.10.0-xilinx-v2021.2 SMP mod_unload aarch64
    parm:           of_id:Openfirmware id of the device to be handled by uio (string)


The Linux kernel shipped with the latest Linux distributions comes with relatively a small number of "built-in modules", 
while the rest of hardware-specific drivers or custom capabilities exist as "loadable modules" which you can selectively load or unload.

The built-in modules are statically compiled into the kernel. Unlike loadable kernel modules which 
can be dynamically loaded, unloaded, looked up or listed using commands like ``modprobe``, ``insmod``, 
``rmmod``, ``modinfo`` or ``lsmod``, built-in kernel modules are always loaded in the kernel upon boot-up, 
and cannot be managed with these commands.

To see all the kernel modules that are compline into the filesystem
``cat /lib/modules/$(uname -r)/modules.builtin | grep gpio``


You can also get a hint on what modules are built-in by running:
``grep "=y" /boot/config-$(uname-r) | more``

* TODO: This is not currently available in my yocto build. I need to look for a way to enable it

************************************************************
How to read from or write to register address using devmem
************************************************************

When working with GPIO sometimes it is useful to see if you can write to the some gpio pins.
devmem is a tool that can verify proof of concept that the gpio is working.

- it require root access
- it is not the best way to control gpio through user space.

To read using ``devmem`` just specify the address and the bus width (8,16, 32, 64) of the address to write.


.. code-block:: bash

   root@tob-t1:~# devmem 0x81002000 32
   0x00000001
   root@tob-t1:~# devmem 0x81002000 64
   0x0000000100000001

To write the register, provide address, bus width, value.

.. code-block:: bash
   
   root@tob-t1:~# devmem 0x81002000 32 0x0
   root@tob-t1:~# devmem 0x81002000 32
   0x00000000
   


************************************************************
How to read information about the cpu in Linux
************************************************************

You can make use of the file /proc/cpuinfo

.. code-block:: bash

   root@tob-t1:~# cat /proc/cpuinfo
   processor       : 0
   BogoMIPS        : 200.00
   Features        : fp asimd aes pmull sha1 sha2 crc32 cpuid
   CPU implementer : 0x41
   CPU architecture: 8
   CPU variant     : 0x0
   CPU part        : 0xd03
   CPU revision    : 4
   
   processor       : 1
   BogoMIPS        : 200.00
   Features        : fp asimd aes pmull sha1 sha2 crc32 cpuid
   CPU implementer : 0x41
   CPU architecture: 8
   CPU variant     : 0x0
   CPU part        : 0xd03
   CPU revision    : 4
   
   processor       : 2
   BogoMIPS        : 200.00
   Features        : fp asimd aes pmull sha1 sha2 crc32 cpuid
   CPU implementer : 0x41
   CPU architecture: 8
   CPU variant     : 0x0
   CPU part        : 0xd03
   CPU revision    : 4
   
   processor       : 3
   BogoMIPS        : 200.00
   Features        : fp asimd aes pmull sha1 sha2 crc32 cpuid
   CPU implementer : 0x41
   CPU architecture: 8
   CPU variant     : 0x0
   CPU part        : 0xd03
   CPU revision    : 4


or you can use ``lcspu`` command

.. code-block:: bash

   root@tob-t1:~# lscpu
   Architecture:                    aarch64
   CPU op-mode(s):                  32-bit, 64-bit
   Byte Order:                      Little Endian
   CPU(s):                          4
   On-line CPU(s) list:             0-3
   Thread(s) per core:              1
   Core(s) per socket:              4
   Socket(s):                       1
   Vendor ID:                       ARM
   Model:                           4
   Model name:                      Cortex-A53
   Stepping:                        r0p4
   CPU max MHz:                     1199.9990
   CPU min MHz:                     299.9990
   BogoMIPS:                        200.00
   Vulnerability Itlb multihit:     Not affected
   Vulnerability L1tf:              Not affected
   Vulnerability Mds:               Not affected
   Vulnerability Meltdown:          Not affected
   Vulnerability Spec store bypass: Not affected
   Vulnerability Spectre v1:        Mitigation; __user pointer sanitization
   Vulnerability Spectre v2:        Not affected
   Vulnerability Srbds:             Not affected
   Vulnerability Tsx async abort:   Not affected
   Flags:                           fp asimd aes pmull sha1 sha2 crc32 cpuid
   root@tob-t1:~#
   

**************************************************************
How to verify if a python package or library is installed
**************************************************************

Usually upon installation of a package using pip or other python package manager,
you can find the packages under ``/usr/lib/python<version>/site-packages``

#. Just ``ls`` that directory or ``find`` command


.. code-block:: python

   root@tob-t1:~# pip3 install GitPython
   Requirement already satisfied: GitPython in /usr/lib/python3.8/site-packages (3.1.27)
   Collecting gitdb<5,>=4.0.1
     Downloading gitdb-4.0.9-py3-none-any.whl (63 kB)
        |████████████████████████████████| 63 kB 502 kB/s
   Collecting smmap<6,>=3.0.1
     Downloading smmap-5.0.0-py3-none-any.whl (24 kB)
   Installing collected packages: smmap, gitdb
   Successfully installed gitdb-4.0.9 smmap-5.0.0
   root@tob-t1:~#

.. code-block:: bash
   
   root@tob-t1:~# find /usr/lib/ -iname "pysoem"
   /usr/lib/python2.7/site-packages/pysoem


#. alternatively you can try to import any module provided by that python library
   and see if there is no error.

    - for example before I downloaded the dependency of ``GitPython`` library,
      an attempt to follow one of their tutorial,

      .. code-block:: python

         root@tob-t1:~# python3
         Python 3.8.5 (default, Jul 20 2020, 13:26:22)
         [GCC 10.2.0] on linux
         Type "help", "copyright", "credits" or "license" for more information.
         >>> from git import Repo
         Traceback (most recent call last):
           File "<stdin>", line 1, in <module>
           File "/usr/lib/python3.8/site-packages/git/__init__.py", line 8, in <module>
             from git.exc import *                       # @NoMove @IgnorePep8
           File "/usr/lib/python3.8/site-packages/git/exc.py", line 8, in <module>
             from gitdb.exc import BadName  # NOQA @UnusedWildImport skipcq: PYL-W0401, PYL-W0614
         ModuleNotFoundError: No module named 'gitdb'
    
    - after pip3 install the `GitPython` and pip install all the dependencies,
      running the same inline python. No error.

To find more information about a particular installed package including the version installed, 
you can use the ``pip show`` command. This is similar to the yum package manager ``yum whatprovides <package-name>``

.. code-block:: bash

   root@tob-t1:~# pip3 show GitPython
   Name: GitPython
   Version: 3.1.27
   Summary: GitPython is a python library used to interact with Git repositories
   Home-page: https://github.com/gitpython-developers/GitPython
   Author: Sebastian Thiel, Michael Trier
   Author-email: byronimo@gmail.com, mtrier@gmail.com
   License: BSD
   Location: /usr/lib/python3.8/site-packages
   Requires: gitdb
   Required-by:
   
   root@tob-t1:~# pip3 show numpy matplotlib pysoem pandas
   Name: numpy
   Version: 1.19.1
   Summary: NumPy is the fundamental package for array computing with Python.
   Home-page: https://www.numpy.org
   Author: Travis E. Oliphant et al.
   Author-email: None
   License: BSD
   Location: /usr/lib/python3.8/site-packages
   Requires:
   Required-by: pandas, matplotlib, h5py, bokeh
   ---
   Name: matplotlib
   Version: 3.3.2
   Summary: Python plotting package
   Home-page: https://matplotlib.org
   Author: John D. Hunter, Michael Droettboom
   Author-email: matplotlib-users@python.org
   License: PSF
   Location: /usr/lib/python3.8/site-packages
   Requires: certifi, cycler, kiwisolver, numpy, pillow, pyparsing, python-dateutil
   Required-by:
   ---
   Name: pysoem
   Version: 1.0.7
   Summary: Cython wrapper for the SOEM Library
   Home-page: https://github.com/bnjmnp/pysoem
   Author: Benjamin Partzsch
   Author-email: benjamin_partzsch@web.de
   License: MIT
   Location: /usr/lib/python3.8/site-packages
   Requires:
   Required-by:
   ---
   Name: pandas
   Version: 1.1.3
   Summary: Powerful data structures for data analysis, time series, and statistics
   Home-page: https://pandas.pydata.org
   Author: None
   Author-email: None
   License: BSD
   Location: /usr/lib/python3.8/site-packages
   Requires: python-dateutil, pytz, numpy
   Required-by:
   
*********************************
How To Control I2C device
*********************************

via U-boot Command line
========================

**Sources**

* `u-boot - i2c github gist <https://gist.github.com/tranthamp/cbdbc6ff3a35a61d9e08>`_
* `nxp access i2c devices under u-boot <https://community.nxp.com/t5/Layerscape/Example-on-how-to-access-I2C-devices-on-the-PCA9547-I2C-mux-on/m-p/711016>`_
Usually with U-boot you can initiate some command to check for i2c device.

.. code-block::
   :caption: i2c probe, read, write

   # Select the i2c bus
   i2c dev <bus>
   i2c dev 0
   
   # Probe the device
   i2c probe <chip>
   i2c probe 0x60
   
   # Read from the device
   i2c read <chip> <chip address> <length> <memory address>
   i2c read 0x60 0x27 1 0x80200000
   
   # Read and Display from the device
   i2c md <chip> <chip address> <length>
   i2c md 0x60 0x27 1
   
   # Write to the device
   i2c mw <chip> <chip address> <value> <length>
   i2c mw 0x60 0x30 0x20 1

.. _TobI2CControlUbootCmdStart:

On the Tarpon Controller Board, here are some steps to control i2c device via u-boot:

#. Press ``ESC`` or any key to stop the booting sequence after a board reset.
#. In order to use the ``i2c probe`` command, you must select the bus first
   
   #. List the available bus(es) as follow:

      .. code-block:: bash
         :caption: find the available bus

         Hit any key to stop autoboot:  0
         ZynqMP> i2c bus
         Bus 0:  i2c@ff030000
   
   #. Select the bus

      .. code-block:: bash

         ZYNQ GEM: ff0b0000, mdio bus ff0b0000, phyaddr 12, interface rgmii-id
         eth0: ethernet@ff0b0000
         Hit any key to stop autoboot:  0
         ZynqMP> i2c probe
         No I2C bus selected
         ZynqMP>
         ZynqMP> i2c dev 0
         Setting bus to 0
      
      - If the device is not available, you will get this error
      
      .. code-block:: bash
         
         ZynqMP> i2c dev 1
         Setting bus to 1
         Failure changing bus number (-19)

#. Now that the bus is selected, (similar to /dev/i2c-0) in linux, we can probe to see the 
   chip addresses. Each value here is in hexadecimal.
   
   .. code-block:: bash

      #. Now that we've selected the first I2C controller, list what device addresses are there
      ZynqMP> i2c probe
      Valid chip addresses: 20 74

#. On the TOB, with the i2c mux (bus switch) at address 0x74, we can write to the device
   using u-boot I2C sub-system with the ``i2c mw`` command in the following format 
   ``i2c mw <chip> <chip address> <value> [length]``

   .. code-block:: bash
      :caption: enumerating the i2c Devices
 
      #. this is is similar to a reset
      ZynqMP> i2c mw 0x74 0x00 0x00
      ZynqMP> i2c probe
      Valid chip addresses: 20 74

      # set the mux, at address 0x74, to connect to different i2c interfaces.
      # we are setting the mux to channel 0.
      ZynqMP> i2c mw 0x74 0x00 0x01
      # Now probe for devices on the mux's channel 0.
      ZynqMP> i2c probe
      Valid chip addresses: 20 32 50 51 52 54 55 56 57 74
   
   The TCA9548A features I2C control using a single 8-bit control register in which each bit 
   controls the enabling and disabling of one of the corresponding 8 switch channels for I2C data 
   flow.
   
   Each bit in the command byte corresponds to a SCn/SDn channel and a high (or 1) selects 
   this channel. Multiple SCn/SDn channels may be selected at the same time
   


   The 8-bit control register listed as B7-B0 with Bit 7 as the MSB,
   
      - when B1 is high (1), channel 1 is enabled. 
        Refer to the tca9548a datasheet pg 18 to see how the control register is used to select the channel.

   In the above example, ``i2c mw 0x74 0x00 0x01`` selects the mux at I2C address 0x74 and writes 
   0x01 to the Control Register which in turn selects channel 0.  Here address 0x00 was chosen but 
   any value can be used to select the mux's only register, its Control Register.

   .. code-block:: bash
      :caption: chosen any value 0x00-0xff still select channel 0

      ZynqMP> i2c mw 0x74 0x01 0x01
      ZynqMP> i2c probe
      Valid chip addresses: 20 32 50 51 52 54 55 56 57 74
      ZynqMP> i2c mw 0x74 0x02 0x01
      ZynqMP> i2c probe
      Valid chip addresses: 20 32 50 51 52 54 55 56 57 74
      ZynqMP> i2c mw 0x74 0xff  0x01
      ZynqMP> i2c probe
      Valid chip addresses: 20 32 50 51 52 54 55 56 57 74
      ZynqMP>

   - **Probing of channel 1 of the i2c bus switch**
     
     .. code-block:: bash
        :caption: channel 1
        
        ZynqMP> i2c mw 0x74 0x00 0x02
        ZynqMP> i2c probe
        Valid chip addresses: 20 36 74
        ZynqMP>

   - **Probing of channel 2 of the i2c bus switch**
     
     .. code-block:: bash
        :caption: channel 2

         ZynqMP> i2c mw 0x74 0x00 0x04
         ZynqMP> i2c probe
         Valid chip addresses: 13 14 20 43 44 74


   - **Probing of channel 3 of the i2c bus switch**
     
     .. code-block:: bash
        :caption: channel 3

         ZynqMP> i2c mw 0x74 0x00 0x08
         ZynqMP> i2c probe
         Valid chip addresses: 00 20 40 41 74
         ZynqMP>


   - **Probing of channel 4 of the i2c bus switch**
     
     .. code-block:: bash
        :caption: channel 4

         ZynqMP> i2c mw 0x74 0x00 0x10
         ZynqMP> i2c probe
         Valid chip addresses: 20 5D 74
         ZynqMP>


   - **Probing of channel 5 of the i2c bus switch**
     
     .. code-block:: bash
        :caption: channel 5

         ZynqMP> i2c mw 0x74 0x00 0x20
         ZynqMP> i2c probe
         Valid chip addresses: 20 74
         ZynqMP>


   - **Probing of channel 6 of the i2c bus switch**
     
     .. code-block:: bash
        :caption: channel 6


         ZynqMP> i2c mw 0x74 0x00 0x40
         ZynqMP> i2c probe
         Valid chip addresses: 20 51 74
         ZynqMP>


   - **Probing of channel 7 of the i2c bus switch**
     
     .. code-block:: bash
        :caption: channel 7

         ZynqMP> i2c mw 0x74 0x00 0x80
         ZynqMP> i2c probe
         Valid chip addresses: 20 36 37 51 74
         ZynqMP>

#. With the TCA9548 you can enable any combination of the channel. Here is me attempting to enable all

   .. code-block:: bash
      :caption: enable all channel

      ZynqMP> i2c mw 0x74 0x00 0xff
      ZynqMP> i2c probe
      Valid chip addresses: 00 13 14 20 32 36 37 40 41 43 44 50 51 52 54 55 56 57 5D 74
      ZynqMP>





.. _TobI2CControlUbootCmdEnd:

Via Linux i2cdetect
=====================

.. _TobI2CControlLinuxCmdStart:

* `sysplay blog <https://sysplay.in/blog/linux/2019/08/detection-of-i2c-devices/>`_

You can use linux utility ``i2cdetect`` if it is available in your embedded system.

#. Check the available block device available in your embedded system as follow
   
   .. code-block:: bash

      root@tob-t1:~# ls -l /dev/i2c*
      crw------- 1 root root 89, 0 Aug 28 04:06 /dev/i2c-0
      root@tob-t1:~# ls -l /sys/bus/i2c/devices/
      total 0
      lrwxrwxrwx 1 root root 0 Aug 28 04:06 i2c-0 -> ../../../devices/platform/axi/ff030000.i2c/i2c-0

      # This will output a list of installed i2c busses. 
      root@tob-t1:~# i2cdetect -l
      i2c-0   i2c             Cadence I2C at ff030000                 I2C adapter


#. use i2c detect to probe for the device

   .. note::
      
      The bus number (here 0) should match the block device file number (e.g. use “-r n” for /dev/i2c-n).

   .. code-block:: bash

      root@tob-t1:~# i2cdetect -r 0
      WARNING! This program can confuse your I2C bus, cause data loss and worse!
      I will probe file /dev/i2c-0 using receive byte commands.
      I will probe address range 0x03-0x77.
      Continue? [Y/n] Y
           0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
      00:          -- -- -- -- -- -- -- -- -- -- -- -- --
      10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
      20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
      30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
      40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
      50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
      60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
      70: -- -- -- -- 74 -- -- --
      root@tob-t1:~#
      # Output of the working command will be an array of all device address locations on that bus,
      # with “- -” or “UU” or a device address, as its value.

   .. note::

      ``- -`` indicates address was probed but no device responded. So, if you are expecting a 
      device at some address and got “- -“, it means either it is not on this bus, or the device 
      is not getting detected because of some hardware issue, which could be hardware lines not 
      connected properly, or voltage supply issue, or something else.

      ``UU`` indicates that probing of this address was skipped because the address is currently in 
      use by a driver. This is strong indication that the device is present, and highly likely that 
      the driver is also in place.

      Device Address in hexadecimal indicates that the device has been detected.

      
      
.. _TobI2CControlLinuxCmdEnd:

************************************
How To Start Remotely a Vmware VM
************************************


Run this command::
   
   vmrun -T vmware start <path-to-vm> [nogui]


rmetellus@localhost:~$ ``sudo vmrun -T vmware start "/home/rmetellus/VMs/VM/f21arm-v2/f21arm-v2.vmx" nogui``

***************************************************
How to Mount Share drive from a network in Linux
***************************************************

#. On the linux machine, find the current user id and username. 

   - this is important as this would allow us to mount the share drive and the user don't have to 
     be sudo to access the content of the drive.

   .. code-block:: bash
      :caption: the different way to expose userid (UID) and groupID (GID)

      ## Way 1: calling the command individually

      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ id -u
      1000
      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ id -g
      1000
      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ id -G
      1000 10

      ## Way 2: call by `id <username>`
      # 1. find the usernamle
      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ whoami
      ssyscs
      # 2. type id <username> to find your uid and gid
      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ id ssyscs
      uid=1000(ssyscs) gid=1000(ssyscs) groups=1000(ssyscs),10(wheel)

#. include the bottom 2 line in your ``/etc/fstab`` file

   .. code-block:: bash
      :caption: Adding //usmn01data01 and //usmn01data03 specific drive

      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ cat /etc/fstab

      #
      # /etc/fstab
      # Created by anaconda on Thu Oct  6 07:27:47 2022
      #
      # Accessible filesystems, by reference, are maintained under '/dev/disk/'.
      # See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info.
      #
      # After editing this file, run 'systemctl daemon-reload' to update systemd
      # units generated from this file.
      #
      /dev/mapper/cs-root     /                       ext4    defaults        1 1
      UUID=545ce394-b1b3-460c-8284-ca80ce454f26 /boot                   xfs     defaults        0 0
      /dev/mapper/cs-home     /home                   ext4    defaults        1 2
      /dev/mapper/cs-swap     none                    swap    defaults        0 0
      //usmn01data01/SSYSFiles     /mnt/drv/usmn01data01/SSYSFiles/  cifs    noauto,user=richelin.metellus,uid=ssyscs,gid=ssyscs,file_mode=0600,dir_mode=0700   0 0
      //usmn01data03/Mariner       /mnt/drv/usmn01data03/Mariner/   cifs    noauto,user=richelin.metellus,uid=ssyscs,gid=ssyscs,file_mode=0600,dir_mode=0700   0 0

#. Now you can call to mount the drive as follow:

   .. code-block:: bash

      #. mount the drive with sudo mount, enter your sudo password if prompted
      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ sudo mount /mnt/drv/usmn01data01/SSYSFiles/
      #. enter the domain password. Here it is the same I use to log in on my  ssys laptop
      Password for richelin.metellus@//usmn01data01/SSYSFiles:  **************
      #. Verify the drive contents are mounted
      ssyscs@NewYoctoBuildVM:~/Workspace/Projects/xlnx_yocto_2021.2$ ls -la /mnt/drv/usmn01data01/SSYSFiles/
      total 196
      drwx------. 2 ssyscs ssyscs 65536 Aug 22 19:10 .
      drwxr-xr-x. 3 root   root    4096 Oct 10 13:49 ..
      drwx------. 2 ssyscs ssyscs     0 Jul 11 16:23 Dept
      -rw-------. 1 ssyscs ssyscs  6148 Oct  9  2014 .DS_Store
      -r--------. 1 ssyscs ssyscs    57 Nov 21  2019 NS.tmp
      drwx------. 2 ssyscs ssyscs     0 Oct 10 11:30 Shared
      drwx------. 2 ssyscs ssyscs     0 Aug 23 08:21 SharedArchive


**************************************************
How To Get Remote Access to A WSL Ubuntu
**************************************************

Scenario: You have 2 windows computer using wsl but you would like to access
the wsl remotely through ssh.


Windows host 1 --> local WSL

Windows Host 2 -> Local WSL (target remote running openssh server) Computer 2

1. on the target remote machine (computer 2), install openSSH on windows.

   i. On Windows you can install Openssh through GUI or on Powershell.

   .. grid:: 2

      .. grid-item-card::  GUI

         Steps to Install openSSH

         1. on the windows search bar, type ``Feature``
         #. click on ``Add Optional Feature`` to popup the ``settings``-> ``Apps`` -> ``Optional features``
            screen.
         
         #. click on ``View features`` 
         #. search for ``OpenSSH server`` (This is is to allow connection from remote machine)
         #. Select it, click on ``Next`` -> ``Install``

         1. Repeat the steps to install ``OpenSSH client`` (optional for computer 2)


      .. grid-item-card::  Powershell

         1. Run power as adminastrator ``Right click`` -> ``Run as Administrator``
         2. verify openSSH is available
            
            .. code-block:: bash
               :emphasize-lines: 1

               PS C:\Windows\system32> Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'

            .. code-block:: bash
               :emphasize-lines: 1

               # output example
               Name  : OpenSSH.Client~~~~0.0.1.0
               State : Installed             

               Name  : OpenSSH.Server~~~~0.0.1.0
               State : Installed
         
         2. install Openssh as needed

            .. code-block:: bash
               :caption: install openssh
               :emphasize-lines: 2, 4

               # Install the OpenSSH Client
               Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0

               # Install the OpenSSH Server
               Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0


2. On the target, comp #2, Configure firewall to allow remote connection.
   
   i. Open the windows search bar on (target remote computer, #2), search for
      ``services``
   
   #. select ``Services`` or press enter
   #. On the details pane, loke for ``OpenSSH SSH Server``, double click it
   #. On the pop, ``General`` tab, from the ``Startup type``, select ``Automatic``
   #.  ``Start``, ``Ok``, ``Apply``

   or the command line way.

   .. code-block:: bash

      # Start the sshd service
      Start-Service sshd
      
      # OPTIONAL but recommended:
      Set-Service -Name sshd -StartupType 'Automatic'
      
      # Confirm the Firewall rule is configured. It should be created automatically by setup. Run the following to verify
      if (!(Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -ErrorAction SilentlyContinue | Select-Object Name, Enabled)) {
          Write-Output "Firewall Rule 'OpenSSH-Server-In-TCP' does not exist, creating it..."
          New-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
      } else {
          Write-Output "Firewall rule 'OpenSSH-Server-In-TCP' has been created and exists."
      }
      

   motivation: I have notice that I couldn't ping even with openSSH running.
   I needed to do some extra stuff for my firewall to allow a remote client computer
   to ping my ip

   following `this tutorial <https://allabouttesting.org/problem-solved-unable-to-ping-computer-in-the-same-network/>`_, 
   
   the following step work for me:

   i. Open the search bar, type ``Run`` 
   #. click ``Run``->  type ``firewall.cpl`` -> ``Ok`` -> click ``Advanced Settings``
   #. Enable the rule ``File and Printer Sharing (Echo Request - ICMPv4-In)`` whose profile
      is ``Private``.

      #. Right click  it then click ``Enable Rule``. or you can do it on the side-bar pane.

         * I only needed to enable one and I can now ping my ipv4 address.

#. On the target, comp #2, configure openSSH server default shell 
   
   I followd these 2 article

   * `MS Learn article <https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_server_configuration#configuring-the-default-shell-for-openssh-in-windows>`_
   * `ServerFault question choosing the shell ssh use <https://serverfault.com/questions/106722/choosing-the-shell-that-ssh-uses>`_

   My steps:

   1. to temperarily use bash, I do
      
      .. code-block:: bash

         $ ssh -t <username@servername> "bash"

      
      * Observation:

         * I enter immedialty my wsl. A wsl session was already running on my target remote laptop.

   
   2. the alternative, Configuring the default ssh shell is done in the Windows 
      registry by adding the full path to the shell executable to ``HKEY_LOCAL_MACHINE\SOFTWARE\OpenSSH``
      in the string value ``DefaultShell``.

      1. Open **cmd** shell and find where the wsl executable is found.
         
         .. code-block:: batch
            :emphasize-lines: 1

            C:\Users\ricky>where wsl
            C:\Windows\System32\wsl.exe
      
      2. On powershell run the following command as adminastrator, to edit the register:
         
         .. code-block:: powershell

            New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\wsl.exe" -PropertyType String -Force

         * here I set to automatically set the default shell to wsl terminal.

            * The same feat could be accomplish using bash.exe as well.

Once all the steps are done, I can immediatly connect to ricky-wsl on my lenovo laptop
from my dell laptop running on the same network.

One thing I have noticed, once I picked the step 3.2.2 the registry method, and set
it to use wsl I cannot specify the ssh shell to use bash as I would do on step 3.1

For example, if I seet the openSSH default termina registry as such

.. code-block:: bash

   PS C:\Windows\system32> New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\bash.exe" -PropertyType String -Force


   DefaultShell : C:\Windows\System32\bash.exe
   PSPath       : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SOFTWARE\OpenSSH
   PSParentPath : Microsoft.PowerShell.Core\Registry::HKEY_LOCAL_MACHINE\SOFTWARE
   PSChildName  : OpenSSH
   PSDrive      : HKLM
   PSProvider   : Microsoft.PowerShell.Core\Registry
   
   
   
   PS C:\Windows\system32>
   
               
* When I log on from the remote client (comp #1), I got the following error
  
  .. code-block:: bash
     
     u112189@FD226M3 MINGW64 ~
     $ ssh -t ricky@192.168.0.23 "powershell"
     ricky@192.168.0.23's password:
     /bin/bash: line 1: powershell: command not found
     Connection to 192.168.0.23 closed.
  
  * that is because when in ``bash`` same as ``wsl``, the command ``powershell`` 
    is not available. So with that configuration I won't be able to remotely 
    access powershell.
  
  .. note::
     if you open windown cmd prompt, if you type either ``wsl`` or ``bash`` you
     will get a wsl session.

