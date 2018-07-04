# Arduino-IDE Tweaks to Aid in Building ESPurna Sketches

The current Arduino IDE allows for customizing `boards.txt` and `platform.txt` by adding files `boards.local.txt` and `platform.local.txt`, respecfully, to the same directory. This allows you to supplement them, w/o editing the files  `boards.txt` and `platform.txt` directly.

Examples of `boards.local.txt` and `platform.local.txt` are in this repository.  These files add ESPurna as a board type with multiple board models. This gives more build control, when using the [ESPurna project](https://github.com/xoseperez/espurna/wiki), under the Arduino IDE. These files should be edited to suit your build needs.

These files are usually located somewhere close to:
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.4.1` or 
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.3.0`

Summary of files and possible locations:
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.4.1/`[`platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/`[`platform.local.txt)
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.4.1/`[`boards.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/`[`boards.local.txt)
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.3.0/`[`boards.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/2.3.0/`[`boards.local.txt) (2.3.0 is different)
  * `~YourUserId/.arduino15/packages/esp8266/hardware/esp8266/2.4.1/variants/sonoff/`[`pins_arduino.h`](https://github.com/mhightower83/Arduino-IDE-Tweaks/master/espurna/variants/sonoff/pins_arduino.h)

File `platform.local.txt` also incorporates global defines. (see [global defines page for details](https://github.com/mhightower83/Arduino-IDE-Tweaks/wiki/global-defines)). Do the following to finish support of global defines.

Inside your Arduino **Sketchbook** folder, create a folder named `include`. 
Inside the include folder add or create the files `ide_global.h` and `global.h`.


File contents for: [`ide_global.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/include/ide_global.h)
```
#ifndef IDE_GLOBAL_H
#define IDE_GLOBAL_H
/*
 * This file lives at ~YourUserId/Arduino/include/ide_global.h
 * Defines placed here are made available to all sketches and modules built.
 *
 * Use with Caution.
 *
 */

#endif
```
File contents for: [`global.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/include/global.h)
```
#pragma once

/** 
 * The following is true, when this file is placed in a sketch's directory:
 *
 * Defines placed in this sketch's global.h file are unique to this sketch's build. 
 * And will be used by all library and core modules for that build. 
 */

```

Your resulting directory structure will look something like this:
  * `~YourUserId/Arduino/include/ide_global.h`
  * `~YourUserId/Arduino/include/global.h`

This copy of `global.h` is a default or template. You do not want to make changes to it. It should be left empty. It is used during the build process, when your sketch doesn't have one. To create global defines for your Sketch, you create a global.h file in your Sketch's directory and add defines to it.
