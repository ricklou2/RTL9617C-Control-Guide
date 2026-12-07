# RTL9617C-Control-Guide

[English](README.md) · **简体中文** · [繁體中文](README.zh-Hant.md)

Realtek RTL9617C（Taurus）PON/路由 SoC 的交换控制面指南。所有内容来自对开源驱动的静态分析，逐个节点核对源码里的读写实现，每条命令都配可直接粘贴的示例。

## 为什么要这份指南

RTL9617C 常被当成「又一个 OpenWrt 设备」，但它的交换控制方式和常见的三种模型都不一样：

- 不是 `swconfig`：没有 `switch0`，`swconfig dev` 找不到设备；
- 不是 DSA：没有 master/conduit，`lan1` 本身就是一张网卡；
- 不是「外置交换芯片 + 主控」：交换逻辑在 SoC 内部的 NI/FE 引擎里。

于是网上大量教程给出的 `swconfig`、`robocfg`、`switch` 命令在这台机器上全部无效，而真正能用的接口散落在驱动的 `debugfs` 里，且没有任何文档。这份指南把那些接口逐条整理出来。

## 控制面一览

| 层面 | 用什么控制 | 内核入口 |
|---|---|---|
| 端口 / 链路 / PHY | `ip`、`ethtool`、phylink | `ni_port.c` |
| L2（VLAN/FDB/MDB/STP） | 标准 Linux bridge | `fe_bridge.c` 注册 switchdev notifier，监听 `FDB_ADD/DEL`、`PORT_OBJ_ADD/DEL`(MDB)、`PORT_ATTR_SET`，卸载到 FE |
| L3（路由 / NAT fast path） | `tc flower` + `flowtable` / `nft` | `ndo_setup_tc` → `fe_cls.c`，flowtable 卸载到 FE |
| 端口镜像 | 私有 debugfs `mirror`（0600 可写） | `fe_main.c` |
| 硬件诊断 / 安全 / QoS | 私有 debugfs | FE / TE 目录 |

一句话：**L2/L3 走标准工具，硬件私有能力走 debugfs，两者不要混用。**

## 节点总览

三组 debugfs 目录，共 35 个节点；另有 1 个无线节点在 mac80211 下，合计 36 个：

| 目录 | 节点数 | 内容 |
|---|---|---|
| `/sys/kernel/debug/4f4300000.ethernet/` | 9 | FE：state、flows、resources、mirror、cls、mcast、mcast_l3、napt6、tunnel |
| `/sys/kernel/debug/rtl9617c_te/` | 10 | TE/NI：te_flow、dos、hostpol、audit、pie、storm、specpkt、l2_cls、pfc、shaper |
| `/sys/kernel/debug/rtl9617c-pon/` | 16 | PON：state、pdc、puc、mpcp、ploam、itu_paths、xgpon、oam、omci、optical、serdes、irq、events、events_clear、regs、reg_write（其中 events_clear 与 reg_write 为 0200 写） |
| `/sys/kernel/debug/ieee80211/phyX/` | 1 | 无线：pe_status（0444 只读） |

> 目录名 `4f4300000.ethernet` 来自 DTS 节点 `ethernet@4f4300000`，即 `dev_name(fe->dev)`。换板子或改 DTS 后名字可能不同，以实机 `ls /sys/kernel/debug` 为准。

## 文档索引

1. **[架构与标准控制面](docs/zh-Hans/overview.md)**
   <br>NI/FE/TE 分层、端口为什么是独立网卡、L2/L3 怎么卸载、和 AN758x 的区别、寄存器访问的三种方式

2. **[命令参考（详解）](docs/zh-Hans/command-reference.md)**
   <br>35 个 debugfs 节点（外加无线 pe_status）的权限、底层硬件表与规模、每条子命令的作用、每个选项的取值范围和含义、示例、常见坑

## 快速上手

确认设备和节点存在：

```
uname -r
ls /sys/kernel/debug/
ls /sys/kernel/debug/4f4300000.ethernet/
ls /sys/kernel/debug/rtl9617c_te/
ls /sys/kernel/debug/rtl9617c-pon/
```

看端口（每个都是独立网卡）：

```
ip -br link
ethtool lan1
```

看引擎状态：

```
cat /sys/kernel/debug/4f4300000.ethernet/state
head -1 /sys/kernel/debug/rtl9617c_te/te_flow
cat /sys/kernel/debug/rtl9617c-pon/state
```

建桥（自动卸载到 FE）：

```
ip link add br-lan type bridge
ip link set lan2 master br-lan
ip link set lan3 master br-lan
ip link set br-lan up
bridge fdb show br br-lan
```

开一个镜像：

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2'     > /sys/kernel/debug/4f4300000.ethernet/mirror
```

## 权限与前提

- 所有 debugfs 节点需要 root；`0400`/`0444` 只读，`0600`/`0644` 读写，`0200` 只写。
- 需要内核挂了 debugfs（OpenWrt 默认 `CONFIG_DEBUG_FS=y`；若精简固件关闭了它，这些节点全部不存在）。
- `mirror` 的 `port`/`mire` 参数落在 16–23 段会被拒绝，这是保留给 CPU 的 ldpid。
- `napt6` 需模块参数 `napt6_enable` 打开，否则只能 `dump`。
- `pfc` 需要 10G 口（port6）存在，否则返回 `-EOPNOTSUPP`。
- PON `reg_write` 需加载时带 `debug_poke=1`，否则 `-EPERM`。

## 范围与说明

- 本项目只覆盖 RTL9617C 的控制面，不含 LuCI、netifd 配置、Wi-Fi 驱动本身的调参。
- 内容通过对 `crysister/rtl9617c-immortalwrt` 与 `Enceka/ponwrt` 源码的静态分析整理，**未在真实设备上逐条执行**。不同板型、不同内核小版本的节点和参数可能有差异，以本机源码/帮助为准。
- 寄存器与交换表写入可能中断网络或使设备失联，请把破坏性操作限制在实验设备上。
- AN758x（EN7581/AN7583）是另一套架构（mt7530 DSA），对照说明见 overview 的最后一节，不要照搬本文命令。

## 许可

文档采用 GPL-2.0-or-later。引用的驱动源码版权归 Realtek 及各提交者所有。

## 致谢

- `crysister/rtl9617c-immortalwrt`：RTL9617C 开源移植与 NI/FE/PON 驱动
- `Enceka/ponwrt`：Airoha AN758x 移植，作为架构对照

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
