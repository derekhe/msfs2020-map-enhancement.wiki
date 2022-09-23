
# Warning

This mod just provides a way for you to inject any map into the map. Please first get permission for the map provider and then uses the maps.

# For version >= 6.1.7

You don't need the following steps now, just enable pro version and it will show up in the start page.

# For version <6.1.7

# Prerequisite
* Use the latest version
* Pro license enabled
  * Please follow the guide to enable pro license: https://github.com/derekhe/msfs2020-map-enhancement/wiki/License

# Find out satellite image URL

* Open Chrome
* Open Duckduckgo which provides a map from apple: https://duckduckgo.com/?q=map&va=b&t=hc&ia=web&iaxm=maps
* Open developer mode in Chrome by pressing F12 and switch to network view

![image](https://user-images.githubusercontent.com/1734077/190183285-586593d1-e7c6-4148-891f-17951651d6e0.png)

* Switch the map to "Satellite"

![image](https://user-images.githubusercontent.com/1734077/189466342-62bad1d9-2935-4e12-9bee-c6f8289f79bc.png)
* You will see images are loading 
![image](https://user-images.githubusercontent.com/1734077/189466419-5b2247ec-69c1-4456-a199-d09dc9cb4dfa.png)
* Find out the images' URL like this:
`https://duckduckgo.com/mapkit/?https://sat-cdn1.apple-mapkit.com/tile?style=7&size=1&scale=1&z=8&x=41&y=97&v=9322&accessKey=1662780854_4048412275974954239_%2F_aP6gtRyO9ISxFNhjobuvNazc8MpBzgO9hDBT4x%2B1AuU%3D`
* Fix the URL and remove the head: `https://sat-cdn1.apple-mapkit.com/tile?style=7&size=1&scale=1&z=8&x=41&y=97&v=9322&accessKey=1662780854_4048412275974954239_%2F_aP6gtRyO9ISxFNhjobuvNazc8MpBzgO9hDBT4x%2B1AuU%3D`
* Notice the url include z,x,y which changes when you drag the map, these are the tile x,y,z

# Build a custom map provider

Add an new entry in the custom map provider editor:

```
- Name: Apple Map
  Description: Apple maps
  UrlPattern: https://sat-cdn3.apple-mapkit.com/tile?style=7&size=1&scale=1&z={z}&x={x}&y={y}&v=9322&accessKey=1662740813_6355843433841784174_%2F_dZniK%2FfUqYig9UKua2NX5PDXvCELOL97E%2BAaRtcVumM%3D
  MapTypeName: XYZTiles
  SupportHDLod: true
```

![image](https://user-images.githubusercontent.com/1734077/189466756-c31e036a-4f23-4c7d-892b-e0e990a65ae6.png)

Press the "Save" button in order to work

# Start flying

Switch to start page, you will see Apple Map is there:

![image](https://user-images.githubusercontent.com/1734077/189466793-d406366e-72ce-46db-ac2a-175c99abf4f5.png)

![image](https://user-images.githubusercontent.com/1734077/189466862-839c9b6c-96e3-45bb-a4db-372cbf5ebabf.png)

Press "Start" to start the mod

![image](https://user-images.githubusercontent.com/1734077/189466895-8324e256-9f7b-4471-8e29-49669ae928a0.png)

# Note

The accesskey is changing, so if the map can't work, you need to refresh it.