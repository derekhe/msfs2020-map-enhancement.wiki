# NOTE
* If are using a cracked version of MSFS, it is not supported! Don't raise any issues here. Only a genuine version is supported.
* Please always use the latest version. Check this page for latest one: https://github.com/derekhe/msfs2020-map-enhancement/releases
* Version < 6 is not supported now

# First thing to do if you have trouble when start the mod

Because this mod will modify the hosts file, most of the issues are caused by the antivirus protection. Please disable the antivirus and check if any host protection feature is disabled. A restart is also necessary for some antivirus programs.

Please check:
 * Upgrade to latest version, newest version can be found in [FlightSim](https://flightsim.to/file/19345/msfs-2020-google-map-replacement)
 * Your user account is a real "Admin" account. Please make sure you have full Admin account.
 * Hosts modification doesn't apply correctly, it may have several reasons, please have a look at following hosts related section.

# The mod damaged my MSFS2020 and MSFS2020 can't load any images

Please delete The following two lines in the C:\Windows\System32\drivers\etc\hosts file:

```
127.0.0.1 kh.ssl.ak.tiles.virtualearth.net
127.0.0.1 khstorelive.azureedge.net
```

# 443 or 42098 port is occupied

## Related issue:

OSError: [WinError 10013] An attempt was made to access a socket in a way forbidden by its access permissions
Please watch the video here to kill any software using 443 or 42098: https://www.youtube.com/watch?v=GMcptMj4jx8

## Hyper-V reserved ports

[Please refer to here](https://stackoverflow.com/questions/58216537/what-is-administered-port-exclusions-in-windows-10)

You can try run this command in PowerShell in administrator mode to exclude these ports

```
netsh int ipv4 add excludedportrange protocol=tcp startport=42000 numberofports=100
```

Or

```
net stop winnat
net start winnat
```

# Image loading issue

The mod starts correctly and it loads 1 image. But there is no traffic when flying in the game.

**The mod MUST start before you start MSFS2020. Don't run it while your MSFS2020 is running.**

**Please make sure this setting is ON:**

![image](https://user-images.githubusercontent.com/1734077/194753018-69b88947-8f5a-4f23-800a-a7ff8a00fefc.png)

And rolling cache is off

![image](https://user-images.githubusercontent.com/1734077/194753025-2d741eef-430f-400f-86a4-3dbd48ee9b76.png)

And check you are online:

![image](https://user-images.githubusercontent.com/1734077/194753044-0de0a926-1421-4d67-af18-69f16ef2bb76.png)

For Chinese system, Also check your system's region is set to English or use Beta (UTF-8) support 

<img src="https://user-images.githubusercontent.com/1734077/194753103-9f985513-d948-4b52-9f03-66a27b443c40.png" width="320"/>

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

<image src="https://user-images.githubusercontent.com/1734077/187676460-9e25a1f0-2263-4b06-8519-256ec60d0031.png" height="300"/>

To fix this, you can set your "terrain details" higher than 200. 400 is best but still can't fix this in some area.

## Google
* You may see google copyright (Google 20xx) on the map when flying in HighLOD mod. I can't remove this and if you don't like it, please disable the HighLOD.

<image src="https://user-images.githubusercontent.com/1734077/187675991-b65215d9-d0cb-4538-b91f-2d60f2e9ec63.png" height="300"/>

* You may see in some city area is brighter and bluer than urban areas somewhere. For example: https://www.google.com/maps/@51.1659465,6.3662235,8042m/data=!3m1!1e3 

<image src="https://user-images.githubusercontent.com/1734077/187675284-59709b67-a0d5-4c64-97d1-50a00a035511.png" height="300"/>

This is because google has photogrammetry (3d building) in these areas. I can't fix this.
https://www.google.com/maps/@51.146285,6.363364,322a,35y,360h,70.19t/data=!3m1!1e3

<image src="https://user-images.githubusercontent.com/1734077/187675573-cc4d7ab4-0de5-4610-b9dd-9810a07490d1.png" height="300"/>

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

# Host related issue

## Host not found

Check if you have `C:\Windows\System32\drivers\etc\hosts` file, if not, create a new empty one using notepad

## Damaged hosts file by other programs

A similar issue is https://github.com/derekhe/msfs2020-google-map/issues/54 Please delete the hosts file in C:\Windows\System32\drivers\etc

# Antivirus

Please disable the antivirus or add an exception rule for the file. Some references:

> https://github.com/derekhe/msfs2020-google-map/issues/66#issuecomment-971497944

> https://github.com/derekhe/msfs2020-google-map/issues/119#issuecomment-980107678

## Read-only permission

Set the hosts file as not read-only, also please refer to here and https://github.com/derekhe/msfs2020-map-enhancement/issues/130#issuecomment-1130916876 and read the answer here:

https://serverfault.com/questions/452268/hosts-file-ignored-how-to-troubleshoot

# Virus report and HTTPS certificate error

Some virus app reports errors and when in the game it promotes for HTTPS certificate error. If so, please add the folder to the whitelist and accept the certificate error. The software is totally open source and you can check every piece of code here.

Because this app needs to modify hosts file, need administrator permission, and needs to install a root certificate, some antivirus may report virus. You can add this app to the whitelist to avoid this. If you are afraid that it contains virus, please upload the app into this website to check: https://virustotal.com If you are still not sure, please stop using this app.