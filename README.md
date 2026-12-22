# OpenWrt feed for Quectel's SPRD PCIe Driver

Based on version 1.1.9, patched to compile on Linux 6.6 to 6.18, compatible with OpenWrt 24.10, 25.12 and main branches.

The [upstream project](https://github.com/zekica/openwrt-sprd-pcie) identifies the driver as 1.1.9 in its release notes. The OpenWrt package Makefile still reports 1.1.8. See [file-level licensing and source comparisons](LICENSING.md).

## Usage

Using your own copy of the buildroot or the OpenWrt SDK, add a new line in `feeds.conf.default`:

```
src-git sprdpcie https://github.com/AidenShaw2020/openwrt-sprd-pcie.git^1300c9f6ce30a4a8829ab6803a34b2e8e43ff560
```

This pins the fork revision containing the changes to modem_ctrl.c and sipa_debugfs.c. If you already have a sprdpcie feed, replace its entry in your active feeds configuration. Use a fresh checkout for a reproducible build. The separate Cudy P2 v2 patch already includes its own copy of this driver.

Update packages from feeds:

```
./scripts/feeds update -a
./scripts/feeds install -a
```

Enable it in menuconfig and build the system or build only the module itself:

```
make -j`nproc` package/sprd-pcie/compile
```

