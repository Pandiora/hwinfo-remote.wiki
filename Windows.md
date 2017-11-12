# Windows

**IMPORTANT:** After you've set up everything like described here, you've to restart your Host-Machine. This will save you from banging your head against the wall.

For Windows we need additional Software to be able to read the temperatures of the Remote-PC. I decided to use HwInfo, since it is reliable.([Download](https://www.hwinfo.com/)) But this isn't enough to read the temperatures, since we need some interface to work with and I decided to provide the data via Webserver in json-Format. There's an AddOn for HwInfo, which exactly does this job, called `RemoteSensor Monitor`, [Download](https://www.hwinfo.com/addons.php) it from HwInfo-AddOn-Page, create a folder (`C:\Remote\`) and put the AddOn in there.

Now copy over the content of the folder of this repository under `hwinfo@pandiora\windows`.
If you've done it right, your file-tree should look like this:

```
C:
 └ Remote
   ├ Remote Sensor Monitor
   | └ Remote Sensor Monitor.exe (and so on)
   ├ rms.vbs
   ├ AcceptRemoteShutdown - Install.reg
   ├ AcceptRemoteShutdown - Uninstall.reg
```

`rms.vbs` is a script for auto-starting HwInfo and the RemoteSensorMonitor and is needed since the RemoteSensorMonitor needs to start after HwInfo is up an running. Additionally there is a bit of code to map a network-drive and start steam, so Steam will recognize the mapped drive and the games on it correctly, but this isn't the topic here. Open the `rms.vbs` and change the value for `strComputer` which is set to `192.168.188.1` to the IP-Address of your router. Additionally, if for some reason your paths to RMS or HwInfo are different, also change the values `C:\Program Files\HWiNFO64\HWINFO64.exe` and `C:\Remote\RemoteSensorMonitor\Remote Sensor Monitor.exe` to your paths.

Now we just need to add this script to our Autostart, for this to be done open your search or start and copy over this path `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup` hit enter and create a symlink to `rms.vbs` by right-clicking in the newly opened explorer-window, selecting `New` -> `Shortcut` -> 'Select' (rms.vbs) and click finish this step.

Next we have to change some settings in HwInfo like in the following screenshots (make sure the Status is installed under `Driver Managmenet` in the HwInfo Settings):

![](https://raw.githubusercontent.com/Pandiora/hwinfo-remote/master/hwinfo-remote%40pandiora/files/hwinfo-remote%40pandiora/screenshots/hwinfo-settings.png)
![](https://raw.githubusercontent.com/Pandiora/hwinfo-remote/master/hwinfo-remote%40pandiora/files/hwinfo-remote%40pandiora/screenshots/hwinfo-sensor-settings.png)

The previous steps should ensure everything starts automagically and the applet can read the sensor-data. Make sure you've set up the Host URL aka IP in the applet settings. If the Applet still fails to pull the sensor-data of your Host-PC, open your browser an navigate to `http://<remote-ip>:55555`. If there is no output probably either the port is blocked in your Windows-Firewall or in your Router. You can debug, by opening your task-manager (Host), stopping the Remote Sensor Monitor.exe and manually starting it. (navigate to your Remote-Folder we previously created -> Remote Sensor Monitor -> double-click `Remote Sensor Monitor.exe`) A console-Window should open, displaying more informations.

Depending the Remote-Controls 