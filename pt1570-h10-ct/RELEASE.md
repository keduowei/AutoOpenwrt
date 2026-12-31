# 友华 PT1570-H10-CT（电信版）精简固件 — PE 硬件转发 + WFO WiFi 卸载（含 1.4GHz 超频版）

使用本地 Ubuntu 虚拟机在 `~/pt1570ct/openwrt`（Realtek RTL9617C / Taurus 平台，Linux 6.18.64）编译的友华 PT1570-H10-CT 电信版（2.5G）固件，提供 **1.2GHz 标准版** 与 **1.4GHz 超频版** 两个镜像。

无任何额外 LuCI 插件，仅保留光猫/NPU/PE 硬件转发、WFO WiFi 卸载与基础网络功能。

## 固件信息

| 项 | 值 |
|---|---|
| 目标 | `rtl9617c/generic` — `youhua_pt1570_h10_ct_2p5g` |
| SoC | Realtek RTL9617C（Taurus），四核 Cortex-A55 |
| 内核 | 6.18.64 |
| 包管理 | apk，共 **126** 个包 |
| 文件大小 | 13,107,484 字节（两版相同） |

### 1.2GHz 标准版

- 文件：`pt1570-h10-ct-1200m-sysupgrade.itb`
- SHA256：`46dace05788a9c4f94efbcc77f68eb555514e9dab80f87926e8102a6347f4de5`

### 1.4GHz 超频版

- 文件：`pt1570-h10-ct-1400m-sysupgrade.itb`
- SHA256：`77ff0e5b8b9fd9e92ac16c9c7c4d59e8333144c5e42350fa0c1ce9154c108378`
- 改动：
  1. DTS OPP 表新增 `opp-1400000000`（已核验 ITB 内 DTB 含该节点）
  2. `clk-taurus.c` 的 `taurus_cpu_rate_table` 新增 `{ .pll = 56, .div = 1 }`（PLL 参数表已有 56× / prediv 3 / divn 168，25MHz → 1400MHz）
  3. `93-rtl9617c-cpu-default` 默认 CPU 频率由 1000MHz 改为 1400MHz（否则仍锁 1.0GHz）

> 超频提示：CPU 核心电压固定 0.92V、无动态调压，温控 105°C hot / 120°C critical。1.4GHz 为 +16.7% 超频，需真机长时间高负载验证稳定性，不稳请刷回标准版。

## NPU / PE 硬件转发与 WiFi 卸载

两版 manifest 完全一致，关键包：

- **PE 硬件转发引擎**：`kmod-rtl9617c-pe` 6.18.64.3.2.0-r5、`rtl9617c-pe-offload` 3.2.0-r5、`kmod-nft-offload`、`kmod-nf-flow`
- **WFO WiFi 硬件卸载**：`kmod-rtl9617c-wfo` 6.18.64.1.0.0-r11（ABI `0x00010001`，与内核匹配）、`rtl9617c-wfo-firmware` 1.0.0-r11（Taroko MIPS32 PE0/PE1 固件 `pe-radio-{rx,tx}.bin`，源码编译）
- **无线驱动**：`kmod-rtw89` 6.18.64.7.2-r21、`kmod-rtw89-8852ce`、`kmod-rtw89-8192xbe`
- **光猫基础**：`rtl9617c-pon-control` 0.11.0-r23、`omcproxy`

## 文件清单

- `pt1570-h10-ct-1200m-sysupgrade.itb` — 1.2GHz 标准版 sysupgrade 固件
- `pt1570-h10-ct-1400m-sysupgrade.itb` — 1.4GHz 超频版 sysupgrade 固件
- `pt1570-h10-ct-1200m.manifest` / `pt1570-h10-ct-1400m.manifest` — 包清单（内容相同）
- `pt1570-h10-ct-1200m.config` — 编译配置
- `sha256sums` — 两版固件 SHA256
- `RELEASE.md` — 本说明

## 刷机

```sh
sha256sum pt1570-h10-ct-1200m-sysupgrade.itb   # 或 1400m 版
# 上传到设备 /tmp 后
sysupgrade -n /tmp/pt1570-h10-ct-1200m-sysupgrade.itb
```

刷入后核对加速与频率：

```sh
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_available_frequencies
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_curfreq
lsmod | grep -iE "rtl9617c_(pe|wfo)|rtw89"
dmesg | grep -iE "wfo|pe-offload|rtl9617c"
```
