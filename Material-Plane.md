The Material Plane tab allows you to update and configure the Material Plane hardware and use Material Companion to connect the Foundry module to the sensor.<br>
This last option is required if your Foundry server is secured.

# Dependencies
Material Companion requires [Python 3.10](https://www.python.org/), [pip](https://pypi.org/project/pip/) and [pymcuprog](https://github.com/microchip-pic-avr-tools/pymcuprog) to write to and read from the Material Plane hardware.<br>
You will have to install Python yourself, but Material Companion will attempt to install pip and pymcuprog. If that fails, follow the installation instructions in the hyperlinks above to install them manually.

#### Linux Users
The USB drivers for the dock do not work properly for some Linux distributions (such as Ubuntu 22.04). When calling `dmesg | grep tty` you might get a message like `ch341-uart converter now disconnected from ttyUSB0`, because the USB interface is claimed by brltty. Most users will not need brltty, so you can probably uninstall it: `sudo apt remove brltty`.<br>
You might also run into permission issues when Material Companion is trying to access a USB port: `Permission denied, cannot open /dev/ttyUSB0`. The easiest solution is to run `sudo chmod 666 /dev/ttyUSB0`.

# Overview
There are 4 tabs:
* [Connection](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane#connection) - For configuring the connection between Foundry and the sensor
* [Sensor](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane#sensor) - For updating and configuring the sensor
* [Base](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane#base) - For updating and configuring the base
* [Pen](https://github.com/MaterialFoundry/MaterialCompanion/wiki/Material-Plane#pen) - For updating and configuring the pen

# Connection
The connection tab is used to display and configure the connection between the Foundry module, sensor and Material Companion. This is used if a secured Foundry server is used or if the sensor can't connect directly to the Foundry client for another reason.<br>

### Module Configuration
To enable this, you must configure the module to connect through Material Companion in the sensor tab of the 'Material Plane Configuration', by selecting 'Connect Through Material Companion' at the 'Connection Mode' setting.<br>
You then have to fill in the Material Companion IP address, which is displayed in the 'Overview' tab in Material Companion (localhost:3001 by default).<br>

### Top Section
In the top section of the 'Connection' tab you can see if Material Companion has connected to the Material Plane module or the sensor.<br>

### Bottom Section
In the bottom section of the 'Connection' tab you can find 2 settings:
* **Connection Event**: This sets when Material Companion will attempt to connect to the sensor, with the following options:
  * **When Module is Connected**: This will let Material Companion try to connect to the sensor as soon as Material Companion is connected to the Material Plane module
  * **When Material Companion Starts**: This will let Material Companion try to connect to the sensor as soon as Material Companion starts
  * **Manual**: This will only let Material Companion try to connect when you press the 'Connect' button under the 'Sensor IP Address' setting
* **Sensor IP Address**: The IP address of the sensor. By default this is `materialsensor.local:3000` but this can be configured on the sensor's webserver. Alternatively you can use the actual IP address which you can find by connecting the sensor to your computer using a USB cable and read the data in the Sensor tab (see below for more info).
  * **Connect/Disconnect Button**: With this button you can force Material Companion to try to make a connection to the sensor

![](https://github.com/MaterialFoundry/MaterialCompanion/blob/main/img/MP-Connection.png?raw=true)

# Sensor
The sensor tab can be used to get a quick overview of important configuration settings, to connect to a WiFi network, and to update the firmware or webserver.

### Reading the Sensor Configuration
At the top of the tab, select the sensor USB port. The production sensor should show up as `COM## (Sensor)`. If it shows up as `COM## (Sensor - Update)`, reset the sensor using the reset button, making sure the `boot` button is not pressed. If the correct USB port does not show up, try refreshing the USB port list.<br>
<br>
You can then press the `Read` button, and after a few seconds all the configuration fields should be filled.

### Connecting to a WiFi Access Point
At the top of the tab, select the sensor USB port. The production sensor should show up as `COM## (Sensor)`. If it shows up as `COM## (Sensor - Update)`, reset the sensor using the reset button, making sure the `boot` button is not pressed. If the correct USB port does not show up, try refreshing the USB port list.<br>
<br>
You can then press the `Connect` button, after which a new window will appear.<br>
In this new window you can press `Scan`. The sensor will then scan for local networks, which will be shown in the field below the `Scan` button. Select the access point you want to connect to, fill in the password, and press `Connect`.<br>
Alternatively you can fill in the SSID (access point name) and password directly without scanning first.<br>
Wait a few seconds for the sensor to restart and try reading the configuration (see above) to confirm that the sensor connected correctly.

### Updating the Sensor Firmware and/or Webserver
At the top of the tab, select the sensor USB port. The production sensor should show up as `COM## (Sensor - Update)`. If it shows up as `COM## (Sensor)`, press and hold the `boot` button on the sensor, followed by pressing the reset button for 1 second, and then release the `boot` button. If the correct USB port does not show up, try refreshing the USB port list.<br>
<br>
Under the `Update` section you can update the sensor firmware and/or webserver. An internet connection is required.<br>
First, select the hardware variant of your sensor under `variant`.<br>
Then, select which firmware and/or webserver versions you want to install. If you only want to install, for example, the webserver, select `None` for the firmware.<br>
Lastly, press the `Update` button.<br>
<br>
A popup window should appear showing the update progress. You can press `Details` for more details on the progress. Once Material Companion states the update is successful you can restart the sensor.

![](https://github.com/MaterialFoundry/MaterialCompanion/blob/main/img/MP-Sensor.png?raw=true)

# Base
The base tab can be used to view and edit the configuration settings and to update the base firmware.<br>
Please note that when reading or writing to the base, you need to use the dock slot with 3 pins and you cannot have a pen connected to the dock.

### Reading the Base Configuration
At the top of the tab, select the dock USB port. The dock should show up as `COM## (Dock)`. If the correct USB port does not show up, try refreshing the USB port list.<br>
<br>
You can then press the `Read` button, and after a few seconds all the configuration fields should be filled.

### Writing the Base Configuration
After reading the configuration (see above), you can edit either the `Id` or `Touch Sensitivity` of the base. After making the changes, press the `Write` button.<br>
A popup window should appear showing the update progress. You can press `Details` for more details on the progress.

### Resetting the Base Configuration
The base configuration can be reset to its default configuration by pressing the `Reset` button.<br>
A popup window should appear showing the update progress. You can press `Details` for more details on the progress.

### Updating the Base Firmware
At the top of the tab, select the dock USB port. The dock should show up as `COM## (Dock)`. If the correct USB port does not show up, try refreshing the USB port list.<br>
<br>
Under the `Update` section you can update the base firmware. An internet connection is required.<br>
Select which firmware versions you want to install, then press the `Update` button.<br>
<br>
A popup window should appear showing the update progress. You can press `Details` for more details on the progress.

![](https://github.com/MaterialFoundry/MaterialCompanion/blob/main/img/MP-Base.png?raw=true)

# Pen
The pen tab can be used to view and edit the configuration settings and to update the pen firmware.<br>
Please note that when reading or writing to the pen, you cannot have a base connected to base slot with 3 pins on the dock.

### Reading the Pen Configuration
At the top of the tab, select the dock USB port. The dock should show up as `COM## (Dock)`. If the correct USB port does not show up, try refreshing the USB port list.<br>
<br>
You can then press the `Read` button, and after a few seconds all the configuration fields should be filled.

### Writing the Pen Configuration
After reading the configuration (see above), you can edit either the `Id` or `Timeout` of the pen. After making the changes, press the `Write` button.<br>
A popup window should appear showing the update progress. You can press `Details` for more details on the progress.

### Resetting the Pen Configuration
The pen configuration can be reset to its default configuration by pressing the `Reset` button.<br>
A popup window should appear showing the update progress. You can press `Details` for more details on the progress.

### Updating the Pen Firmware
At the top of the tab, select the dock USB port. The dock should show up as `COM## (Dock)`. If the correct USB port does not show up, try refreshing the USB port list.<br>
<br>
Under the `Update` section you can update the pen firmware. An internet connection is required.<br>
Select which firmware versions you want to install, then press the `Update` button.<br>
<br>
A popup window should appear showing the update progress. You can press `Details` for more details on the progress.

![](https://github.com/MaterialFoundry/MaterialCompanion/blob/main/img/MP-Pen.png?raw=true)