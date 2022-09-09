Note: you must active pro license to use this feature

Configuration file structure:
```yaml
---
- Name: ServiceName
  Description: Your description
  UrlPattern: https://serviceurl/{z}/{y}/{x}
  MapTypeName: XYZTiles
  InvalidContentMd5: F27D9DE7F80C13501F470595E327AA6D
  SupportHDLod: false
- Name: ...
```

### Name
Your map provider's name

### Description
Some description on the first page

### UrlPattern

Your map provider's url, `{x}` `{y}` `{z}` are the placeholders for the tile number, `{quadkey}` is the Bing map's quadkey, `{token}` is the token you input in the mapbox token settings (can be used for other maps too)
### MapTypeName
- QuadKey: bing map use quadkey
- XYZTiles: google maps or similar, Refer to: https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames
- TMSTiles: Ref to: https://wiki.openstreetmap.org/wiki/TMS

### InvalidContentMd5

In the example is ArcGIS's invalid content's MD5, which is [this image](https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/100/200/300). When the mod detects it is an invalid content using this MD5, it will skip loading the satellite image.

### SupportHDLod

If your satellite image has higher levels and can be used to provide HDLod, you can turn it on.

## Image-adjustment feature

https://github.com/derekhe/msfs2020-map-enhancement/wiki/Image-adjustment