# Getting winix device ID

1. Install https://mitmproxy.org to your system.
For mac os 
```
brew install mitmproxy
```
2. Run `mitmproxy` from  terminal

![](https://github.com/banzalik/homebridge-winix-c545/blob/master/run-mitmproxy.png)

3. Open iOs device and add the proxy setting.

**IP address**: local IP address machine where running mitmproxy

**port**: 8080

![](https://github.com/banzalik/homebridge-winix-c545/blob/master/ios-proxy-settings.PNG)

4. Open ios browser and go to http://mitm.it

5. Click the Apple icon

6. Allow download certificate

![](https://github.com/banzalik/homebridge-winix-c545/blob/master/cert-downloaded.PNG)

7. Select iPhone as a device to installation target

![](https://github.com/banzalik/homebridge-winix-c545/blob/master/add-cert.PNG)

8. Goto Settings / Profile Downloaded

![](https://github.com/banzalik/homebridge-winix-c545/blob/master/add-profile.png)

9. Install profile


![](https://github.com/banzalik/homebridge-winix-c545/blob/master/install-profile.PNG)
![](https://github.com/banzalik/homebridge-winix-c545/blob/master/install-profile-2.PNG)

10. Goto Setting / About / Certificate Trust Settings

11. Enable mitroxy Certificate
![](https://github.com/banzalik/homebridge-winix-c545/blob/master/enabling-cert-2.PNG)


12. Opne winix app

13. Turn/on(off) device

14. Comeback to mitroxy terminal and check device id

![](https://github.com/banzalik/homebridge-winix-c545/blob/master/device-id.png)

It should be requested to server like `https://us.api.winix-iot.com/common/control/devices/AABBCCDDEEFF_dasdsadasdasdasd/A211/A02:0`
where `AABBCCDDEEFF_dasdsadasdasdasd` - device ID 

15. Do not forge turn off proxy settings.

16. Do not share device ID.


