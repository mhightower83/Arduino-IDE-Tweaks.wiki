# Global Sketch Specific Defines

I needed a method to apply sketch specific defines to all library and core modules built.

This is one solution. It requires requires two .h files. `ide_global.h` file,
common for all sketches. And an optional second file, `global.h`, in the sketch's
directory. Defines, placed in these files, are made available to all modules
built, during the build process. Defines placed in a sketch's
`global.h` file are unique to that sketch's build. And will be used by all library and core
modules for that build.

**To implement this**

Create an `include` directory inside your **Sketchbook** directory.  Place the files [`ide_global.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/include/ide_global.h) and [`global.h`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/include/global.h) there.  This copy of `global.h` is a default or template. You do not want to make changes to it. It should be left empty. It is used during the build process, when your sketch doesn't have one.

Add [`platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/platform.local.txt) to the same folder, that holds the `platform.txt` file, in your installation.

Example locations would be in: 
 * `C:\Users\**YourUserId**\AppData\Local\Arduino15\packages\esp8266\hardware\esp8266\2.3.0` or 
 * `/local/**YourUserId**/.arduino15/packages/esp8266/hardware/esp8266/2.3.0`

`platform.local.txt` part in this, is adding forms of `-include .../...global.h` to the compile flags so the new includes are always accessed. As well as other steps to further support this. You can find additional information on the workings of `platform.local.txt` [here](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5-3rd-party-Hardware-specification).

You will need to make changes to `platform.local.txt`. The minimal will be, to replace `YourUserId` with a value appropriate for your installation. Such that, `custom.globalh.path` will point to your `.../Arduino/include/` directory.
If you are not using default file locations, make other updates as need.

A note to Windows users, GIT needs to have been installed. A few GNU commands are used from that product.
