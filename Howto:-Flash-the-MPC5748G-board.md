* First on the MPC5748G DEVKIT board itself set the Jumper (J11) to PIN 2-3 and keep this position. You don't have to set it back. Default is 1-2. If you don't set the Jumper to this position you will not be able to flash it. Setting this jumper makes the board to be powered through OpenSDA interface. (From original manual: Jumper Setting: 2-3: USB powered 5V Supply, through OpenSDA interface).
  * _Failure message will then be: "Warning: Device is not detected or may be censored. Please check connections or please enter password in GDB server parameters within debug configurations using the flag -uncensoredpassword=n, then restart the debug session._
* Open flexray_adapter project in S32 Development Studio
* Set "Release" configuration as active, then build the project.
![](https://i.ibb.co/bQLt728/image.png)
* Connect the DEVKIT board to PC via OpenSDA port.
* From "Run" menu, choose "Flash from file".
![](https://i.ibb.co/z4d2Hxp/flash-from-file.png)
* From the left tree view, choose "flexray_adapter release"
* Set debug setting to use OpenSDA as the debugger for flashing, find the board in "Port" list.
![](https://i.ibb.co/d5XxWS2/debug-setting.png)
* Click "Flash" button start flashing, the progress is shown in "Console" page. Sometimes the flashing is slow, just be patient.
![](https://i.ibb.co/GCkhWXc/image.png)
* Your board can be used as a FlexRay adapter now.