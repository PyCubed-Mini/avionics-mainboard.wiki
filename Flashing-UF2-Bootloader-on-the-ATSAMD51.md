# Flashing UF2 Bootloader on the ATSAMD51
The following procedure needs to be performed only once (barring any bricking / updating the bootloader) on a newly assembled mainboard with an
unprogrammed MCU - In our case, the ATSAMD51J19A
### What you need
* An ATSAMD51 board (such as the PyCubed-Mini mainboard)
* A Windows PC with atleast 2 free USB ports
* A Segger J-Link (we use the EDU Mini model)
* 2x5 pin 1.27mm pitch ribbon cable
* A USB-C and a micro-USB cable

### Step 1: Setting up your PC
* Visit https://www.microchip.com/en-us/tools-resources/develop/microchip-studio#Downloads, scroll down, and download the Web installer version of 
Microchip Studio. (The offline installer should also work, however I have had issues with antivirus software blocking it)

* Accept the terms and conditions, and deselect the "send anonymous data" box. On the next page select the architectures you'd like to install - 
we will only be using SAM boards. Finally, deselect "Advanced Software Framework and Example Projects" as these are not necessary. The rest of the
installation should be fairly straightforward.

[[https://i.imgur.com/uF8Csil.png|width=250px]][[https://i.imgur.com/WUYsJA7.png|width=250px]][[https://i.imgur.com/UAxyeYx.png|width=250px]]

* If asked to install the XC8 compiler, simply hit okay without installing - it is not necessary for this guide.

[[https://i.imgur.com/2dhO0oW.png|width=400px]]

* Microchip Studio should now be set up and open.

* Next visit https://www.segger.com/downloads/jlink/, and download the latest Windows version of the J-Link software. The install process for this
is fairly straightforward. The default settings work fine for me.

* A new window will open asking to update Atmel Studio to the latest Segger software version. Make sure the check mark is selected, and click "ok"

[[https://i.imgur.com/OQJUxIX.png|width=400px]]

* Your computer is now ready for flashing the bootloader

### Step 2: Wiring the JLink
* 
