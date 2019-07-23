# Compiling the project
1. First on the MPC5748G DEVKIT board itself set the Jumper (J11) to PIN 2-3 and keep this position. You don't have to set it back. Default is 1-2. If you don't set the Jumper to this position you will not be able to flash it. Setting this jumper makes the board to be powered through OpenSDA interface. (From original manual: Jumper Setting: 2-3: USB powered 5V Supply, through OpenSDA interface).
  * _Failure message will then be: "Warning: Device is not detected or may be censored. Please check connections or please enter password in GDB server parameters within debug configurations using the flag -uncensoredpassword=n, then restart the debug session._
2. Open flexray_adapter project in S32 Development Studio
* Set "Release" configuration as active, then build the project.
![](https://i.ibb.co/bQLt728/image.png)
* Connect the DEVKIT board to PC via OpenSDA port.
3. From "Run" menu, choose "Flash from file".
![](https://i.ibb.co/z4d2Hxp/flash-from-file.png)
4. From the left tree view, choose "flexray_adapter release"
* Set debug setting to use OpenSDA as the debugger for flashing, find the board in "Port" list.
![](https://i.ibb.co/d5XxWS2/debug-setting.png)
5. Click "Flash" button start flashing, the progress is shown in "Console" page. Sometimes the flashing is slow, just be patient.
![](https://i.ibb.co/GCkhWXc/image.png)
* Your board can be used as a FlexRay adapter now.

## Flashing using the .elf file
If you got the already compiled firmware you can directly start flashing your DevKit and the procedure is pretty much the same as for the previous case. 

_**Remember to set the Jumper (J11) to PIN 2-3**_

1. Go to `File > Import`
2. Under the `C/C++` select `C/C++ Executable`
![](https://i.postimg.cc/L5NxmFmq/Image-065.png)

3. Find the `flash.elf` file and click on `Finish`

![](https://i.postimg.cc/sfc6Y75V/Image-066.png)

4. On your workspace will appear a new project on the `Project Explorer`

![](https://i.postimg.cc/6p7MxPg3/Image-068.png)

5. Go to `Run > Flash from file`

6. From the left tree view, Create a new configuration - at this point you might not have any and name it `flexray_adapter release`
* Set debug setting to use OpenSDA as the debugger for flashing, find the board in "Port" list.

7. On the right side of the popup, **add a new project** by clicking on `Browse` and select the new imported "Project" with the `.elf` extension
![](https://i.postimg.cc/52Zn43Wm/Image-069.png)
8. Click the `Flash` button and have a look at the `Console` for any output.
![](https://i.ibb.co/GCkhWXc/image.png)
Your board can be used as a FlexRay adapter now.
