This page explain all of the extended features of MD-Dumper

Manual Mode
-----
You can also use MD Dumper in manual mode.  <br>
Manual mode can be usefull if header of the cartridge is not correct for exemple for Homebrew.  <br>
You can specify how the cartridge will be read : flat mode or Bankswitch mode.  <br>
You can force size of the output rom file.  <br>
You can force system : MD , SMS , GG <br>

<img src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview02.PNG" data-canonical-src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview02.png" width="49%" />

Editable CSV Special Games/Mapper 
-----

In the main folder of MD Dumper you can find a csv file named gameslist.csv.  <br>
This file is loaded at the start of MD Dumper and add all of the entry into MD Dumper Database.  <br>
You can use it for adding special games without rewrite the executable software.  <br>
Games is described as follow :  <br>
 -Checksum stored in 4 bytes.  <br>
 -ROM Size stored in 4 bytes.  <br>
 -Mapper type in 1 byte :  1 : SVP Mapper , 2 : SSFII Mapper , 3 : Lock-ON Mapper , 4 : Extended SSFII Mapper , 5 : Pier Solar Mapper , 6 : Papirum Mapper.   <br>
 -Save type in 1 byte : 0 : No Backup Memory , 1 : Parallel Backup Memory , 4 : Serial Memory .  <br>
 -Save size in 2 byte : 0 : No Backup Memory , 1 : Parallel Backup Memory , 4 : Serial Memory .  <br>
 -Game Name in 32 bytes : .  <br>
 -Mapper Name in 32 bytes : .  <br> 

<img src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview03.PNG" data-canonical-src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview03.png" width="49%" />   

Editable CSV NOR Flash compatibility
-----

In the main folder of MD Dumper you can find a second csv file named flashlist.csv.  <br>
This file is loaded at the start of MD Dumper and add all of the entry into MD Dumper Database.  <br>
You can use it for forcing flash chip to use one of the embedded write / erase algos.  <br>
Flash Chip is described as follow :  <br>
 -ChipID stored in 4 bytes. it's the concat of Device and Manufacturer ID  <br>
 -Chip Size stored in 3 bytes.  001 = 1Mo/8MB 002= 2Mo/16MB etc... <br>
 -Erase Algo in 1 byte.  Algo selection for Erase Algo <br>
 -Write Algo in 1 byte.  Algo selection for Write Algo <br>
 -Chip Name in 11 bytes. Displayed flash Name in MD Dumper Software <br>
 -Chip VCC in 2 bytes.   Displayed flash Voltage in MD Dumper Software <br>
 -Manufacturer in 18 bytes.  Displayed flash Manufacturer in MD Dumper Software <br>

<img src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview04.PNG" data-canonical-src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview04.png" width="49%" /> 

Editable CSV SMS / GAME GEAR Gamelist
-----
In the main folder of MD Dumper you can find a third csv file named sms-gg_crc.csv.  <br>
This file is loaded at the start of MD Dumper and add all of the entry into MD Dumper Database.  <br>
You can use it for forcing Master System / Game Gear games to be detected.  <br>
It can be usefull for add Homebrew , this file only add official games.  <br>
SMS/GG games is described as follow :  <br>
 -CRC32 of the first bank stored in 8 bytes. <br>
 -CRC32 of the game stored in 8 bytes. <br>
 -Game Size stored in 4 bytes.  0512 = 512Kb / 4MB  1024 = 1024 Kb / 8MB  <br>
 -Game Type stored in 3 bytes.  SMS or " GG" with one space before GG  <br>
 -Game Name in 48 bytes. Displayed Game Name in MD Dumper Software <br>
 -Game Region in 20 bytes. Displayed Game Region in MD Dumper Software <br>

<img src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview05.PNG" data-canonical-src="https://github.com/X-death25/MD_Dumper_CLI/blob/main/github_gfx/preview05.png" width="100%" /> 
