Currently I don't want to send this Applet to Cinnamon-Spices, since it is unfinished and unpolished, but you can install it easily on your system if you want to. For cinnamon all applets are stored at `~/.local/share/cinnamon/applets` and the folder `hwinfo-remote@pandiora/files/hwinfo-remote@pandiora/` have to be put there, if you want to add this applet to your system. Don't put the first folder `hwinfo-remote@pandiora` there and instead the underlying/second one.

If you copied the files correctly, you can then right-click on your taskbar, click `Add Applet to taskbar` and then select and activate `Remote Temperature Monitor` from the list. The applet should get added to your taskbar and display `na°C` as temperatures. Now click settings (for this applet) and at least alter the `Host-URL`-Setting.

Depending on which OS your Remote-Computer runs you also have to select the `Host OS`. Depending on your Host OS you have to follow the Instructions of Windows or Linux. Windows is more complex and needs additional software.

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
```

`rms.vbs` is a script for auto-starting HwInfo and the RemoteSensorMonitor and is needed since the RemoteSensorMonitor needs to start after HwInfo is up an running. Additionally there is a bit of code to map a network-drive and start steam, so Steam will recognize the mapped drive and the games on it correctly, but this isn't the topic here. Open the `rms.vbs` and change the value for `strComputer` which is set to `192.168.188.1` to the IP-Address of your router. Additionally, if for some reason your paths to RMS or HwInfo are different, also change the values `C:\Program Files\HWiNFO64\HWINFO64.exe` and `C:\Remote\RemoteSensorMonitor\Remote Sensor Monitor.exe` to your paths.

# Linux

Currently not working, since there is no functionality implemented, will be added later.