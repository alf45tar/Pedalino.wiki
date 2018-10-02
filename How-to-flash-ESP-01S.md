ESP-01S module is usually shipped with AT-Command firmware and flashing a new firmware requires an USB to Serial adapter as outlined [here](https://arduino-esp8266.readthedocs.io/en/latest/boards.html#minimal-hardware-setup-for-bootloading-and-usage).

You can upload firmare to ESP-01S without any hardware addition or modification.
Pedalino uses Arduino Mega as USB to Serial adapter (technally is a serial passthrough between Serial and Serial3 ports).

### Preliminary operations

1. From Pedalino menu select _Options->Firmware Update_
2. Press and hold **Flash** button 
3. Press and release **Reset** button
4. Release **Flash** button (the ESP01S built-in led will flash shortly)

Continue with PlatformIO **or** Arduino IDE as you prefer.

### PlatformIO

5. Launch Visual Studio Code
6.  
7. Run the following command from _View->Command Palette_ (Ctrl+Shift+P)
   - PlatformIO: Upload
8. When requested select the COM port used by Arduino Mega or modify `platformio.ini`

Parameter|Value
-----|-----
`upload_port`|_Arduino Mega COM port_
`upload_speed`|115200
`upload_resetmethod`|none

### Arduino IDE

5. Launch Arduino IDE
6. Load `PedalinoESP` sketch
7. Set the board parameters as follow

![](https://github.com/alf45tar/Pedalino/blob/master/images/arduino-ide-esp8266-flash-options.png)

8. Select _Sketch->Upload_ (Ctrl+U)

### Post upload operations

9. Reset Arduino Mega
10. Reset ESP01S
11. Enjoy your Pedalino


>USB to Serial adapter mode is required just for the first firmware update. Once connected to WiFi the ESP-01S module can be updated connecting your browser to <http://pedalino.local/update>.