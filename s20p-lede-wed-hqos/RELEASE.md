# CLX S20P LEDE 6.18.67 + WED + PPE/HWNAT + MT7986 硬件级 QoS (HQoS/PPPQ)

在 `s20p-lede-wed-20261230` 的基础上，把 MediaTek 官方 `mtk-openwrt-feeds` 的 **HQoS / PPPQ 硬件 QoS** 移植到 6.18.67 内核并编入固件。插件清单与上一版完全一致（393 包），WED、PPE/HWNAT、PassWall(Xray) 全部保留。

## 固件信息

| 项 | 值 |
|---|---|
| 目标 | `mediatek/filogic` — `clx_s20p`（MT7986A / NETSYS v2） |
| 内核 | 6.18.67（含 `999-mtk-hqos-6.18.patch`） |
| 固件文件 | `openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin`（47,892,726 字节） |
| SHA256 | `6675ed81bf9918c23507a2da4f581f87a8e1c5a038b63b056f836d7617bb5e4d` |
| 包清单 | 393 包，与 `s20p-lede-wed-20261230` 一致 |

## 硬件 QoS 实现

MT7986 的 QDMA 有 4 个调度器、16 个 TX 队列，每队列支持最小保障速率、最大限速、WRR 权重 / SP 严格优先级和保留单元；PPE 的 FOE 表项可写 `QID` / `DSCP`，WED 卸载的 WiFi 流量同样走这条队列通路。

本次从 `mtk-openwrt-feeds` 25.12（6.12）与 24.10（6.6）补丁适配到 6.18.67，包含：

- `qos_toggle` 模式切换（`/sys/kernel/debug/ppe0/qos_toggle`、`ppe1/qos_toggle`）：
  - `0` = 关闭 HQoS/PPPQ
  - `1` = 纯 HQoS（FOE 队列完全由 `ct mark` 低 5 位决定）
  - `2` = **PPPQ + ct mark 覆盖（默认）**：未标记流量按 LAN/WiFi 端口隔离到 q3..q8，`ct mark` 高位 >= 9 的流量按 `ct mark` 低 5 位走指定队列
- `qdma_sch0..3`：4 个 QDMA 调度器的 enable / SP|WRR / 带宽上限
- `qdma_txq0..15`：每个 TX 队列的 scheduler、min/max rate、weight、resv（读取的是 6.18 原生 QDMA 寄存器，未引入 3000 行厂商专有 debugfs，避免破坏现有 PPE/WED 稳定性）
- `nf_conntrack_qos` + DSCP learning（`xt_FLOWOFFLOAD` 与 `nft_flow_offload` 两条路径）
- `mtk_select_queue()` 支持 `skb->mark` 低 5 位选 TX 队列（软件路径同样可用）
- 默认启动脚本 `/etc/uci-defaults/98-s20p-hqos` 写入 `qos_toggle=2`

## 调参示例

```sh
# 查看状态
cat /sys/kernel/debug/ppe0/qos_toggle
for i in 0 1 2 3; do echo "== sch$i =="; cat /sys/kernel/debug/ppe0/qdma_sch$i; done
for i in 0 1 2 3 9 10; do echo "== txq$i =="; cat /sys/kernel/debug/ppe0/qdma_txq$i; done

# 调度器 0：启用 WRR，上限 2500 Mbps
echo "1 wrr 2500" > /sys/kernel/debug/ppe0/qdma_sch0

# 队列 9：归调度器 0，min 10Mbps，max 950Mbps，weight 10，resv 0
# 格式：scheduler min_en min_rate max_en max_rate weight resv
echo "0 1 10 1 950 10 0" > /sys/kernel/debug/ppe0/qdma_txq9

# nftables：把需要优先的游戏/语音连接标记到队列 9（ct mark 高字节 >= 9 触发 HQoS 覆盖）
nft add rule inet firewalld forward meta l4proto udp ct mark set 0x09
```

> 注意：PPPQ 模式下未标记流量仍按端口走独立队列，不会全部挤到 q0；修改队列限速前请先 `cat` 读原值，避免把 WAN 队列设得过低导致掉速。

## 与硬件加速/WED 共存

- `options mt7915e wed_enable=1`（`/etc/modules.conf`）
- `99-s20p-hwaccel`：`flow_offloading=1` / `flow_offloading_hw=1` / `flow_offloading_hw_ipv6=1`
- HQoS 直接作用于 PPE FOE 表项的 QID 与 QDMA 硬件调度器，不需要关闭 HFO，也不经过 CPU 软件 qdisc，因此不像 SQM/CAKE 那样牺牲吞吐。

## 文件清单

- `openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin` — sysupgrade 固件
- `openwrt-mediatek-filogic-clx_s20p.manifest` — 包清单（393 行）
- `999-mtk-hqos-6.18.patch` — 6.18.67 内核 HQoS/PPPQ/DSCP 完整移植补丁（22 个文件，1173 行）

## 刷机

```sh
sha256sum openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
# 上传后保留配置升级（确认 /etc/sysupgrade.conf 已含 /etc/config）
sysupgrade -c /tmp/openwrt-mediatek-filogic-clx_s20p-squashfs-sysupgrade.bin
```
