# Command Reference

**Language:** English · [简体中文](../zh-Hans/command-reference.md) · [繁體中文](../zh-Hant/command-reference.md)

[Back to README](../../README.md)

Every node lives under `debugfs` at these fixed paths (the directory `4f4300000.ethernet` comes from the DTS node `ethernet@4f4300000`; confirm with `ls /sys/kernel/debug` on the device):

- FE forwarding engine: `/sys/kernel/debug/4f4300000.ethernet/`
- TE traffic engine: `/sys/kernel/debug/rtl9617c_te/`
- PON: `/sys/kernel/debug/rtl9617c-pon/`

Every write is "one command per write", so a shell redirect is enough:

```
echo '<command>' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

A failed write returns `-EINVAL` (bad arguments) or `-EPERM`/`-EOPNOTSUPP` (not permitted or unsupported by hardware); `dmesg` usually adds nothing.

## Module index

**FE**: [state](#state) · [flows](#flows) · [resources](#resources) · [mirror](#mirror) · [cls](#cls) · [mcast](#mcast) · [mcast_l3](#mcast_l3) · [napt6](#napt6) · [tunnel](#tunnel)

**TE**: [te_flow](#te_flow) · [dos](#dos) · [hostpol](#hostpol) · [audit](#audit)

**NI**: [pie](#pie) · [storm](#storm) · [specpkt](#specpkt) · [l2_cls](#l2_cls) · [pfc](#pfc) · [shaper](#shaper)

**PON**: [16 nodes](#pon)

**Wireless**: [pe_status](#pe_status)

---

# FE forwarding engine

## state

`/sys/kernel/debug/4f4300000.ethernet/state` — mode `0400` (read-only)

Global engine state and resource usage. The output contains `source_mac=used/total`, `interface=used/total`, `mtu=used/total`, `hash=used/total`, `counted=used/total`, per-queue `tx_acct[...]`/`rx_acct[...]` user counters, and a mirror summary line (`enabled=`, `mode=`, `arg0..2`, `len`, `ctrl`, `mirrored_flows`). Start here when hunting "table full / hash collision / port counter anomaly".

**Examples**

Everything at once:

```
cat /sys/kernel/debug/4f4300000.ethernet/state
```

Only the hash usage:

```
grep hash /sys/kernel/debug/4f4300000.ethernet/state
```

## flows

`/sys/kernel/debug/4f4300000.ethernet/flows` — mode `0400` (read-only)

Snapshot of every published flow, one per line:

```
cookie=1a2b in=lan1 out=lan3 hash=12 counter=5 cos=3 cos_set=1 proto=17 packets=42 bytes=9000 learned=1 deleting=0 pol=-1 host=1
```

`in`/`out` are interface names, `hash` is the FE hash slot, `pol`>0 means a TE policer is bound, `host` marks host/CPU flows. This is how you confirm a 5-tuple actually reached the hardware.

**Examples**

All flows:

```
cat /sys/kernel/debug/4f4300000.ethernet/flows
```

Count them:

```
wc -l < /sys/kernel/debug/4f4300000.ethernet/flows
```

Flows with a policer bound:

```
grep -v 'pol=-1' /sys/kernel/debug/4f4300000.ethernet/flows
```

## resources

`/sys/kernel/debug/4f4300000.ethernet/resources` — mode `0400` (read-only)

Occupancy detail for the hardware pools: source MAC table, interface table, MTU table, hash table, counted table, each with usage and allocation bitmap. Read-only diagnostic.

**Example**

```
cat /sys/kernel/debug/4f4300000.ethernet/resources
```

## mirror

`/sys/kernel/debug/4f4300000.ethernet/mirror` — mode `0600` (read-write)

Port mirroring. This is a **private** implementation; standard DSA `tc mirred` does nothing on this chip, you must use this node. Reading prints current state plus the four L2FE MIRE rules:

```
enabled=1 mode=selective arg0=2 arg1=0 arg2=0 len=128 ctrl=0x80000001 mirror_len=0x80 mirrored_flows=3
mire_ctrl=0x00000000 drop_src=0 keep_old=0 lspid_remap=0
mire[0] mode=ingress(1) lspid=2 ldpid=0 flowid=0 dst_ldpid=5 rx_mirror=0
```

Seven write commands (verbatim from the usage comment in `fe_main.c`):

| Command | Effect |
|---|---|
| `disable` | Clear the L3PE mirror registers |
| `raw <arg0> <arg1> <arg2>` | Write the three fields directly (arg0 6bit / arg1 3bit / arg2 8bit) |
| `port <arg0>` / `enable <arg0>` | Shorthand, arg0 only; values 16–23 return `-EINVAL` |
| `len <bytes>` | Mirror copy length (12bit) |
| `mode <global\|selective>` | Mirror all flows, or per-flow/CLS selectively |
| `flow <hash_index> <0\|1>` | Toggle MRR_EN on one published flow |
| `mire <sess 0..3> <off\|ingress\|egress> [src_ldpid] [dst_ldpid] [rx_mir]` | Program one L2FE MIRE rule; for `ingress` src is an lspid, for `egress` it is an ldpid |
| `mire-ctrl <drop_src> <keep_old> <lspid_remap>` | Three 0/1 switches |

**Examples**

Mirror lan2 traffic to lan4 (global first):

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

Set copy length to 128 bytes:

```
echo 'len 128' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

Mirror only one flow (find the hash in `flows` first):

```
echo 'mode selective' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'flow 12 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

One ingress MIRE rule (session 0, source lspid=2, destination ldpid=5):

```
echo 'mire 0 ingress 2 5' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

With RX mirroring:

```
echo 'mire 0 ingress 2 5 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

Clear session 0:

```
echo 'mire 0 off' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

Disable everything:

```
echo 'disable' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

## cls

`/sys/kernel/debug/4f4300000.ethernet/cls` — mode `0600` (read-write)

The L3 classifier (CLS) table, written straight into hardware rows. There are WAN and LAN profiles; besides user rows, rows 0..15 and 128..143 are reserved for tunnels. Reading prints `wan_rows=x/y lan_rows=x/y reserved_tunnel_rows=0..15,128..143` plus every rule field.

Commands:

| Command | Effect |
|---|---|
| `add <k=v ...>` | Add or overwrite a rule |
| `del <profile> <slot>` | Delete a slot (profile accepts `wan`/`lan`/`0`/`1`) |
| `flush [wan\|lan\|all]` | Bulk clear |

Keys accepted by `add` (full table from `cls_cmd_add`):

`profile` (wan/lan/0/1, default lan), `slot`/`id`, `type` (`full` forces a full key / `v6` / `v4` / `auto`), `pri` (0–15, lower wins), `rslt` (0–3), `override` (0/1; 1 forces rslt=3 and pri=15), `src`/`dst` (IPv4/IPv6 CIDR such as `10.0.0.0/8`), `proto`, `sport`, `dport` (ranges like `100-200`), `dscp`, `ecn`, `vid`, `lspid`, `frag`, `ttl1`, `mc`, `mac_sa`, `tcp_flags`, `action` (`drop`/`redirect`|`pbr`/`trap`/`qos`|`permit`|`mirror`), `ldpid` (`pe0`/`pe1`/`cpu0` or numeric), `deepq`, `continue`, `set_cos`, `set_dscp`, `pol1`, `pol2`, `pol3`, `mirror`, `dmac`, `smac`.

**Examples**

Drop UDP 53 from 10.1.2.0/24:

```
echo 'add profile=lan pri=5 src=10.1.2.0/24 proto=udp dport=53 action=drop' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Redirect TCP 1000-2000 from 192.168.1.10 to pe1 and set COS=5:

```
echo 'add profile=lan src=192.168.1.10/32 proto=tcp sport=1000-2000 action=redirect ldpid=pe1 set_cos=5' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Mirror by destination MAC:

```
echo 'add profile=lan dmac=aa:bb:cc:dd:ee:ff action=mirror' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Pin to slot 7 so rollback is easy:

```
echo 'add profile=lan slot=7 pri=15 proto=icmp action=trap' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Delete slot 7 of the lan profile:

```
echo 'del lan 7' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Flush all:

```
echo 'flush all' > /sys/kernel/debug/4f4300000.ethernet/cls
```

Show the table:

```
cat /sys/kernel/debug/4f4300000.ethernet/cls
```

## mcast

`/sys/kernel/debug/4f4300000.ethernet/mcast` — mode `0600` (read-write)

L2 multicast FIB (ARB MC): 64 FIB slots plus an MCGID bitmap allocator. Reading prints `ready=`, `last:`, `mce_hdr`, `mcgid bitmap`, `allocated`, each `mce N: mcgid= members=`, and `group <mac> vid= mcgid= ports=`.

Commands (verbatim from the usage comment):

| Command | Effect |
|---|---|
| `dump` | No-op; the read side is the dump |
| `alloc` | Allocate one software MCGID; the result is in `last:` |
| `free <mcgid>` | Drop one reference |
| `get <mcgid>` | Print that group's snapshot into `last:` |
| `set <mcgid> <w0> <w1> <w2>` | Write the 3 ARB MC FIB words for the group's only member |
| `member <mcgid> <idx> <w0> <w1> <w2>` | Write an explicit slot (idx<64) |
| `program <mcgid> <mask> <w0> <w1> <w2>` | Rebuild the port mask (64-bit hex) and write 3 words |
| `program-ports <mcgid> <mask>` | Rebuild the port mask only |

**Examples**

Allocate a group:

```
echo 'alloc' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

Set member words for the returned mcgid (say 5):

```
echo 'set 5 0x00000001 0x00000002 0x00000003' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

Port mask bits 0 and 2 for group 5:

```
echo 'program-ports 5 0x5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

Write explicit slot 3:

```
echo 'member 5 3 0x11 0x22 0x33' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

Inspect:

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast
```

Release:

```
echo 'free 5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

## mcast_l3

`/sys/kernel/debug/4f4300000.ethernet/mcast_l3` — mode `0400` (read-only)

L3 multicast state (IGMP/MLD proxy and MFC offload). The first line is `enabled= mcast_hw= routes= learned= updates= rejects= drops=`, followed by `vif`, `mfc v4/v6` and `flow v4/v6` details. Read-only.

**Examples**

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

Just the route count:

```
head -1 /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

## napt6

`/sys/kernel/debug/4f4300000.ethernet/napt6` — mode `0600` (read-write)

IPv6 NAPT (NAPT66) action template and 64-bit prefix table. Off by default, gated by the module parameter `napt6_enable`; only `dump` works while disabled.

| Command | Effect |
|---|---|
| `dump` | No-op; the read side prints |
| `pack` | Re-pack from the internal decode and verify a 12-word round trip |
| `action-raw <48-byte hex>` | Load 12 action words directly (96 hex chars; spaces/colons allowed) |
| `prefix-add <u64 prefix>` | Add a prefix, return its index |
| `prefix-del <idx>` | Delete a prefix |
| `prefix-get <idx>` | Read back prefix and reference count |

**Examples**

Read state:

```
cat /sys/kernel/debug/4f4300000.ethernet/napt6
```

Round-trip self check:

```
echo 'pack' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

Add a prefix:

```
echo 'prefix-add 0x0000000000000001' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

Read prefix 0:

```
echo 'prefix-get 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

Delete prefix 0:

```
echo 'prefix-del 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

## tunnel

`/sys/kernel/debug/4f4300000.ethernet/tunnel` — mode `0600` (read-write)

L3 tunnel/Dual pools (DS-Lite, 6RD, MAP-T, VXLAN, L2TP/PPTP): content / control / FMR slots plus the EIF hash table. The first line is `ready= dual_hdr= ecn_check= 6rd_remap=(pre,suf) mapt=(pre,fmr,drf) vxlan_sport=a..b vxlan_dport0= last:`, followed by the three bitmaps, per-slot `owner/type`, EIF hash slots and physical rows.

| Command | Effect |
|---|---|
| `dump` | No-op |
| `content-alloc` / `control-alloc` / `fmr-alloc` | Allocate a slot, return its index |
| `content-free N` / `control-free N` / `fmr-free N` | Free |
| `content-get N` / `control-get N` / `fmr-get N` | Read back and format into `last:` |
| `content-raw N <hex>` | Write 16 content words directly |
| `control-raw N <w0..w15>` | Write 16 control words (decimal or 0x) |
| `control-set N <type>` | Change only the type field |
| `fmr-set N <prefix_hi> <prefix_lo> <word2>` | Write three FMR words |
| `eif-alloc N <param>` / `eif-free N` / `eif N` | Allocate/free an EIF hash slot, or look up its physical row |
| `vxlan-dport N <port>` | Set a VXLAN destination-port entry |
| `vxlan-sport-range N <max>` | Set the source-port range N..max |
| `ecn-check 0\|1` | Toggle ECN checking |
| `6rd-remap 0\|1 [pre] [suf]` | 6RD address remap, pre 0–31, suf 0–63 |
| `mapt-cfg <32\|40\|48\|56\|64\|96> [fmr] [drf]` | MAP-T prefix length and FMR index |

`control-set` type names: `ds-lite` (alias `IP4INIP6`), `6rd`, `mapt` (alias `MAP-T`), `vxlan`, `l2tp`, `pptp`.

**Examples**

Inspect resources:

```
cat /sys/kernel/debug/4f4300000.ethernet/tunnel
```

Allocate a control slot (suppose it returns 3):

```
echo 'control-alloc' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

Tag it as VXLAN:

```
echo 'control-set 3 vxlan' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

Set VXLAN destination port 4789 (slot 0):

```
echo 'vxlan-dport 0 4789' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

Source-port range 10000..20000:

```
echo 'vxlan-sport-range 10000 20000' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

Enable ECN checking:

```
echo 'ecn-check 1' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

Configure MAP-T with a 32-bit prefix:

```
echo 'mapt-cfg 32 0 0' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

Free it:

```
echo 'control-free 3' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

---

# TE traffic engine

## te_flow

`/sys/kernel/debug/rtl9617c_te/te_flow` — mode `0600` (read-write)

TE-side policers, aggregation groups, WRED profiles/bindings/AFGS, PIE and the DoS master switch. Reading exports all slot state.

| Command | Effect |
|---|---|
| `dump` | No-op; the read side prints |
| `policer <slot> <cir_kbps> <pir_kbps> <cbs> <pbs>` | Configure a per-flow policer (allocates if absent) |
| `policer-free <slot>` | Free |
| `grp <slot> <cir> <pir> <cbs> <pbs>` | Configure a group policer |
| `grp-free <slot>` | Free the group |
| `wred <queue> <profile> [field\|all]` | Bind a WRED profile to a queue field (or all) |
| `wred-prof <profile> <w0..w7>` | Write 8 profile words directly |
| `wred-dump <profile>` | Dump one profile (goes to dmesg) |
| `wred-ctrl <0\|1> [ecn]` | WRED master switch, optionally with ECN; enabling WRED switches away from PIE |
| `wred-cfg <fast_decay 0\|1> <weight 0..15> [sel_worst 0\|1]` | AFGS decay parameters |
| `wred-afgs <idx> <depth> [depth_eq1]` | Write one AFGS entry |
| `pie <port> <value>` | Write the PIE/WRED port-enable word verbatim |
| `dos on\|off` | DoS engine master switch |

**Examples**

100M/200M policer on flow slot 3, CBS/PBS zero:

```
echo 'policer 3 100000 200000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Group 1:

```
echo 'grp 1 500000 500000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Enable WRED and ECN:

```
echo 'wred-ctrl 1 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Queue 0 binds profile 2 (default field only):

```
echo 'wred 0 2' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Queue 0, all fields:

```
echo 'wred 0 2 all' > /sys/kernel/debug/rtl9617c_te/te_flow
```

AFGS weight 8 with fast decay:

```
echo 'wred-cfg 1 8' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Enable DoS:

```
echo 'dos on' > /sys/kernel/debug/rtl9617c_te/te_flow
```

Show everything:

```
cat /sys/kernel/debug/rtl9617c_te/te_flow
```

## dos

`/sys/kernel/debug/rtl9617c_te/dos` — mode `0600` (read-write)

DoS detection table: 16 attack types, each with an independent enable and hardware action (drop / trap to CPU).

Type names (full table from `te_dos_type_name`):

`icmp_flood` · `fin_flood` · `syn_flood` · `syn_with_data` · `udp_bomb` · `ping_of_death` · `icmp_fragment` · `tcp_frag_error` · `tcp_short_hdr` · `syn1024` · `null_scan` · `xma_scan` · `syn_fin_scan` · `blat_attacks` · `land_attacks` · `smac_eq_dmac`

| Command | Effect |
|---|---|
| `dump` | No-op; the read side prints |
| `type <name> on\|drop\|trap\|off` | One L3 type: `on`/`drop` drops in hardware, `trap` sends to CPU, `off` disables |
| `l2-type <name> on\|drop\|trap\|off` | Same for L2 types |
| `type-en <value>` / `l2-type-en <value>` | Write the type enable bitmap directly |
| `th <type> <value>` | Write the threshold (candidate 9-bit field) |
| `l2-th <type> <value>` | L2 threshold |
| `pol-id <type> <value>` | Write the L3 policy id (L2 has no such field and returns `-EOPNOTSUPP`) |
| `port-mask <mask>` / `l2-port-mask <mask>` | Port mask (64-bit) |
| `trap <field> <value>` / `l2-trap <field> <value>` | Trap event fields: `ldpid`, `cos`, `keep`, `t0`–`t5` |
| `drop <field> <value>` | Drop event fields |
| `flood` / `l2-flood` | No-op; counters appear in the read-side dump |
| `flood-clear` / `l2-flood-clear` | Clear flood counters |
| `flood-unit <value>` / `l2-flood-unit <value>` | Set the flood counter unit |
| `l3-raw <w0..wN>` / `l2-raw <w0..wN>` | Load the whole table with 32-bit words |
| `l3-blit <mask> <w0..wN>` / `l2-blit <mask> <w0..wN>` | Masked whole-table write |

**Examples**

Enable SYN flood and trap to CPU:

```
echo 'type syn_flood trap' > /sys/kernel/debug/rtl9617c_te/dos
```

Disable ICMP flood:

```
echo 'type icmp_flood off' > /sys/kernel/debug/rtl9617c_te/dos
```

SYN flood threshold 200:

```
echo 'th syn_flood 200' > /sys/kernel/debug/rtl9617c_te/dos
```

Trap event ldpid 16:

```
echo 'trap ldpid 16' > /sys/kernel/debug/rtl9617c_te/dos
```

Only ports 0, 1 and 2 participate:

```
echo 'port-mask 0x7' > /sys/kernel/debug/rtl9617c_te/dos
```

Clear flood counters:

```
echo 'flood-clear' > /sys/kernel/debug/rtl9617c_te/dos
```

Inspect:

```
cat /sys/kernel/debug/rtl9617c_te/dos
```

## hostpol

`/sys/kernel/debug/rtl9617c_te/hostpol` — mode `0600` (read-write)

Host policy table: per-MAC ingress/egress dual-vector rate limiting. Reading dumps entries and MIB.

| Command | Effect |
|---|---|
| `dump` | No-op |
| `add <mac> <ingress> <egress> [ivm egm]` | Add an entry; the optional pair is the meter number (`0` = auto) |
| `del <mac>` | Delete |
| `lookup <mac>` | Query ingress/egress limits and binding state |
| `mib` | Dump counters |
| `mib-clear` | Clear counters |

**Examples**

Limit aa:bb:cc:dd:ee:ff to 100/200 up/down:

```
echo 'add aa:bb:cc:dd:ee:ff 100 200' > /sys/kernel/debug/rtl9617c_te/hostpol
```

Query:

```
echo 'lookup aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
```

Delete:

```
echo 'del aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
```

Counters:

```
cat /sys/kernel/debug/rtl9617c_te/hostpol
```

## audit

`/sys/kernel/debug/rtl9617c_te/audit` — mode `0600` (read-write)

Audit / per-group accounting (per-group rx/tx statistics with pol2 rate limiting).

| Command | Effect |
|---|---|
| `enable 0\|1` | Master switch |
| `name <group> <label>` | Name a group (group 1..N-1) |
| `rate <group> <ul_kbps> <dl_kbps>` | Set rates |
| `rate-clear` | Clear all rates |
| `clear [group]` | Clear MIB (all groups when omitted) |
| `mode 0\|1` | Switch pol2 configuration mode |
| `pol1_dummy 0\|1` | Debug pol1 placeholder |

**Examples**

Enable auditing:

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/audit
```

Name group 2 "lan":

```
echo 'name 2 lan' > /sys/kernel/debug/rtl9617c_te/audit
```

10M/20M for group 2:

```
echo 'rate 2 10000 20000' > /sys/kernel/debug/rtl9617c_te/audit
```

Clear group 2 counters:

```
echo 'clear 2' > /sys/kernel/debug/rtl9617c_te/audit
```

Inspect:

```
cat /sys/kernel/debug/rtl9617c_te/audit
```

---

# NI / L2 security / QoS

## pie

`/sys/kernel/debug/rtl9617c_te/pie` — mode `0600` (read-write)

L3TE PIE / queue management (8 ports, 64 VOQs, multiple buffer pools). Mutually exclusive with WRED: enabling PIE clears `WRED_EN` and sets `CM_SEL_PIE`.

| Command | Effect |
|---|---|
| `reset` | Reset the PIE hardware |
| `enable 0\|1` | Master switch |
| `port <dir 0\|1> <ldpid> <0\|1>` | Per-direction per-port enable |
| `map <lpid> <cos> <pvoq> <0\|1>` | VOQ mapping |
| `target <v\|all> <p\|all> <tgt> [lo] [hi] [brst]` | Latency target / low-high thresholds / burst reset; `all` means the whole range |
| `rate <v\|all> <mbps> [peak_mbps]` | Service and peak rate |
| `pool <p> <buff> <a> <b> <ceil> <qfull> <burst> <mean>` | Buffer pool parameters (8, fixed order) |
| `aqm <mid> <big> [inter]` | AQM mid/large thresholds and interval |
| `ecn 0\|1` | ECN marking |

**Examples**

Enable PIE:

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/pie
```

Logical port 8, COS 3 to VOQ 5:

```
echo 'map 8 3 5 1' > /sys/kernel/debug/rtl9617c_te/pie
```

All VOQs, all pools: latency target 5000, burst 100:

```
echo 'target all all 5000 0 0 100' > /sys/kernel/debug/rtl9617c_te/pie
```

All VOQs: 1000Mbps service, 2000Mbps peak:

```
echo 'rate all 1000 2000' > /sys/kernel/debug/rtl9617c_te/pie
```

Pool 0 (buff=64, a=32, b=512, ceil=0x0fffffff, qfull=1000, burst=200, mean=8):

```
echo 'pool 0 64 32 512 268435455 1000 200 8' > /sys/kernel/debug/rtl9617c_te/pie
```

AQM thresholds:

```
echo 'aqm 128 2048' > /sys/kernel/debug/rtl9617c_te/pie
```

Enable ECN:

```
echo 'ecn 1' > /sys/kernel/debug/rtl9617c_te/pie
```

Reset:

```
echo 'reset' > /sys/kernel/debug/rtl9617c_te/pie
```

## storm

`/sys/kernel/debug/rtl9617c_te/storm` — mode `0600` (read-write)

L2 broadcast/multicast/unknown-unicast flood suppression, backed by L2TE policers.

| Command | Effect |
|---|---|
| `l2 set <port> <type> <rate> [mode] [burst]` | Rate limit per port and type |
| `l2 clear <port> <type>` | Clear |
| `l3 set <slot 0..7> <rate> [mode] [burst]` | Rate limit by L3 slot |
| `l3 clear <slot>` | Clear |
| `agr set <grp 0..7> <rate> [mode] [burst]` | Rate limit by aggregation group |
| `agr clear <grp>` | Clear |
| `reset` | Reset everything |

`<type>` is `uuc` (same as `dlf`), `umc`, or `bc` (same as `bcast`). `mode` defaults to `pps`; write `bps` for bandwidth units. `rate` must be non-zero.

**Examples**

Cap lan3 (port 3) broadcast at 1000 pps, burst 100:

```
echo 'l2 set 3 bc 1000 pps 100' > /sys/kernel/debug/rtl9617c_te/storm
```

Cap port 3 unknown unicast at 5Mbps:

```
echo 'l2 set 3 uuc 5000 bps' > /sys/kernel/debug/rtl9617c_te/storm
```

Clear port 3 multicast limiting:

```
echo 'l2 clear 3 umc' > /sys/kernel/debug/rtl9617c_te/storm
```

L3 slot 2 at 2000 pps:

```
echo 'l3 set 2 2000' > /sys/kernel/debug/rtl9617c_te/storm
```

Aggregation group 0 at 3000 pps:

```
echo 'agr set 0 3000' > /sys/kernel/debug/rtl9617c_te/storm
```

Reset everything:

```
echo 'reset' > /sys/kernel/debug/rtl9617c_te/storm
```

## specpkt

`/sys/kernel/debug/rtl9617c_te/specpkt` — mode `0600` (read-write)

Special-packet handling (OAM/MPCP/UDF and friends). The code hard-isolates them: `spb=7` and the EFM-OAM/MPCP/UDF0 types cannot be rewritten (they return `-EPERM`) so PON registration is never broken.

| Command | Effect |
|---|---|
| `l2 set <spb 1..6> <type 0..31> <fwd\|trap\|drop\|limit> [cos] [agr]` | L2 special-packet action |
| `l3 set <tbl 0\|1> <type 0..63> <off\|fwd\|trap\|drop\|limit> [ldpid] [cos] [pol] [grp] [mrr]` | L3 special-packet action |
| `arp_filter off` or `arp_filter on <ip> <mask>` | ARP filtering |

**Examples**

Drop L2 spb=2, type=5:

```
echo 'l2 set 2 5 drop' > /sys/kernel/debug/rtl9617c_te/specpkt
```

Trap to CPU with COS 4:

```
echo 'l2 set 2 5 trap 4' > /sys/kernel/debug/rtl9617c_te/specpkt
```

Rate limit that class (aggregation group 1):

```
echo 'l2 set 2 5 limit 0 1' > /sys/kernel/debug/rtl9617c_te/specpkt
```

L3 table 0, type 12 to ldpid 3:

```
echo 'l3 set 0 12 trap 3' > /sys/kernel/debug/rtl9617c_te/specpkt
```

ARP filtering, allow only 192.168.1.0/24:

```
echo 'arp_filter on 192.168.1.0 255.255.255.0' > /sys/kernel/debug/rtl9617c_te/specpkt
```

Turn it off:

```
echo 'arp_filter off' > /sys/kernel/debug/rtl9617c_te/specpkt
```

## l2_cls

`/sys/kernel/debug/rtl9617c_te/l2_cls` — mode `0600` (read-write)

L2 ACL: 32 slots, 1..31 usable (slot 0 is reserved). Reading exports the rule table.

| Command | Effect |
|---|---|
| `add <slot 1..31> <k=v ...>` | Add a rule |
| `del <slot>` | Delete a rule |
| `clear` | Clear all |

Keys accepted by `add`: `mac_da`, `mac_sa`, `vid` (0–4095), `ethtype` (consumes an ethtype encoding entry), `spcl` (special-packet code 0–31), `ip_sa`/`ip_da` (with `/prefix` such as `10.0.0.0/24`), `proto`, `dport`, `sport`, `action` (`drop`/`trap`/`permit`, default `drop`), `cos`, `pol` (<512), `grp` (<8).

**Examples**

Drop VID 100:

```
echo 'add 3 vid=100 action=drop' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

Permit everything from aa:bb:cc:dd:ee:01:

```
echo 'add 4 mac_sa=aa:bb:cc:dd:ee:01 action=permit' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

Send ethtype 0x0806 (ARP) to policer 5:

```
echo 'add 5 ethtype=0x0806 pol=5 action=trap' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

Delete slot 3:

```
echo 'del 3' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

Clear:

```
echo 'clear' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

## pfc

`/sys/kernel/debug/rtl9617c_te/pfc` — mode `0600` (read-write)

802.1Qbb PFC on XGE6 (the 10G port). Mutually exclusive with 802.3x Pause; enabling PFC clears Pause. Requires port6 to exist, otherwise returns `-EOPNOTSUPP`.

| Command | Effect |
|---|---|
| `on` / `1` | Enable TX+RX PFC |
| `off` / `0` | Disable both |
| `tx` | TX only |
| `rx` | RX only |

**Examples**

Enable PFC:

```
echo 'on' > /sys/kernel/debug/rtl9617c_te/pfc
```

RX only:

```
echo 'rx' > /sys/kernel/debug/rtl9617c_te/pfc
```

Disable:

```
echo 'off' > /sys/kernel/debug/rtl9617c_te/pfc
```

Inspect:

```
cat /sys/kernel/debug/rtl9617c_te/pfc
```

## shaper

`/sys/kernel/debug/rtl9617c_te/shaper` — mode `0400` (read-only)

L2TE/L3TE shaper state: first line `l2te_glb=... (shaper_en=..) l3te_glb=...`, second line `l2te_ipg=.. sel=.. l3te_ipg=.. sel=.. lan_dq_bufs=..`, then per-queue shaping parameters. **Read-only**; change rates through `tc`/`pie`/`te_flow policer`.

**Examples**

```
cat /sys/kernel/debug/rtl9617c_te/shaper
```

Only the global lines:

```
head -2 /sys/kernel/debug/rtl9617c_te/shaper
```

---

# PON

Directory `/sys/kernel/debug/rtl9617c-pon/`. Except `events_clear` and `reg_write`, everything is `0400` read-only diagnostics. PON is separate hardware from switching; this is observation only.

| Node | Content |
|---|---|
| `state` | Current PON mode (epon/gpon/xgpon/xgspon), MPCP registration, PLOAM state, ONU ID, OMCC readiness, LLID count |
| `pdc` | PDC (downstream) channel state and queue mapping |
| `puc` | PUC (upstream) channel state, the four `queue_map_81bc` words |
| `mpcp` | MPCP registers/enable/registration frame counters |
| `ploam` | PLOAM rx/tx counters, MIC errors, last rx/tx message type/seq/len/time |
| `itu_paths` | ITU-T G.984/G.9807 path table: port0..1=pvt, cir/pir indexes 0..7=omcc, 8..255=gem |
| `xgpon` | XGTC readiness, alloc_valid, XGTC ctrl/actp words |
| `oam` | EPON OAM state (valid in EPON mode only) |
| `omci` | OMCI/OMCC readiness and GEM port |
| `optical` | Optical module state (`optical_status` block registers) |
| `serdes` | SerDes CSR state |
| `irq` | PON interrupt statistics and last event |
| `events` | Ring-buffer events, each line `seq= t_ms= mode= ph= ev= a= b= c=` |
| `events_clear` | `0200` write-only, clears the event ring |
| `regs` | Per-window register dump (`name: off=val ...`); blocks not ready print `n/a (in reset)` |
| `reg_write` | `0200` write-only, writes MAC-block registers; **requires `debug_poke=1` at load time** |

`reg_write` format is `"%x %x"` (offset value); the offset must be 4-byte aligned and below `PON_REG_MAX_OFFSET`.

**Examples**

PON mode and registration state:

```
cat /sys/kernel/debug/rtl9617c-pon/state
```

PLOAM traffic:

```
cat /sys/kernel/debug/rtl9617c-pon/ploam
```

Recent events:

```
cat /sys/kernel/debug/rtl9617c-pon/events
```

Clear events (plain 0200 write, no `debug_poke` needed):

```
echo 1 > /sys/kernel/debug/rtl9617c-pon/events_clear
```

Register windows:

```
cat /sys/kernel/debug/rtl9617c-pon/regs
```

Write a register (confirm the module loaded with `debug_poke=1`, otherwise `-EPERM`):

```
echo '0x10 0xdeadbeef' > /sys/kernel/debug/rtl9617c-pon/reg_write
```

---

# Wireless

## pe_status

`/sys/kernel/debug/ieee80211/phyX/pe_status` — mode `0444` (read-only)

The Wi-Fi offload (WFO) status node rtw89 adds for RTL9617C, injected by `106-wifi-rtw89-rtl9617c-wfo.patch`. Reports the current Packet Engine offload state, so you can tell whether Wi-Fi traffic really takes the hardware fast path. Replace `phyX` with the real phy index.

**Examples**

Find the phy index:

```
ls /sys/kernel/debug/ieee80211/
```

Read the state:

```
cat /sys/kernel/debug/ieee80211/phy0/pe_status
```

---

# Notes

- Everything here is `debugfs`: not persistent, gone after reboot. Persist by putting commands in a boot script.
- The driver rewrites some registers on link changes and when VLAN/STP is applied, so hand-written values can be overwritten. That is architectural, not a bug.
- Writes that change forwarding (`cls add`, `mire`, `l2_cls add`, `storm`, `specpkt`): record the original value and prepare a rollback first.
- PON writes (`reg_write`) carry the highest risk; lab devices only.
