# Arduino-IDE Tweaks to Aid in Building ESPurna Firmware

# **Under reconstruction**


To aid in building the [ESPurna Firmware](https://github.com/xoseperez/espurna/wiki) under the *Arduino IDE*, I created a board selection of *ESPurna* with different board *models* to supply the defines needed for building firmware for a specific device. This was done by adding the files `boards.local.txt` and `platform.local.txt` to the ESP8266 hardware platform folder where `boards.txt` and `platform.txt` already exist.
To find this folder see 
[Finding Platform Folder](https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/Finding-Platform-Folder).

With file `boards.local.txt` and `platform.local.txt`, you are effectively updating `boards.txt` and `platform.txt` without having to modify the original files. 

Examples of `boards.local.txt` and `platform.local.txt` are in this repository. These files should be edited to suit your build needs.

Summary of files and possible locations:
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.4.1/`[`platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/platform.local.txt)
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.4.1/`[`boards.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/boards.local.txt)<sup><a href="#f1" id="a1">1</a></sup>
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.3.0/`[`boards.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/2.3.0/boards.local.txt)<sup><a href="#f1">1</a></sup>
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.4.1/variants/sonoff/`[`pins_arduino.h`](https://github.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/variants/sonoff/pins_arduino.h)

 <sup><a id="f1">1. The files `boards.local.txt` for core 2.3.0 and 2.4.1 are different. All other files are the same for core 2.3.0 and 2.4.1.</a><a href="#a1" title="Back">↩</a></sup>

File `platform.local.txt` also incorporates global defines. (see [global defines page for details](https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/global-defines)). Do the following to finish support of global defines.

Inside your Arduino **Sketchbook** folder, create a folder named `include`. 
Inside the include folder add or create the files `ide_global.h` and `global.h`.


File contents for: [`ide_globals.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globals_h/include/ide_globals.h)
```
#ifndef IDE_GLOBAL_H
#define IDE_GLOBAL_H
/**
 * This file lives at ~YourUserId/Arduino/include/ide_global.h
 * Defines, placed here, are made available to all sketches and modules built.
 * See link for more information:
 *   https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/global-defines
 *
 */

#endif

```
File contents for: [`globals.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globals_h/include/globals.h)
```
#pragma once
/**
 * Defines, placed in this sketch's globals.h file, are unique to this Sketch's
 * build. And will be used by all library and core modules for that build.
 * See link for more information:
 *   https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/global-defines
 */

```

Your resulting directory structure will look something like this:
  * `~YourUserId/Arduino/include/ide_globals.h`
  * `~YourUserId/Arduino/include/globals.h`

This copy of `global.h` is a default or template. You do not want to make changes to it. It should be left empty. It is used during the build process when your sketch doesn't have one. To create global defines for your Sketch, you create a global.h file in your Sketch's directory and add defines to it.

For information on what you can do with `boards.txt`, `boards.local.txt`, `platform.txt`, and `platform.local.txt` see the [Arduino IDE 1.5 3rd party Hardware specification](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5-3rd-party-Hardware-specification).
