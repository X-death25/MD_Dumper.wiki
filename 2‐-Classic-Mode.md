This page explain all of the basic features of MD-Dumper 

Installation ( Windows )
-----

-Download Lastest release for Windows in the Github and extract it in a new or any folder.  <br>
-Plug the USB Cable.  <br>
-Wait for Windows automatic hardware installation. <br>
-Launch USB View ( in the tools folder).  <br>
-if everything is ok you should see "MD Dumper STM32F1" and it's informations.  <br>

<img src="https://github.com/X-death25/MD_Dumper/blob/main/github_gfx/usbview.png" data-canonical-src="https://github.com/X-death25/MD_Dumper/blob/main/github_gfx/usbview.png" width="50%" /> 

-if you see a yellow warning that's mean no driver is currently attached to Sega
Dumper so you must use Zadig to force WinUSB driver to Sega Dumper.  <br>
-After first installation process just disconnect and reconnect USB cable.  <br>
-You can launch & use MD Dumper :) .  <br>

Installation (Linux)
-----

.......  <br>

Dump a Sega Cartridge
-----

-Insert a compatible Sega cartridge on the dumper.  <br>
-Sega Megadrive Cartridge can be inserted directly , Master system / Game gear need an adaptator <br>
( official and third party is supported as well).  <br>
-Press the button and wait until all led is turning off.  <br>
-Run MD_Dumper_GUI.bat and click on the Launch button.  <br>
-Wait until dump is finished .  <br>
    -A file named dump_smd.bin is created for a Sega Megadrive Cartridge dump. <br>
    -A file named dump_sms.sms is created for a Sega Master System Cartridge dump. <br>
    -A file named dump_gg.gg is created for a Sega Game Gear Cartridge dump.  <br> 

Rewrite Third party Cartridge
-----

_Rewrite mode support only sega megadrive system_

-Insert Krizz FlashKit or compatible cartridge on the dumper.  <br>
-Press the button and wait until all led is turning off.  <br>
-Run MD_Dumper_GUI.bat and click on the Write Mode button.  <br>
-Select Write and ROM option. <br>
-click on the Launch button.  <br>
-Select your rom file  <br>
-Wait until operation is completed  <br>
-You can turn off dumper and put cartridge on your console  <br>

Backup Memory Read
-----

_Dump backup memory support only sega megadrive system_

-Insert your game cartridge on the dumper.  <br>
-Press the button and wait until all led is turning off.  <br>
-Run MD_Dumper_GUI.bat and click on the Read Mode button.  <br>
-Kepp the Auto button option. <br>
-click on the Launch button.  <br>
-Wait until operation is completed  <br>
-You can turn off dumper. <br>
-Two files is created dump_smd.srm is a compatible save game for use with emu or flashcard | raw.srm is an 1:1 dump of all the bytes stored on the backup ram. <br>

Backup Memory Write
-----

_Write backup memory support only sega megadrive system_

-Insert your game cartridge on the dumper.  <br>
-Press the button and wait until all led is turning off.  <br>
-Run MD_Dumper_GUI.bat and click on the Write Mode button.  <br>
-Kepp the Auto button option. <br>
-Select your save file  <br>
-Wait until operation is completed  <br>
-You can turn off dumper and put cartridge on your console you will find your save data  <br>
