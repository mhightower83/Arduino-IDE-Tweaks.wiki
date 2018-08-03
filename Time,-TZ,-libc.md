## Time
With Arduino ESP8266 Core 2.4.0 _newlib C Library_ (_libc_) was added. And thus support for a common time functions.
Manual for _newlib C Library_ [here](ftp://sourceware.org/pub/newlib/libc.pdf)

## TZ Variable
For _libc_ to handle timezone and daylight savings time for a local, the TZ environment variable needs to be set.
A description of the format can be found [here at page 289](ftp://sourceware.org/pub/newlib/libc.pdf) and 
[here](https://www.ibm.com/developerworks/aix/library/au-aix-posix/index.html#10UnderstandthePOSIXformatoutline)

Also when calling `configTime()`, use 0 for timezone and daylight options. This causes sntp code to maintain a GMT zoned
time. The _libc_ time function calls works off GMT zoned time.