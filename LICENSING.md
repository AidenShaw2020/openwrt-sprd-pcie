# File-level licensing

Original headers control. See [GPL v2](LICENSES/GPL-2.0) and [the syscall exception](LICENSES/Linux-syscall-note). No extension of the exception to unmarked files.

## Provenance

[SOURCE-HASHES.tsv](SOURCE-HASHES.tsv) records SHA-256 for all 60 files under `kernel/sprd-pcie`, including Makefiles and platform patches. Compare the raw Git blobs, without checkout line-ending conversion. For example, run `git show HEAD:kernel/sprd-pcie/src/sipa/sipa_debugfs.c | sha256sum` in a POSIX shell.

- Initial import as identified by [zekica](https://github.com/zekica/openwrt-sprd-pcie/tree/f0c98b22dede447717128fe53848cc9280d5a8dd).
- [Upstream after Linux 6.18 changes](https://github.com/zekica/openwrt-sprd-pcie/tree/baf67713fa782a3adff2afe7b75493114b8760cc).
- [Fork snapshot](https://github.com/AidenShaw2020/openwrt-sprd-pcie/tree/1300c9f6ce30a4a8829ab6803a34b2e8e43ff560). Of 60 files, 58 match the upstream snapshot exactly. The two changed files are `src/mcd/modem_ctrl.c` and `src/sipa/sipa_debugfs.c` under the package directory.

Nine of the ten C or header files listed below without an explicit GPL marker match the initial import byte for byte. The exception is `sipa_debugfs.c`. Matching files establish a comparison point only. The initial import has no root license file. Preserve existing file notices and verify the rights for unmarked contributions and platform patches before redistributing them.

## ARM64 build check

The package in this fork and both historical Cudy patch trees produced the same set of build inputs on stock Linux 6.12.94 with arm64 defconfig and GCC 12.2.0. The comparison used the [Cudy source checksums](https://github.com/AidenShaw2020/openwrt-cudy-p2-v2-patch/blob/12980d5be29a58bf4bf1382b6f52fa69d66b4e65/records/sprd-pcie.tsv). Each build linked 22 C objects and referenced 16 local headers. The compiler reported an unused `data_buf` in `sipa_debugfs.c`.

Of the ten files below with no explicit GPL marker, nine participated in this configuration. Only `include/mdm_ctrl.h` was absent from the dependency records. Other configurations may use it. The five `license=GPL v2` entries in the linked object's `.modinfo` describe the module. See the [kernel documentation on MODULE_LICENSE](https://docs.kernel.org/process/license-rules.html#module-license) for the distinction between module metadata and file-level terms.

To repeat the check, run the following from the feed root on Linux with a fresh, writable [Linux 6.12.94](https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.12.94.tar.xz) source tree. Use a clean copy of the feed because Kbuild writes intermediate files into the source directory.

```sh
set -e
kernel=/path/to/linux-6.12.94
src="$PWD/kernel/sprd-pcie/src"
export ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-
make -C "$kernel" defconfig
make -C "$kernel" -j6 modules_prepare
make -C "$kernel" -j6 M="$src" sprd_pcie.o
cat "$src/sprd_pcie.mod"
find "$src" -name '.*.o.cmd' -exec grep -h -F "$src/" {} + | grep -E '\.h[[:space:]]' | sort -u
readelf -p .modinfo "$src/sprd_pcie.o"
```

The check covers compilation and relocatable linking only. It does not confirm the OpenWrt-specific kernel configuration, completion of modpost, a loadable module, modem operation, or permission to redistribute all sources.

### Files outside this build

The remaining six C and header files from the package are listed relative to `kernel/sprd-pcie/src`.

- `include/mdm_ctrl.h`
- `mcd/modem_ctrl.c`
- `pcie/pcie_client_resource.c`
- `pcie/pcie_sipa_res.c`
- `pcie/pcie_sipa_res.h`
- `pwake_function/ipq4019/pcie-qcom.c`

## Source headers

- kernel/sprd-pcie/src/include/mdm_ctrl.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/include/pcie-rc-sprd.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/include/sipa.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/include/sipc.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/include/sipc_big_to_little.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/include/sprd_mpm.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/include/sprd_pcie_ep_device.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/include/sprd_pcie_resource.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/mcd/modem_ctrl.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/pcie/pcie_client_resource.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/pcie/pcie_host_resource.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/pcie/pcie_sipa_res.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/pcie/pcie_sipa_res.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/pcie/sprd_pcie_ep_device.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/pcie/sprd_pcie_quirks.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/power_manager/power_manager.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/pwake_function/ipq4019/pcie-qcom.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipa/sipa_core.c — GPL-2.0 WITH Linux-syscall-note
- kernel/sprd-pcie/src/sipa/sipa_core.h — GPL-2.0 WITH Linux-syscall-note
- kernel/sprd-pcie/src/sipa/sipa_debugfs.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_dele_cmn.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipa/sipa_dummy.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipa/sipa_eth.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipa/sipa_eth.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_nic.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipa/sipa_phy_v0/sipa_common_fifo_hal.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_phy_v0/sipa_fifo_irq_hal.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_phy_v0/sipa_fifo_phy.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_skb_recv.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipa/sipa_skb_send.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipc/sblock.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/sblock.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/sbuf.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/sbuf.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/sipc.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/sipc_debugfs.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/sipc_debugfs.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/sipc_priv.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/smem.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/smsg.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/spipe.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/spipe.h — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/spool.c — GNU General Public License version 2 stated in the source header
- kernel/sprd-pcie/src/sipc/spool.h — GNU General Public License version 2 stated in the source header
