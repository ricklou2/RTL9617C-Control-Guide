# 命令参考

**语言:** [English](../en/command-reference.md) · 简体中文 · [繁體中文](../zh-Hant/command-reference.md)

[返回 README](../../README.zh-Hans.md)

每个节点都写在 `debugfs` 里，路径固定如下（目录名 `4f4300000.ethernet` 来自 DTS 的 `ethernet@4f4300000`，以实机 `ls /sys/kernel/debug` 为准）：

- FE 转发引擎：`/sys/kernel/debug/4f4300000.ethernet/`
- TE 流量引擎：`/sys/kernel/debug/rtl9617c_te/`
- PON：`/sys/kernel/debug/rtl9617c-pon/`

所有写命令都是「一次 write 一条命令」，用 shell 重定向即可：

```
echo '<命令>' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

写失败返回 `-EINVAL`（参数错）或 `-EPERM`/`-EOPNOTSUPP`（硬件不支持/被禁止），`dmesg` 里一般没有额外提示。

## 模块导航

**FE**：[state](#state) · [flows](#flows) · [resources](#resources) · [mirror](#mirror) · [cls](#cls) · [mcast](#mcast) · [mcast_l3](#mcast_l3) · [napt6](#napt6) · [tunnel](#tunnel)

**TE**：[te_flow](#te_flow) · [dos](#dos) · [hostpol](#hostpol) · [audit](#audit)

**NI**：[pie](#pie) · [storm](#storm) · [specpkt](#specpkt) · [l2_cls](#l2_cls) · [pfc](#pfc) · [shaper](#shaper)

**PON**：[state 等 16 项](#pon)

**无线**：[pe_status](#pe_status)

---

# FE 转发引擎

## state

`/sys/kernel/debug/4f4300000.ethernet/state` — 权限 `0400`（只读）

FE 引擎的全局状态与资源占用总览，输出包含 `source_mac=已用/总数`、`interface=已用/总数`、`mtu=已用/总数`、`hash=已用/总数`、`counted=已用/总数`，以及每条 TX/RX 队列的 `tx_acct[...]`/`rx_acct[...]` 用户计数和镜像汇总行（`enabled=`、`mode=`、`arg0..2`、`len`、`ctrl`、`mirrored_flows`）。排查「流表满 / hash 冲突 / 端口计数异常」时先看这里。

**示例**

一次性看全部：

```
cat /sys/kernel/debug/4f4300000.ethernet/state
```

只看 hash 使用率：

```
grep hash /sys/kernel/debug/4f4300000.ethernet/state
```

## flows

`/sys/kernel/debug/4f4300000.ethernet/flows` — 权限 `0400`（只读）

当前所有已发布流的快照，每行一条，格式形如：

```
cookie=1a2b in=lan1 out=lan3 hash=12 counter=5 cos=3 cos_set=1 proto=17 packets=42 bytes=9000 learned=1 deleting=0 pol=-1 host=1
```

`in`/`out` 是网卡名，`hash` 是 FE hash 槽位，`pol`>0 表示绑定了 TE policer，`host` 表示主机/CPU 相关流。确认某条五元组是否真的进了硬件，就看这一行。

**示例**

看全部流：

```
cat /sys/kernel/debug/4f4300000.ethernet/flows
```

统计流数量：

```
wc -l < /sys/kernel/debug/4f4300000.ethernet/flows
```

挑出绑了 policer 的流：

```
grep -v 'pol=-1' /sys/kernel/debug/4f4300000.ethernet/flows
```

## resources

`/sys/kernel/debug/4f4300000.ethernet/resources` — 权限 `0400`（只读）

硬件资源池的占用明细：source MAC 表、interface 表、MTU 表、hash 表、counted 表各自的使用量与分配位图。属于只读诊断，不可写。

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/resources
```

## mirror

`/sys/kernel/debug/4f4300000.ethernet/mirror` — 权限 `0600`（读写）

端口镜像。这是**私有实现**，标准 DSA 的 `tc mirred` 在这颗芯片上不生效，必须走这个节点。读操作打印当前镜像状态与 4 条 L2FE MIRE 规则：

```
enabled=1 mode=selective arg0=2 arg1=0 arg2=0 len=128 ctrl=0x80000001 mirror_len=0x80 mirrored_flows=3
mire_ctrl=0x00000000 drop_src=0 keep_old=0 lspid_remap=0
mire[0] mode=ingress(1) lspid=2 ldpid=0 flowid=0 dst_ldpid=5 rx_mirror=0
```

写命令共 7 条（源码 `fe_main.c` 的 usage 注释原文）：

| 命令 | 作用 |
|---|---|
| `disable` | 清空 L3PE 镜像寄存器 |
| `raw <arg0> <arg1> <arg2>` | 直接写三个字段（arg0 6bit / arg1 3bit / arg2 8bit） |
| `port <arg0>` 或 `enable <arg0>` | 简写，只设 arg0；arg0 落在 16–23 段会返回 `-EINVAL` |
| `len <bytes>` | 镜像拷贝长度（12bit） |
| `mode <global\|selective>` | 全局镜像所有流，还是按流/CLS 选择性镜像 |
| `flow <hash_index> <0\|1>` | 对某条已发布流单独开关 MRR_EN |
| `mire <sess 0..3> <off\|ingress\|egress> [src_ldpid] [dst_ldpid] [rx_mir]` | 配一条 L2FE MIRE 规则；`ingress` 时 src 是 lspid，`egress` 时 src 是 ldpid |
| `mire-ctrl <drop_src> <keep_old> <lspid_remap>` | 三个 0/1 开关 |

**示例**

把 lan2 的流量镜像到 lan4（先全局）：

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

设置拷贝长度 128 字节：

```
echo 'len 128' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

只镜像其中一条流（先 `cat flows` 找 hash）：

```
echo 'mode selective' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'flow 12 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

配一条入口 MIRE 规则（会话 0，源 lspid=2，目的 ldpid=5）：

```
echo 'mire 0 ingress 2 5' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

带 RX 镜像：

```
echo 'mire 0 ingress 2 5 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

清掉会话 0：

```
echo 'mire 0 off' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

全部关闭：

```
echo 'disable' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

## cls

`/sys/kernel/debug/4f4300000.ethernet/cls` — 权限 `0600`（读写）

L3 分类器（CLS）规则表，直写硬件行。分成 WAN / LAN 两个 profile，user 行之外还有 0..15、128..143 被 tunnel 保留。读操作打印 `wan_rows=x/y lan_rows=x/y reserved_tunnel_rows=0..15,128..143` 以及每条规则的完整字段。

命令：

| 命令 | 作用 |
|---|---|
| `add <k=v ...>` | 新增/覆盖一条规则 |
| `del <profile> <slot>` | 删除指定 profile 的 slot（profile 可写 `wan`/`lan`/`0`/`1`） |
| `flush [wan\|lan\|all]` | 批量清空 |

`add` 支持的键（源码 `cls_cmd_add` 全表）：

`profile`（wan/lan/0/1，默认 lan）、`slot`／`id`（槽位）、`type`（`full` 强制完整键 / `v6` / `v4` / `auto`）、`pri`（0–15，越小越优先）、`rslt`（0–3）、`override`（0/1，置 1 会强制 rslt=3 且 pri=15）、`src`／`dst`（IPv4/IPv6 CIDR，如 `10.0.0.0/8`）、`proto`、`sport`、`dport`（支持 `100-200` 区间）、`dscp`、`ecn`、`vid`、`lspid`、`frag`、`ttl1`、`mc`、`mac_sa`、`tcp_flags`、`action`（`drop`/`redirect`｜`pbr`/`trap`/`qos`｜`permit`｜`mirror`）、`ldpid`（`pe0`/`pe1`/`cpu0` 或数字）、`deepq`、`continue`、`set_cos`、`set_dscp`、`pol1`、`pol2`、`pol3`、`mirror`、`dmac`、`smac`。

**示例**

丢弃来自 10.1.2.0/24 的 UDP 53：

```
echo 'add profile=lan pri=5 src=10.1.2.0/24 proto=udp dport=53 action=drop' > /sys/kernel/debug/4f4300000.ethernet/cls
```

把源 192.168.1.10 的 TCP 1000-2000 重定向到 pe1，并改 COS=5：

```
echo 'add profile=lan src=192.168.1.10/32 proto=tcp sport=1000-2000 action=redirect ldpid=pe1 set_cos=5' > /sys/kernel/debug/4f4300000.ethernet/cls
```

按目的 MAC 镜像：

```
echo 'add profile=lan dmac=aa:bb:cc:dd:ee:ff action=mirror' > /sys/kernel/debug/4f4300000.ethernet/cls
```

指定固定槽位 7 写（便于回滚定位）：

```
echo 'add profile=lan slot=7 pri=15 proto=icmp action=trap' > /sys/kernel/debug/4f4300000.ethernet/cls
```

删掉 lan profile 的第 7 槽：

```
echo 'del lan 7' > /sys/kernel/debug/4f4300000.ethernet/cls
```

清空全部：

```
echo 'flush all' > /sys/kernel/debug/4f4300000.ethernet/cls
```

看规则表：

```
cat /sys/kernel/debug/4f4300000.ethernet/cls
```

## mcast

`/sys/kernel/debug/4f4300000.ethernet/mcast` — 权限 `0600`（读写）

L2 组播 FIB 表（ARB MC）。64 个 FIB 槽位 + MCGID 位图分配器。读操作打印 `ready=`、`last:`、`mce_hdr`、`mcgid bitmap`、`allocated`、每个 `mce N: mcgid= members=`、以及 `group <mac> vid= mcgid= ports=`。

命令（源码 usage 注释原文）：

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，读侧才是 dump |
| `alloc` | 申请一个软件 MCGID，结果看 `last:` |
| `free <mcgid>` | 释放一个引用 |
| `get <mcgid>` | 把该组的快照打回 `last:` |
| `set <mcgid> <w0> <w1> <w2>` | 直接写该组唯一成员的 3 个 ARB MC FIB 字 |
| `member <mcgid> <idx> <w0> <w1> <w2>` | 写指定槽位（idx<64） |
| `program <mcgid> <mask> <w0> <w1> <w2>` | 重建端口掩码（64bit 十六进制）并写 3 个字 |
| `program-ports <mcgid> <mask>` | 只重建端口掩码 |

**示例**

申请一个组：

```
echo 'alloc' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

用返回的 mcgid（假设是 5）设置成员字：

```
echo 'set 5 0x00000001 0x00000002 0x00000003' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

把组 5 的端口掩码设为 bit0/bit2：

```
echo 'program-ports 5 0x5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

写指定槽位 3：

```
echo 'member 5 3 0x11 0x22 0x33' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

查看：

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast
```

释放：

```
echo 'free 5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

## mcast_l3

`/sys/kernel/debug/4f4300000.ethernet/mcast_l3` — 权限 `0400`（只读）

L3 组播（IGMP/MLD 代理与 MFC 卸载）状态。首行 `enabled= mcast_hw= routes= learned= updates= rejects= drops=`，随后是 `vif`、`mfc v4/v6`、`flow v4/v6` 明细。只读。

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

只看路由数：

```
head -1 /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

## napt6

`/sys/kernel/debug/4f4300000.ethernet/napt6` — 权限 `0600`（读写）

IPv6 NAPT（NAPT66）的 action 模板与 64bit 前缀表。默认关闭，由模块参数 `napt6_enable` 控制；关闭时只有 `dump` 可用。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，读侧输出 |
| `pack` | 用内部解码结果重新打包，做 12 字往返自检 |
| `action-raw <48字节十六进制>` | 直接灌 12 个 action 字（96 个 hex 字符，可带空格/冒号） |
| `prefix-add <u64 前缀>` | 加一条前缀，返回索引 |
| `prefix-del <idx>` | 删前缀 |
| `prefix-get <idx>` | 读回前缀与引用数 |

**示例**

读状态：

```
cat /sys/kernel/debug/4f4300000.ethernet/napt6
```

自检打包：

```
echo 'pack' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

加前缀：

```
echo 'prefix-add 0x0000000000000001' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

读前缀 0：

```
echo 'prefix-get 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

删前缀 0：

```
echo 'prefix-del 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

## tunnel

`/sys/kernel/debug/4f4300000.ethernet/tunnel` — 权限 `0600`（读写）

L3 隧道/Dual（DS-Lite、6RD、MAP-T、VXLAN、L2TP/PPTP）资源池：content / control / FMR 三类槽位，外加 EIF hash 表。首行是 `ready= dual_hdr= ecn_check= 6rd_remap=(pre,suf) mapt=(pre,fmr,drf) vxlan_sport=a..b vxlan_dport0= last:`，然后是三类位图、各槽 `owner/type`、EIF hash 槽与物理行。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作 |
| `content-alloc` / `control-alloc` / `fmr-alloc` | 申请一个槽，返回索引 |
| `content-free N` / `control-free N` / `fmr-free N` | 释放 |
| `content-get N` / `control-get N` / `fmr-get N` | 读回并格式化到 `last:` |
| `content-raw N <hex>` | 直接写 content 16 字 |
| `control-raw N <w0..w15>` | 直接写 control 16 字（十进制/0x） |
| `control-set N <类型>` | 只改类型字段 |
| `fmr-set N <prefix_hi> <prefix_lo> <word2>` | 写 FMR 三个字 |
| `eif-alloc N <param>` / `eif-free N` / `eif N` | EIF hash 槽分配/释放/查询物理行 |
| `vxlan-dport N <port>` | 设置 VXLAN 目的端口表项 |
| `vxlan-sport-range N <max>` | 设置源端口范围 N..max |
| `ecn-check 0\|1` | 开关 ECN 检查 |
| `6rd-remap 0\|1 [pre] [suf]` | 6RD 地址重映射，pre 0–31、suf 0–63 |
| `mapt-cfg <32\|40\|48\|56\|64\|96> [fmr] [drf]` | MAP-T 前缀长度与 FMR 索引 |

`control-set` 的类型名：`ds-lite`（别名 `IP4INIP6`）、`6rd`、`mapt`（别名 `MAP-T`）、`vxlan`、`l2tp`、`pptp`。

**示例**

看资源：

```
cat /sys/kernel/debug/4f4300000.ethernet/tunnel
```

申请一个 control 槽（假设得到 3）：

```
echo 'control-alloc' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

把它标成 VXLAN：

```
echo 'control-set 3 vxlan' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

设 VXLAN 目的端口 4789（槽 0）：

```
echo 'vxlan-dport 0 4789' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

设源端口范围 10000..20000：

```
echo 'vxlan-sport-range 10000 20000' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

开 ECN 检查：

```
echo 'ecn-check 1' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

配置 MAP-T，前缀 32bit：

```
echo 'mapt-cfg 32 0 0' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

释放：

```
echo 'control-free 3' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

---

# TE 流量引擎

## te_flow

`/sys/kernel/debug/rtl9617c_te/te_flow` — 权限 `0600`（读写）

TE 侧的限速器（policer）、聚合组（group）、WRED profile / 绑定 / AFGS、PIE 与 DoS 总开关。读操作导出全部槽位状态。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，读侧输出 |
| `policer <slot> <cir_kbps> <pir_kbps> <cbs> <pbs>` | 配置单个 flow policer，不存在则自动分配 |
| `policer-free <slot>` | 释放 |
| `grp <slot> <cir> <pir> <cbs> <pbs>` | 配置聚合组 policer |
| `grp-free <slot>` | 释放聚合组 |
| `wred <queue> <profile> [field\|all]` | 把 WRED profile 绑到队列的某个字段（或全部） |
| `wred-prof <profile> <w0..w7>` | 直接写 8 个 profile 字 |
| `wred-dump <profile>` | 导出某个 profile（结果进 dmesg） |
| `wred-ctrl <0\|1> [ecn]` | WRED 总开关，可选同时开 ECN；开 WRED 会切走 PIE |
| `wred-cfg <fast_decay 0\|1> <weight 0..15> [sel_worst 0\|1]` | AFGS 衰减参数 |
| `wred-afgs <idx> <depth> [depth_eq1]` | 写一条 AFGS 表项 |
| `pie <port> <value>` | 直接写 PIE/WRED 端口使能字（原样透传） |
| `dos on\|off` | DoS 引擎总开关 |

**示例**

给 flow 槽 3 配 100M/200M 限速，CBS/PBS 用 0：

```
echo 'policer 3 100000 200000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

配聚合组 1：

```
echo 'grp 1 500000 500000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

开启 WRED 并同时开 ECN：

```
echo 'wred-ctrl 1 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

队列 0 绑 profile 2（只绑默认字段）：

```
echo 'wred 0 2' > /sys/kernel/debug/rtl9617c_te/te_flow
```

队列 0 全字段绑 profile 2：

```
echo 'wred 0 2 all' > /sys/kernel/debug/rtl9617c_te/te_flow
```

设 AFGS 衰减权重 8、开快速衰减：

```
echo 'wred-cfg 1 8' > /sys/kernel/debug/rtl9617c_te/te_flow
```

开 DoS：

```
echo 'dos on' > /sys/kernel/debug/rtl9617c_te/te_flow
```

查看全部：

```
cat /sys/kernel/debug/rtl9617c_te/te_flow
```

## dos

`/sys/kernel/debug/rtl9617c_te/dos` — 权限 `0600`（读写）

DoS 攻击检测表：16 种攻击类型，每种可独立使能并选择硬件动作（丢弃 / 上送 CPU）。

攻击类型名（源码 `te_dos_type_name` 全表）：

`icmp_flood` · `fin_flood` · `syn_flood` · `syn_with_data` · `udp_bomb` · `ping_of_death` · `icmp_fragment` · `tcp_frag_error` · `tcp_short_hdr` · `syn1024` · `null_scan` · `xma_scan` · `syn_fin_scan` · `blat_attacks` · `land_attacks` · `smac_eq_dmac`

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，读侧输出 |
| `type <类型> on\|drop\|trap\|off` | 单个 L3 类型：`on`/`drop` 硬件丢弃，`trap` 上送 CPU，`off` 关闭 |
| `l2-type <类型> on\|drop\|trap\|off` | 同上，L2 类型 |
| `type-en <值>` / `l2-type-en <值>` | 直接写类型使能位图 |
| `th <类型> <值>` | 写阈值（9bit 候选字段） |
| `l2-th <类型> <值>` | L2 阈值 |
| `pol-id <类型> <值>` | 写 L3 policy id（L2 无此字段，返回 `-EOPNOTSUPP`） |
| `port-mask <mask>` / `l2-port-mask <mask>` | 端口掩码（64bit） |
| `trap <字段> <值>` / `l2-trap <字段> <值>` | 配置上送 CPU 事件字段：`ldpid`、`cos`、`keep`、`t0`–`t5` |
| `drop <字段> <值>` | 配置丢弃事件字段 |
| `flood` / `l2-flood` | 空操作，计数在读侧 dump |
| `flood-clear` / `l2-flood-clear` | 清洪泛计数 |
| `flood-unit <值>` / `l2-flood-unit <值>` | 设洪泛计数单位 |
| `l3-raw <w0..wN>` / `l2-raw <w0..wN>` | 整表灌 32bit 字 |
| `l3-blit <mask> <w0..wN>` / `l2-blit <mask> <w0..wN>` | 带掩码的整表写入 |

**示例**

开 SYN flood 并上送 CPU：

```
echo 'type syn_flood trap' > /sys/kernel/debug/rtl9617c_te/dos
```

关掉 ICMP flood：

```
echo 'type icmp_flood off' > /sys/kernel/debug/rtl9617c_te/dos
```

设置 SYN flood 阈值 200：

```
echo 'th syn_flood 200' > /sys/kernel/debug/rtl9617c_te/dos
```

上送 CPU 事件的 ldpid 设为 16：

```
echo 'trap ldpid 16' > /sys/kernel/debug/rtl9617c_te/dos
```

只让 0、1、2 号口参与检测：

```
echo 'port-mask 0x7' > /sys/kernel/debug/rtl9617c_te/dos
```

清洪泛计数：

```
echo 'flood-clear' > /sys/kernel/debug/rtl9617c_te/dos
```

查看：

```
cat /sys/kernel/debug/rtl9617c_te/dos
```

## hostpol

`/sys/kernel/debug/rtl9617c_te/hostpol` — 权限 `0600`（读写）

主机策略表（按 MAC 的 ingress/egress 双向量限速）。读操作 dump 表项与 MIB。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作 |
| `add <mac> <ingress> <egress> [ivm egm]` | 加一条；第 3、4 参数是可选的 meter 编号（`0` 为自动） |
| `del <mac>` | 删除 |
| `lookup <mac>` | 查询该 MAC 的 ingress/egress 限速与是否绑定 |
| `mib` | 导出计数 |
| `mib-clear` | 清零 |

**示例**

限制 aa:bb:cc:dd:ee:ff 上下行各 100/200：

```
echo 'add aa:bb:cc:dd:ee:ff 100 200' > /sys/kernel/debug/rtl9617c_te/hostpol
```

查询：

```
echo 'lookup aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
```

删除：

```
echo 'del aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
```

看计数：

```
cat /sys/kernel/debug/rtl9617c_te/hostpol
```

## audit

`/sys/kernel/debug/rtl9617c_te/audit` — 权限 `0600`（读写）

审计/分组计量（按组统计收发并做 pol2 限速）。

| 命令 | 作用 |
|---|---|
| `enable 0\|1` | 总开关 |
| `name <组号> <名字>` | 给组起名（组号 1..N-1） |
| `rate <组号> <上行kbps> <下行kbps>` | 设速率 |
| `rate-clear` | 清全部速率 |
| `clear [组号]` | 清 MIB（不带组号清全部） |
| `mode 0\|1` | 切换 pol2 配置模式 |
| `pol1_dummy 0\|1` | 调试用 pol1 占位 |

**示例**

开启审计：

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/audit
```

给 2 号组起名 lan：

```
echo 'name 2 lan' > /sys/kernel/debug/rtl9617c_te/audit
```

设 2 号组 10M/20M：

```
echo 'rate 2 10000 20000' > /sys/kernel/debug/rtl9617c_te/audit
```

清 2 号组计数：

```
echo 'clear 2' > /sys/kernel/debug/rtl9617c_te/audit
```

查看：

```
cat /sys/kernel/debug/rtl9617c_te/audit
```

---

# NI / L2 安全 / QoS

## pie

`/sys/kernel/debug/rtl9617c_te/pie` — 权限 `0600`（读写）

L3TE 的 PIE / 队列管理（8 端口、64 VOQ、多缓冲池）。和 WRED 互斥：开 PIE 会清 `WRED_EN`、置 `CM_SEL_PIE`。

| 命令 | 作用 |
|---|---|
| `reset` | 复位 PIE 硬件 |
| `enable 0\|1` | 总开关 |
| `port <dir 0\|1> <ldpid> <0\|1>` | 按方向+端口开关 PIE |
| `map <lpid> <cos> <pvoq> <0\|1>` | VOQ 映射 |
| `target <v\|all> <p\|all> <tgt> [lo] [hi] [brst]` | 延迟目标/高低阈值/突发复位，`all` 表示整段 |
| `rate <v\|all> <mbps> [peak_mbps]` | 服务速率与峰值速率 |
| `pool <p> <buff> <a> <b> <ceil> <qfull> <burst> <mean>` | 缓冲池参数（8 个参数，顺序固定） |
| `aqm <mid> <big> [inter]` | AQM 中/大包阈值与间隔 |
| `ecn 0\|1` | ECN 标记 |

**示例**

开 PIE：

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/pie
```

8 号逻辑端口 COS 3 映射到 VOQ 5：

```
echo 'map 8 3 5 1' > /sys/kernel/debug/rtl9617c_te/pie
```

所有 VOQ、所有池把延迟目标设为 5000，burst 设为 100：

```
echo 'target all all 5000 0 0 100' > /sys/kernel/debug/rtl9617c_te/pie
```

所有 VOQ 服务速率 1000Mbps、峰值 2000Mbps：

```
echo 'rate all 1000 2000' > /sys/kernel/debug/rtl9617c_te/pie
```

池 0 参数（buff=64, a=32, b=512, ceil=0x0fffffff, qfull=1000, burst=200, mean=8）：

```
echo 'pool 0 64 32 512 268435455 1000 200 8' > /sys/kernel/debug/rtl9617c_te/pie
```

AQM 阈值：

```
echo 'aqm 128 2048' > /sys/kernel/debug/rtl9617c_te/pie
```

开 ECN：

```
echo 'ecn 1' > /sys/kernel/debug/rtl9617c_te/pie
```

复位：

```
echo 'reset' > /sys/kernel/debug/rtl9617c_te/pie
```

## storm

`/sys/kernel/debug/rtl9617c_te/storm` — 权限 `0600`（读写）

L2 广播/组播/未知单播的洪水抑制（storm guard），底层是 L2TE policer。

| 命令 | 作用 |
|---|---|
| `l2 set <port> <type> <rate> [mode] [burst]` | 按端口+类型限速 |
| `l2 clear <port> <type>` | 清除 |
| `l3 set <slot 0..7> <rate> [mode] [burst]` | 按 L3 槽位限速 |
| `l3 clear <slot>` | 清除 |
| `agr set <grp 0..7> <rate> [mode] [burst]` | 按聚合组限速 |
| `agr clear <grp>` | 清除 |
| `reset` | 复位全部 |

`<type>` 取 `uuc`（等同 `dlf`）、`umc`、`bc`（等同 `bcast`）。`mode` 默认 `pps`，写 `bps` 切到带宽单位。`rate` 不能为 0。

**示例**

限制 lan3（端口 3）的广播为 1000 pps，突发 100：

```
echo 'l2 set 3 bc 1000 pps 100' > /sys/kernel/debug/rtl9617c_te/storm
```

限制端口 3 的未知单播为 5Mbps：

```
echo 'l2 set 3 uuc 5000 bps' > /sys/kernel/debug/rtl9617c_te/storm
```

清除端口 3 的组播限制：

```
echo 'l2 clear 3 umc' > /sys/kernel/debug/rtl9617c_te/storm
```

L3 槽 2 限 2000 pps：

```
echo 'l3 set 2 2000' > /sys/kernel/debug/rtl9617c_te/storm
```

聚合组 0 限 3000 pps：

```
echo 'agr set 0 3000' > /sys/kernel/debug/rtl9617c_te/storm
```

全部复位：

```
echo 'reset' > /sys/kernel/debug/rtl9617c_te/storm
```

## specpkt

`/sys/kernel/debug/rtl9617c_te/specpkt` — 权限 `0600`（读写）

特殊报文处理（OAM/MPCP/UDF 等）。代码里硬隔离：`spb=7` 与 EFM-OAM/MPCP/UDF0 类型禁止改写（返回 `-EPERM`），避免打断 PON 注册。

| 命令 | 作用 |
|---|---|
| `l2 set <spb 1..6> <type 0..31> <fwd\|trap\|drop\|limit> [cos] [agr]` | L2 特殊报文动作 |
| `l3 set <tbl 0\|1> <type 0..63> <off\|fwd\|trap\|drop\|limit> [ldpid] [cos] [pol] [grp] [mrr]` | L3 特殊报文动作 |
| `arp_filter off` 或 `arp_filter on <ip> <mask>` | ARP 过滤 |

**示例**

把 L2 spb=2、type=5 的报文丢弃：

```
echo 'l2 set 2 5 drop' > /sys/kernel/debug/rtl9617c_te/specpkt
```

上送 CPU 并带 COS 4：

```
echo 'l2 set 2 5 trap 4' > /sys/kernel/debug/rtl9617c_te/specpkt
```

对该类报文限速（用 agr 组 1）：

```
echo 'l2 set 2 5 limit 0 1' > /sys/kernel/debug/rtl9617c_te/specpkt
```

L3 表 0 type 12 重定向到 ldpid 3：

```
echo 'l3 set 0 12 trap 3' > /sys/kernel/debug/rtl9617c_te/specpkt
```

开启 ARP 过滤（只允许 192.168.1.0/24 的 ARP）：

```
echo 'arp_filter on 192.168.1.0 255.255.255.0' > /sys/kernel/debug/rtl9617c_te/specpkt
```

关闭：

```
echo 'arp_filter off' > /sys/kernel/debug/rtl9617c_te/specpkt
```

## l2_cls

`/sys/kernel/debug/rtl9617c_te/l2_cls` — 权限 `0600`（读写）

L2 ACL（32 个槽，1..31 可用；槽 0 保留）。读操作导出规则表。

| 命令 | 作用 |
|---|---|
| `add <slot 1..31> <k=v ...>` | 加规则 |
| `del <slot>` | 删规则 |
| `clear` | 清全部 |

`add` 支持的键：`mac_da`、`mac_sa`、`vid`（0–4095）、`ethtype`（会占一条 ethtype 编码表项）、`spcl`（特殊报文码 0–31）、`ip_sa`／`ip_da`（支持 `/前缀`，如 `10.0.0.0/24`）、`proto`、`dport`、`sport`、`action`（`drop`/`trap`/`permit`，默认 `drop`）、`cos`、`pol`（<512）、`grp`（<8）。

**示例**

丢弃 VID 100 的报文：

```
echo 'add 3 vid=100 action=drop' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

放行来自 aa:bb:cc:dd:ee:01 的所有帧：

```
echo 'add 4 mac_sa=aa:bb:cc:dd:ee:01 action=permit' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

限制 ethtype 0x0806（ARP）到 policer 5：

```
echo 'add 5 ethtype=0x0806 pol=5 action=trap' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

删 3 号槽：

```
echo 'del 3' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

清空：

```
echo 'clear' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

## pfc

`/sys/kernel/debug/rtl9617c_te/pfc` — 权限 `0600`（读写）

XGE6（10G 口）的 802.1Qbb PFC。和 802.3x Pause 互斥，开 PFC 会清 Pause。要求 port6（10G）存在，否则返回 `-EOPNOTSUPP`。

| 命令 | 作用 |
|---|---|
| `on` / `1` | 同时开 TX+RX PFC |
| `off` / `0` | 全关 |
| `tx` | 只开 TX |
| `rx` | 只开 RX |

**示例**

开 PFC：

```
echo 'on' > /sys/kernel/debug/rtl9617c_te/pfc
```

只开 RX：

```
echo 'rx' > /sys/kernel/debug/rtl9617c_te/pfc
```

关：

```
echo 'off' > /sys/kernel/debug/rtl9617c_te/pfc
```

查看：

```
cat /sys/kernel/debug/rtl9617c_te/pfc
```

## shaper

`/sys/kernel/debug/rtl9617c_te/shaper` — 权限 `0400`（只读）

L2TE/L3TE 的整形器状态：首行 `l2te_glb=... (shaper_en=..) l3te_glb=...`，第二行 `l2te_ipg=.. sel=.. l3te_ipg=.. sel=.. lan_dq_bufs=..`，随后是各队列的整形参数。**只读**，改速率请走 `tc`/`pie`/`te_flow policer`。

**示例**

```
cat /sys/kernel/debug/rtl9617c_te/shaper
```

只看全局行：

```
head -2 /sys/kernel/debug/rtl9617c_te/shaper
```

---

# PON

目录 `/sys/kernel/debug/rtl9617c-pon/`，除 `events_clear` 与 `reg_write` 外全部是 `0400` 只读诊断。PON 与交换是两套硬件，这里只做状态观测。

| 节点 | 内容 |
|---|---|
| `state` | 当前 PON 模式（epon/gpon/xgpon/xgspon）、MPCP 注册状态、PLOAM 状态、ONU ID、OMCC 就绪、LLID 数 |
| `pdc` | PDC（下行）通道状态与队列映射 |
| `puc` | PUC（上行）通道状态、`queue_map_81bc` 四个字 |
| `mpcp` | MPCP 寄存器/使能/注册帧计数 |
| `ploam` | PLOAM 收发计数、MIC 错误、最后一条收/发报文的 type/seq/len/时间 |
| `itu_paths` | ITU-T G.984/G.9807 路径表：port0..1=pvt，cir/pir 索引 0..7=omcc、8..255=gem |
| `xgpon` | XGTC 就绪、alloc_valid、XGTC ctrl/actp 字 |
| `oam` | EPON OAM 状态（仅 EPON 模式有效） |
| `omci` | OMCI/OMCC 就绪与 GEM 端口 |
| `optical` | 光模块状态（`optical_status` 块寄存器） |
| `serdes` | SerDes CSR 状态 |
| `irq` | PON 中断统计与最后事件 |
| `events` | 环形事件缓冲区，每行 `seq= t_ms= mode= ph= ev= a= b= c=` |
| `events_clear` | `0200` 只写，清空事件环 |
| `regs` | 按窗口打印各寄存器块（`name: off=val ...`），未就绪的块显示 `n/a (in reset)` |
| `reg_write` | `0200` 只写，直接写 MAC 块寄存器，**需加载时 `debug_poke=1`** |

`reg_write` 的格式是 `"%x %x"`（偏移 值），偏移必须 4 字节对齐且小于 `PON_REG_MAX_OFFSET`。

**示例**

看 PON 模式与注册状态：

```
cat /sys/kernel/debug/rtl9617c-pon/state
```

看 PLOAM 收发：

```
cat /sys/kernel/debug/rtl9617c-pon/ploam
```

看最近事件：

```
cat /sys/kernel/debug/rtl9617c-pon/events
```

清空事件（必须在 `debug_poke=1` 之外也能写，因为它是 0200 普通写）：

```
echo 1 > /sys/kernel/debug/rtl9617c-pon/events_clear
```

打印寄存器窗口：

```
cat /sys/kernel/debug/rtl9617c-pon/regs
```

写寄存器（先确认模块加载时带了 `debug_poke=1`，否则返回 `-EPERM`）：

```
echo '0x10 0xdeadbeef' > /sys/kernel/debug/rtl9617c-pon/reg_write
```

---

# 无线

## pe_status

`/sys/kernel/debug/ieee80211/phyX/pe_status` — 权限 `0444`（只读）

rtw89 驱动为 RTL9617C 加的 Wi-Fi offload（WFO）状态节点，由 `106-wifi-rtw89-rtl9617c-wfo.patch` 注入。读取当前 PE（Packet Engine）卸载状态，用于确认 Wi-Fi 流量是否真的走了硬件加速。`phyX` 换成实际 phy 编号。

**示例**

找到 phy 编号：

```
ls /sys/kernel/debug/ieee80211/
```

读状态：

```
cat /sys/kernel/debug/ieee80211/phy0/pe_status
```

---

# 使用提醒

- 所有节点都在 `debugfs`，重启不保留；需要持久化请写进开机脚本。
- 驱动会在链路变化、下 VLAN/STP 时重写部分寄存器，手动写的值可能被覆盖，这是架构行为，不是 bug。
- 会改变转发行为的写（`cls add`、`mire`、`l2_cls add`、`storm`、`specpkt`）请先记录原值并准备回滚。
- 涉及 PON 的写（`reg_write`）风险最高，只建议在实验设备上做。
