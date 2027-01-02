# CLX S20P LEDE 6.18.67 + WED + PPE/HWNAT + HQoS/PPPQ + 硬件加速界面（卡片式新版）

本版替换原 `s20p-lede-wed-hqos-ui-20270102` 的固件与清单。内核与插件配置保持不变，重点把「网络 → 硬件加速」重做成卡片式硬件卸载与芯片加速看板，并补齐逐队列编辑下发能力（包版本 `luci-app-s20p-hwaccel 1.0-r3`）。

![MT7986 硬件加速与芯片卸载面板](https://github.com/keduowei/AutoOpenwrt/releases/download/s20p-lede-wed-hqos-ui-20270102/hwaccel-wed-qos-ui.png)

## 固件信息

| 项 | 值 |
|---|---|
| 目标 | `mediatek/filogic` — `clx_s20p`（MT7986A / NETSYS v2） |
| 内核 | 6.18.67（`999-mtk-hqos-6.18.patch` + `999z-mtk-hqos-qos-read.patch`） |
| 固件文件 | `openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin`（47,902,966 字节） |
| SHA256 | `9eb9fc80a054497e585f83160ea432a490683f5d665f3a0ec8fa52b272f63054` |
| 包清单 | 394 包（`luci-app-s20p-hwaccel 1.0-r3`），PassWall(Xray) / WED / PPE / HQoS 全部保留 |

## 新版「网络 → 硬件加速」界面

- **顶部操作栏**：实时刷新时间、暂停/恢复 5 秒自动刷新、立即应用规则
- **8 张实时状态卡**：DMA LSO、page_pool 零拷贝、多核收包调优、PPE 活跃流数、WED TX/RX MIB、HQoS 模式、IPv6 硬件卸载、组播 m2u
- **芯片卸载架构图**：LAN 端口 → PPE 转发引擎 / QDMA HQoS / WED 无线卸载 → WAN 端口，附逐项状态明细表
- **队列设置**：HQoS 模式 `0/1/2`、软件/硬件/IPv6 流量卸载与 WED 开关、16 条 `qdma_txq` 逐行「编辑」下发、`qdma_sch0` WRR 启停

开关与 HQoS 模式保存在 `/etc/config/hwaccel`，由 `/etc/init.d/s20p-hwaccel`（START=99）每次开机应用；逐队列 WRR/限速参数直接写 debugfs，立即生效，重启后需重新下发。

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
- `hwaccel-wed-qos-ui.png` — 新版硬件加速面板真机截图
- `999-mtk-hqos-6.18.patch` — 6.18.67 内核 HQoS/PPPQ/DSCP 完整移植补丁
- `999z-mtk-hqos-qos-read.patch` — `qos_toggle` 读取（seq_printf）与权限（0644）修复

## 刷机

```sh
sha256sum openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
# 建议保留配置升级（/etc/sysupgrade.conf 已含 /etc/config）
sysupgrade -c /tmp/openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
```

刷完进后台：**网络 → 硬件加速**，可直接看到 PPE / WED / HQoS 的运行状态、逐队列编辑并开关。
