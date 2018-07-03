# Arduino-IDE Tweaks to Aid in Building ESPurna Sketches

The current Arduino IDE allows for customizing `boards.txt` and `platform.txt` by adding files `boards.local.txt` and `platform.local.txt`, respecfully, to the same directory. This allows you to supplement them, w/o editing the files  `boards.txt` and `platform.txt` directly.

Examples of those files are in this repository.  These files add new menu items and board types. ESPurna is added as a board type with multiple board models. This gives a more build control, when using the [ESPurna project](https://github.com/xoseperez/espurna/wiki), under the Arduino IDE environment. These files should be edited to suit your build needs.

These files are usually located somewhere close to:
  * `~YourUserId/.arduino15}/packages/esp8266/hardware/esp8266/2.4.1` or 
  * `~YourUserId/.arduino15}/packages/esp8266/hardware/esp8266/2.3.0`

Summary of files and locations:
  * `~YourUserId/.arduino15}/packages/esp8266/hardware/esp8266/2.4.1/`[`platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/`[`platform.local.txt)
  * `~YourUserId/.arduino15}/packages/esp8266/hardware/esp8266/2.4.1/`[`boards.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/`[`boards.local.txt)
  * `~YourUserId/.arduino15}/packages/esp8266/hardware/esp8266/2.3.0/`[`boards.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/2.3.0/`[`boards.local.txt) (2.3.0 is different)
  * `~YourUserId/.arduino15}/packages/esp8266/hardware/esp8266/2.4.1/variants/sonoff/`[`pins_arduino.h`](https://github.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/variants/sonoff/pins_arduino.h)

File `platform.local.txt` also incorporates global defines. (see [global defines page for details](https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/global-defines)). Add these files to the directory `include` created under your Sketchbook directory. Similar to this:
  * `~YourUserId/Arduino/include/`[`ide_global.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/include/ide_global.h)
  * `~YourUserId/Arduino/include/`[`global.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/include/global.h)

