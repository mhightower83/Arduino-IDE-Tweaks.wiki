## Time
With the Arduino ESP8266 Core version number 2.4.0, the _newlib C Library_ (_libc_) was added. And thus support for a familiar collection of time functions has been added.
A manual for the _newlib C Library_ can be found [here](ftp://sourceware.org/pub/newlib/libc.pdf)

## TZ Variable
For _libc_ to handle timezone and daylight savings time for a local, the TZ environment variable must be set.
A description of the format can be found [here on page 289](ftp://sourceware.org/pub/newlib/libc.pdf) and 
[here](https://www.ibm.com/developerworks/aix/library/au-aix-posix/index.html#10UnderstandthePOSIXformatoutline).

Also when calling `configTime()`, use 0 for timezone and daylight options. This causes the sntp code to maintain a GMT zone time. The _libc_ time function calls works off GMT zone time.

## DHCP and NTP Server - Observations
* The char strings pointers used to identify NTP Servers in the call to `configTime()` cannot be ephemeral. 
* A call to `dhcp_set_ntp_servers()` will overwrite any _NTP Server Names_ set by a previous call to `configTime()` or `sntp_setservername()`.
* When `dhcp_set_ntp_servers()` is called with a list of NTP Server Addresses, any remaining possitions, not set from the list, are cleared.
* `dhcp_set_ntp_servers()` is called as part of the DHCP process. When `lwIP` is built with the defines: `LWIP_DHCP` and `SNTP_GET_SERVERS_FROM_DHCP` set.
* Calls to `sntp_setserver()`, when built with `SNTP_SERVER_DNS` defined, will set to `NULL` the _NTP Server Name_ set by a previous call to `sntp_setservername()`. Note, this is how `dhcp_set_ntp_servers()` is clearing previously set _NTP Server Names_.
* In summary, when the DHCP server has been configured to give out _NTP Server Names_,
calling `configTime()` with one to three _NTP Server Name_ arguments has no effect. You just as well be calling with nullptr, `configTime(0, 0, nullptr, nullptr, nullptr)`.
* When the DHCP server has _not_ been configured to give out _NTP Server Name_, then the _NTP Server Names_ provided by configTime() are used.
* This information is my interpited of the code at `tools\sdk\lwip2\builder\lwip2-src\src\apps\sntp\sntp.c`.
