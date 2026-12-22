# File-level licensing

Original headers control. See [GPL v2](LICENSES/GPL-2.0) and [the syscall exception](LICENSES/Linux-syscall-note). No extension of the exception to unmarked files.

## Provenance

[SOURCE-HASHES.tsv](SOURCE-HASHES.tsv) records SHA-256 for all 60 files under `kernel/sprd-pcie`, including Makefiles and platform patches. Compare the raw Git blobs, without checkout line-ending conversion. For example, run `git show HEAD:kernel/sprd-pcie/src/sipa/sipa_debugfs.c | sha256sum` in a POSIX shell.

- Initial import as identified by [zekica](https://github.com/zekica/openwrt-sprd-pcie/tree/f0c98b22dede447717128fe53848cc9280d5a8dd).
- [Upstream after Linux 6.18 changes](https://github.com/zekica/openwrt-sprd-pcie/tree/baf67713fa782a3adff2afe7b75493114b8760cc).
- [Fork snapshot](https://github.com/AidenShaw2020/openwrt-sprd-pcie/tree/1300c9f6ce30a4a8829ab6803a34b2e8e43ff560). Of 60 files, 58 match the upstream snapshot exactly. The two changed files are `src/mcd/modem_ctrl.c` and `src/sipa/sipa_debugfs.c` under the package directory.

Nine of the ten C or header files listed below without an explicit GPL marker match the initial import byte for byte. The exception is `sipa_debugfs.c`. Matching files establish a comparison point only. The initial import has no root license file. Preserve existing file notices and verify the rights for unmarked contributions and platform patches before redistributing them.

## Source headers

- kernel/sprd-pcie/src/include/mdm_ctrl.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/include/pcie-rc-sprd.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/include/sipa.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/include/sipc.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/include/sipc_big_to_little.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/include/sprd_mpm.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/include/sprd_pcie_ep_device.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/include/sprd_pcie_resource.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/mcd/modem_ctrl.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/pcie/pcie_client_resource.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/pcie/pcie_host_resource.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/pcie/pcie_sipa_res.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/pcie/pcie_sipa_res.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/pcie/sprd_pcie_ep_device.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/pcie/sprd_pcie_quirks.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/power_manager/power_manager.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/pwake_function/ipq4019/pcie-qcom.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipa/sipa_core.c — GPL-2.0 WITH Linux-syscall-note
- kernel/sprd-pcie/src/sipa/sipa_core.h — GPL-2.0 WITH Linux-syscall-note
- kernel/sprd-pcie/src/sipa/sipa_debugfs.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_dele_cmn.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipa/sipa_dummy.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipa/sipa_eth.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipa/sipa_eth.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_nic.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipa/sipa_phy_v0/sipa_common_fifo_hal.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_phy_v0/sipa_fifo_irq_hal.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_phy_v0/sipa_fifo_phy.h — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipa/sipa_skb_recv.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipa/sipa_skb_send.c — no explicit GPL marker detected, verify provenance
- kernel/sprd-pcie/src/sipc/sblock.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/sblock.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/sbuf.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/sbuf.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/sipc.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/sipc_debugfs.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/sipc_debugfs.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/sipc_priv.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/smem.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/smsg.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/spipe.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/spipe.h — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/spool.c — GPL reference, see header or module declaration
- kernel/sprd-pcie/src/sipc/spool.h — GPL reference, see header or module declaration
