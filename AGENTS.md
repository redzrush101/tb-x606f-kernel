# Kernel port instructions

This is the Linux 4.19.127 TB-X306F donor repository. The target is the
TB-X606F on Android 10. The original TB-X606F kernel was Linux 4.9.190+.

Work on `x606f-android10-port`. Preserve `x306f-stock` and
`x306f-s220039-source` as the original source baseline. Use Kbuild with an
out-of-tree build directory.

The default `achilles6_row_wifi_defconfig` builds the TB-X606F target and its
device trees. The connectivity drivers are built in from
`drivers/misc/mediatek/connectivity`, and MET lives in
`drivers/misc/mediatek/met_drv/4.14`. The WCN3 release booted on S301068 firmware.
Do not flash or reboot the attached tablet without the user's authorization.
