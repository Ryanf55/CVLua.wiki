Once the CVLua kit is recieved, follow the guide below to get up and running.

# Installation
##  Hardware Setup
1. Remove the original CV end panels with a phillips head screwdriver.
1. Install the new end panels. Make sure to place the main plate on before tightening the second end panel.
1. Do not over-tighten or strip the factory screws. They don't have much bite in the aluminum case, only tighten till they just start to become snug.
1. Zip tie or screw on the clamps onto the radio bar. Zip ties if you main plate has holes, otherwise use the included adjustable clamps.
1. Open up the battery bay. Plug in the OpenTX connector to the 4-pin port. Plug the servo lead into the ClearView's FPC adapter. Ensure the colors match as noted on the PCB. Placement of the connection board is up to you.
1. Note: For a cleaner install, open up the radio and route wires internally to the module bay. The connection board can be left inside the radio, just ensure it is properly heat shrunk or taped to avoid shorting anything.
1. Turn on the radio. The connection board will blink.  
1. Connect the DC power jack to the ClearView to make sure it boots up.

## Software Setup:
1. Update the radio to 2.4 or later.
1. Hold the yaw and roll trim switches towards the center of the radio as it is powered on to enter bootloader mode.
1. Plug in a mini USB to the back of the radio and open up the SD card directory through a computer. 
1. Place the CVLua script inside SCRIPTS/TELEMETRY folder.
1. Disconnect the USB.
1. Exit bootloader mode
1. Hold MENU to enter the radio menu and hit page until the Hardware screen.
1. Scroll down and change the hardware interface to "Lua"
1. Go to the model menu telemetry page and set one of four telemetry screens to script. Select "CVLUA".
1. Exit the menu, hold Page to open telemetry scripts and you should see the CVLua script. If multiple scripts are installed, click Page to cycle between them.

# Usage
Enter the CVLua script. Navigate with + and - keys. Hit enter to select items. From the main menu, click exit 3x in a row to enter the button emulator. The +,-, and enter keys are mirrored on the ClearView. When in this mode, the CV menu is displayed. When the button emulator is exited, the CV will always return to live video. 

Currently supported features:
* Button emulation with plus, minus and enter keys
* Change Band
* Change Channel Number

