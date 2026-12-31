# Skyworth SK-D840N LEDE 7.3.11 (ZX279133) 光猫精简版 + NPU 硬件加速

使用本地 Ubuntu 虚拟机从最新上游 `coolsnowwolf/lede` master（HEAD `3ce767ba`，2026-12-31 17:36）编译的 Skyworth SK-D840N（ZTE ZX279133，10G PON 光猫，无 WiFi）精简固件。

## 固件信息

| 项 | 值 |
|---|---|
| 目标 | `zte/zx279133` — `skyworth_sk-d840n` |
| 内核 | 7.3.11 |
| 源码 | `coolsnowwolf/lede` master `3ce767ba`（含 93 个 ZTE 7.3 补丁，覆盖 12-22 NPU SQM / FTTR / PON / ZMesh 与 12-26 PLCR token 校准修复） |
| 版本 | `r0-3ce767ba` |
| 包管理 | apk，共 **252** 个包 |
| 固件文件 | `openwrt-zte-zx279133-skyworth_sk-d840n-squashfs-sysupgrade.bin`（18 MB / 18,708,744 字节） |
| SHA256 | `9cf4f90d713c4d7469fec61e22b57e0a9ceecabd1f23c1cd7f5c3ce75341162e` |

## NPU / PON 硬件加速

- NPU microcode `zx279133-npu.bin`（`mcode_intel.bin`，md5 `fdfcf5bb87c98510cc00c3cad60ab24a`）已通过 `CONFIG_EXTRA_FIRMWARE="zte/zx279133/mcode_intel.bin"` 内嵌进内核，无需额外加载固件文件。
- 已编入 NPU / PON 相关包：
  - `kmod-zte-npu` 7.3.11-r1
  - `kmod-zte-npu-pon` 7.3.11-r1
  - `kmod-npu-tun` 7.3.11-r1
  - `kmod-zte-fnoffload` 7.3.11-r1
  - `npu-qos` 4
  - `sqm-npu-policy` 38
  - `zte-pon-tools` 3.0-r31
  - `luci-app-zte-pon` + `luci-i18n-zte-pon-zh-cn`
- 精简版：不含 WiFi、Docker、PassWall 等额外插件，仅保留光猫/PON/NPU 与基础网络功能。

## 文件清单

- `openwrt-zte-zx279133-skyworth_sk-d840n-squashfs-sysupgrade.bin` — sysupgrade 固件
- `openwrt-zte-zx279133-skyworth_sk-d840n-initramfs.itb` — initramfs 镜像
- `openwrt-zte-zx279133-rootfs.cpio.gz` — rootfs
- `sha256sums` — 原构建 sha256
- `openwrt-zte-zx279133-skyworth_sk-d840n.manifest` — 包清单（252 行）
- `config.buildinfo` / `feeds.buildinfo` / `version.buildinfo` / `profiles.json` — 构建信息
- `d840n-lede-latest.config` — 本次编译使用的 `.config`
- `packages/` — 独立 apk 包

## 刷机

```sh
sha256sum openwrt-zte-zx279133-skyworth_sk-d840n-squashfs-sysupgrade.bin
# 上传到设备 /tmp 后
sysupgrade -n /tmp/openwrt-zte-zx279133-skyworth_sk-d840n-squashfs-sysupgrade.bin
```

刷入后建议核对 NPU 初始化与硬件分载：

```sh
dmesg | grep -iE "npu|zx279133|pon"
cat /etc/config/firewall   # 确认 flow_offloading / flow_offloading_hw
```
