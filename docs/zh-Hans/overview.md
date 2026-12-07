# 架构与标准控制面

**语言:** [English](../en/overview.md) · 简体中文 · [繁體中文](../zh-Hant/overview.md)

[返回 README](../../README.zh-Hans.md)

## 一句话结论

RTL9617C 没有外置交换芯片，也不使用 `swconfig`，更不是 DSA。交换功能由 SoC 内的 **NI 引擎**（网络接口/寄存器/DMA）和 **FE 转发引擎**（L2/L3 卸载）实现，每个端口被注册成一张**独立网卡**，L2 用标准 Linux bridge，L3 用 `tc`/`nft` 卸载，硬件私有能力额外通过 `debugfs` 暴露。

## 硬件分层

| 层 | 组件 | 作用 |
|---|---|---|
| 端口 | NI（`realtek,rtl9617c-ni`，`@0x4f4300000`） | 端口 MAC、DMA、队列管理、MIB、SerDes |
| 转发 | FE（L2FE + L3FE） | 二层桥接/三层路由的硬件卸载 |
| 流量 | TE（L2TE + L3TE） | policer、整形、WRED/PIE、DoS、ACL |
| PON | 独立 MAC 块 | GPON/EPON/XG-PON/XGS-PON，与交换互不影响 |

驱动 `ni_main.c` 在 probe 时 `devm_platform_ioremap_resource_byname()` 映射 `ni`、`dma`、`qm-axi`、`reset`、`fe-axi` 五个区域，再用 `devm_regmap_init_mmio()` 包成 regmap，所有读写走 `rtl_ni_read/write/rmw`。**这就是为什么核心寄存器不在 MDIO 上**——不像 MT753x 那样能用 `mdio-netlink` 字节码旁路。

## 端口怎么呈现

`ni_port.c` 对 DTS `ethernet-ports` 下每个 `port` 子节点执行：

```
alloc_etherdev_mq() → dev->name = DTS label → phylink_create() → register_netdev()
```

结果是 `lan1`…`lan4` 各是一张独立 net_device，各自带 phylink、ethtool ops 和 `ndo_setup_tc`。没有 DSA 的 master/conduit 概念，也没有 `switch0` 这种聚合设备。因此：

- 端口查询：`ip link`、`ethtool lan1`
- 链路/自协商：`ethtool -s lan1`
- 端口统计：`ethtool -S lan1` 或 `/proc/net/dev`

## L2 怎么走

`fe_bridge.c` 注册了 switchdev notifier（`register_switchdev_notifier` + `register_switchdev_blocking_notifier`），监听：

- `SWITCHDEV_FDB_ADD_TO_DEVICE` / `SWITCHDEV_FDB_DEL_TO_DEVICE`：FDB 增删
- `SWITCHDEV_PORT_OBJ_ADD` / `SWITCHDEV_PORT_OBJ_DEL`：MDB（组播）对象
- `SWITCHDEV_PORT_ATTR_SET`：端口属性，其中关心 `SWITCHDEV_ATTR_ID_PORT_MROUTER`

也就是说，建 bridge、加端口、VLAN、FDB、STP 这些操作全部用标准工具完成，驱动自动把结果写进 FE 硬件表。

**示例**

建桥并加两个口：

```
ip link add br-lan type bridge
ip link set lan2 master br-lan
ip link set lan3 master br-lan
ip link set br-lan up
```

看 FDB（含硬件卸载项）：

```
bridge fdb show br br-lan
```

DSA 语义的 VLAN：

```
bridge vlan add dev lan2 vid 100
bridge vlan show
```

端口隔离（STP 关闭 + isolated）：

```
ip link set lan2 type bridge_slave isolated on
```

## L3 怎么走

端口 netdev 的 `ndo_setup_tc` 指向 `rtl_ni_setup_tc()`，它分两路：`rtl_fe_setup_tc()`（FE 的 flow block）和 `rtl_ni_qos_setup_tc()`。因此 `tc flower` + `flowtable` 或 `nft` 的 flow offload 都能落到 FE。

**示例**

建 flowtable 并做硬件卸载：

```
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol ip flower \
   dst_ip 192.168.1.10 action mirred egress redirect dev lan3
```

用 nft 开 flow offload（需要内核 `nf_flow_table` 支持）：

```
nft add table inet filter
nft add flowtable inet filter ft { hook ingress priority 0; devices = { lan1, lan2, lan3, lan4 }; }
nft add chain inet filter fwd { type filter hook forward priority 0; }
nft add rule inet filter fwd ip protocol tcp flow add @ft
```

确认卸载：

```
tc -s filter show dev lan1 ingress
```

## 硬件私有能力在哪

标准 bridge/tc 覆盖不到的功能都在 `debugfs`：

- 端口镜像：`mirror`（不能用 `tc mirred`）
- L3 分类器：`cls`
- L2 ACL：`l2_cls`
- 组播 FIB：`mcast` / `mcast_l3`
- 限速：`te_flow policer` / `storm` / `hostpol` / `audit`
- WRED/PIE：`te_flow` / `pie`
- DoS：`dos`
- 隧道：`tunnel`
- IPv6 NAPT：`napt6`

完整命令与示例见 [命令参考](command-reference.md)。

## 和 AN758x 的区别

| 项 | RTL9617C | AN758x（EN7581/AN7583） |
|---|---|---|
| 交换实现 | NI + FE，端口=独立 netdev | 内置 switch，mt7530 DSA 驱动接管 |
| 端口模型 | 无 DSA master | DSA 从属口 + CPU conduit |
| L2 | switchdev → FE | DSA → switchdev |
| 配置工具 | `ip`/`bridge`/`ethtool` | `bridge`/`ip`/`ethtool`（同为 DSA 风格） |
| 私有接口 | FE/TE 的 debugfs | `ppe`、`wedN` 等 debugfs |
| swconfig | 无 | 无（配置里显式关闭） |

## 寄存器访问

| 方式 | 适用 | 说明 |
|---|---|---|
| 驱动封装 | 全部 | 优先用标准命令和 debugfs，驱动保证锁与顺序 |
| `/dev/mem` + `mmap` | 仅调试 | 需要 root，`CONFIG_IO_STRICT_DEVMEM` 下只能碰已注册的 MMIO；有踩坏 DMA 描述符的风险 |
| `debugfs reg_write` | PON 块 | 需 `debug_poke=1`，无锁、无过滤，实验专用 |

**不要**指望 `mdio-netlink`：核心寄存器是 MMIO，不在 MDIO 总线上，读不到。
