## Time
With the Arduino ESP8266 Core version number 2.4.0, the _newlib C Library_ (_libc_) was added. And thus support for a familiar collection of time functions has been added.
A manual for the _newlib C Library_ can be found [here](ftp://sourceware.org/pub/newlib/libc.pdf)

## TZ Variable
For _libc_ to handle timezone and daylight savings time for a local, the TZ environment variable needs to be set.
A description of the format can be found [here on page 289](ftp://sourceware.org/pub/newlib/libc.pdf) and 
[here](https://www.ibm.com/developerworks/aix/library/au-aix-posix/index.html#10UnderstandthePOSIXformatoutline).

Also when calling `configTime()`, use 0 for timezone and daylight options. This causes sntp code to maintain a GMT zone
time. The _libc_ time function calls works off GMT zone time.

## DHCP NTP Servers
A call to `dhcp_set_ntp_servers()` will overwrite any NTP Server Names set by a previous call to `configTime()`. `dhcp_set_ntp_servers()` is called as part of the DHCP process. When `lwIP` is built with the defines: `LWIP_DHCP` and `SNTP_GET_SERVERS_FROM_DHCP` set.