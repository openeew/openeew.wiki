We recommend you install your board following the method described in the [Quick Start](https://github.com/openeew/openeew/wiki/Quick-Start). However you can also install directly from source code using PlatformIO.

### Install PlatformIO
Follow this guide to [install PlatformIO](https://docs.platformio.org/en/latest/integration/ide/vscode.html#installation) on your machine. PlaformIO offers several benefits to the Arduino IDE, particularly the ability to contain dependencies within a simple folder structure.

### Build the project
Build the project using the check mark on the bottom toolbar, then upload using the arrow button adjacent to it. The IDE should automatically detect the board of your connected OpenEEW sensor and start to write the new firmware.

To add the certificates (you can request these in [Slack](https://join.slack.com/t/openeew/shared_invite/zt-cibhc0za-XKReMPobi2DsrPusORJZVQ)) and other contents of the data folder to the SPIFFS memory, you need to open tasks in the PlaformIO menubar on the left, and select Upload FileSystem Image:

<img src="https://github.com/openeew/openeew-firmware/raw/main/images/platformio-spiffs.png" width="500"/>

### Config.h
In the config.h file two levels of debugging can be set, first "debug" variable needs to be set true to allow serial communication and only basic status lines are part of the output. Second level is set by making LOG_L2 true, this would give specific output on the WiFi events.

The Sample rate needs to be defined by making true either of the 125Hz or 31.25Hz options. Device Id can be edited also, along with the udp port and destination IP.
