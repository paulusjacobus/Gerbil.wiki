# How to load the FTDI usb serial driver on a MAC OS X?

Load the drivers from http://www.ftdichip.com for the OS X system and install the dmg package by clicking on it. Follow the instructions which should install the driver. 
The instructions are here: http://www.ftdichip.com/Support/Documents/AppNotes/AN_134_FTDI_Drivers_Installation_Guide_for_MAC_OSX.pdf
Reboot and insert the usb connection. The driver should load if not you might need to install the kernel extension.

To load a kernel extension into OS X, you’ll need to use the command line kextload utility. The syntax is otherwise simple enough, requiring sudo for administrative access to perform the action:

Start the terminal in MAC via Finder, Applications, Utilities, Terminal:

    $ Sudo –I
    $ Sudo Kextload –b com.FTDI.driver.FTDIUSBSerialDriver

hit return and with the entry of the administrator password the kernel extension will be loaded into OS X.
Leave the admin root access mode through:

    $ Exit

Test whether the extension has been loaded through:

    $ Sudo kextstat |grep com.FTDI.driver.FTDIUSBSerialDriver

HAMACLT0010:~ paul.degroot$ kextstat |grep com.FTDI
  152    0 0xffffff7f82d8b000 0x7000     0x7000     com.FTDI.driver.FTDIUSBSerialDriver (2.3) ECC3AF36-431D-370D-86F2-5237785E9CF8 <102 39 5 4 3 1>

kextload = load the extension into OS X kernel
