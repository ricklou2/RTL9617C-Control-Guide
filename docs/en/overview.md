# Architecture and Standard Control Plane

**Language:** English · [简体中文](../zh-Hans/overview.md) · [繁體中文](../zh-Hant/overview.md)

[Back to README](../../README.md)

## The short version

RTL9617C has no external switch chip, does not use `swconfig`, and is not DSA. Switching lives inside the SoC: the **NI engine** (network interface, registers, DMA) plus the **FE forwarding engine** (L2/L3 offload). Each port is registered as an **independent net_device**, L2 goes through the standard Linux bridge, L3 through `tc`/`nft` offload, and the private hardware features are exposed through `debugfs`.

## Hardware layers

| Layer | Component | Role |
|---|---|---|
| Port | NI (`realtek,rtl9617c-ni`, `@0x4f4300000`) | Port MAC, DMA, queue management, MIB, SerDes |
| Forwarding | FE (L2FE + L3FE) | Hardware offload for L2 bridging and L3 routing |
| Traffic | TE (L2TE + L3TE) | Policers, shaping, WRED/PIE, DoS, ACL |
| PON | Separate MAC block | GPON/EPON/XG-PON/XGS-PON, independent of switching |

During probe, `ni_main.c` maps five regions with `devm_platform_ioremap_resource_byname()` (`ni`, `dma`, `qm-axi`, `reset`, `fe-axi`), wraps them in a regmap via `devm_regmap_init_mmio()`, and every access goes through `rtl_ni_read/write/rmw`. **That is why the core registers are not on MDIO** — unlike MT753x, you cannot reach them with `mdio-netlink` bytecode.

## How ports appear

For every `port` child of `ethernet-ports` in the DTS, `ni_port.c` does:

```
alloc_etherdev_mq() → dev->name = DTS label → phylink_create() → register_netdev()
```

So `lan1`…`lan4` are each an independent net_device with its own phylink, ethtool ops and `ndo_setup_tc`. There is no DSA master/conduit and no `switch0` aggregate device. Consequently:

- Port inspection: `ip link`, `ethtool lan1`
- Link / autoneg: `ethtool -s lan1`
- Counters: `ethtool -S lan1` or `/proc/net/dev`

## How L2 works

`fe_bridge.c` registers switchdev notifiers (`register_switchdev_notifier` + `register_switchdev_blocking_notifier`) and listens for:

- `SWITCHDEV_FDB_ADD_TO_DEVICE` / `SWITCHDEV_FDB_DEL_TO_DEVICE`: FDB add/delete
- `SWITCHDEV_PORT_OBJ_ADD` / `SWITCHDEV_PORT_OBJ_DEL`: MDB (multicast) objects
- `SWITCHDEV_PORT_ATTR_SET`: port attributes, specifically `SWITCHDEV_ATTR_ID_PORT_MROUTER`

In other words, creating a bridge, enslaving ports, VLANs, FDB and STP all use standard tooling, and the driver writes the results into FE hardware tables.

**Examples**

Create a bridge and enslave two ports:

```
ip link add br-lan type bridge
ip link set lan2 master br-lan
ip link set lan3 master br-lan
ip link set br-lan up
```

FDB with offloaded entries:

```
bridge fdb show br br-lan
```

DSA-style VLANs:

```
bridge vlan add dev lan2 vid 100
bridge vlan show
```

Port isolation (STP off + isolated):

```
ip link set lan2 type bridge_slave isolated on
```

## How L3 works

The port netdev's `ndo_setup_tc` points at `rtl_ni_setup_tc()`, which splits into `rtl_fe_setup_tc()` (the FE flow block) and `rtl_ni_qos_setup_tc()`. So both `tc flower` + `flowtable` and `nft` flow offload land in FE.

**Examples**

Clsact + flower redirect:

```
tc qdisc add dev lan1 clsact
tc filter add dev lan1 ingress protocol ip flower \
   dst_ip 192.168.1.10 action mirred egress redirect dev lan3
```

nft flow offload (needs `nf_flow_table` in the kernel):

```
nft add table inet filter
nft add flowtable inet filter ft { hook ingress priority 0; devices = { lan1, lan2, lan3, lan4 }; }
nft add chain inet filter fwd { type filter hook forward priority 0; }
nft add rule inet filter fwd ip protocol tcp flow add @ft
```

Confirm the offload:

```
tc -s filter show dev lan1 ingress
```

## Where private features live

Anything standard bridge/tc cannot express is in `debugfs`:

- Port mirroring: `mirror` (`tc mirred` does not work)
- L3 classifier: `cls`
- L2 ACL: `l2_cls`
- Multicast FIB: `mcast` / `mcast_l3`
- Rate limiting: `te_flow policer` / `storm` / `hostpol` / `audit`
- WRED/PIE: `te_flow` / `pie`
- DoS: `dos`
- Tunnels: `tunnel`
- IPv6 NAPT: `napt6`

Full commands and examples are in the [command reference](command-reference.md).

## Differences from AN758x

| Item | RTL9617C | AN758x (EN7581/AN7583) |
|---|---|---|
| Switch implementation | NI + FE, ports are plain netdevs | Embedded switch driven by mt7530 DSA |
| Port model | No DSA master | DSA slave ports + CPU conduit |
| L2 | switchdev → FE | DSA → switchdev |
| Tooling | `ip`/`bridge`/`ethtool` | `bridge`/`ip`/`ethtool` (also DSA style) |
| Private interfaces | FE/TE debugfs | `ppe`, `wedN` debugfs |
| swconfig | None | None (explicitly disabled in config) |

## Register access

| Method | Applies to | Notes |
|---|---|---|
| Driver wrappers | Everything | Prefer standard commands and debugfs; the driver guarantees locking and ordering |
| `/dev/mem` + `mmap` | Debug only | Needs root; under `CONFIG_IO_STRICT_DEVMEM` only registered MMIO is reachable; risk of corrupting DMA descriptors |
| `debugfs reg_write` | PON block | Requires `debug_poke=1`, no locking, no filtering; lab only |

Do **not** expect `mdio-netlink` to work: the core registers are MMIO, not on an MDIO bus, so it cannot see them.
