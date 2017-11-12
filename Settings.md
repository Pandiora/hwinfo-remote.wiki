This page lists all available settings and explains them.

| Parameter                  | Type | Description |
|:---------------------------------------------------|:-----------|:-------------|
|`Host OS`                  |combobox|Here you can select the operating system of the remote-pc|
|`Submenu-Title`|entry|Will be used as title for the Submenu (Remote-Controls)|
|`Host URL`|entry|Could be an IP (for Windows with Port 55555), so i.e. you can write `HOSTPC:55555` or `127.0.0.1`|
|`Host User`|entry|Is the remote-user we use to login|
|`Host Password`|entry|Is the password of the remote-user we use to login|
|`Update Interval`|spinbutton|Defines the interval in which the applet-icon gets rendered again|
|`Temperature Unit`|combobox|Defines your preferred to be used Temperature Unit|
|`Display Settings`|combobox|Here you can select which form of Graph and Text the apple-icon should have|
|`Line Width`|slider|Defines the line-width of all graphs|
|`Icon Text Color`|colorchooser|Defines the color of the text of your applet-icon|
|`Color for CPU-Graph`|colorchooser|Defines the color of the cpu-graph of your applet-icon|
|`Color for GPU-Graph`|colorchooser|Defines the color of the gpu-graph of your applet-icon|
|`Color for Motherboard-Graph`|colorchooser|Defines the color of the motherboard/brd-graph of your applet-icon|
|`Icon Padding Horizontal`|slider|Defines the horizontal (left|right) padding of your applet-icon|
|`Icon Padding Vertical`|slider|Defines the vertical (top|bottom) padding of your applet-icon|
|`Shortname for CPU`|entry|Defines the text which appears for the first (CPU)-Graph in your applet-icon (should be max 3 characters long)|
|`CPU-Keyword (Windows)`|combobox|Selects the value by keyword from HWInfo-JSON-Output and is for Windows only|
|`Shortname for GPU`|entry|Defines the text which appears for the first (CPU)-Graph in your applet-icon (should be max 3 characters long)|
|`GPU-Keyword (Windows)`|combobox|Selects the value by keyword from HWInfo-JSON-Output and is for Windows only|
|`Shortname for Motherboard`|entry|Defines the text which appears for the first (CPU)-Graph in your applet-icon (should be max 3 characters long)|
|`Motherboard-Keyword (Windows)`|combobox|Selects the value by keyword from HWInfo-JSON-Output and is for Windows only|
|`Host MAC-Address`|entry|Here you can specify Host-MAC-Address, which you can find out by using i.e. `ipconfig` under Windows|
|`WOL-Package`|combobox|Specifys which WakeOnLan-Package should be used. Since there are more Linux-Distributions than just Linux Mint which use Cinnamon as their DE, you have to select which package you can install and use. None of these packages are pre-installed. The command to call one of the wol-programs has to be exactly like it is written in the dropdown.|
|`Menu Text (*)`|entry|Here you can specify the text of this menu-entry|
|`Menu Icon (*)`|iconfilechooser|Here you can select an icon for your menu-entry|
|`Menu Command (*)`|combobox|Here you can select a custom command for your menu-entry|