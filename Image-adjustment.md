The image adjustment feature is pro feature that can let you adjust the image by tunning each RGB channel. It should work together with custom map provider feature.

Here is one example:

```yaml
- Name: 中国定制
  Description: 中国定制超清地图，包含国内所有高清地图，地图完整性和色彩连贯性远超谷歌和必应地图，直连。注意：不包含中国以外的区域，地图使用请遵循法律法规，仅用于个人娱乐用途，版权归原地图所有者所有。
  UrlPattern: https://tile.charmingglobe.com/tile/world/tms/{z}/{x}/{y}?v=v1&token=Bearer%20a84a40c81f784490a4c5689187054abf
  MapTypeName: TMSTiles
  InvalidContentMd5: CF5182E434498EA1D63EBC171A7643C5
  SupportHDLod: true
  ChannelAdjustParameters:
  - ChannelName: Red
    BrightnessPercentage: -5
    ContrastPercentage: 0
  - ChannelName: Green
    BrightnessPercentage: -11
    ContrastPercentage: 0
  - ChannelName: Blue
    BrightnessPercentage: -8
    ContrastPercentage: 0
  - ChannelName: All
    BrightnessPercentage: -5
    ContrastPercentage: -10
```

In the above example, the `ChannelAdjustParameters` contains 4 adjustments triggered in sequence (order matters):
* Red channel brightness decreased by 5 percent
* Green channel brightness decreased by 11 percent
* Blue channel brightness decreased by 8 percent
* After tunning individual channels, the last one decrease brightness by 5 percent and contrast by 10 percent.

This fixes the issue that China HD map is too green.