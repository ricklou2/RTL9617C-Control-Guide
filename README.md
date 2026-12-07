# RTL9617C-Control-Guide

**English** · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

A control-plane guide for the switching side of the Realtek RTL9617C (Taurus) PON/router SoC. Everything here comes from static analysis of the open-source driver: every node was checked against its read/write implementation in the source, and every command has a copy-pasteable example.

## Why this guide exists

RTL9617C is often treated as "just another OpenWrt box", yet its switch control matches none of the three usual models:

- Not `swconfig`: there is no `switch0`, and `swconfig dev` finds nothing.
- Not DSA: no master/conduit; `lan1` is itself a net_device.
- Not "external switch chip + host": the switching logic lives in the SoC's internal NI/FE engines.

So the `swconfig`, `robocfg` and `switch` recipes found all over the internet do nothing on this chip, while the interfaces that actually work are scattered across driver `debugfs` with zero documentation. This guide collects them.

## Control plane at a glance

| Layer | Controlled via | Kernel entry |
|---|---|---|
| Port / link / PHY | `ip`, `ethtool`, phylink | `ni_port.c` |
| L2 (VLAN/FDB/MDB/STP) | Standard Linux bridge | `fe_bridge.c` registers switchdev notifiers for `FDB_ADD/DEL`, `PORT_OBJ_ADD/DEL` (MDB), `PORT_ATTR_SET`, offloading into FE |
| L3 (routing / NAT fast path) | `tc flower` + `flowtable` / `nft` | `ndo_setup_tc` → `fe_cls.c`, flowtable offloaded into FE |
| Port mirroring | Private debugfs `mirror` (0600 writable) | `fe_main.c` |
| Hardware diagnostics / security / QoS | Private debugfs | FE / TE directories |

In one line: **L2/L3 through standard tooling, private hardware features through debugfs — don't mix the two.**

## Node inventory

Three debugfs directories with 35 nodes; plus one wireless node under mac80211, 36 in total:

| Directory | Nodes | Content |
|---|---|---|
| `/sys/kernel/debug/4f4300000.ethernet/` | 9 | FE: state, flows, resources, mirror, cls, mcast, mcast_l3, napt6, tunnel |
| `/sys/kernel/debug/rtl9617c_te/` | 10 | TE/NI: te_flow, dos, hostpol, audit, pie, storm, specpkt, l2_cls, pfc, shaper |
| `/sys/kernel/debug/rtl9617c-pon/` | 16 | PON: state, pdc, puc, mpcp, ploam, itu_paths, xgpon, oam, omci, optical, serdes, irq, events, events_clear, regs, reg_write (`events_clear` and `reg_write` are 0200 write-only) |
| `/sys/kernel/debug/ieee80211/phyX/` | 1 | Wireless: pe_status (0444 read-only) |

> The directory name `4f4300000.ethernet` comes from the DTS node `ethernet@4f4300000`, i.e. `dev_name(fe->dev)`. On another board or a modified DTS the name can differ; trust `ls /sys/kernel/debug` on the device.

## Documentation

1. **[Architecture and standard control plane](docs/en/overview.md)**
   <br>NI/FE/TE layering, why each port is a standalone netdev, how L2/L3 offload works, the difference from AN758x, and the three ways to touch registers

2. **[Command reference (detailed)](docs/en/command-reference.md)**
   <br>All 35 debugfs nodes (plus wireless pe_status): permissions, backing hardware table and scale, what each subcommand does, the range and meaning of every option, examples, and common pitfalls

## Quick start

Confirm the device and nodes exist:

```
uname -r
ls /sys/kernel/debug/
ls /sys/kernel/debug/4f4300000.ethernet/
ls /sys/kernel/debug/rtl9617c_te/
ls /sys/kernel/debug/rtl9617c-pon/
```

Ports (each is a netdev):

```
ip -br link
ethtool lan1
```

Engine state:

```
cat /sys/kernel/debug/4f4300000.ethernet/state
head -1 /sys/kernel/debug/rtl9617c_te/te_flow
cat /sys/kernel/debug/rtl9617c-pon/state
```

Bridge (offloads into FE automatically):

```
ip link add br-lan type bridge
ip link set lan2 master br-lan
ip link set lan3 master br-lan
ip link set br-lan up
bridge fdb show br br-lan
```

Start a mirror:

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2'     > /sys/kernel/debug/4f4300000.ethernet/mirror
```

## Permissions and prerequisites

- All debugfs nodes need root; `0400`/`0444` read-only, `0600`/`0644` read-write, `0200` write-only.
- The kernel must mount debugfs (OpenWrt defaults to `CONFIG_DEBUG_FS=y`; a slimmed firmware that disables it has none of these nodes).
- `mirror` rejects `port`/`mire` arguments in the 16–23 range; those ldpid values are reserved for the CPU.
- `napt6` needs the module parameter `napt6_enable`; otherwise only `dump` works.
- `pfc` needs the 10G port (port6) to exist, else `-EOPNOTSUPP`.
- PON `reg_write` requires `debug_poke=1` at load time, else `-EPERM`.

## Scope and caveats

- This project covers the RTL9617C control plane only, not LuCI, netifd configuration, or Wi-Fi driver tuning.
- Content was compiled by static analysis of `crysister/rtl9617c-immortalwrt` and `Enceka/ponwrt`; it has **not** been executed line by line on real hardware. Node sets and arguments can differ by board and kernel minor version — trust the machine's own source/help.
- Register and switch-table writes can cut off the network or lock you out. Keep destructive operations on lab devices.
- AN758x (EN7581/AN7583) is a different architecture (mt7530 DSA); see the last section of the overview for the comparison, and do not copy these commands onto it.

## License

Documentation is GPL-2.0-or-later. Quoted driver source remains copyright Realtek and its respective contributors.

## Credits

- `crysister/rtl9617c-immortalwrt`: RTL9617C open port with NI/FE/PON drivers
- `Enceka/ponwrt`: Airoha AN758x port, used as the architectural contrast

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
