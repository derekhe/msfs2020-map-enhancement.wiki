# Chinese user manual

中文说明书下载链接:https://pan.baidu.com/s/10Qx0WFYTiQjZ15biQyRzIw?pwd=ambw 提取码:ambw 复制这段内容后打开百度网盘手机App，操作更方便哦

# English user manual

This is the first time you use this mod and please read the following guide carefully otherwise you will experience problems.
Please always use the latest version. Check this page for the latest one: https://github.com/derekhe/msfs2020-map-enhancement/releases

# Setup check and guide

This mod needs correct setup otherwise you may experience issues. Please check the settings one by one carefully if you have trouble.

* The mod MUST start before you start MSFS2020. Don't run it while your MSFS2020 is running.

* Open the mod and you should in main page
    * If server start fails, please jump to [Server start issue](#server-start-issue)

* Choose your favourite map and click "Start". Try "Bing (Latest)" for the first time.

* It should load 1 image or 4 images (when High LOD is on). 
    * If you see "Image server test failed", please jump to [Image server test failed](#image-server-test-failed)
    * If you see "MS server override is not working", please jump to [MS server override is not working](#ms-server-override-is-not-working)
    * If you need a pro license or have license issues, please jump to [Pro license](https://github.com/derekhe/msfs2020-map-enhancement/wiki/License)

<img width="600" alt="屏幕截图 2023-06-07 220950" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/f58e8c91-3bd6-4c27-85e1-eea6df1088e1">


* Start the Game

* In the game, the data settings "BING DATA WORLD GRAPHICS" **MUST** be **ON**

![image](https://user-images.githubusercontent.com/1734077/194753018-69b88947-8f5a-4f23-800a-a7ff8a00fefc.png)

* Rolling cache is **OFF**

![image](https://user-images.githubusercontent.com/1734077/194753025-2d741eef-430f-400f-86a4-3dbd48ee9b76.png)

* In the main page, check that you are online

![image](https://user-images.githubusercontent.com/1734077/194753044-0de0a926-1421-4d67-af18-69f16ef2bb76.png)

* For Chinese systems, make sure your system's region is set to English or use Beta (UTF-8) support. Otherwise the data won't load.

<img src="https://user-images.githubusercontent.com/1734077/194753103-9f985513-d948-4b52-9f03-66a27b443c40.png" width="320"/>

* When playing the game, you may notice several issues
    * [Image quality issue](#image-quality-issue)
    * [Ground is blury](#ground-is-blury)
    * [Color blocks on ground]()
    * [Why the building and trees are there](#what-can-this-mod-do-and-what-cant)
    * [Game crash](#game-crash)
    * [The mod damaged my MSFS2020 and MSFS2020 can't load any images](#the-mod-damaged-my-msfs2020-and-msfs2020-cant-load-any-images)

-------------
# Server start issue

Server won't start and it says "443 or 42098 port is occupied"

## Admin permission

Make sure Your user account is a real "Admin" account. Please make sure you have a full Admin account.

## Related issue:

OSError: [WinError 10013] An attempt was made to access a socket in a way forbidden by its access permissions.

Please watch this video to learn how to kill any software using 443 or 42098: https://www.youtube.com/watch?v=GMcptMj4jx8

## Hyper-V reserved ports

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

# Image server test failed

<img width="600" alt="image" src="https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/b4053546-9690-41f6-8b52-fc89d2715a3f">

## Google maps

If you were flying with Google maps without issue recently and it sudden broken, it may because Google maps blocks you because large amount of data request (especially High LOD is turned on). You can open [Google maps](https://maps.google.com) see if you can view the satellite images.

If no, try these actions:
* Use a VPN to access Google maps. I don't have any recommendations, please try different providers.
* Wait until Google unblocks you and turn OFF High LOD next time.
* Turn on the mod's cache to save some image loading bandwith.
* Try to use other maps see if it works

If yes, try:
* [Fix the hosts file](#hosts-file-issues)
* Start the mod again and try. It will create hosts file for you automatically.
* Try to use other maps see if it works

## Other maps

Please try use "Bing (Latest)" for testing. If it works, then the mod is working fine. You may have trouble accessing other maps' server.


# MS server override is not working

* Disable antivirus or add this mod into whitelist
* Delete the hosts file (`C:\windows\system32\drivers\etc\hosts`)
* Restart the computer after you deleting the hosts file
* Start the mod again and try. It will create hosts file for you automatically.

# Keep getting put into offline mode when using this Mod

Please have a look this video and set the value to 0: https://github.com/derekhe/msfs2020-map-enhancement/issues/389#issuecomment-1536191538

# Image quality issue

## Common

When you are facing an image quality issue, please try the following:
* Clear the cache inside the mod.
* Clear and disable the rolling cache inside the game.
* Check the map to see if the map provider has an image quality issue. This mod provides as is an image from map providers.
* If you have <=16GB memory, it may caused by not enough memory.

![image](https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/994fafe5-4716-4ca2-8323-97b068033cdf)

## All maps

Because the map tiles may have different colors in different layers, MSFS2020 may first load higher layers (which is what you see in the sky).

<img src="https://user-images.githubusercontent.com/1734077/187676084-e43bd58d-01c6-4411-ad11-8131d2c07990.png" height="300"/>

MSFS2020 will continue to load lower layers which are more detailed and need some time to load. So during your flight, you will see some tiles appear differently, especially fly with a high attitude.

<img src="https://user-images.githubusercontent.com/1734077/187676460-9e25a1f0-2263-4b06-8519-256ec60d0031.png" height="300"/>

To fix this, **you can set your "terrain details" higher than 200**. 400 is best but still can't fix this in some area.

## Google
* You may see google copyright (Google 20xx) on the map when flying in HighLOD mod. I can't remove this and if you don't like it, please disable the HighLOD.

<img src="https://user-images.githubusercontent.com/1734077/187675991-b65215d9-d0cb-4538-b91f-2d60f2e9ec63.png" height="300"/>

* You may see in some city area is brighter and bluer than urban areas somewhere. For example: https://www.google.com/maps/@51.1659465,6.3662235,8042m/data=!3m1!1e3

<img src="https://user-images.githubusercontent.com/1734077/187675284-59709b67-a0d5-4c64-97d1-50a00a035511.png" height="300"/>

This is because google has photogrammetry (3d building) in these areas. I can't fix this.
https://www.google.com/maps/@51.146285,6.363364,322a,35y,360h,70.19t/data=!3m1!1e3

<img src="https://user-images.githubusercontent.com/1734077/187675573-cc4d7ab4-0de5-4610-b9dd-9810a07490d1.png" height="300"/>

# Ground is blury

![image](https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/b7bca74d-700b-47cd-b862-707343d4ba5f)

Please set the network settings in mod's setting page. Change the default "Enhanced" into "Normal"

![image](https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/b6c84c96-2833-4037-8c0f-dd453877cf82)

# Color blocks on ground

![image](https://github.com/derekhe/msfs2020-map-enhancement/assets/1734077/b6c84c96-2833-4037-8c0f-dd453877cf82)

* Try not to use DX12
* Disable the "Rolling cache" in the game
* Clear the mod's cache

# What can this mod do and what can't?

Can:

* Replace the built-in Bing satellite image with other satellite image providers
* Somewhere Bing satellite image not covered (which display as autogenerated image) can be replaced with other satellite image providers
* Remove Microsoft's color correction, which brings the natural color back

Can't

* Autogenerated buildings, trees, and roads stay the same as before
* Photogrammetry from google not included, will keep using Bing's

# Game crash

Theoretically this mod can't crash the game, if you have problems, please:
* If there is a recent SU update, please check if any bugs it brings together
* After a SU update, please check if your community mod has problem.
* Upgrade your graphics card driver
* If you are overclocked, please check your hardware.

# The mod damaged my MSFS2020 and MSFS2020 can't load any images

## How to fix it

1. Go to the following directory:
    
    ```
    C:\Windows\System32\drivers\etc
    ```

2. Open the `hosts` file with Notepad.

3. Delete the following two lines:
    
    ```
    127.0.0.1 kh.ssl.ak.tiles.virtualearth.net
    127.0.0.1 khstorelive.azureedge.net
    ```

4. Save the file and close Notepad.

5. Restart your computer.

# Hosts file issues

## Damaged hosts file by other programs

If the hosts file is damaged by other programs, you may need to delete it and create a new one.

## Antivirus

If you have an antivirus program installed, it may be blocking the hosts file. To check this, open your antivirus program and disable it temporarily. Then, try to open the hosts file. If it opens, then your antivirus program was the problem. You can either disable it permanently or add an exception rule for the hosts file.

## Read-only permission

If the hosts file is set to read-only, you will not be able to edit it. To change this, follow these steps:

1. Right-click the hosts file and select Properties.
2. Click the Security tab.
3. Click Edit.
4. Select your user account and click Full Control.
5. Click OK.
6. Click OK again.

# Virus report and HTTPS certificate error

Some antivirus programs may report this software as a virus. This is because the software needs to modify the hosts file, install a root certificate, and run with administrator privileges. 

If you are concerned about the virus reports, you can add the software to your antivirus program's whitelist. You can also try uploading the software to VirusTotal to get a second opinion.

If you are still not sure, you can stop using the software. However, we believe that the software is safe and useful, and we encourage you to give it a try.

We hope this information is helpful. If you have any further questions, please feel free to contact us.
