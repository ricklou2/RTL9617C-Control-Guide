# Command Reference (Detailed)

**Language:** English · [简体中文](../zh-Hans/command-reference.md) · [繁體中文](../zh-Hant/command-reference.md)

[Back to README](../../README.md)

This file explains all 36 non-standard debugfs nodes of RTL9617C: where the node lives, its permissions, what hardware table sits behind it, how many entries it has, what each subcommand does, the valid range and meaning of every option, one copy-pasteable example, and the mistakes people actually make.

Path convention (`4f4300000.ethernet` comes from the DTS node `ethernet@4f4300000`, i.e. `dev_name(fe->dev)`; it can differ on other boards):

| Directory | Nodes | Responsibility |
|---|---|---|
| `/sys/kernel/debug/4f4300000.ethernet/` | 9 | FE forwarding engine (L2FE + L3FE) |
| `/sys/kernel/debug/rtl9617c_te/` | 10 | TE traffic engine / L2 security / QoS |
| `/sys/kernel/debug/rtl9617c-pon/` | 16 | PON MAC |
| `/sys/kernel/debug/ieee80211/phyX/` | 1 | rtw89 wireless offload status |

**General read/write rules**

- One write carries exactly one command: `echo '<command>' > <node>`. Two commands in one write fail as a whole.
- `-EINVAL`: wrong argument count, value or format. `-EPERM`: field protected. `-EOPNOTSUPP`: hardware lacks it (e.g. PFC without a 10G port). `-EBUSY`: slot occupied.
- Permission codes: `0400`/`0444` read-only, `0600`/`0644` read-write, `0200` write-only. Root is required everywhere.
- Every value goes **straight into hardware**, is lost on reboot, and is never written back to any config file.

---

# FE forwarding engine

FE is two blocks: L2FE (bridging, multicast, port masks) and L3FE (routing, NAT, tunnels, classifier). The nodes come from `fe/fe_main.c`, `fe_cls.c`, `fe_mcast.c`, `fe_mcast_l3.c`, `fe_napt6.c` and `fe_tunnel.c`.

## state

`4f4300000.ethernet/state` — `0400` read-only, no subcommands

**Purpose**: overall FE health and resource usage. First stop when troubleshooting; it answers "is anything full".

**Output blocks**:

| Field | Meaning |
|---|---|
| `source_mac=<used>/<total>` | Source-MAC index table occupancy, one per interface or per table entry needing source disambiguation |
| `interface=<used>/<total>` | Interface (lspid) table occupancy, mapping to internal FE port numbers |
| `mtu=<used>/<total>` | MTU descriptors; each distinct MTU value takes one |
| `hash=<used>/<total>` | Flow hash slots; every line in `flows` occupies one |
| `counted=<used>/<total>` | Counter slots for flows requiring exact accounting |
| `tx_acct[...]` / `rx_acct[...]` | User counters bound to each TX/RX queue (what `tc` and `ethtool -S` read) |
| `enabled=.. mode=.. arg0..2=.. len=..` | Mirror summary, same source as the `mirror` node |
| `mirrored_flows=N` | Flows currently carrying MRR_EN |

**Examples**

```
cat /sys/kernel/debug/4f4300000.ethernet/state
grep -E 'hash|counted' /sys/kernel/debug/4f4300000.ethernet/state
```

**Pitfalls**: once `hash` is full, new flows stop entering hardware and fall back to software — you see "bulk traffic fine, small flows slow". Wait for old flows to expire or flush them; there is no `free` command here.

## flows

`4f4300000.ethernet/flows` — `0400` read-only, no subcommands

**Purpose**: snapshot of flows published to hardware. It is the only proof that a given 5-tuple actually reached FE.

**Per-line fields**:

| Field | Meaning |
|---|---|
| `cookie=` | Kernel-side flow identifier |
| `in=` / `out=` | Ingress/egress interfaces (lan1…lan4, pe0/pe1) |
| `hash=` | FE hash slot, the handle for `mirror flow <hash>` |
| `counter=` | Counter slot |
| `cos=` / `cos_set=` | COS assigned to the flow, and whether a rule set it explicitly |
| `proto=` | Protocol number (6=TCP, 17=UDP, 1=ICMP …) |
| `packets=` / `bytes=` | Hardware counter snapshot |
| `learned=` | Learned rather than statically configured |
| `deleting=` | Being torn down (transient) |
| `pol=-1` or `pol=N` | Bound TE policer slot; -1 means none |
| `host=1` | Host/CPU path flow (trap or locally terminated), not a forwarding flow |

**Examples**

```
cat /sys/kernel/debug/4f4300000.ethernet/flows
wc -l < /sys/kernel/debug/4f4300000.ethernet/flows
grep 'pol=' /sys/kernel/debug/4f4300000.ethernet/flows | grep -v 'pol=-1'
grep 'host=1' /sys/kernel/debug/4f4300000.ethernet/flows
```

**Pitfalls**: `deleting=1` rows are mid-removal and may vanish before the next `cat`; don't build stable statistics on them.

## resources

`4f4300000.ethernet/resources` — `0400` read-only, no subcommands

**Purpose**: the bitmaps behind `state`. When `state` says "31/32 used", this shows exactly which 31 indexes are held, which is how you spot a leak.

**Output**: bitmaps and allocation state for source MAC, interface, MTU, hash and counted tables.

**Examples**

```
cat /sys/kernel/debug/4f4300000.ethernet/resources
```

**Pitfalls**: read-only. You cannot free anything here; a real leak needs a reboot or reinitialisation of the owning subsystem.

## mirror

`4f4300000.ethernet/mirror` — `0600` read-write

**Purpose**: port mirroring. This chip has **no** DSA `tc mirred` path; standard `tc` mirroring does nothing, only this node works.

**Backing hardware**: one group of L3FE mirror fields (`arg0/arg1/arg2/len/ctrl`), four L2FE MIRE (Mirror Engine) rules (`RTL_L2FE_MIRE_SESSIONS=4`), and a three-switch `mire_ctrl` register.

**Read-side output**:

```
enabled=1 mode=selective arg0=2 arg1=0 arg2=0 len=128 ctrl=0x80000001 mirror_len=0x80 mirrored_flows=3
mire_ctrl=0x00000000 drop_src=0 keep_old=0 lspid_remap=0
mire[0] mode=ingress(1) lspid=2 ldpid=0 flowid=0 dst_ldpid=5 rx_mirror=0
```

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `disable` | none | Clears the L3FE mirror enable and its fields; equivalent to zeroing the `ctrl` bits. Does not touch the four MIRE rules |
| `raw <arg0> <arg1> <arg2>` | arg0 6bit (0–63), arg1 3bit (0–7), arg2 8bit (0–255) | Writes the three fields directly, with no semantic checks. arg0 may land in the reserved range; this is the low-level escape hatch |
| `port <arg0>` | arg0 6bit | Shorthand for `raw arg0 0 0`, the common case. **arg0 in 16–23 returns `-EINVAL`**; those ldpid values are reserved for the CPU |
| `enable <arg0>` | same | Exactly equivalent to `port`, kept as an alias |
| `len <bytes>` | 12bit (0–4095) | Bytes copied per mirrored frame. 0 copies headers only, 128 is the usual compromise, full-frame mirroring needs at least the max frame size |
| `mode global` | — | Mirror every flow through FE; most expensive, most predictable |
| `mode selective` | — | Mirror only flows flagged by CLS `mirror=1` or individually enabled via `flow <hash> 1` |
| `flow <hash> <0\|1>` | hash taken from `flows` | Set/clear MRR_EN on a single flow. Only meaningful with `mode selective` |
| `mire <sess> <off>` | sess 0–3 | Disable that MIRE session |
| `mire <sess> <ingress\|egress> <src>` | src is an **lspid** for ingress, an **ldpid** for egress | Source only; mirrors to the default destination |
| `mire <sess> <ingress\|egress> <src> <dst>` | dst is a destination ldpid | Explicit destination |
| `mire <sess> <ingress\|egress> <src> <dst> <rx_mir>` | rx_mir 0/1 | Fourth optional argument also mirrors the RX direction |
| `mire-ctrl <drop_src> <keep_old> <lspid_remap>` | each 0/1 | `drop_src`: drop the original after copying (monitor-only). `keep_old`: new rules stack instead of replacing. `lspid_remap`: mirrored copies use a remapped lspid |

**Examples**

Mirror lan2 fully to lan4, 128-byte headers:

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2'     > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'len 128'    > /sys/kernel/debug/4f4300000.ethernet/mirror
```

Mirror only the flow with hash 12 from `flows`:

```
echo 'mode selective' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'flow 12 1'       > /sys/kernel/debug/4f4300000.ethernet/mirror
```

One ingress MIRE rule (session 0, source lspid 2, destination ldpid 5, bidirectional):

```
echo 'mire 0 ingress 2 5 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

Stack rather than replace:

```
echo 'mire-ctrl 0 1 0' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

Undo everything:

```
echo 'mire 0 off' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'disable'    > /sys/kernel/debug/4f4300000.ethernet/mirror
```

**Pitfalls**:
- lspid is an internal FE port number, not a NIC index. lan2's lspid follows DTS port ordering; derive it from `state`'s `interface` table or `flows`' `in=`.
- `mode global` with a large `len` can saturate the monitor port, and the dropped copies are invisible.
- `port` works only in 0–15 and 24–63; 16–23 is the CPU/PE reserved range.

## cls

`4f4300000.ethernet/cls` — `0600` read-write

**Purpose**: L3 classifier / PBR / CIDR longest prefix. The hardware is a 256-entry TCAM split into two profiles:

| Profile | Tunnel-reserved rows | User rows |
|---|---|---|
| 0 (wan) | 0–15 | 16–127, 112 rows |
| 1 (lan) | 128–143 | 144–255, 112 rows |

Default FIBs 1024–1039 never appear here. `slot` is an index **relative to the user base** (0–111); the driver maps it to a real TCAM row.

**Commands**:

| Command | Arguments | Explanation |
|---|---|---|
| `add <k=v ...>` | see key table | Add or overwrite a rule. Omitted keys act as wildcards |
| `del <profile> <slot>` | profile `wan`/`lan`/`0`/`1`; slot 0–111 | Delete the row and release its CIDR/FIB resources |
| `flush` | none | Clear **both** profiles' user rows |
| `flush wan` | — | Profile 0 only |
| `flush lan` | — | Profile 1 only |
| `flush all` | — | Same as no argument |

**Keys accepted by `add`** (ranges are the actual checks in `cls_cmd_add`):

| Key | Range | Meaning |
|---|---|---|
| `profile` | `wan`/`0`, `lan`/`1` | Target profile, default `lan` |
| `slot` / `id` | 0 – `RTL_FE_CLS_USER_ROWS-1` | Pin the row; otherwise the driver picks a free one |
| `type` | `full` / `v4` / `v6` / `auto` | `full` forces a complete key; `v6` forces an IPv6 key; `v4`/`auto` infer from `src`/`dst` |
| `pri` | 0–15 | Priority, **lower wins**. Decides who applies when rules overlap |
| `rslt` | 0–3 | Hardware result selector; rarely set by hand |
| `override` | 0/1 | Forces `rslt=3` and, if `pri` is not given, `pri=15` (lowest). Use for a catch-all rule |
| `src` / `dst` | IPv4/IPv6 CIDR such as `10.0.0.0/8`, `2001:db8::/32` | Source/destination match. Both must be the same family or `-EINVAL`; no `/` means a host address |
| `proto` | `tcp`/`udp`/`icmp`/`icmpv6`/`gre`/`esp` or 0–255 | Protocol match |
| `sport` / `dport` | a port, or a range `1000-2000` | L4 ports. **sport and dport cannot both be ranges**; hardware has one range field |
| `dscp` | 0–63 | DSCP match |
| `ecn` | 0–3 | ECN bits match |
| `vid` | 0–4095 | VLAN ID match |
| `lspid` | 0–63 | Internal source-port match |
| `frag` | 0/1 | Match IP fragments |
| `ttl1` | 0/1 | Match TTL=1 (traceroute and loopback probes) |
| `mc` | 0/1 | Match multicast |
| `mac_sa` | MAC | Source MAC match (needs the CLS MAC key mode) |
| `tcp_flags` | 0–0x1ff | TCP flag mask (9 bits: FIN/SYN/RST/PSH/ACK/URG/ECE/CWR/NS) |
| `action` | `drop`, `redirect`/`pbr`, `trap`, `qos`/`permit`/`mirror` | Post-match action, see below |
| `ldpid` | `pe0`=0x14, `pe1`=0x15, `cpu0`=0x10, or 0–63 | Target port for redirect/trap |
| `deepq` | 0/1 | Use the deep destination queue when 1 |
| `continue` | 0/1 | Keep matching subsequent rules (non-terminal rule) |
| `set_cos` | 0–7 | Rewrite COS |
| `set_dscp` | 0–63 | Rewrite DSCP |
| `pol1` | 0–255 | Bind POL1 meter (shares the `te_flow`/`hostpol` slot namespace) |
| `pol2` | 0–63 | Bind POL2 (L3TE policer) |
| `pol3` | 0–63 | Bind POL3 (aggregation group) |
| `mirror` | 0/1 | Flag the rule for mirroring; works with `mirror mode selective` |
| `dmac` / `smac` | MAC | Destination/source MAC rewrite or match, depending on key mode |

**How `action` really maps** (a common trap):

| Written as | Actual internal action |
|---|---|
| `drop` | `CLS_ACT_DROP`, hardware drop |
| `redirect` or `pbr` | `CLS_ACT_REDIRECT`, rewrite destination port from `ldpid` |
| `trap` | `CLS_ACT_TRAP`, send to CPU |
| `qos` / `permit` / `mirror` | All three map to `CLS_ACT_QOS`. **`action=mirror` does not mirror by itself**; you must also set `mirror=1` and put the `mirror` node into selective mode |

**Examples**

Drop UDP 53 from 10.1.2.0/24:

```
echo 'add profile=lan pri=5 src=10.1.2.0/24 proto=udp dport=53 action=drop' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Redirect TCP 1000–2000 from 192.168.1.10 to pe1, COS=5:

```
echo 'add profile=lan src=192.168.1.10/32 proto=tcp sport=1000-2000 action=redirect ldpid=pe1 set_cos=5' > /sys/kernel/debug/4f4300000.ethernet/cls
```

IPv6 prefix, trap to CPU:

```
echo 'add profile=wan type=v6 src=2001:db8::/32 proto=icmpv6 action=trap ldpid=cpu0' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Catch-all flagged for mirroring:

```
echo 'add profile=lan override=1 mirror=1 action=qos' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Inspect before deleting:

```
cat /sys/kernel/debug/4f4300000.ethernet/cls
echo 'del lan 7' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Clear one profile:

```
echo 'flush wan' > /sys/kernel/debug/4f4300000.ethernet/cls
```

**Pitfalls**:
- `pri` is **lower-wins**, the opposite of most "bigger number wins" conventions.
- Giving ranges to both `sport` and `dport` fails; there is one range field.
- Mixing IPv4 and IPv6 in `src`/`dst` fails.
- Each CIDR rule consumes a FIB entry, released only by `del`/`flush`; repeated add/del of the same prefix can exhaust FIB.
- Rules land straight in TCAM. A bad `pri` can drop management traffic and lock you out.

## mcast

`4f4300000.ethernet/mcast` — `0600` read-write

**Purpose**: L2 multicast FIB (ARB MC). 64 FIB slots (`RTL_FE_MCAST_FIBS=64`), each group with one or more members, each member carrying three 32-bit words (`RTL_FE_MCAST_FIB_WORDS=3`).

**Read-side output**: `ready=`, `last:` (return value of the last command), `mce_hdr` (`in=`/`out=`), `mcgid bitmap` (allocated software group IDs), `allocated` (count), `mce N: mcgid= members=`, and `group <mac> vid= mcgid= ports=` (entries derived from traffic).

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `dump` | none | No-op purely so the write is legal; the read side is the dump |
| `alloc` | none | Allocate a free MCGID; the result appears in `last:`. All 64 in use returns `-EBUSY` |
| `free <mcgid>` | 0–63 | Drop one reference; the group is reclaimed when member refs hit zero |
| `get <mcgid>` | 0–63 | Format that group's snapshot into `last:` for verification |
| `set <mcgid> <w0> <w1> <w2>` | three 32-bit values | Write the three words for the group's only member, creating one if none exists |
| `member <mcgid> <idx> <w0> <w1> <w2>` | idx < 64 | Write three words into an explicit slot, for multi-member groups |
| `program <mcgid> <mask> <w0> <w1> <w2>` | mask is 64-bit hex | Rebuild the port mask and write three words. Bits set in the mask are the internal ports that receive the group |
| `program-ports <mcgid> <mask>` | same | Change the port mask only, leaving FIB words alone |

**Examples**

Allocate a group and fill member words for the returned mcgid (say 5):

```
echo 'alloc' > /sys/kernel/debug/4f4300000.ethernet/mcast
echo 'set 5 0x00000001 0x00000002 0x00000003' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

Only internal ports 0 and 2 receive it:

```
echo 'program-ports 5 0x5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

Third slot of a multi-member group:

```
echo 'member 5 3 0x11 0x22 0x33' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

Inspect and release:

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast
echo 'free 5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

**Pitfalls**: `alloc` only reserves a software group ID and **writes no hardware**. Without `set`/`program` the group owns a number but has no FIB behind it. Only `program`/`program-ports` put traffic on the hardware path.

## mcast_l3

`4f4300000.ethernet/mcast_l3` — `0400` read-only, no subcommands

**Purpose**: L3 multicast state (IGMP/MLD proxy plus MFC offload). This answers "did the multicast route actually reach hardware".

**Output**:

| Field | Meaning |
|---|---|
| `enabled=` | Subsystem enabled |
| `mcast_hw=` | Hardware multicast forwarding available |
| `routes=` | Established L3 multicast routes |
| `learned=` | Entries obtained by learning (IGMP/MLD messages) |
| `updates=` / `rejects=` / `drops=` | Hardware updates / rejected / dropped |
| `vif ...` | Multicast virtual interface (upstream) mapping |
| `mfc v4/v6 ...` | Multicast forwarding entries (source group → downstream ports) |
| `flow v4/v6 ...` | Multicast flows published to FE |

**Examples**

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast_l3
head -1 /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

**Pitfalls**: a growing `rejects` usually means a VIF is unbound or the hardware group table is full; check whether FIB is exhausted in `mcast` first.

## napt6

`4f4300000.ethernet/napt6` — `0600` read-write

**Purpose**: IPv6 NAPT (NAPT66) action template (twelve 32-bit words = 48 bytes) and the 64-bit prefix table used to map the low 64 bits of IPv6 into something IPv4 can address.

**Gating**: with the module parameter `napt6_enable` off, only `dump` is accepted; everything else returns `-EOPNOTSUPP`.

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `dump` | none | No-op; the read side prints |
| `pack` | none | Re-pack from the driver's internal decode into twelve words and compare against current hardware — a round trip self-check. Run it after `action-raw` to validate encoding |
| `action-raw <hex>` | 96 hex chars (48 bytes), spaces/colons allowed | Load all twelve action words. No semantic checks; low-level escape hatch |
| `prefix-add <u64>` | 64-bit, `0x` prefixed | Add a prefix, return its index. Full table returns `-ENOSPC` |
| `prefix-del <idx>` | index | Release; reclaimed when the reference count reaches zero |
| `prefix-get <idx>` | index | Print the prefix and its reference count into `last:` |

**Examples**

```
cat /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'pack' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-add 0x0000000000000001' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-get 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-del 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

**Pitfalls**: a wrong `action-raw` makes all NAPT66 traffic behave oddly with no error reported anywhere. `cat` the node and keep the original 48 bytes before writing.

## tunnel

`4f4300000.ethernet/tunnel` — `0600` read-write

**Purpose**: L3 tunnel/Dual resource pools. Three kinds of slots, each sixteen 32-bit words (`RTL_FE_DUAL_WORDS=16`):

| Pool | Holds |
|---|---|
| content | Tunnel content description (inner/outer addresses, protocol fields) |
| control | Tunnel control description (type, flags, ports, TTL and so on) |
| FMR | Forwarding Mapping Rule — 6RD/MAP-T prefixes and parameters |

There is also an EIF hash table (flow → physical row) and a group of global switches (ECN check, 6RD remap, MAP-T config, VXLAN ports).

**Read-side first line**:

```
ready=1 dual_hdr=1 ecn_check=0 6rd_remap=(0,0) mapt=(0,0,0) vxlan_sport=0..0 vxlan_dport0=0 last:
```

Followed by the three pool bitmaps, each slot's `owner/type`, and the EIF hash slots and their physical rows.

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `dump` | none | No-op |
| `content-alloc` / `control-alloc` / `fmr-alloc` | none | Take a free slot from that pool; index goes into `last:`; `-ENOSPC` when full |
| `content-free N` / `control-free N` / `fmr-free N` | slot index | Return it; reclaimed at zero references |
| `content-get N` / `control-get N` / `fmr-get N` | slot index | Read back and format semantically into `last:` |
| `content-raw N <hex>` | 64 hex chars (16 words) | Whole-block content write |
| `control-raw N <w0..w15>` | sixteen decimal or 0x values | Whole-block control write |
| `control-set N <type>` | see table | Change only the type field, preserving the rest |
| `fmr-set N <prefix_hi> <prefix_lo> <word2>` | three 32-bit | Write three FMR words (the first two are the high/low halves of the 64-bit prefix) |
| `eif-alloc N <param>` | N slot, param 32-bit | Allocate the EIF hash slot and write its parameter |
| `eif-free N` | slot | Free |
| `eif N` | slot | Query which physical row the hash slot maps to |
| `vxlan-dport N <port>` | N entry index, port 0–65535 | Set a VXLAN destination-port entry (4789 is typical) |
| `vxlan-sport-range N <max>` | N lower bound, max upper bound | Set the VXLAN source-port hash range `N..max` |
| `ecn-check 0\|1` | — | Check ECN on tunnel decapsulation and drop on anomaly |
| `6rd-remap 0\|1 [pre] [suf]` | pre 0–31, suf 0–63 | 6RD address remap prefix/suffix lengths |
| `mapt-cfg <32\|40\|48\|56\|64\|96> [fmr] [drf]` | fmr/drf indexes | MAP-T prefix length plus FMR and DRF indexes |

**`control-set` type names**:

| Name | Alias | Protocol |
|---|---|---|
| `ds-lite` | `IP4INIP6` | DS-Lite (IPv4-in-IPv6) |
| `6rd` | — | 6RD |
| `mapt` | `MAP-T` | MAP-T |
| `vxlan` | — | VXLAN |
| `l2tp` | — | L2TP |
| `pptp` | — | PPTP |

**Examples**

```
cat /sys/kernel/debug/4f4300000.ethernet/tunnel
echo 'control-alloc' > /sys/kernel/debug/4f4300000.ethernet/tunnel
echo 'control-set 3 vxlan' > /sys/kernel/debug/4f4300000.ethernet/tunnel
echo 'vxlan-dport 0 4789' > /sys/kernel/debug/4f4300000.ethernet/tunnel
echo 'vxlan-sport-range 10000 20000' > /sys/kernel/debug/4f4300000.ethernet/tunnel
echo 'ecn-check 1' > /sys/kernel/debug/4f4300000.ethernet/tunnel
echo 'mapt-cfg 32 0 0' > /sys/kernel/debug/4f4300000.ethernet/tunnel
echo '6rd-remap 1 32 0' > /sys/kernel/debug/4f4300000.ethernet/tunnel
echo 'control-free 3' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

**Pitfalls**: `control-raw`/`content-raw` overwrite whole blocks; save the original with `control-get` first or you will destroy existing tunnel configuration. Changing the `mapt-cfg` prefix length instantly invalidates existing MAP-T rules.

---

# TE traffic engine

TE is L2TE plus L3TE. L2TE carries the layer-2 policers (storm/specpkt/ACL/PFC/shaping) and L3TE the layer-3 policers, WRED/PIE, DoS, host policy and auditing. The nodes come from `ni/ni_te_flow.c`, `ni_pie.c`, `ni_l2_sec.c` and `ni_qos.c`, under `/sys/kernel/debug/rtl9617c_te/`.

## te_flow

`rtl9617c_te/te_flow` — `0600` read-write

**Purpose**: the L3TE control panel covering policers, aggregation groups, WRED, PIE and the DoS master switch. The most used TE node.

**Scale**: 32 WRED profiles (eight 32-bit words each), 64 WRED queues, 8 selectable fields per queue, 8 aggregation groups.

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `dump` | none | No-op; the read side exports all slots |
| `policer <slot> <cir_kbps> <pir_kbps> <cbs> <pbs>` | cir/pir in kbps, cbs/pbs in bytes | Configure dual-rate three-colour marking (srTCM/trTCM). `cir` is committed rate, `pir` peak rate (must be ≥ cir or `-EINVAL`), `cbs`/`pbs` the committed/peak burst sizes. The slot is allocated if absent |
| `policer-free <slot>` | — | Release the policer and return bound flows to unlimited |
| `grp <slot> <cir> <pir> <cbs> <pbs>` | slot is a group 0–7 | Configure a group policer, sharing one rate pool across ports (whole-LAN rate limiting) |
| `grp-free <slot>` | — | Release the group |
| `wred <queue> <profile> [field\|all]` | queue 0–63, profile 0–31, field 0–7 | Bind a WRED profile to a queue. Without the third argument the default field is used; `all` binds all eight; a number binds that single field (per-DSCP/COS drop grading) |
| `wred-prof <profile> <w0..w7>` | profile 0–31, eight 32-bit | Write the eight profile words (threshold/slope encoding) with no semantic checks |
| `wred-dump <profile>` | profile 0–31 | Decode a profile into dmesg (not stdout) |
| `wred-ctrl <0\|1> [ecn]` | second argument optional 0/1 | WRED master switch. **Enabling WRED clears PIE's `CM_SEL_PIE`**; they are mutually exclusive. A second `1` also enables ECN marking |
| `wred-cfg <fast_decay> <weight> [sel_worst]` | 0/1, 0–15, 0/1 | AFGS (Adaptive Fair Green Slope) decay parameters; a larger `weight` smooths history more |
| `wred-afgs <idx> <depth> [depth_eq1]` | idx entry, depth value, 0/1 | Write one AFGS entry; `depth_eq1` also triggers when depths are equal |
| `pie <port> <value>` | port, 32-bit value | Write the PIE/WRED port-enable word verbatim. Low-level escape hatch; don't use it without the bit definitions |
| `dos on` / `dos off` | — | DoS master switch. `off` disables the engine but does not clear the table; use `type ... off` in the `dos` node |

**Examples**

100M/200M on flow slot 3 (CBS/PBS 0 means driver defaults):

```
echo 'policer 3 100000 200000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Whole aggregation group 1 at 500M:

```
echo 'grp 1 500000 500000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
echo 'grp-free 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Enable WRED with ECN:

```
echo 'wred-ctrl 1 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Queue 0, default field, profile 2:

```
echo 'wred 0 2' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Queue 1, only field 3, profile 4:

```
echo 'wred 1 4 3' > /sys/kernel/debug/rtl9617c_te/te_flow
```

AFGS with fast decay and weight 8:

```
echo 'wred-cfg 1 8' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Enable DoS:

```
echo 'dos on' > /sys/kernel/debug/rtl9617c_te/te_flow
```

**Pitfalls**:
- `cir`/`pir` are **kbps**: writing 100 means 100kbps, not 100Mbps.
- An allocated policer must be freed, or slots leak and new flows can no longer be shaped.
- WRED and PIE are mutually exclusive; whichever is enabled last wins and the other is silently cleared.
- `wred` only binds fields, it does not set thresholds; write them first with `wred-prof`.

## dos

`rtl9617c_te/dos` — `0600` read-write

**Purpose**: DoS attack detection. Sixteen attack types, each independently enabled, with the action either a hardware drop or a trap to CPU.

**The sixteen types** (names from `te_dos_type_name`; use the left column in commands):

| Name | Detects |
|---|---|
| `icmp_flood` | ICMP flood |
| `fin_flood` | FIN flood |
| `syn_flood` | SYN flood |
| `syn_with_data` | SYN carrying data (anomalous) |
| `udp_bomb` | UDP bomb / oversized UDP |
| `ping_of_death` | Oversized ICMP (ping of death) |
| `icmp_fragment` | Fragmented ICMP |
| `tcp_frag_error` | Malformed TCP fragmentation |
| `tcp_short_hdr` | TCP header too short |
| `syn1024` | 1024-byte SYN payload fingerprint (attack tooling) |
| `null_scan` | All flags zero scan |
| `xma_scan` | Xmas scan (several flags set) |
| `syn_fin_scan` | SYN+FIN scan |
| `blat_attacks` | Blat attack signature |
| `land_attacks` | Land attack (source equals destination) |
| `smac_eq_dmac` | Source MAC equals destination MAC |

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `dump` | none | No-op |
| `type <name> on` | L3 type name | Enable the check with the default action |
| `type <name> drop` | — | Enable and drop in hardware (sets `type-en` plus the drop event) |
| `type <name> trap` | — | Enable and send to CPU, for sampling or alerting |
| `type <name> off` | — | Disable that type |
| `l2-type <name> on\|drop\|trap\|off` | L2 type names | Same, against the L2 detection table |
| `type-en <value>` | 16-bit bitmap | Write the L3 enable bitmap directly, bit order per hardware |
| `l2-type-en <value>` | — | Same for L2 |
| `th <type> <value>` | 9-bit (0–511) | Threshold (packets or bytes per second, per `flood-unit`) |
| `l2-th <type> <value>` | — | L2 threshold |
| `pol-id <type> <value>` | policer index | Bind an L3 policer to the type. **L2 types have no such field**; using it returns `-EOPNOTSUPP` |
| `port-mask <mask>` | 64-bit | Which internal ports participate. bit0 = port 0 |
| `l2-port-mask <mask>` | 64-bit | Same for L2 |
| `trap <field> <value>` | field table below | Configure the "trap to CPU" event |
| `l2-trap <field> <value>` | same | L2 version |
| `drop <field> <value>` | same | Configure the drop event |
| `flood` / `l2-flood` | none | No-op; counters appear in the read-side dump |
| `flood-clear` / `l2-flood-clear` | none | Zero the flood counters |
| `flood-unit <value>` | 0/1 (pps vs bps semantics) | Flood counter unit |
| `l2-flood-unit <value>` | — | L2 version |
| `l3-raw <w0..wN>` | whole table | Load the entire L3 detection table |
| `l2-raw <w0..wN>` | — | L2 version |
| `l3-blit <mask> <w0..wN>` | mask bitmap | Masked write, changing only bits set in the mask; safer than `raw` |
| `l2-blit <mask> <w0..wN>` | — | L2 version |

**Fields for `trap`/`drop`**:

| Field | Meaning |
|---|---|
| `ldpid` | Destination port after trap or drop |
| `cos` | COS assigned |
| `keep` | Preserve the original queue/COS |
| `t0`–`t5` | Six event flag bits (count/alert/rate, per hardware definition) |

**Examples**

Enable SYN flood and trap to CPU:

```
echo 'type syn_flood trap' > /sys/kernel/debug/rtl9617c_te/dos
```

Threshold 200, trap port 16:

```
echo 'th syn_flood 200' > /sys/kernel/debug/rtl9617c_te/dos
echo 'trap ldpid 16' > /sys/kernel/debug/rtl9617c_te/dos
```

Only ports 0/1/2 participate:

```
echo 'port-mask 0x7' > /sys/kernel/debug/rtl9617c_te/dos
```

Disable ICMP flood and clear counters:

```
echo 'type icmp_flood off' > /sys/kernel/debug/rtl9617c_te/dos
echo 'flood-clear' > /sys/kernel/debug/rtl9617c_te/dos
```

Change a single bit instead of the whole table:

```
echo 'l3-blit 0x00010000 0x0 0x0' > /sys/kernel/debug/rtl9617c_te/dos
```

**Pitfalls**: one bad `l3-raw` overwrites the configuration of all sixteen types; prefer `l3-blit` or per-type `type`. A wrong `trap ldpid` can flood the management port with alerts.

## hostpol

`rtl9617c_te/hostpol` — `0600` read-write

**Purpose**: host policy table, per-MAC ingress/egress dual-vector rate limiting. Use this for "each station gets its own limit" rather than per-port limits.

**Scale**: 32 entries, 32 vmeters (rate-limiter instances), 6-byte MAC addresses.

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `dump` | none | No-op |
| `add <mac> <ingress> <egress>` | ingress/egress in kbps | Add rate limits for that MAC, auto-allocating a vmeter |
| `add <mac> <ingress> <egress> <ivm> <egm>` | ivm/egm 0–255 | Use explicit ingress/egress vmeters. `0` means auto (`VMETER_AUTO`). Sharing a vmeter means sharing one rate pool |
| `del <mac>` | — | Delete the policy and release its vmeters |
| `lookup <mac>` | — | Show up/down rates, bound vmeter indexes and whether the policy is active |
| `mib` | none | Export rx/tx counters |
| `mib-clear` | none | Zero the counters |

**Examples**

```
echo 'add aa:bb:cc:dd:ee:ff 100 200' > /sys/kernel/debug/rtl9617c_te/hostpol
echo 'lookup aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
echo 'del aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
cat /sys/kernel/debug/rtl9617c_te/hostpol
```

**Pitfalls**: only applies to traffic whose MAC is known or learned. When all 32 entries are used, `add` returns `-ENOSPC`; delete an old one first. Two MACs sharing a vmeter affect each other's rate.

## audit

`rtl9617c_te/audit` — `0600` read-write

**Purpose**: per-group rx/tx accounting (polled every 10 seconds, `RTL_TE_AUDIT_POLL_SEC=10`) with pol2 rate limiting per group. 32 groups, names up to 32 characters.

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `enable 0\|1` | — | Audit master switch; once off, polling stops and counters freeze |
| `name <group> <label>` | group 1–31 (0 reserved), label ≤32 chars | Name a group; display only, no functional effect |
| `rate <group> <ul_kbps> <dl_kbps>` | group 1–31 | Set that group's pol2 rate; 0 means unlimited |
| `rate-clear` | none | Clear all group rates |
| `clear` | none | Clear all group MIBs |
| `clear <group>` | group | Clear that group's MIB only |
| `mode 0\|1` | — | pol2 configuration mode (0 = independent per-group rates, 1 = shared/other hardware mode) |
| `pol1_dummy 0\|1` | — | Set the pol1 slot to the unlimited sentinel `RTL_TE_AUDIT_DUMMY_POL1=0x9F`, isolating pol1 while debugging auditing |

**Examples**

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/audit
echo 'name 2 lan' > /sys/kernel/debug/rtl9617c_te/audit
echo 'rate 2 10000 20000' > /sys/kernel/debug/rtl9617c_te/audit
echo 'clear 2' > /sys/kernel/debug/rtl9617c_te/audit
cat /sys/kernel/debug/rtl9617c_te/audit
```

**Pitfalls**: group 0 is reserved, so `name 0` and `rate 0` return `-EINVAL`. `enable 0` freezes counters but does **not** reset them; use `clear`.

## pie

`rtl9617c_te/pie` — `0600` read-write

**Purpose**: L3TE PIE / queue management across three buffer pools (0 = Small, 1 = Middle, 2 = Big) and 16 VOQs.

**Relationship to WRED**: mutually exclusive. `enable 1` sets `CM_SEL_PIE` and clears `WRED_EN`; `wred-ctrl 1` in `te_flow` does the reverse. Only one is active.

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `reset` | none | Reset PIE hardware to defaults (thresholds, pools and mapping all restored) |
| `enable 0\|1` | — | Master switch; enabling also sets `aqm_enable=1` and `action_type=0` |
| `port <dir> <ldpid> <en>` | dir 0/1, ldpid port, en 0/1 | Enable PIE per direction and destination port |
| `map <lpid> <cos> <pvoq> <en>` | lpid logical port, cos 0–7, pvoq 0–15, en 0/1 | VOQ mapping: bind (logical port, COS) to a VOQ; en=0 unbinds |
| `target <v\|all> <p\|all> <tgt> [lo] [hi] [brst]` | targets/thresholds in microseconds | Latency target. `v` is a VOQ index, `p` a pool index, `all` the whole range. `lo`/`hi` are the low/high threshold pair, `brst` the burst reset threshold |
| `rate <v\|all> <mbps> [peak_mbps]` | Mbps | VOQ service rate; peak defaults to mbps |
| `pool <p> <buff> <a> <b> <ceil> <qfull> <burst> <mean>` | p 0–2, eight parameters | Buffer pool parameters: total buffer, a/b allocation factors, ceiling, queue-full threshold, burst threshold, mean weight. Fixed order; a missing parameter is `-EINVAL` |
| `aqm <mid> <big> [inter]` | thresholds, interval | AQM mid/large-packet thresholds and measurement interval |
| `ecn 0\|1` | — | ECN marking; when on, queues mark CE instead of dropping outright |

**Examples**

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/pie
echo 'map 8 3 5 1' > /sys/kernel/debug/rtl9617c_te/pie
echo 'target all all 5000 0 0 100' > /sys/kernel/debug/rtl9617c_te/pie
echo 'rate all 1000 2000' > /sys/kernel/debug/rtl9617c_te/pie
echo 'pool 0 64 32 512 268435455 1000 200 8' > /sys/kernel/debug/rtl9617c_te/pie
echo 'aqm 128 2048' > /sys/kernel/debug/rtl9617c_te/pie
echo 'ecn 1' > /sys/kernel/debug/rtl9617c_te/pie
echo 'reset' > /sys/kernel/debug/rtl9617c_te/pie
```

**Pitfalls**: `pool` has no defaults for its eight parameters; all are mandatory, and `ceil` is usually written as a large hex value. `reset` restores every pool parameter to default, discarding all tuning.

## storm

`rtl9617c_te/storm` — `0600` read-write

**Purpose**: L2 broadcast/multicast/unknown-unicast flood suppression, backed by L2TE policers (the PKT_TYPE table from `0x2500` and the AGR_FLOW table from `0x25b8`).

**Type codes** (hardware values): `MC_UC=0`, `UUC=1` (unknown unicast, alias `dlf`), `UMC=2` (unknown multicast), `BC=3` (broadcast, alias `bcast`).

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `l2 set <port> <type> <rate> [mode] [burst]` | port internal number, type above, rate non-zero, mode `pps` (default) or `bps`, burst | Rate limit per port and type. In `bps` mode the rate unit is kbps |
| `l2 clear <port> <type>` | — | Clear that combination |
| `l3 set <slot> <rate> [mode] [burst]` | slot 0–7 | Limit by L3 slot, independent of port |
| `l3 clear <slot>` | — | Clear |
| `agr set <grp> <rate> [mode] [burst]` | grp 0–7 | Limit by aggregation group, sharing one pool across ports |
| `agr clear <grp>` | — | Clear |
| `reset` | none | Reset all flood suppression |

**Examples**

Port 3 broadcast capped at 1000pps, burst 100:

```
echo 'l2 set 3 bc 1000 pps 100' > /sys/kernel/debug/rtl9617c_te/storm
```

Port 3 unknown unicast at 5Mbps:

```
echo 'l2 set 3 uuc 5000 bps' > /sys/kernel/debug/rtl9617c_te/storm
```

L3 slot 2 at 2000pps, aggregation group 0 at 3000pps:

```
echo 'l3 set 2 2000' > /sys/kernel/debug/rtl9617c_te/storm
echo 'agr set 0 3000' > /sys/kernel/debug/rtl9617c_te/storm
```

Clear and reset:

```
echo 'l2 clear 3 umc' > /sys/kernel/debug/rtl9617c_te/storm
echo 'reset' > /sys/kernel/debug/rtl9617c_te/storm
```

**Pitfalls**: `rate 0` is rejected — to stop limiting, use `clear`. In `bps` mode the unit is **kbps**, not bits per second.

## specpkt

`rtl9617c_te/specpkt` — `0600` read-write

**Purpose**: handling of special packets (OAM, MPCP, DHCP, ARP, PPPoE, NDP, UDF and similar). PON registration depends on these, so the code hard-protects the critical ones.

**Protection**: `spb=7` (the PON-only range) and the EFM-OAM/MPCP/UDF0 types cannot be rewritten; they return `-EPERM`.

**Existing type codes** (hardware-defined, usable as `type` references):

| Code | Packet |
|---|---|
| 9 | EFM OAM |
| 10 | MPCP |
| 13 | IGMP/MLD |
| 14 | ARP |
| 15 | DHCP |
| 17 | PPPoE Discovery |
| 18 | PPPoE Session |
| 19 | NDP |
| 22 | UDF0 |

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `l2 set <spb> <type> <action> [cos] [agr]` | spb 1–6 (7 forbidden), type 0–31, action `fwd`/`trap`/`drop`/`limit` | L2 special-packet action. `cos` is the assigned COS, `agr` the aggregation group used for `limit` |
| `l3 set <tbl> <type> <action> [ldpid] [cos] [pol] [grp] [mrr]` | tbl 0/1, type 0–63, action `off`/`fwd`/`trap`/`drop`/`limit` | L3 special-packet action. `ldpid` destination, `pol` policer, `grp` aggregation group, `mrr` mirror flag |
| `arp_filter off` | none | Disable ARP filtering |
| `arp_filter on <ip> <mask>` | IPv4 plus dotted mask | Only ARP inside that subnet passes; the rest is dropped (ARP flood/spoof protection) |

**Examples**

```
echo 'l2 set 2 5 drop' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l2 set 2 5 trap 4' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l2 set 2 5 limit 0 1' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l3 set 0 12 trap 3' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'arp_filter on 192.168.1.0 255.255.255.0' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'arp_filter off' > /sys/kernel/debug/rtl9617c_te/specpkt
```

**Pitfalls**: touching the `spb` range or the OAM/MPCP entries de-registers the ONU, and the symptom looks like "PON LED blinking, cannot come online" — very hard to trace back here. A wrong subnet in `arp_filter on` kills ARP and the whole network goes dark.

## l2_cls

`rtl9617c_te/l2_cls` — `0600` read-write

**Purpose**: L2 ACL. 32 slots, 1–31 usable, **slot 0 reserved**.

**Subcommands**:

| Subcommand | Arguments | Explanation |
|---|---|---|
| `add <slot> <k=v ...>` | slot 1–31 | Add a rule. Give at least one match key, or the rule matches everything |
| `del <slot>` | 1–31 | Delete and release its ethtype encoding and other resources |
| `clear` | none | Clear all user slots |

**Keys accepted by `add`**:

| Key | Range | Meaning |
|---|---|---|
| `mac_da` | MAC | Destination MAC match |
| `mac_sa` | MAC | Source MAC match |
| `vid` | 0–4095 | VLAN ID match |
| `ethtype` | 0x0000–0xFFFF | Ethertype match. **Consumes an ethtype encoding entry**; the table is small and returns `-ENOSPC` when exhausted |
| `spcl` | 0–31 | Special-packet code, see the `specpkt` type table |
| `ip_sa` / `ip_da` | IPv4, optional `/prefix` | Source/destination IP match |
| `proto` | 0–255 or a protocol name | Protocol match |
| `dport` / `sport` | 0–65535 | L4 ports |
| `action` | `drop` (default) / `trap` / `permit` | Post-match action |
| `cos` | 0–7 | COS assigned on match |
| `pol` | < 512 | Bind an L2 policer |
| `grp` | < 8 | Bind an aggregation group |

**Examples**

```
echo 'add 3 vid=100 action=drop' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'add 4 mac_sa=aa:bb:cc:dd:ee:01 action=permit' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'add 5 ethtype=0x0806 pol=5 action=trap' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'del 3' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'clear' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

**Pitfalls**: omitting `action` defaults to **drop**, so a "just count this" rule becomes silent packet loss. The ethtype table is small; repeatedly adding and deleting different ethtypes exhausts it.

## pfc

`rtl9617c_te/pfc` — `0600` read-write

**Purpose**: 802.1Qbb priority flow control on XGE6 (the 10G port). **Mutually exclusive with 802.3x Pause**; enabling PFC clears Pause.

**Prerequisite**: port6 (10G) must exist, otherwise `-EOPNOTSUPP`.

**Subcommands**:

| Subcommand | Explanation |
|---|---|
| `on` or `1` | Enable both TX and RX PFC |
| `off` or `0` | Disable both and restore 802.3x Pause capability |
| `tx` | TX only: send PFC frames telling the peer we are congested |
| `rx` | RX only: honour the peer's PFC frames and pause our own transmission |

**Examples**

```
echo 'on' > /sys/kernel/debug/rtl9617c_te/pfc
echo 'rx' > /sys/kernel/debug/rtl9617c_te/pfc
echo 'off' > /sys/kernel/debug/rtl9617c_te/pfc
cat /sys/kernel/debug/rtl9617c_te/pfc
```

**Pitfalls**: with PFC enabled on the switch but only TX on the NIC, you can hit a "pause without resume" deadlock that looks like a dead link. Both ends must be configured symmetrically.

## shaper

`rtl9617c_te/shaper` — `0400` **read-only**, no subcommands

**Purpose**: inspect the effective L2TE/L3TE shaper state. You do not change rates here; use `tc`/`pie`/`te_flow policer`.

**Output**:

| Field | Meaning |
|---|---|
| `l2te_glb=.. (shaper_en=..)` | L2TE global shaping |
| `l3te_glb=..` | L3TE global shaping word |
| `l2te_ipg=.. sel=..` | L2TE minimum packet gap and select bit |
| `l3te_ipg=.. sel=..` | L3TE equivalent |
| `lan_dq_bufs=..` | LAN destination-queue buffers |
| Later lines | Per-queue shaping parameters (rate/burst/enable) |

**Examples**

```
cat /sys/kernel/debug/rtl9617c_te/shaper
head -2 /sys/kernel/debug/rtl9617c_te/shaper
```

**Pitfalls**: values may reflect what `tc` or `pie` computed rather than what you typed, because the driver converts and rounds units.

---

# PON

Directory `/sys/kernel/debug/rtl9617c-pon/`, registered by `pon/pon_debug.c`, `pon_debug_events.c` and `pon_debug_regs.c`.

PON is a **separate hardware block** with no coupling to switching or forwarding. Nearly every node here is read-only observation: did the ONU register, is optical power sane, has a register block left reset. Only two nodes are writable, and both are gated.

## state

`rtl9617c-pon/state` — `0400` read-only

**Purpose**: the PON overview page. Look here first for any PON problem.

**Content**:

| Item | Meaning |
|---|---|
| `mode` | Current PON mode: `epon` / `gpon` / `xgpon` / `xgspon`, set by hardware strapping and firmware, not changeable at runtime |
| `mpcp` | MPCP registration state machine stage (unregistered / RANGING / registered) |
| `ploam` | PLOAM state (capability negotiation done or not) |
| `onu_id` | Assigned ONU-ID (GPON) or LLID (EPON) |
| `omcc` | Whether the OMCC (OMCI channel) is ready |
| `llid` | Number of established logical links under EPON |

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/state
```

**Pitfalls**: `mode` cannot be changed through debugfs. Switching GPON/XGS-PON requires board configuration or hardware strapping.

## pdc

`rtl9617c-pon/pdc` — `0400` read-only

**Purpose**: PDC (Physical Downstream Channel) configuration and queue mapping. Downstream data arrives from the OLT and is distributed through PDC to the GEM/LLID queues.

**Content**: PDC channel enables, port mapping table, current queue bindings.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/pdc
```

**Pitfalls**: if downstream is dead but `state` says registered, check whether the PDC queue mapping is empty.

## puc

`rtl9617c-pon/puc` — `0400` read-only

**Purpose**: PUC (Physical Upstream Channel) state, including the four `queue_map_81bc` words (upstream queue to T-CONT/alloc-ID mapping).

**Content**: upstream channel enables, the four mapping words, per-queue allocation state.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/puc
```

**Pitfalls**: when upstream bandwidth is nearly zero, a mismatch between the PUC queue mapping and the alloc-IDs granted by the OLT is a common cause.

## mpcp

`rtl9617c-pon/mpcp` — `0400` read-only

**Purpose**: MPCP (Multi-Point Control Protocol) sublayer state: enables, registration registers, GATE/REPORT frame counters.

**Content**: MPCP enable, laser on/off state, registration attempts, received GATE/REPORT counts.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/mpcp
```

## ploam

`rtl9617c-pon/ploam` — `0400` read-only

**Purpose**: PLOAM (Physical Layer Operations, Administration and Maintenance) message statistics — the key node for "why won't it register".

**Content**:

| Item | Meaning |
|---|---|
| rx/tx counts | PLOAM messages received and sent |
| `mic_error` | MIC verification failures. Steady growth means key or sequence desynchronisation |
| Last received | `type` / `seq` / `len` / timestamp |
| Last sent | same |

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/ploam
```

**Pitfalls**: growing `mic_error` usually means the ONU key disagrees with the OLT (related to per-device keys), not an optical power problem.

## itu_paths

`rtl9617c-pon/itu_paths` — `0400` read-only

**Purpose**: ITU-T G.984 / G.9807 path (T-CONT / GEM port) table.

**Content**:

| Item | Meaning |
|---|---|
| `port0..1` | The two PWT (physical wrapper termination) channels |
| `cir/pir` indexes 0..7 | Alloc-ID range dedicated to OMCC |
| `cir/pir` indexes 8..255 | GEM port range, one path per GEM |

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/itu_paths
```

**Pitfalls**: a mis-mapped GEM port makes one service (say IPTV) fail while everything else works.

## xgpon

`rtl9617c-pon/xgpon` — `0400` read-only

**Purpose**: XG-PON / XGS-PON XGTC (XGEM Transmission Convergence) layer state.

**Content**: XGTC readiness, `alloc_valid`, XGTC control words, the `actp` (allocation control) word.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/xgpon
```

**Pitfalls**: meaningless in GPON mode; "not ready" there is normal.

## oam

`rtl9617c-pon/oam` — `0400` read-only

**Purpose**: EPON OAM sublayer state (MPCP plus OAM extensions).

**Content**: OAM enable, discovered OAM objects, link state.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/oam
```

**Pitfalls**: **only valid in EPON mode**. Empty under GPON/XGS-PON, which is not a fault.

## omci

`rtl9617c-pon/omci` — `0400` read-only

**Purpose**: OMCI/OMCC (ONU management control channel) state: readiness, bound GEM port, message counters.

**Content**: `omcc_ready`, GEM port number, rx/tx counts.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/omci
```

**Pitfalls**: with `omcc_ready=0` the OLT cannot provision anything, which appears as "registered but completely unable to get online". This is the first thing to check for that symptom.

## optical

`rtl9617c-pon/optical` — `0400` read-only

**Purpose**: optical module (BOSA) state from the `optical_status` register block.

**Content**: TX power, RX power, temperature, voltage, bias current, LOS (loss of signal) flag.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/optical
```

**Pitfalls**: RX power below roughly −27dBm means check the fibre and splitter before blaming the driver. When LOS is set, every other PON status is unreliable.

## serdes

`rtl9617c-pon/serdes` — `0400` read-only

**Purpose**: PON SerDes CSR snapshot: CDR lock, equaliser settings, error status.

**Content**: CSR values and lock flags.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/serdes
```

**Pitfalls**: without CDR lock, optical power can be fine yet no data arrives; such problems are usually hardware or soldering.

## irq

`rtl9617c-pon/irq` — `0400` read-only

**Purpose**: PON interrupt statistics: per-source trigger counts and a summary of the last event.

**Content**: counters per interrupt bit, last event time.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/irq
```

**Pitfalls**: one counter growing quickly (say RX error) indicates a physical-layer problem, not a configuration one.

## events

`rtl9617c-pon/events` — `0400` read-only

**Purpose**: a ring buffer of PON state transitions, enough to reconstruct when registration was lost.

**Per-line format**:

```
seq=12 t_ms=34567 mode=gpon ph=mpcp ev=register_done a=1 b=0 c=0
```

| Field | Meaning |
|---|---|
| `seq` | Monotonic event sequence, used to spot lost events |
| `t_ms` | Milliseconds since boot |
| `mode` | PON mode at that time |
| `ph` | Sublayer (mpcp/ploam/omci/optical …) |
| `ev` | Event name |
| `a`/`b`/`c` | Three auxiliary parameters whose meaning depends on the event |

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/events
tail -20 /sys/kernel/debug/rtl9617c-pon/events
```

**Pitfalls**: the buffer wraps, so a long-running box only shows the recent window; long-term observation needs your own polling.

## events_clear

`rtl9617c-pon/events_clear` — `0200` **write-only**

**Purpose**: clear the event ring so `seq` and content start fresh — convenient for "clear, then reproduce the failure once".

**What to write**: any non-empty content; the value is ignored.

**Examples**

```
echo 1 > /sys/kernel/debug/rtl9617c-pon/events_clear
```

**Pitfalls**: this is an ordinary write and does not need `debug_poke`. Old events are gone forever, so save them first:

```
cat /sys/kernel/debug/rtl9617c-pon/events > /tmp/pon_events.bak
```

## regs

`rtl9617c-pon/regs` — `0400` read-only

**Purpose**: register snapshot of the PON MAC, printed per block as `name: off=val ...`.

**Content**: current values per register block. Blocks not out of reset show `n/a (in reset)`.

**Examples**

```
cat /sys/kernel/debug/rtl9617c-pon/regs
grep 'in reset' /sys/kernel/debug/rtl9617c-pon/regs
```

**Pitfalls**: `n/a (in reset)` means power or clock is not up for that block, and other values read at that moment are equally unreliable.

## reg_write

`rtl9617c-pon/reg_write` — `0200` **write-only**, requires `debug_poke=1`

**Purpose**: write PON MAC block registers directly. **The riskiest command in this document.**

**Format**: `"%x %x"`, i.e. `offset value`, both hex (`0x` optional).

**Constraints**: the offset must be 4-byte aligned and below `PON_REG_MAX_OFFSET`; without `debug_poke=1` at load time every write returns `-EPERM`.

**Examples**

```
echo '0x10 0xdeadbeef' > /sys/kernel/debug/rtl9617c-pon/reg_write
```

**Pitfalls**:
- No locking, and no protection beyond the range check; a bad write can leave PON dead until reboot.
- Never bulk-write without a `regs` capture first.
- On production hardware, consider not compiling the node at all.

---

# Wireless

## pe_status

`ieee80211/phyX/pe_status` — `0444` read-only, no subcommands

**Purpose**: the Wi-Fi offload (WFO) status rtw89 adds for RTL9617C, confirming whether Wi-Fi traffic takes the hardware fast path. Injected by `package/kernel/mac80211/patches/rtl/106-wifi-rtw89-rtl9617c-wfo.patch`.

**Content**: Packet Engine (PE) offload enable state and the offloaded path/queue information.

**Examples**

```
ls /sys/kernel/debug/ieee80211/
cat /sys/kernel/debug/ieee80211/phy0/pe_status
```

**Pitfalls**: `phyX` numbering follows load order; don't hardcode `phy0` on multi-phy systems. This node lives under the mac80211 subtree, not the three SoC directories.

---

# Node quick reference

| Node | Path | Mode | Writable | One line |
|---|---|---|---|---|
| state | `4f4300000.ethernet/state` | 0400 | no | FE health and resource usage |
| flows | `4f4300000.ethernet/flows` | 0400 | no | Published flow snapshot |
| resources | `4f4300000.ethernet/resources` | 0400 | no | Resource bitmaps |
| mirror | `4f4300000.ethernet/mirror` | 0600 | yes | Port mirroring (private) |
| cls | `4f4300000.ethernet/cls` | 0600 | yes | L3 classifier / PBR / CIDR |
| mcast | `4f4300000.ethernet/mcast` | 0600 | yes | L2 multicast FIB |
| mcast_l3 | `4f4300000.ethernet/mcast_l3` | 0400 | no | L3 multicast state |
| napt6 | `4f4300000.ethernet/napt6` | 0600 | yes | IPv6 NAPT |
| tunnel | `4f4300000.ethernet/tunnel` | 0600 | yes | Tunnel/Dual pools |
| te_flow | `rtl9617c_te/te_flow` | 0600 | yes | Policer/WRED/PIE/DoS control |
| dos | `rtl9617c_te/dos` | 0600 | yes | 16 DoS checks |
| hostpol | `rtl9617c_te/hostpol` | 0600 | yes | Per-MAC rate limiting |
| audit | `rtl9617c_te/audit` | 0600 | yes | Per-group accounting |
| pie | `rtl9617c_te/pie` | 0600 | yes | PIE / queue management |
| storm | `rtl9617c_te/storm` | 0600 | yes | Flood suppression |
| specpkt | `rtl9617c_te/specpkt` | 0600 | yes | Special-packet actions |
| l2_cls | `rtl9617c_te/l2_cls` | 0600 | yes | L2 ACL |
| pfc | `rtl9617c_te/pfc` | 0600 | yes | 10G port PFC |
| shaper | `rtl9617c_te/shaper` | 0400 | no | Shaper state |
| state (PON) | `rtl9617c-pon/state` | 0400 | no | PON overview |
| pdc | `rtl9617c-pon/pdc` | 0400 | no | Downstream channel |
| puc | `rtl9617c-pon/puc` | 0400 | no | Upstream channel |
| mpcp | `rtl9617c-pon/mpcp` | 0400 | no | MPCP state |
| ploam | `rtl9617c-pon/ploam` | 0400 | no | PLOAM statistics |
| itu_paths | `rtl9617c-pon/itu_paths` | 0400 | no | GEM/T-CONT paths |
| xgpon | `rtl9617c-pon/xgpon` | 0400 | no | XGTC state |
| oam | `rtl9617c-pon/oam` | 0400 | no | EPON OAM |
| omci | `rtl9617c-pon/omci` | 0400 | no | OMCC readiness |
| optical | `rtl9617c-pon/optical` | 0400 | no | Optical power/temperature |
| serdes | `rtl9617c-pon/serdes` | 0400 | no | SerDes CSRs |
| irq | `rtl9617c-pon/irq` | 0400 | no | Interrupt counters |
| events | `rtl9617c-pon/events` | 0400 | no | Event ring |
| events_clear | `rtl9617c-pon/events_clear` | 0200 | yes | Clear the event ring |
| regs | `rtl9617c-pon/regs` | 0400 | no | Register snapshot |
| reg_write | `rtl9617c-pon/reg_write` | 0200 | yes | Direct register write (high risk) |
| pe_status | `ieee80211/phyX/pe_status` | 0444 | no | Wireless offload status |

---

# Notes

- Nothing here survives a reboot; persist by putting commands in a boot script.
- The driver rewrites related registers on link changes, VLAN/STP changes and flow updates, so hand-written values can be overwritten. That is architectural.
- Writes that change forwarding (`cls add`, `mire`, `l2_cls add`, `storm`, `specpkt`, `dos type`): record the original value and prepare a rollback first.
- PON writes (`reg_write`) carry the highest risk; lab devices only.
- All ranges come from the validation code in the driver, not from the full hardware capability; narrower limits may exist on some parts.
