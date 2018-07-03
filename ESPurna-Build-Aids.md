# Arduino-IDE Tweaks to Aid in Building ESPurna Sketches

The current Arduino IDE allows for customizing `boards.txt` and `platform.txt` by adding files `boards.local.txt` and `platform.local.txt`, respecfully, to the same directory. This allows you to supplement them, w/o editing the files  `boards.txt` and `platform.txt` directly.

Examples of those files are in this repository.  These files add new menu items and board types. ESPurna is added as a board type with multiple board models. This gives a little more build control, under the Arduino IDE environment. These files should be edited to suit your build needs.

These files are usually located somewhere close to:
  * `...{Arduino15 | .arduino15}/packages/esp8266/hardware/esp8266/2.4.1` or 
  * `...{Arduino15 | .arduino15}/packages/esp8266/hardware/esp8266/2.3.0`

Summary of files and locations:
  * [`...{Arduino15 | .arduino15}/packages/esp8266/hardware/esp8266/2.4.1/platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/platform.local.txt)
  * [`...{Arduino15 | .arduino15}/packages/esp8266/hardware/esp8266/2.4.1/boards.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/boards.local.txt)
  * [`...{Arduino15 | .arduino15}/packages/esp8266/hardware/esp8266/2.4.1/variants/sonoff/pins_arduino.h`](https://github.com/mhightower83/Arduino-IDE-Tweaks/blob/master/espurna/variants/sonoff/pins_arduino.h)


Under 

File `platform.local.txt` also incorporates globalh.
