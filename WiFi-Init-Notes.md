# WiFi Init Notes
Start by extracting some interesting details from [Arduino ESP8266 Core Issue #1054](https://github.com/esp8266/Arduino/issues/1054#issuecomment-469923743) There are a lot more interesting points in this Iuuse discussion.

* Correct order Set `mode` before calling `softAP`. [[ref]](https://github.com/esp8266/Arduino/issues/1054#issuecomment-158611389)
```
WiFi.mode(WIFI_AP_STA);
WiFi.softAP(ap_ssid, SecuritySettings.WifiAPKey);
```
* Only call these when there is a change in WiFi settings.
```
WiFi.mode(WIFI_STA);
WiFi.begin(id, pass);
```
Each time these are done, the Espressif SDK writes these settings to flash memory. If these are done at every boot, depending on your frequency, this might result in some wear to these sectors of flash memory. [[ref]](https://github.com/esp8266/Arduino/issues/1054#issuecomment-158404894)

* If I am reading this correctly, using `WiFi.persistent(false);` will result in using the SDK calls that do not save the WiFi credential information in flash. Thus a sketch that always calls WiFi.mode/WiFi.begin should be able to avoid wearing out the flash. [[ref]](https://github.com/esp8266/Arduino/issues/1054#issuecomment-158663415)

* As it relates to the use of `WiFi.persistent(false);`, there is an interesting [code summary of `ESP8266WiFiGeneric.cpp`.](https://github.com/esp8266/Arduino/issues/1054#issuecomment-361566646) However, I miss the point he makes in his final summary. It implies a need to do a `WiFi.persistent(true);`. Maybe this is in the context of using DeepSleep. TODO: reread description.

* Concerns of FLASH wear -
Suggestion to use SPIFFS which has wear leveling built in. [[ref]](https://github.com/esp8266/Arduino/issues/1054#issuecomment-158611718)

* Polymorphism -What is it? It would appear that C++ overloaded function calls would qualify as a simple form; however, there is much more to it than that. Needs more googling. [Hmm, this description of Polymorphism sounds good.](https://stackoverflow.com/a/40314797)The point to note, it cannot be used from an [ISR](https://github.com/markszabo/IRremoteESP8266/issues/634#issuecomment-472015378), when *vtables* are in flash.
