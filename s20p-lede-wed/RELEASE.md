# CLX S20P LEDE 6.18.67 (mt76) + WED 无线卸载 + 硬件加速

按当前路由器（CLX S20P / MT7986A / LEDE R26.12.16 / apk / 395 包）的插件清单，用原 `leanS20` 源码重编的固件。

## 固件信息

| 项 | 值 |
|---|---|
| 目标 | `mediatek/filogic` — `clx_s20p`（S20P，MT7986A） |
| 内核 | 6.18.67 |
| 源码 | `~/leanS20`（含 S20P 机型补丁，按需未更新上游 12 月新提交） |
| 包管理 | apk，共 **393** 个包（原机 395，少了 2 个 shadowsocksr-libev 包，见下） |
| 版本 | `r261230`（无 .git，写在 `version` 文件） |
| 固件文件 | `openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin`（46 MB / 47,892,726 字节） |
| SHA256 | `f2ad28165669af9ecc4562ff471d01b7cae538e9ca993bb8e9ee77f60bad5640` |

## 主要特性

- **WiFi 无线卸载（WED）默认开启**：镜像内 `/etc/modules.conf` 已写 `options mt7915e wed_enable=1`（不改 `modules.d` 里的纯模块名）；mt76 为 `2026-09-01-be5ce791`，mt7915e 带 `wed_enable` 参数与 `mt76_wed_*` 符号，已在同源路由上实测 `attaching wed device 0 version 2`、`WED_TX_MIB/WED_WDMA_RX_MIB` 持续增长、ppe1 出现 WiFi 客户端 BND 表项。
- **硬件加速默认开启**：`/etc/uci-defaults/99-s20p-hwaccel` 首次启动写入 `firewall.@defaults[0].flow_offloading=1`、`flow_offloading_hw=1`、`flow_offloading_hw_ipv6=1`（镜像内 `/etc/config/firewall` 已带 `flow_offloading`/`flow_offloading_hw`）。
- **PassWall**：`luci-app-passwall=y`，`INCLUDE_Xray=y`，**不含 sing-box**（`INCLUDE_SingBox is not set`）。
- **ShadowsocksR 已去掉**：`shadowsocksr-libev-ssr-local` / `-redir` 未编入（feed 自带 `src/` 残缺、补丁对不上上游，按需只要 xray 即可）；SS 客户端保留 `shadowsocks-rust-sslocal`。
- **与路由器原插件清单的差异补齐**：`igmpproxy`、`luci-app-filemanager`(+zh-cn)、`kmod-hwmon-pwmfan`（给 `target/linux/mediatek/Makefile` 的 `FEATURES` 加 `pwm` 后 `CONFIG_PWM_SUPPORT=y` 才可见）。

## 实测截图：硬件加速与卸载（MT7986 / PPE + WED）

路由器实机「硬件加速与卸载」完整看板：**PPE 已启用 · 无线 WED 已启用**，MT7986C（Filogic 830）4×A53，LAN 端 br-lan 2.5G、WAN 端 2500Mb/s `pppoe-wan`（VLAN 3525）。FE 转发引擎 8/32768 流、绑定 5 口、IPv4 4 / IPv6 4、表项 58；上行 50 条卸载连接 / 20 条 `HW_OFFLOAD`、conntrack 总计 1223；无线 WED 下 PE0 无线上传（TX MIB 2,327,664）与 PE1 无线下发（RX MIB 1,875,701）均在运行，证明 PPE/HWNAT 与 WiFi 硬件卸载同时生效。

![MT7986 硬件加速与卸载看板](https://raw.githubusercontent.com/keduowei/AutoOpenwrt/s20p-lede-wed/s20p-lede-wed/hwaccel-wed-dashboard.png)

另附「MEDIATEK MT7986 · PPE COPROCESSOR」看板：PPE 引擎时钟 760.0 MHz，硬件加速就绪，角色模式为「通用数据面卸载（共享）+ 硬件 Wi-Fi 卸载（WED）」。

![MT7986 PPE 协处理器看板](https://raw.githubusercontent.com/keduowei/AutoOpenwrt/s20p-lede-wed/s20p-lede-wed/ppe-wed-dashboard.jpg)

## 构建期对源码的 2 处最小改动（均为 `.git` 缺失引起）

1. `rules.mk`：`AUTORELEASE` 的 fallback 由 `%s.%05d`（`261215.42580`）改为 `%s%05d`（纯数字），否则 apk 拒绝带小数点的版本号。
2. 新增 `version` 文件（内容 `r261230`），供 `scripts/getver.sh` 读取，否则 `REVISION=unknown` 也会被 apk 拒绝。

## 文件清单

- `openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin` — sysupgrade 固件
- `sha256sums` — 原构建 sha256
- `openwrt-mediatek-filogic-clx_s20p.manifest` — 包清单（393 行）
- `config.buildinfo` / `feeds.buildinfo` / `version.buildinfo` — 构建信息
- `s20p-wed.config` — 本次编译使用的 `.config`
- `hwaccel-wed-dashboard.png` — 实机「硬件加速与卸载」完整看板截图（PPE + WED，1808×1127）
- `ppe-wed-dashboard.jpg` — 实机 PPE 协处理器 / WED 看板截图

## 刷机

```sh
# 校验
sha256sum openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
# 上传到路由器 /tmp 后
sysupgrade -n /tmp/openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
```

保留配置升级也可以，但 `flow_offloading*` 与 `wed_enable` 的默认项只在全新配置/首次启动的 uci-defaults 时自动写入，保留旧配置时请在「网络 → 防火墙 → 软件流量分载」手动确认三项已勾选。
