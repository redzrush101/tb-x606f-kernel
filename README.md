# Lenovo Tab M10 FHD Plus (TB-X606F) kernel

Linux 4.19.127 for the TB-X606F on Android 10, based on TB-X306F sources.
The default target is `achilles6_row_wifi_defconfig`; it builds
`arch/arm64/boot/dts/mediatek/mt6765.dtb` plus the
`arch/arm64/boot/dts/mediatek/achilles6_row_wifi.dtb` board overlay.

## Source layout

- `drivers/misc/mediatek/connectivity/` - WMT/common, WLAN (AXI Gen4m),
  Bluetooth, GPS and FM drivers, built into the kernel. See
  [source provenance](drivers/misc/mediatek/connectivity/SOURCE.md).
- `drivers/misc/mediatek/met_drv/` - MET core/device code and the imported
  `4.14` sources.

The WCN3 release booted on a TB-X606F running S301068 firmware. Wi-Fi and
Bluetooth were exercised on that release. [WCN3 release](https://github.com/redzrush101/tb-x606f-kernel/releases/tag/v4.19.127-x606f-wcn3)

The original upstream kernel README is available in [README](README).
