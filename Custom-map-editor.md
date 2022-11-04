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