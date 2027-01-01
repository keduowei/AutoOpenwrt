# 友华 PT1570-H10-CT（电信版）固件 — LuCI + CPU 调频 + 双频 WiFi + PE/WFO（含 1.4GHz 超频版）

使用本地 Ubuntu 虚拟机在 `~/pt1570ct/openwrt`（Realtek RTL9617C / Taurus 平台，Linux 6.18.64）编译的友华 PT1570-H10-CT 电信版（2.5G）固件，提供 **1.2GHz 标准版** 与 **1.4GHz 超频版** 两个镜像。

本次更新补齐 Web 管理后台：加入 `luci` + `uhttpd` + 中文语言包、`cpufreq` + `luci-app-cpufreq`（CPU 性能调节）、默认 WiFi 检测脚本，开机即可从 `192.168.1.1` 进入 LuCI。

## 固件信息

| 项 | 值 |
|---|---|
| 目标 | `rtl9617c/generic` — `youhua_pt1570_h10_ct_2p5g` |
| SoC | Realtek RTL9617C（Taurus），四核 Cortex-A55 |
| 内核 | 6.18.64 |
| 包管理 | apk，共 **158** 个包 |
| 文件大小 | 13,631,772 字节（两版相同） |

### 1.2GHz 标准版

- 文件：`pt1570-h10-ct-1200m-sysupgrade.itb`
- SHA256：`066235808ab4026dad9e36108d5a68be9ef105daa0f488d01d1d3df02aa215f5`

### 1.4GHz 超频版

- 文件：`pt1570-h10-ct-1400m-sysupgrade.itb`
- SHA256：`e70e452dcdf8ec8c2c32de332b327cd1fbdc039912a90755800b564d96cfdfdc`
- 改动：
  1. DTS OPP 表新增 `opp-1400000000`（已核验 ITB 内 DTB 含该节点）
  2. `clk-taurus.c` 的 `taurus_cpu_rate_table` 新增 `{ .pll = 56, .div = 1 }`（PLL 参数表已有 56× / prediv 3 / divn 168，25MHz → 1400MHz）
  3. `93-rtl9617c-cpu-default` 默认 CPU 频率由 1000MHz 改为 1400MHz（否则仍锁 1.0GHz）

> 超频提示：CPU 核心电压固定 0.92V、无动态调压，温控 105°C hot / 120°C critical。1.4GHz 为 +16.7% 超频，需真机长时间高负载验证稳定性，不稳请刷回标准版。

## LuCI / CPU 性能调节 / WiFi

- **Web 后台**：`luci`、`luci-base`、`luci-theme-bootstrap`、`luci-mod-admin-full`、`luci-mod-network`、`luci-mod-status`、`luci-mod-system`、`luci-app-firewall`、`luci-app-package-manager`、`uhttpd`、`uhttpd-mod-ubus`、`rpcd-mod-luci`，含 `luci-i18n-base-zh-cn` 等中文语言包。
- **CPU 频率与动态调频**：内核 `CONFIG_CPU_FREQ=y`，可用 governor 包含 `userspace`、`schedutil`、`performance`、`ondemand`、`conservative`、`powersave`；OPP 档位 400 / 500 / 600 / 700 / 800 / 1000 / 1050 / 1100 / 1150 / 1200 MHz（超频版另有 1400 MHz）。LuCI 入口：**系统 → CPU Freq**（`luci-app-cpufreq` + `cpufreq`），可切换调频策略与 min/max 频率。默认由 `93-rtl9617c-cpu-default` 锁在 `userspace` 固定 1000MHz / 1400MHz 保证稳定，按需在页面里改成 `schedutil` 或 `performance` 即可。
- **双频 WiFi**：设备树含 `wifi5g`（PCIe0，RTL8852CE）与 `wifi2g`（PCIe1，RTL8192XBE），`realtek,wifi-wfo-radios = <2>`；固件含 `kmod-rtw89-8852ce`、`kmod-rtw89-8192xbe`、`wpad-mbedtls`、`wireless-regdb`、`luci-mod-network` 无线页面，并新增 `/etc/uci-defaults/99-pt1570-wifi-detect` 自动生成 `/etc/config/wireless`，开机后可在 **网络 → 无线** 配置 SSID/密码。

## NPU / PE 硬件转发与 WiFi 卸载

两版 manifest 完全一致，关键包：

- **PE 硬件转发引擎**：`kmod-rtl9617c-pe`、`rtl9617c-pe-offload`、`kmod-nft-offload`、`kmod-nf-flow`
- **WFO WiFi 硬件卸载**：`kmod-rtl9617c-wfo` 6.18.64.1.0.0-r11（ABI `0x00010001`，与内核匹配）、`rtl9617c-wfo-firmware` 1.0.0-r11（Taroko MIPS32 PE0/PE1 固件 `pe-radio-{rx,tx}.bin`，源码编译）
- **无线驱动**：`kmod-rtw89` 6.18.64.7.2-r21、`kmod-rtw89-8852ce`、`kmod-rtw89-8192xbe`
- **光猫基础**：`rtl9617c-pon-control`、`omcproxy`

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

刷入后核对加速、CPU 频率与无线：

```sh
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_available_frequencies
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_cur_freq
lsmod | grep -iE "rtl9617c_(pe|wfo)|rtw89"
dmesg | grep -iE "wfo|pe-offload|rtl9617c|rtw89"
wifi status
```
