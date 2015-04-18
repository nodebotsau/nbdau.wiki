This has a range of information useful for NodeBots days and sessions.

## Getting Arduino Uno clone boards to work.

On most OSes these will "just work" (TM) however on Windows 7 and 8 they probably won't. The way to resolve this is to plug in the arduino wait for the driver to file then do the following:

* To to program files > Arduino > Drivers
 * Extract the "Old Arduino Drivers" file to that folder
* Go to device manager, find unknown device, r-click -> Update Driver Software
 * Select Browse my computer for driver software
 * Select "Let me pick..."
 * hit next then "Have disk"
 * Select the folder where the arduino drivers were extracted
 * Choose Arduino Uno Rev 3

Install should happen just fine now.


