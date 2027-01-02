# CLX S20P LEDE 6.18.67 + WED + PPE/HWNAT + HQoS/PPPQ + 硬件加速界面

在 `s20p-lede-wed-hqos-20270101` 基础上补齐此前缺失的两块：

1. **硬件加速 / HQoS 有 LuCI 界面了**（新增 `luci-app-s20p-hwaccel`，菜单：**网络 → 硬件加速**）
2. **HQoS 开机自动生效**（此前 `qos_toggle` 只由首次开机的 uci-defaults 写一次，`qos_toggle` 是内存变量，重启就会掉回 0，等于没开）

同时修了两个内核侧小问题（`999z-mtk-hqos-qos-read.patch`）：

- `qos_toggle` 的 read 原实现用 `pr_info()` 打到内核日志，`cat` 永远读不到 —— 改成 `seq_printf()`，现在 `cat /sys/kernel/debug/ppe0/qos_toggle` 会返回当前模式 `0/1/2`
- `qos_toggle` debugfs 节点权限从 `0444` 改为 `0644`（原 `S_IRUGO` 无写权限位）

## 固件信息

| 项 | 值 |
|---|---|
| 目标 | `mediatek/filogic` — `clx_s20p`（MT7986A / NETSYS v2） |
| 内核 | 6.18.67（`999-mtk-hqos-6.18.patch` + `999z-mtk-hqos-qos-read.patch`） |
| 固件文件 | `openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin`（47,892,726 字节） |
| SHA256 | `4170c19b74aca20084b930d629d65a4928d5f859e25b0209fd101eee9e93efd6` |
| 包清单 | 394 包（上一版 393 + `luci-app-s20p-hwaccel`），PassWall(Xray) / WED / PPE / HQoS 全部保留 |

## 新增：网络 → 硬件加速（LuCI 面板）

- **运行状态**（每 5 秒刷新）：内核版本、PPE 流表条目数、WED 是否生效、软件/硬件/IPv6 流量卸载状态、`qos_toggle` 当前生效值、开机配置值
- **流量卸载**：软件 / 硬件 PPE(HWNAT) / IPv6 硬件开关
- **WiFi 硬件卸载（WED）**：写 `/etc/modules.conf` 的 `options mt7915e wed_enable=1`，重启生效
- **硬件级 QoS（HQoS / PPPQ）**：`0` 关闭 / `1` HQoS（ct mark 选队列）/ `2` PPPQ 按端口队列 + ct mark

配置保存在 `/etc/config/hwaccel`，点击「保存并应用」后立即生效并落盘；每次开机由 `/etc/init.d/s20p-hwaccel`（START=99）重新应用，重启后不再丢。

## 开机默认值（已写进固件，无需手动配置）

`/etc/config/hwaccel` 默认：

```
flow_offloading=1
flow_offloading_hw=1
flow_offloading_hw_ipv6=1
wed_enable=1
hqos_mode=2
```

对应行为：

- `/etc/modules.conf`：`options mt7915e wed_enable=1`（WED 开机即加载）
- `/etc/init.d/s20p-hwaccel`：每次开机写 `firewall.@defaults[0].flow_offloading* = 1`、确保 WED 配置、写 `qos_toggle=2` 到 `ppe0/ppe1`
- 旧的一次性脚本 `98-s20p-hqos` / `99-s20p-hwaccel` 保留作为兜底

## 手动调参（调试用）

```sh
# 查看 HQoS 当前模式（修复后可直接读取）
cat /sys/kernel/debug/ppe0/qos_toggle   # 0=off 1=HQoS 2=PPPQ
for i in 0 1 2 3; do echo "== sch$i =="; cat /sys/kernel/debug/ppe0/qdma_sch$i; done
for i in 0 1 2 3 9 10; do echo "== txq$i =="; cat /sys/kernel/debug/ppe0/qdma_txq$i; done

# 调度器 0：启用 WRR，上限 2500 Mbps
echo "1 wrr 2500" > /sys/kernel/debug/ppe0/qdma_sch0
# 队列 9：scheduler min_en min_rate max_en max_rate weight resv
echo "0 1 10 1 950 10 0" > /sys/kernel/debug/ppe0/qdma_txq9

# 界面里改模式，或直接改配置
uci set hwaccel.settings.hqos_mode=2 && uci commit hwaccel
/etc/init.d/s20p-hwaccel reload
```

## 文件清单

- `openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin` — sysupgrade 固件
- `openwrt-mediatek-filogic-clx_s20p.manifest` — 包清单（394 行）
- `999-mtk-hqos-6.18.patch` — 6.18.67 内核 HQoS/PPPQ/DSCP 完整移植补丁
- `999z-mtk-hqos-qos-read.patch` — `qos_toggle` 读取（seq_printf）与权限（0644）修复

## 刷机

```sh
sha256sum openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
# 建议保留配置升级（/etc/sysupgrade.conf 已含 /etc/config）
sysupgrade -c /tmp/openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
```

刷完进后台：**网络 → 硬件加速**，可直接看到 PPE / WED / HQoS 的运行状态并开关。
