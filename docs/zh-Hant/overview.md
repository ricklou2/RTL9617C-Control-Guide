# 架構與標準控制面

**語言:** [English](../en/overview.md) · [簡體中文](../zh-Hans/overview.md) · 繁體中文

[返回 README](../../README.zh-Hant.md)

## 一句話結論

RTL9617C 沒有外接交換晶片，也不使用 `swconfig`，更不是 DSA。交換功能由 SoC 內的 **NI 引擎**（網路介面/暫存器/DMA）和 **FE 轉發引擎**（L2/L3 解除安裝）實現，每個埠被註冊成一張**獨立網絡卡**，L2 用標準 Linux bridge，L3 用 `tc`/`nft` 解除安裝，硬體私有能力額外透過 `debugfs` 暴露。

## 硬體分層

| 層 | 元件 | 作用 |
|---|---|---|
| 埠 | NI（`realtek,rtl9617c-ni`，`@0x4f4300000`） | 埠 MAC、DMA、佇列管理、MIB、SerDes |
| 轉發 | FE（L2FE + L3FE） | 二層橋接/三層路由的硬體解除安裝 |
| 流量 | TE（L2TE + L3TE） | policer、整形、WRED/PIE、DoS、ACL |
| PON | 獨立 MAC 塊 | GPON/EPON/XG-PON/XGS-PON，與交換互不影響 |

驅動 `ni_main.c` 在 probe 時 `devm_platform_ioremap_resource_byname()` 對映 `ni`、`dma`、`qm-axi`、`reset`、`fe-axi` 五個區域，再用 `devm_regmap_init_mmio()` 包成 regmap，所有讀寫走 `rtl_ni_read/write/rmw`。**這就是為什麼核心暫存器不在 MDIO 上**——不像 MT753x 那樣能用 `mdio-netlink` 位元組碼旁路。

## 埠怎麼呈現

`ni_port.c` 對 DTS `ethernet-ports` 下每個 `port` 子節點執行：

```
alloc_etherdev_mq() → dev->name = DTS label → phylink_create() → register_netdev()
```

結果是 `lan1`…`lan4` 各是一張獨立 net_device，各自帶 phylink、ethtool ops 和 `ndo_setup_tc`。沒有 DSA 的 master/conduit 概念，也沒有 `switch0` 這種聚合裝置。因此：

- 埠查詢：`ip link`、`ethtool lan1`
- 鏈路/自協商：`ethtool -s lan1`
- 埠統計：`ethtool -S lan1` 或 `/proc/net/dev`

## L2 怎麼走

`fe_bridge.c` 註冊了 switchdev notifier（`register_switchdev_notifier` + `register_switchdev_blocking_notifier`），監聽：

- `SWITCHDEV_FDB_ADD_TO_DEVICE` / `SWITCHDEV_FDB_DEL_TO_DEVICE`：FDB 增刪
- `SWITCHDEV_PORT_OBJ_ADD` / `SWITCHDEV_PORT_OBJ_DEL`：MDB（組播）物件
- `SWITCHDEV_PORT_ATTR_SET`：埠屬性，其中關心 `SWITCHDEV_ATTR_ID_PORT_MROUTER`

也就是說，建 bridge、加埠、VLAN、FDB、STP 這些操作全部用標準工具完成，驅動自動把結果寫進 FE 硬體表。

**示例**

建橋並加兩個口：

```
ip link add br-lan type bridge
ip link set lan2 master br-lan
ip link set lan3 master br-lan
ip link set br-lan up
```

看 FDB（含硬體解除安裝項）：

```
bridge fdb show br br-lan
```

DSA 語義的 VLAN：

```
bridge vlan add dev lan2 vid 100
bridge vlan show
```

埠隔離（STP 關閉 + isolated）：

```
ip link set lan2 type bridge_slave isolated on
```

## L3 怎麼走

埠 netdev 的 `ndo_setup_tc` 指向 `rtl_ni_setup_tc()`，它分兩路：`rtl_fe_setup_tc()`（FE 的 flow block）和 `rtl_ni_qos_setup_tc()`。因此 `tc flower` + `flowtable` 或 `nft` 的 flow offload 都能落到 FE。

**示例**

建 flowtable 並做硬體解除安裝：

```
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol ip flower \
   dst_ip 192.168.1.10 action mirred egress redirect dev lan3
```

用 nft 開 flow offload（需要核心 `nf_flow_table` 支援）：

```
nft add table inet filter
nft add flowtable inet filter ft { hook ingress priority 0; devices = { lan1, lan2, lan3, lan4 }; }
nft add chain inet filter fwd { type filter hook forward priority 0; }
nft add rule inet filter fwd ip protocol tcp flow add @ft
```

確認解除安裝：

```
tc -s filter show dev lan1 ingress
```

## 硬體私有能力在哪

標準 bridge/tc 覆蓋不到的功能都在 `debugfs`：

- 埠映象：`mirror`（不能用 `tc mirred`）
- L3 分類器：`cls`
- L2 ACL：`l2_cls`
- 組播 FIB：`mcast` / `mcast_l3`
- 限速：`te_flow policer` / `storm` / `hostpol` / `audit`
- WRED/PIE：`te_flow` / `pie`
- DoS：`dos`
- 隧道：`tunnel`
- IPv6 NAPT：`napt6`

完整命令與示例見 [命令參考](command-reference.md)。

## 和 AN758x 的區別

| 項 | RTL9617C | AN758x（EN7581/AN7583） |
|---|---|---|
| 交換實現 | NI + FE，埠=獨立 netdev | 內建 switch，mt7530 DSA 驅動接管 |
| 埠模型 | 無 DSA master | DSA 從屬口 + CPU conduit |
| L2 | switchdev → FE | DSA → switchdev |
| 配置工具 | `ip`/`bridge`/`ethtool` | `bridge`/`ip`/`ethtool`（同為 DSA 風格） |
| 私有介面 | FE/TE 的 debugfs | `ppe`、`wedN` 等 debugfs |
| swconfig | 無 | 無（配置裡顯式關閉） |

## 暫存器訪問

| 方式 | 適用 | 說明 |
|---|---|---|
| 驅動封裝 | 全部 | 優先用標準命令和 debugfs，驅動保證鎖與順序 |
| `/dev/mem` + `mmap` | 僅除錯 | 需要 root，`CONFIG_IO_STRICT_DEVMEM` 下只能碰已註冊的 MMIO；有踩壞 DMA 描述符的風險 |
| `debugfs reg_write` | PON 塊 | 需 `debug_poke=1`，無鎖、無過濾，實驗專用 |

**不要**指望 `mdio-netlink`：核心暫存器是 MMIO，不在 MDIO 匯流排上，讀不到。
