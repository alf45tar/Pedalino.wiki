ESP-01S module is usually shipped with AT-Command firmware and flashing a new firmware requires an USB to Serial adapter as outlined [here](https://arduino-esp8266.readthedocs.io/en/latest/boards.html#minimal-hardware-setup-for-bootloading-and-usage).

You can upload firmare to ESP-01S without any hardware addition or modification.
Pedalino uses Arduino Mega as USB to Serial adapter (technally is a serial passthrough between Serial and Serial3 ports).

### Preliminary operations to activate USB to Serial adapter mode

- Boot Arduino in serial passthrough mode
  - Press and hold **Reset** button on LCD Keypad Shield
  - Press **Right** button
  - Release **Right** when one or more # sign appear on LCD
  - Release **Reset** button

- Boot ESP-01S in flash mode
  - Press and hold **Flash** button
  - Press and release **Reset** button
  - Release **Flash** button (the ESP01S built-in led will flash shortly)

Continue with PlatformIO **or** Arduino IDE as you prefer.

### PlatformIO

- Install [PlatformIO IDE for VSCode](https://platformio.org/install/ide?install=vscode)
- Run the following commands from View->Command Palette (Ctrl+Shift+P)
    - Git: Clone
    - You will be asked for the URL of the remote repository (<https://github.com/alf45tar/Pedalino>) and the parent directory under which to put the local repository.
    - PlaftormIO: Build
    - PlatformIO: Upload
- When requested select the COM port used by Arduino Mega or modify `platformio.ini`

Parameter|Value
-----|-----
`upload_port`|_Arduino Mega COM port_
`upload_speed`|115200
`upload_resetmethod`|none

### Arduino IDE

- Install the current upstream Arduino IDE at the 1.8 level or later. The current version is at the [Arduino website](http://www.arduino.cc/en/main/software)
- Start Arduino and open Preferences window
- Enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json` into _Additional Board Manager URLs_ field. You can add multiple URLs, separating them with commas.
- Open Boards Manager from _Tools->Board_ menu and install _esp8266_ platform
- Select `Generic ESP8266 Module` board from _Tools->Board_ menu after installation
- Set the board parameters as follow

![](https://github.com/alf45tar/Pedalino/blob/master/images/arduino-ide-esp8266-flash-options.png)

- Load `PedalinoESP` sketch
- Select _Sketch->Upload_ (Ctrl+U)

### Post upload operations

- Reset Arduino Mega
- Reset ESP-01S
- Enjoy your Pedalino


>USB to Serial adapter mode is required just for the first firmware update. Once connected to WiFi the ESP-01S module can be updated connecting your browser to <http://pedalino.local/update>.