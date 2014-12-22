Most of the core firmware functionality is contained within Software/firmware_main/VMETER.c. If you want to change the structure of the settings that are stored in eeprom (memory that survives power loss), you may also need to change files in Software/firmware_eeprom_writer. The eeprom write is typically only needed to pre-load settings on a blank VMeter.

Pre-reqs (the versions of these are important):

* [LUFA](http://www.fourwalledcubicle.com/LUFA.php)[110528](http://www.github.com/abcminiuser/lufa/archive/LUFA-110528.zip)
* AVR Toolchain ver 3.0.149 
    * (avr-gcc should output gcc version 4.4.3 (AVR_Toolchain_3.0_149)).
    * No direct link available, unfortunately. Happy to provide if you contact. Dependency on this version is due to usage of a pre-compiled library for the capacitive sensing.
* QTouch, Atmel's cap touch library is included in this repository.
* HID Bootloader, the program used to push new firmware out to the VMeter. Compiled versions for Windows and Mac are already included in this repository (hid_bootloader_cli).

Install the AVR Toolchain and add its bin directory to your system's path. On Windows 7, you do this by clicking start, right-clicking Computer, select properties, choose advanced system settings, and then add or prepend the Path System Variable with the bin directory. Check by opening a command prompt and typing avr-gcc -v.

Install LUFA so that it's parallel with the firmware directory:
Software/LUFA-110528/Bootloaders
Software/LUFA-110528/Demos
...
/Software/firmware_main

Open a command prompt and type **make** and that should be it!

To load the firmware on a VMeter, follow the instruction for [firmware upgrading](http://vmeter.net/upgrading-firmware-new/). This entails sending a special command to the VMeter so it resets in bootloader mode as a HID USB device.


If you're starting from a completely blank chip, you'll need to install the bootloader using something like Atmel's [Dragon](http://www.atmel.com/tools/AVRDRAGON.aspx) (can re-write the chip after it's already soldered) along with AVR Studio. The one tricky setting in AVR Studio is to make sure the bootloader is 2kB or 1024 words.