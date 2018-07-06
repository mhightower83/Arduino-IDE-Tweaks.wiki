# Global Sketch Specific Defines

I needed a method to apply sketch specific defines to all library and core module builds.

This is one solution. It requires requires two .h files. File `ide_global.h` will be common to all sketches. And an optional second file, `global.h`, in the sketch's directory. Defines, placed in these files, are made available to all modules
built, during the build process. Defines placed in a sketch's
`global.h` file are unique to that sketch's build. And will be used by all library and core
modules for that build.

To implement this, you need to create/add the following files:
  * `ide_global.h`
  * `global.h`
  * `platform.local.txt`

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

Last, you need to find the right folder for `platform.local.txt`. It is the same folder that holds `platform.txt` file for the hardware platform you are interested in. Note, with the 3rd party board support for like the ESP8266 installed, there is more than one present on your disk drive. For this example we are interested in the one that supports the ESP8266.

Example locations would be in: 
 * `C:\Users\**YourUserId**\AppData\Local\Arduino15\packages\esp8266\hardware\esp8266\2.4.1` or 
 * `/local/**YourUserId**/.arduino15/packages/esp8266/hardware/esp8266/2.4.1`

`platform.local.txt` part in this, is adding forms of `-include .../...global.h` to the compile flags so the new includes are always accessed. As well as other steps to further support this. You can find general details on `platform.local.txt` [here](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5-3rd-party-Hardware-specification).

You will need to make changes to `platform.local.txt`. The minimal will be, to replace `**YourUserId**` with a value appropriate for your installation. Such that `custom.globalh.path` will point to the `include` folder, that you created in your Arduino **Sketchbook** folder.
If you are not using default file locations, make other updates as need.

A note to Windows users, GIT needs to have been installed. A few GNU commands are used from that product.

File contents for: [`platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/globalh/platform.local.txt)
```
recipe.hooks.prebuild.01.pattern=echo You need to edit "platform.local.txt" and replace "**YourUserId**" with your user id.
#
#                Attention!
#
# Delete the above lines and do edits below. Replace **YourUserId** with a value that
# will result in custom.globalh.path pointing to your Sketchbook Arduino/include directory.
# If you are not using default file locations, make other updates as need.

custom.userid=**YourUserId**



custom.globalh.path=/home/{custom.userid}/Arduino/include
custom.globalh.path.windows=C:\Users\{custom.userid}\Documents\Arduino\include
custom.gnutool.path=/bin
# Assumes GIT is installed on Windows systems.
custom.gnutool.path.windows=C:\Program Files\Git\usr\bin

compiler.c.extra_flags=-include "{custom.globalh.path}/ide_global.h" -include "{build.path}/sketch/global.h"
compiler.S.extra_flags=-include "{custom.globalh.path}/ide_global.h" -include "{build.path}/sketch/global.h"
compiler.cpp.extra_flags=-include "{custom.globalh.path}/ide_global.h" -include "{build.path}/sketch/global.h"

# Copy a sketch/global.h template file into the build tree if it is missing.
# This file is a default. If you have one in your sketch's source directory,
# the Arduino IDE build process will replace the default.
recipe.hooks.prebuild.02.pattern="{custom.gnutool.path}/mkdir" -p "{build.path}/sketch"
recipe.hooks.prebuild.03.pattern="{custom.gnutool.path}/cp" -n --preserve=timestamps "{custom.globalh.path}/global.h" "{build.path}/sketch/global.h"

```