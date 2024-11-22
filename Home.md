Welcome to the MD_Dumper wiki!

MD Dumper is an USB-C Sega Megadrive cartridge Dumper/Writer :
Hardware is based on an Cortex ARM processor directly wired on the Megadrive Cartridge slot.

You just need an USB-C to USB. <br>
Connect the dumper to the PC and wait blue led activation. Insert game cartridge. <br>
Start the software. Enjoy ! <br>

<img src="https://cdn.tindiemedia.com/images/resize/YpRgW9uyvyjQ5KgXSU_0zA7al5s=/p/full-fit-in/1200x800/i/210181/products/2024-07-03T17%3A28%3A00.681Z-DSC_0119.JPG?1720002497"/> 

Supported Features
-----

| Feature | Implemented |
| ------- | ----------- |
| ROM Dump up to 32 MEG  Classic              | :white_check_mark: |
| ROM Dump up to 128 MEG  Bankswitch          | :white_check_mark: |
| SRAM Backup Memory Classic                  | :white_check_mark: |
| SRAM Backup Memory Bankswitch               | :white_check_mark: |
| Rewrite Krikzz flashkit cart or compatible  | :white_check_mark: |
| Rewrite 64 MEG flash cartridge (bankswitch) | :arrows_counterclockwise: |
| ROM Dump in Sega Lock-on mode               | :white_check_mark: |
| ROM Dump in Super Street Fighter II mapper  | :white_check_mark: |
| Master System / MARK III ROM Dump           | :white_check_mark: |
| GAME GEAR ROM Dump                          | :white_check_mark: |
| Extended CSV features                       | :white_check_mark: |
| Open-Everdrive support                      | :arrows_counterclockwise: |

How to use it ? (Command Line)
-----

*Read a cartridge in automatic mode : MD_Dumper -read auto

     Automatic mode will use cartridge header game information for calculate all needed infos

*Read a cartridge in bankswitch mapper mode : MD_Dumper -read bankswitch

*Read a cartridge in manual mode : MD_Dumper -read manual _size_ _system_
   
     _size_ is the output file size for ROM Dump
     _system_ is the host system : md for megadrive   sms for Master System / Mark3   gg for Game Gear

     exemple 1 : MD_Dumper -read manual 64 md : force read 64 Ko of the cartridge in Megadrive mode
     exemple 2 : MD_Dumper -read manual 1024 gg : force read 1024 Ko of the cartridge in Game Gear mode

these manual option can be usefull with non correct header.

How to use it ? (GUI)
-----

You can start gui mode by sending command -gui. <br>
exemple : MD_Dumper -gui
If your operating system is Windows you can also use the shortcut MD_Dumper_GUI.bat in the main folder  <br>

Gui works in the same way as CLI : <br>

1 . You need to choose Read or Write mode. <br>
       Read will dump cartridge to a file in your computer. <br>
       Write will send selected file to the specified memory on the cartridge. <br>

2 . You need to choose source memory <br>

       ROM "Read Only Memory" is the game memory on the cartridge . <br>
       Backup RAM is the memory used to store your progress on the cartridge . <br>

3 . You need to select memory size or use header info stored in the cartridge <br>

4 . Finally select main system : Megadrive , Master System ( SMS ) or Game Gear (GG) <br>

*5 (optionnal) . Special option Bankswitch mode will force read in mapper mode Super Street Fighter 2 <br>

*6 (optionnal) . For Backup Memory read Serial I²C and Serial SPI is not yet supported, only few official games support it <br>


Operating System Compatibility
-----

Microsoft Windows 7-8-10-11
Linux

Where i can buy it ?
-----

https://www.tindie.com/products/xdeath/md-dumper-usb-megadrive-cartridge-readerwriter/

Troubleshooting
-----

You can open an issue here in the Github. <br>
You can also join the Discord for see an active and pleasant area 🥇  <br>
https://discord.gg/8AtuA29Dnw

Special Thanks
-----

- paulfertser for his code on how to use usb hid on stm32 , it's the first piece of my first version of md dumper https://github.com/paulfertser/stm32-tx-hid
- libopencm3 for the very cool STM32 dev lib.
- ichigobankai for some low level arm optimisation and the Master System / Game Gear part. 
- Marv17 for a lot of hardware and software test.
- Jackobo (Akina Usagi) for the beautiful GUI.
- Sik for his wonderfull website about Megadrive hardware / dev info https://plutiedev.com/
- Libcsv used in the software https://github.com/rgamble/libcsv  author : rgamble
