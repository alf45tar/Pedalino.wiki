ESP-01S module is usually shipped with AT-Command firmware and flashing a new firmware requires an USB to Serial adapter as outlined [here](https://arduino-esp8266.readthedocs.io/en/latest/boards.html#minimal-hardware-setup-for-bootloading-and-usage).

Pedalino can upload firmare to ESP-01S board without any additonal hardware or hardware modification.
Pedalino use Arduino Mega as USB to Serial adapter (technally is a serial passthrough between Serial and Serial3 ports).

To activate the USB to Serial mode from Pedalino menu select Options->Firmware Update. Flash ESP-01S as usual using Arduino IDE or PlatformiIO with the following parameters:

Parameter|Value
-----|-----
upload_port|Arduino Mega COM port
upload_speed|115200
upload_resetmethod|none

If you use PlatformioIO just set your COM port into platformio.ini.

USB to Serial adapter mode is required just for the first firmware update. Once connected to WiFi the ESP-01S module can be updated connecting your browser to <http://pedalino.local/update>.