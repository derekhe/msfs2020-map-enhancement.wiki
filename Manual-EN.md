<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [1. Chinese user manual](#1-chinese-user-manual)
- [2. What is the replacement for Microsoft Flight Simulator HD map?](#2-what-is-the-replacement-for-microsoft-flight-simulator-hd-map)
- [3. Software download](#3-software-download)
- [4. Use](#4-use)
- [5. How to obtain a license for pro maps](#5-how-to-obtain-a-license-for-pro-maps)
- [Uninstall](#uninstall)
- [6. FAQ Guide](#6-faq-guide)
  - [6.1. Which map is better?](#61-which-map-is-better)
  - [6.2. What does this software replace?](#62-what-does-this-software-replace)
  - [6.3. Server start issue](#63-server-start-issue)
    - [6.3.1. Admin permission](#631-admin-permission)
    - [6.3.2. Related issue:](#632-related-issue)
    - [6.3.3. Hyper-V reserved ports](#633-hyper-v-reserved-ports)
    - [6.3.4. Troubleshooting backend server error](#634-troubleshooting-backend-server-error)
  - [6.4. Hosts file issues](#64-hosts-file-issues)
    - [6.4.1. Damaged hosts file by other programs](#641-damaged-hosts-file-by-other-programs)
    - [6.4.2. Antivirus](#642-antivirus)
    - [6.4.3. Read-only permission](#643-read-only-permission)
  - [6.5. Virus report and HTTPS certificate error](#65-virus-report-and-https-certificate-error)
  - [6.6. The map can be loaded, but it is slow to load](#66-the-map-can-be-loaded-but-it-is-slow-to-load)
  - [6.7. Keep getting put into offline mode when using this Mod](#67-keep-getting-put-into-offline-mode-when-using-this-mod)
  - [6.8. Google maps are not loading](#68-google-maps-are-not-loading)
  - [6.9. The map color is inconsistent in various places.](#69-the-map-color-is-inconsistent-in-various-places)
    - [6.9.1. Google](#691-google)
    - [6.9.2. Other maps](#692-other-maps)
  - [6.10. After flying high in the sky, there is a circle of different colors outside, like the kind that follows the plane.](#610-after-flying-high-in-the-sky-there-is-a-circle-of-different-colors-outside-like-the-kind-that-follows-the-plane)
  - [6.11. The map is still the one provided by Microsoft.](#611-the-map-is-still-the-one-provided-by-microsoft)
  - [6.12. The map is an offline map](#612-the-map-is-an-offline-map)
  - [6.13. The game is entered normally, but the map is not loaded, and BING online maps are all open.](#613-the-game-is-entered-normally-but-the-map-is-not-loaded-and-bing-online-maps-are-all-open)
  - [6.14. After entering the game, the application is displayed in the loading image, but the terrain in the game is very blurry and cannot be played.](#614-after-entering-the-game-the-application-is-displayed-in-the-loading-image-but-the-terrain-in-the-game-is-very-blurry-and-cannot-be-played)
  - [6.15. After exiting and re-entering the game, the game loads very slowly and displays the default image.](#615-after-exiting-and-re-entering-the-game-the-game-loads-very-slowly-and-displays-the-default-image)
  - [6.16. A rainbow effect appears on the map](#616-a-rainbow-effect-appears-on-the-map)
  - [6.17. Game crashes](#617-game-crashes)
  - [6.18. How to install the new version](#618-how-to-install-the-new-version)
  - [6.19. Software prompts Device is blocked, License is blocked, Version is too old](#619-software-prompts-device-is-blocked-license-is-blocked-version-is-too-old)
  - [6.20. When does license become invalid?](#620-when-does-license-become-invalid)
  - [6.21. What are the websites related to license?](#621-what-are-the-websites-related-to-license)
  - [6.22. How to renew?](#622-how-to-renew)
  - [6.23. What should I do if I have other questions?](#623-what-should-i-do-if-i-have-other-questions)

<!-- /code_chunk_output -->


# 1. Chinese user manual

中文说明书下载链接:https://pan.baidu.com/s/10Qx0WFYTiQjZ15biQyRzIw?pwd=ambw 提取码:ambw 复制这段内容后打开百度网盘手机App，操作更方便哦

# 2. What is the replacement for Microsoft Flight Simulator HD map?

MSFS2020 Map Enhancement replaces the scenery in MSFS2020 with high-definition map scenery to achieve a more realistic flight experience in MSFS2020. Customized maps require the professional version of MSFS2020 Map Enhancement to be used, and other free data sources can be used normally.

*Note: All maps are shared by netizens. **The copyright of the maps belongs to the map manufacturers**. Only the configuration files of netizens are integrated for ease of use. Please abide by laws and regulations when using the map. It is only for entertainment use. It is prohibited to be used for other illegal purposes. If there is any infringement, please contact us.*

# 3. Software download

GitHub: https://github.com/derekhe/msfs2020-map-enhancement/releases

The software automatically downloads updates, and there is usually no need to download updates manually.

# 4. Use

1. Make sure the flight simulator is **NOT** running, otherwise the loading will not be successful. Before clicking the Start button in the MOD, flight simulation cannot be started, otherwise problems such as non-loading and blurry screen will occur.
1. Open the MSFS2020 Map Enhancement software and choose your favourite map. If you don't know which one to choose, you can choose `Bing Map (Latest)` or `ArcGIS`. 
1. If everything is normal, the `Loaded value` in `Network` will gradually increase. At this time, enter the main interface of the game, and the latest map will be displayed. Loaded will continue to increase when dragging the map. If the error keeps growing, there is something wrong with the network configuration. 
2. The bottom column of the software interface contains the currently loaded image information and whether it is High LOD (high definition). 
`NETWORK` contains the current network status, and Loaded refers to how many pictures have been loaded. If an Error occurs, there is a problem with the network configuration. Data is how much data is used. 
`CACHE` is the status of the cache. If it is Disabled, it means the cache is not turned on. Please refer to the following settings. Load is the number of images loaded from the cache, and Write is the number of images written to the cache. Size is the size of valid data in the cache.
3. After entering the game, you must do the following, otherwise the map will not be loaded, the map will be confused, or the game will even crash.
4. Make sure you are **online** in the main interface
<img width="890" alt="image" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/d2c01c56-74fb-45dd-9675-bc112830114f">
1. Please make sure that `BING online map` is `turned on` in your `DATA` option in the game.
<img width="867" alt="image" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/ed01a4d3-e041-49e3-8f21-4a370b801731">
1. Make sure that the `Rolling cache` is in the `OFF` state, otherwise problems such as screen blur will occur. If you really need to use it, please clean it up once
<img width="867" alt="image" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/81b09ff6-553e-486d-afd3-75b86241031f">
1. Now you can play the game smoothly. If you have any problems, please jump to FAQ Guide

# 5. How to obtain a license for pro maps

Please read this link: https://github.com/derekhe/msfs2020-map-enhancement/wiki/License

# Uninstall

Please goto Add or Remove Programs in Windows and uninstall it.

# 6. FAQ Guide

## 6.1. Which map is better?

You need to try this yourself, each map has its advantages and disadvantages.

## 6.2. What does this software replace?

It only replaces the land, and has no effect on 3D buildings, plants, etc.

Can:

* Replace the built-in Bing satellite image with other satellite image providers
* Somewhere Bing satellite image not covered (which display as autogenerated image) can be replaced with other satellite image providers
* Remove Microsoft's color correction, which brings the natural color back

Can't

* Autogenerated buildings, trees, and roads stay the same as before
* Photogrammetry from google not included, will keep using Bing's
 
## 6.3. Server start issue

Server won't start and it says "443 or 42098 port is occupied"

### 6.3.1. Admin permission

Make sure Your user account is a real "Admin" account. Please make sure you have a full Admin account.

### 6.3.2. Related issue:

OSError: [WinError 10013] An attempt was made to access a socket in a way forbidden by its access permissions.

Please watch this video to learn how to kill any software using 443 or 42098: https://www.youtube.com/watch?v=GMcptMj4jx8

### 6.3.3. Hyper-V reserved ports

[Please refer to this link](https://stackoverflow.com/questions/58216537/what-is-administered-port-exclusions-in-windows-10) for more information.

You can try running this command in PowerShell in administrator mode to exclude these ports:

```
netsh int ipv4 add excludedportrange protocol=tcp startport=42000 numberofports=100
```

Or

```
net stop winnat
net start winnat
```

### 6.3.4. Troubleshooting backend server error

1. Open the command prompt as an administrator. 2. use cd command and go to the folder where the software is located. e.g. (C:\Program Files\MSFS2020 Map Enhancement\resources\core\release)
   1. `cd "C:\Program Files\MSFS2020 Map Enhancement\resources\core\release"`
   2. Make sure you have double quote if you have space in the path.
3. Make sure core.exe exists in the folder.
   1. `dir core.exe`
   2. If it doesn't there you may in the wrong folder.
4. run the core.exe
   1. type `core.exe` and enter
   2. the core.exe should have output like and it will hang there, which means it is running correctly:
      1. `C:\Program Files\MSFS2020 Map Enhancement\resources\core\release>core.exe
[11:00:21 INF] App started ver=7.5.9.0 device id=49KQ3WPM8SKP5EHYVZVTT6N6TPHSWTA1H4QWX8NQY25JA3M5E6R0
`
   3. If it shows the error message, please take a screenshot and send it to the author.
   4. If you want to stop the server, you can press `Ctrl+C` to stop it.

## 6.4. Hosts file issues

### 6.4.1. Damaged hosts file by other programs

If the hosts file is damaged by other programs, you may need to delete it and create a new one.

### 6.4.2. Antivirus

If you have an antivirus program installed, it may be blocking the hosts file. To check this, open your antivirus program and disable it temporarily. Then, try to open the hosts file. If it opens, then your antivirus program was the problem. You can either disable it permanently or add an exception rule for the hosts file.

### 6.4.3. Read-only permission

If the hosts file is set to read-only, you will not be able to edit it. To change this, follow these steps:

1. Right-click the hosts file and select Properties.
2. Click the Security tab.
3. Click Edit.
4. Select your user account and click Full Control.
5. Click OK.
6. Click OK again.

## 6.5. Virus report and HTTPS certificate error

Some antivirus programs may report this software as a virus. This is because the software needs to modify the hosts file, install a root certificate, and run with administrator privileges. 

If you are concerned about the virus reports, you can add the software to your antivirus program's whitelist. You can also try uploading the software to VirusTotal to get a second opinion.

If you are still not sure, you can stop using the software. However, we believe that the software is safe and useful, and we encourage you to give it a try.

We hope this information is helpful. If you have any further questions, please feel free to contact us.

## 6.6. The map can be loaded, but it is slow to load

Make sure you don't turn on HighLOD, because HighLOD will take up 4 times the amount of data and will load slower. It is recommended to turn on cache at the same time to get better loading effect.

## 6.7. Keep getting put into offline mode when using this Mod

Please have a look this video and set the value to 0: https://github.com/derekhe/msfs2020-map-enhancement/issues/389#issuecomment-1536191538

Set the software to `Normal` in `Network Setting` and try again.

## 6.8. Google maps are not loading

This is because Google has blocked the IP address of the server. Please try to use a proxy or VPN.

## 6.9. The map color is inconsistent in various places.

Normally, when taking map photos, they are affected by weather, atmosphere, etc., and clouds, color casts, etc. are likely to occur. This can be solved by changing to a different map.

### 6.9.1. Google

You may see google copyright (Google 20xx) on the map when flying in HighLOD mod. I can't remove this and if you don't like it, please disable the HighLOD will be better.

<img src="https://user-images.githubusercontent.com/1734077/187675991-b65215d9-d0cb-4538-b91f-2d60f2e9ec63.png" height="300"/>

You may see in some city area is brighter and bluer than urban areas somewhere. For example: https://www.google.com/maps/@51.1659465,6.3662235,8042m/data=!3m1!1e3

<img src="https://user-images.githubusercontent.com/1734077/187675284-59709b67-a0d5-4c64-97d1-50a00a035511.png" height="300"/>

This is because google has photogrammetry (3d building) in these areas. I can't fix this.
https://www.google.com/maps/@51.146285,6.363364,322a,35y,360h,70.19t/data=!3m1!1e3

<img src="https://user-images.githubusercontent.com/1734077/187675573-cc4d7ab4-0de5-4610-b9dd-9810a07490d1.png" height="300"/>

### 6.9.2. Other maps

Because the map tiles may have different colors in different layers, MSFS2020 may first load higher layers (which is what you see in the sky).

<img src="https://user-images.githubusercontent.com/1734077/187676084-e43bd58d-01c6-4411-ad11-8131d2c07990.png" height="300"/>

MSFS2020 will continue to load lower layers which are more detailed and need some time to load. So during your flight, you will see some tiles appear differently, especially fly with a high attitude.

<img src="https://user-images.githubusercontent.com/1734077/187676460-9e25a1f0-2263-4b06-8519-256ec60d0031.png" height="300"/>

To fix this, **you can set your "terrain details" higher than 200**. 400 is best but still can't fix this in some area.

## 6.10. After flying high in the sky, there is a circle of different colors outside, like the kind that follows the plane.

<img width="500" alt="image" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/d97d93ec-3f3c-4ae3-a4ca-f7e79743e34f">
 
Please adjust the terrain LOD, usually around 200 for better results.

## 6.11. The map is still the one provided by Microsoft.

Please make sure to open this software first, and then open Flight Simulator. The order cannot be reversed.

## 6.12. The map is an offline map

Please make sure your regional settings are correct, please refer to the previous article
 
## 6.13. The game is entered normally, but the map is not loaded, and BING online maps are all open.

Delete the hosts file in the system. If everything else has been checked, please try to delete the hosts file in the `C:\windows\system32\drivers\etc` folder.
 
## 6.14. After entering the game, the application is displayed in the loading image, but the terrain in the game is very blurry and cannot be played.

  <img width="400" alt="image" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/6386674b-dba9-4a57-b4dc-a9b4252adfcc">

This is a problem with the network loading terrain, please try setting `Network Setting` to `Normal`

![image](https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/b6c84c96-2833-4037-8c0f-dd453877cf82)
 
## 6.15. After exiting and re-entering the game, the game loads very slowly and displays the default image.

Enter MSFS2020 Map Enhancement once and exit again.
If that doesn't work, delete these lines in: C:\Windows\System32\drivers\etc\hosts file
```
127.0.0.1 t0.ssl.ak.tiles.virtualearth.net
127.0.0.1 t1.ssl.ak.tiles.virtualearth.net
127.0.0.1 t2.ssl.ak.tiles.virtualearth.net
127.0.0.1 t3.ssl.ak.tiles.virtualearth.net
127.0.0.1 kh.ssl.ak.tiles.virtualearth.net
127.0.0.1 khstorelive.azureedge.net
```
Then restart the computer

## 6.16. A rainbow effect appears on the map

  <img width="400" alt="image" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/4a0ca4f7-be13-4ca6-b64d-991398743797">

* Do not use DX12, it may cause problems
* Turn off the Rolling Cache in the game
* Clear the cache in the application

## 6.17. Game crashes

99.99% of game crashes have nothing to do with this plug-in, please check:
* If the game software itself has just been updated, it may be caused by Microsoft's own bug.
* Block all third-party plug-ins and try again. Crashes caused by third-party plug-ins are usually more significant
* Clear in-game cache
* Clear the cache in this plug-in (Clear Cache)
* Update graphics card driver
* If there is overclocking, please turn off overclocking
* If the memory is 16G, is it possible that there is insufficient memory? This patch takes up about 500M of memory and does not consume much memory.
* Check your locale, it must be set correctly (see above)

## 6.18. How to install the new version
Usually an overlay installation is sufficient. If the overlay installation does not work, please uninstall it and try again.

## 6.19. Software prompts Device is blocked, License is blocked, Version is too old

Device is blocked and License is blocked are usually caused by incorrect payment information. Please contact the author to resolve it.

Version is too old please download the latest version

## 6.20. When does license become invalid?

* If the time has expired, you can purchase it again when the time comes.
* Replacing the CPU hard disk, reinstalling the system, etc. may cause the license to be invalid. Please contact me and it can be replaced once for free within the validity period.

## 6.21. What are the websites related to license?

https://appsmith.key.aiflygo.com/app/home-6545b5bb2b303d11c03cdf14

## 6.22. How to renew?

Please purchase a one and request a new license on the website.

## 6.23. What should I do if I have other questions?

Please submit issues in https://github.com/derekhe/msfs2020-map-enhancement/issues