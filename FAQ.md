# Chinese user manual

下载链接：链接:https://pan.baidu.com/s/10Qx0WFYTiQjZ15biQyRzIw?pwd=ambw 提取码:ambw 复制这段内容后打开百度网盘手机App，操作更方便哦

# English user FAQ

# NOTE
* If you are using a cracked version of MSFS, it is not supported! Only a genuine version is supported.
* Please always use the latest version. Check this page for the latest one: https://github.com/derekhe/msfs2020-map-enhancement/releases
* Version < 6 is not supported now

# First thing to do if you have trouble when starting the mod

Most issues are caused by antivirus protection because this mod modifies the hosts file. Please disable your antivirus and check if any host protection feature is disabled. A restart is also necessary for some antivirus programs.

Please check:
 * Upgrade to the latest version. The newest version can be found in [FlightSim](https://flightsim.to/file/19345/msfs-2020-google-map-replacement)
 * Your user account is a real "Admin" account. Please make sure you have a full Admin account.
 * Hosts modification doesn't apply correctly. It may have several reasons. Please have a look at the following hosts related section.

# Setup checks

The mod starts correctly and it loads 1 image. But there is no traffic when flying in the game.

**The mod MUST start before you start MSFS2020. Don't run it while your MSFS2020 is running.**

Please make sure this setting is ON:

![image](https://user-images.githubusercontent.com/1734077/194753018-69b88947-8f5a-4f23-800a-a7ff8a00fefc.png)

And rolling cache is OFF:

![image](https://user-images.githubusercontent.com/1734077/194753025-2d741eef-430f-400f-86a4-3dbd48ee9b76.png)

Also, check that you are online:

![image](https://user-images.githubusercontent.com/1734077/194753044-0de0a926-1421-4d67-af18-69f16ef2bb76.png)

For Chinese systems, make sure your system's region is set to English or use Beta (UTF-8) support:

<img src="https://user-images.githubusercontent.com/1734077/194753103-9f985513-d948-4b52-9f03-66a27b443c40.png" width="320"/>

# 443 or 42098 port is occupied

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

# Image not load

If the image is not loading, please remove your hosts file and create a new one.

# Keep getting put into offline mode when using this Mod

Please have a look this video and set the value to 0: https://github.com/derekhe/msfs2020-map-enhancement/issues/389#issuecomment-1536191538

# Image quality issue

## Common

When you are facing an image quality issue, please try the following:
* Clear the cache inside the mod.
* Clear and disable the rolling cache inside the game.
* Check the map to see if the map provider has an image quality issue. This mod provides as is an image from map providers.
* If you have <=16GB memory, it may caused by not enough memory.

## All maps

Because the map tiles may have different colors in different layers, MSFS2020 may first load higher layers (which is what you see in the sky).

<img src="https://user-images.githubusercontent.com/1734077/187676084-e43bd58d-01c6-4411-ad11-8131d2c07990.png" height="300"/>

MSFS2020 will continue to load lower layers which are more detailed and need some time to load. So during your flight, you will see some tiles appear differently, especially fly with a high attitude.

<img src="https://user-images.githubusercontent.com/1734077/187676460-9e25a1f0-2263-4b06-8519-256ec60d0031.png" height="300"/>

To fix this, you can set your "terrain details" higher than 200. 400 is best but still can't fix this in some area.

## Google
* You may see google copyright (Google 20xx) on the map when flying in HighLOD mod. I can't remove this and if you don't like it, please disable the HighLOD.

<img src="https://user-images.githubusercontent.com/1734077/187675991-b65215d9-d0cb-4538-b91f-2d60f2e9ec63.png" height="300"/>

* You may see in some city area is brighter and bluer than urban areas somewhere. For example: https://www.google.com/maps/@51.1659465,6.3662235,8042m/data=!3m1!1e3

<img src="https://user-images.githubusercontent.com/1734077/187675284-59709b67-a0d5-4c64-97d1-50a00a035511.png" height="300"/>

This is because google has photogrammetry (3d building) in these areas. I can't fix this.
https://www.google.com/maps/@51.146285,6.363364,322a,35y,360h,70.19t/data=!3m1!1e3

<img src="https://user-images.githubusercontent.com/1734077/187675573-cc4d7ab4-0de5-4610-b9dd-9810a07490d1.png" height="300"/>

## ArcGIS

* Can't provide high lod because the level is limited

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
