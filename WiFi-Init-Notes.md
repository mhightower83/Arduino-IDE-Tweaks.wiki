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
* Concerns of FLASH wear -
Suggestion to use SPIFFS which has wear leveling built in. [[ref]](https://github.com/esp8266/Arduino/issues/1054#issuecomment-158611718)