# .ELF File Summary
To get a summary report of some interesting sections of the .elf file, such as `.text` (iram), `.irom0.text`, `.data`, `.bss`, and `.rodata`.

Bring up **File->Preferences** dialog box.

Find the line that looks like this: **Show verbose output during: [] compilation [] upload**

Place a check mark in the box in front of **compilation**

Adding these lines to [`platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/map/platform.local.txt):
```

tools.elfsum.cmd=xtensa-lx106-elf-objdump
tools.elfsum.path={compiler.path}
tools.elfsum.flags=-h -w --section=.text --section=.irom0.text --section=.data --section=.bss --section=.rodata
recipe.hooks.linking.postlink.1.pattern="{tools.elfsum.path}{tools.elfsum.cmd}" {tools.elfsum.flags} "{build.path}/{build.project_name}.elf"

```
# Generate .MAP File
Adding this line to [`platform.local.txt`](https://raw.githubusercontent.com/mhightower83/Arduino-IDE-Tweaks/master/map/platform.local.txt) will get you a map file in the build directory:
```

compiler.c.elf.extra_flags=-Wl,-Map,{build.path}/{build.project_name}.map

```