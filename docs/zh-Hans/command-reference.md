# 命令参考（详解）

**语言:** [English](../en/command-reference.md) · 简体中文 · [繁體中文](../zh-Hant/command-reference.md)

[返回 README](../../README.zh-Hans.md)

本文件逐个解释 RTL9617C 全部 36 个非标 debugfs 节点：节点位置、权限、底层是什么硬件表、有多少项、每条子命令做什么、每个选项的取值范围和含义、一个可粘贴示例、以及容易踩的坑。

路径约定（`4f4300000.ethernet` 来自 DTS `ethernet@4f4300000`，即 `dev_name(fe->dev)`，换板可能不同）：

| 目录 | 节点数 | 负责 |
|---|---|---|
| `/sys/kernel/debug/4f4300000.ethernet/` | 9 | FE 转发引擎（L2FE + L3FE） |
| `/sys/kernel/debug/rtl9617c_te/` | 10 | TE 流量引擎 / L2 安全 / QoS |
| `/sys/kernel/debug/rtl9617c-pon/` | 16 | PON MAC |
| `/sys/kernel/debug/ieee80211/phyX/` | 1 | rtw89 无线卸载状态 |

**通用读写规则**

- 写操作是「一次 write 一条命令」，用 `echo '<命令>' > <节点>` 即可；一次写里放两条命令会整条失败。
- 返回 `-EINVAL`：参数个数、取值或格式不对；`-EPERM`：该字段被保护；`-EOPNOTSUPP`：硬件不具备（例如没有 10G 口时开 PFC）；`-EBUSY`：槽位被占用。
- 权限码：`0400`/`0444` 只读，`0600`/`0644` 读写，`0200` 只写。全部需要 root。
- 所有值都**直接进硬件**，重启即失效，不写回任何配置文件。

---

# FE 转发引擎

FE = L2FE + L3FE 两块。L2FE 管桥接/组播/端口掩码，L3FE 管路由/NAT/隧道/分类器。debugfs 节点由 `fe/fe_main.c`、`fe_cls.c`、`fe_mcast.c`、`fe_mcast_l3.c`、`fe_napt6.c`、`fe_tunnel.c` 分别注册。

## state

`/sys/kernel/debug/4f4300000.ethernet/state` — `0400` 只读，无子命令

**作用**：FE 的整体健康度与资源占用。这是排障的第一入口，能一眼看出「表满了没有」。

**输出分块**：

| 字段 | 含义 |
|---|---|
| `source_mac=<已用>/<总数>` | 源 MAC 索引表占用。每张网卡/每条需要区分源的表项占一个 |
| `interface=<已用>/<总数>` | 接口（lspid）表占用，对应 FE 内部端口号 |
| `mtu=<已用>/<总数>` | MTU 描述符占用，每个不同 MTU 值占一项 |
| `hash=<已用>/<总数>` | 流 hash 槽占用，`flows` 里每条流都占一个 |
| `counted=<已用>/<总数>` | 需要精确计数的流所占的计数槽 |
| `tx_acct[...]` / `rx_acct[...]` | 每条 TX/RX 队列绑定的用户计数（供 `tc`/`ethtool -S` 取值） |
| `enabled=.. mode=.. arg0..2=.. len=..` | 镜像总状态汇总，与 `mirror` 节点同源 |
| `mirrored_flows=N` | 当前处于 MRR_EN 的流数量 |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/state
grep -E 'hash|counted' /sys/kernel/debug/4f4300000.ethernet/state
```

**坑**：`hash` 满了以后新流不再进硬件，退化到软件转发，表现为「大流量正常、小流很慢」。此时要么 `mirror flow` 之外的手段清流，要么等老流超时。

## flows

`/sys/kernel/debug/4f4300000.ethernet/flows` — `0400` 只读，无子命令

**作用**：已发布到硬件的流表快照。这是判断「某条五元组到底有没有进 FE」的唯一依据。

**每行字段**：

| 字段 | 含义 |
|---|---|
| `cookie=` | 内核侧流标识 |
| `in=` / `out=` | 入/出接口名（lan1…lan4、pe0/pe1） |
| `hash=` | FE hash 槽号，用于 `mirror flow <hash>` 精确定位 |
| `counter=` | 计数槽号 |
| `cos=` / `cos_set=` | 该流被赋予的 COS，及是否由规则显式设置 |
| `proto=` | 协议号（6=TCP、17=UDP、1=ICMP…） |
| `packets=` / `bytes=` | 硬件计数快照 |
| `learned=` | 是否由学习得到（而非静态规则） |
| `deleting=` | 正在拆除中（有短暂过渡态） |
| `pol=-1` 或 `pol=N` | 绑定的 TE policer 槽，-1 表示未绑定 |
| `host=1` | 该流属于主机/CPU 路径（上送、本地终止），不是转发流 |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/flows
wc -l < /sys/kernel/debug/4f4300000.ethernet/flows
grep 'pol=' /sys/kernel/debug/4f4300000.ethernet/flows | grep -v 'pol=-1'
grep 'host=1' /sys/kernel/debug/4f4300000.ethernet/flows
```

**坑**：`deleting=1` 的行说明流正在被异步删除，紧接着 `cat` 可能就消失了，不适合用来做稳定统计。

## resources

`/sys/kernel/debug/4f4300000.ethernet/resources` — `0400` 只读，无子命令

**作用**：`state` 的资源计数背后那张位图。当 `state` 显示「已用 31/32」时，这里能看出 31 个具体是哪些索引被占，用于确认是否有泄漏。

**输出**：source MAC、interface、MTU、hash、counted 五张表的位图与分配情况。

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/resources
```

**坑**：只读诊断，不能在这里释放资源。泄漏要靠重启或对应的子系统重新初始化解决。

## mirror

`/sys/kernel/debug/4f4300000.ethernet/mirror` — `0600` 读写

**作用**：端口镜像。本芯片**没有** DSA 的 `tc mirred` 路径，标准 `tc` 镜像命令无效，只能用这个节点。

**底层**：L3FE 的一组镜像字段（`arg0/arg1/arg2/len/ctrl`）+ L2FE 的 4 条 MIRE（Mirror Engine）规则（`RTL_L2FE_MIRE_SESSIONS=4`），另有一个 `mire_ctrl` 三开关寄存器。

**读侧输出**：

```
enabled=1 mode=selective arg0=2 arg1=0 arg2=0 len=128 ctrl=0x80000001 mirror_len=0x80 mirrored_flows=3
mire_ctrl=0x00000000 drop_src=0 keep_old=0 lspid_remap=0
mire[0] mode=ingress(1) lspid=2 ldpid=0 flowid=0 dst_ldpid=5 rx_mirror=0
```

**子命令逐条**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `disable` | 无 | 清掉 L3FE 镜像的使能与各字段，等同于把 `ctrl` 相关位归零；不影响 4 条 MIRE 规则 |
| `raw <arg0> <arg1> <arg2>` | arg0：6bit（0–63）、arg1：3bit（0–7）、arg2：8bit（0–255） | 三个字段直接写。`raw` 不做语义检查，arg0 可以落到保留段，属于底层逃生门 |
| `port <arg0>` | arg0：6bit | `raw arg0 0 0` 的简写，最常用。**arg0 落在 16–23 会返回 `-EINVAL`**，这段 ldpid 保留给 CPU |
| `enable <arg0>` | 同上 | 与 `port` 完全等价，仅为语义清晰保留的别名 |
| `len <bytes>` | 12bit（0–4095） | 镜像拷贝的字节数。设 0 等于不拷贝有效载荷，只镜像头部；设 128 是常见折中；整帧镜像需要设到最大帧长以上 |
| `mode global` | — | 所有经过 FE 的流都镜像，不需要逐流开关。开销最大、最直观 |
| `mode selective` | — | 只有被 CLS `mirror=1` 标记、或 `flow <hash> 1` 单独打开的流才镜像 |
| `flow <hash> <0\|1>` | hash 取 `flows` 里的槽号 | 对单条流置/清 MRR_EN。必须先把 `mode` 设为 `selective` 才有意义 |
| `mire <sess> <off>` | sess：0–3 | 关闭该 MIRE 会话（清使能位） |
| `mire <sess> <ingress\|egress> <src>` | sess 0–3；src 在 ingress 时是 **lspid**，egress 时是 **ldpid** | 只给源、不给目的，表示「镜像到默认目的」 |
| `mire <sess> <ingress\|egress> <src> <dst>` | dst 是目的 ldpid | 指定精确目的端口 |
| `mire <sess> <ingress\|egress> <src> <dst> <rx_mir>` | rx_mir：0/1 | 第 4 个可选参数控制 RX 方向是否也镜像（双向镜像） |
| `mire-ctrl <drop_src> <keep_old> <lspid_remap>` | 各 0/1 | `drop_src`=镜像后丢弃源报文（等于「复制到监控口但不影响业务」的反面）；`keep_old`=新规则与旧规则叠加而非替换；`lspid_remap`=镜像副本使用重映射后的 lspid |

**示例**

把 lan2 全量镜像到 lan4，只拷 128 字节头：

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2'     > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'len 128'    > /sys/kernel/debug/4f4300000.ethernet/mirror
```

只镜像 `flows` 里 hash=12 的那条流：

```
echo 'mode selective' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'flow 12 1'       > /sys/kernel/debug/4f4300000.ethernet/mirror
```

配一条入口 MIRE（会话 0，源 lspid=2，目的 ldpid=5，双向）：

```
echo 'mire 0 ingress 2 5 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

叠加而非替换规则：

```
echo 'mire-ctrl 0 1 0' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

全部撤销：

```
echo 'mire 0 off' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'disable'    > /sys/kernel/debug/4f4300000.ethernet/mirror
```

**坑**：
- lspid 是 FE 内部端口号，不等于网卡序号。lan2 的 lspid 一般由 DTS 端口顺序决定，可从 `state` 的 `interface` 表或 `flows` 的 `in=` 反推。
- `mode global` + `len` 设很大时，镜像口可能被打爆，监控端丢包看不出来。
- `port` 只在 0–15 与 24–63 可用；16–23 是 CPU/PE 保留段。

## cls

`/sys/kernel/debug/4f4300000.ethernet/cls` — `0600` 读写

**作用**：L3 分类器 / PBR / CIDR 最长前缀。硬件是 256 项 TCAM，分两个 profile：

| profile | tunnel 保留 | 用户可用 |
|---|---|---|
| 0（wan） | 行 0–15 | 行 16–127，共 112 行 |
| 1（lan） | 行 128–143 | 行 144–255，共 112 行 |

另有默认 FIB 1024–1039 永不在此节点出现。`slot` 参数是**相对用户基址的索引**（0–111），驱动内部换算成真实 TCAM 行。

**命令**：

| 命令 | 参数 | 说明 |
|---|---|---|
| `add <k=v ...>` | 见下方键表 | 新增或覆盖一条规则。未指定的键表示「不参与匹配」（通配） |
| `del <profile> <slot>` | profile：`wan`/`lan`/`0`/`1`；slot：0–111 | 删除对应行，并释放其占用的 CIDR/FIB 资源 |
| `flush` | 无参数 | 清空**两个** profile 的全部用户行 |
| `flush wan` | — | 只清 profile 0 |
| `flush lan` | — | 只清 profile 1 |
| `flush all` | — | 与无参数等价 |

**add 的键**（全部来自 `cls_cmd_add` 的解析，范围是代码里的真实校验）：

| 键 | 取值 | 含义 |
|---|---|---|
| `profile` | `wan`/`0`、`lan`/`1` | 目标 profile，默认 `lan` |
| `slot` / `id` | 0 – `RTL_FE_CLS_USER_ROWS-1` | 指定行号；不指定则由驱动挑空行 |
| `type` | `full` / `v4` / `v6` / `auto` | `full` 强制写完整键（不压缩通配）；`v6` 强制 IPv6 键；`v4`/`auto` 按 `src`/`dst` 自动判断 |
| `pri` | 0–15 | 优先级，**数字越小越先匹配**。冲突时决定谁生效 |
| `rslt` | 0–3 | 结果类型字段（硬件 result 选择），一般不必手填 |
| `override` | 0/1 | 置 1 时强制 `rslt=3`，且若未给 `pri` 则强制 `pri=15`（最低优先级），用于「兜底规则」 |
| `src` / `dst` | IPv4/IPv6 CIDR，如 `10.0.0.0/8`、`2001:db8::/32` | 源/目的地址匹配。两者必须同族，否则 `-EINVAL`；不带 `/` 视为主机地址 |
| `proto` | `tcp`/`udp`/`icmp`/`icmpv6`/`gre`/`esp` 或 0–255 | 协议匹配 |
| `sport` / `dport` | 单端口，或 `1000-2000` 区间 | L4 端口。**sport 与 dport 不能同时用区间**（硬件只有一个 range 字段） |
| `dscp` | 0–63 | DSCP 匹配 |
| `ecn` | 0–3 | ECN 位匹配 |
| `vid` | 0–4095 | VLAN ID 匹配 |
| `lspid` | 0–63 | FE 内部源端口匹配 |
| `frag` | 0/1 | 是否匹配 IP 分片 |
| `ttl1` | 0/1 | 是否匹配 TTL=1（用于识别 traceroute/环回探测） |
| `mc` | 0/1 | 是否匹配组播 |
| `mac_sa` | MAC 地址 | 源 MAC 匹配（需要 CLS 的 MAC 键模式） |
| `tcp_flags` | 0–0x1ff | TCP 标志位掩码匹配（9 bit：FIN/SYN/RST/PSH/ACK/URG/ECE/CWR/NS） |
| `action` | `drop`、`redirect`/`pbr`、`trap`、`qos`/`permit`/`mirror` | 命中后的动作，见下 |
| `ldpid` | `pe0`=0x14、`pe1`=0x15、`cpu0`=0x10，或 0–63 | 重定向/上送的目的端口 |
| `deepq` | 0/1 | 目的队列选择：置 1 走 deep queue |
| `continue` | 0/1 | 命中后是否继续匹配后续规则（非终止规则） |
| `set_cos` | 0–7 | 命中后改写 COS |
| `set_dscp` | 0–63 | 命中后改写 DSCP |
| `pol1` | 0–255 | 绑定 POL1 限速器（对应 `te_flow`/`hostpol` 的 slot 命名空间） |
| `pol2` | 0–63 | 绑定 POL2（L3TE policer） |
| `pol3` | 0–63 | 绑定 POL3（聚合组） |
| `mirror` | 0/1 | 给该规则打镜像标记，配合 `mirror mode selective` 使用 |
| `dmac` / `smac` | MAC 地址 | 目的/源 MAC 的改写或匹配（视硬件键模式） |

**action 的真实映射**（易踩坑）：

| 写法 | 实际内部动作 |
|---|---|
| `drop` | `CLS_ACT_DROP`，硬件丢弃 |
| `redirect` 或 `pbr` | `CLS_ACT_REDIRECT`，按 `ldpid` 改写目的端口 |
| `trap` | `CLS_ACT_TRAP`，上送 CPU |
| `qos` / `permit` / `mirror` | 三者都映射到 `CLS_ACT_QOS`。**`action=mirror` 本身不会镜像**，只是走 QoS 路径；真正镜像要额外写 `mirror=1` 并配合 `mirror` 节点的 selective 模式 |

**示例**

丢弃来自 10.1.2.0/24 的 UDP 53：

```
echo 'add profile=lan pri=5 src=10.1.2.0/24 proto=udp dport=53 action=drop' > /sys/kernel/debug/4f4300000.ethernet/cls
```

把 192.168.1.10 的 TCP 1000–2000 重定向到 pe1 并改 COS=5：

```
echo 'add profile=lan src=192.168.1.10/32 proto=tcp sport=1000-2000 action=redirect ldpid=pe1 set_cos=5' > /sys/kernel/debug/4f4300000.ethernet/cls
```

IPv6 前缀匹配 + 上送 CPU：

```
echo 'add profile=wan type=v6 src=2001:db8::/32 proto=icmpv6 action=trap ldpid=cpu0' > /sys/kernel/debug/4f4300000.ethernet/cls
```

兜底规则（最低优先级，标记镜像）：

```
echo 'add profile=lan override=1 mirror=1 action=qos' > /sys/kernel/debug/4f4300000.ethernet/cls
```

条带化验证（先看规则表再删）：

```
cat /sys/kernel/debug/4f4300000.ethernet/cls
echo 'del lan 7' > /sys/kernel/debug/4f4300000.ethernet/cls
```

清空一个 profile：

```
echo 'flush wan' > /sys/kernel/debug/4f4300000.ethernet/cls
```

**坑**：
- `pri` 是**越小越优先**，与常见「数字大优先」相反。
- `sport` 与 `dport` 同时给区间会失败；硬件只有一套 range 字段。
- `src`/`dst` 混用 v4 与 v6 会失败。
- 每条 CIDR 规则会占 FIB 项，`flush` 才会释放；反复 `add`/`del` 同一前缀可能短期耗尽 FIB。
- 规则直接进 TCAM，写错 `pri` 可能让管理流量被 drop 掉，远程失联。

## mcast

`/sys/kernel/debug/4f4300000.ethernet/mcast` — `0600` 读写

**作用**：L2 组播 FIB（ARB MC 表）。64 个 FIB 槽（`RTL_FE_MCAST_FIBS=64`），每组 1 个或多个成员，每个成员 3 个 32bit 字（`RTL_FE_MCAST_FIB_WORDS=3`）。

**读侧输出**：`ready=`、`last:`（最近一条命令的返回）、`mce_hdr`（`in=`/`out=`）、`mcgid bitmap`（已分配的软件组号）、`allocated`（计数）、`mce N: mcgid= members=`、`group <mac> vid= mcgid= ports=`（从报文反推的表项）。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `dump` | 无 | 空操作，仅为了让 write 合法；读侧才是 dump |
| `alloc` | 无 | 申请一个空闲 MCGID，结果写在 `last:`。用满 64 个返回 `-EBUSY` |
| `free <mcgid>` | 0–63 | 释放一个引用。组内成员引用归零后才真正回收 |
| `get <mcgid>` | 0–63 | 把该组的当前快照格式化进 `last:`，用于核对 |
| `set <mcgid> <w0> <w1> <w2>` | 三个 32bit 值 | 给「唯一成员」直接写 3 字；若该组还没有成员则新建一个 |
| `member <mcgid> <idx> <w0> <w1> <w2>` | idx < 64 | 给显式槽位写 3 字，用于多成员组 |
| `program <mcgid> <mask> <w0> <w1> <w2>` | mask 为 64bit 十六进制 | 重建端口掩码并写 3 字。掩码哪一位为 1 就表示哪个内部端口收到该组播 |
| `program-ports <mcgid> <mask>` | 同上 | 只改端口掩码，不动 FIB 字 |

**示例**

申请组并按返回值（假设 5）填成员字：

```
echo 'alloc' > /sys/kernel/debug/4f4300000.ethernet/mcast
echo 'set 5 0x00000001 0x00000002 0x00000003' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

只让内部端口 0 和 2 收到：

```
echo 'program-ports 5 0x5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

多成员组的第 3 个槽：

```
echo 'member 5 3 0x11 0x22 0x33' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

核对与释放：

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast
echo 'free 5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

**坑**：`alloc` 只分配软件组号，**不写硬件**；不跟 `set`/`program` 的话该组只是占了个号，硬件里没有对应 FIB。真正让流量走硬件的是 `program`/`program-ports`。

## mcast_l3

`/sys/kernel/debug/4f4300000.ethernet/mcast_l3` — `0400` 只读，无子命令

**作用**：L3 组播（IGMP/MLD 代理 + MFC 卸载）的运行状态。这里能看到「组播路由到底有没有进硬件」。

**输出**：

| 字段 | 含义 |
|---|---|
| `enabled=` | 该子系统是否启用 |
| `mcast_hw=` | 硬件组播转发是否可用 |
| `routes=` | 已建立的 L3 组播路由数 |
| `learned=` | 通过学习（IGMP/MLD 报文）得到的条目数 |
| `updates=` / `rejects=` / `drops=` | 下发硬件的更新次数 / 被拒绝 / 被丢弃 |
| `vif ...` | 组播虚拟接口（上游口）映射 |
| `mfc v4/v6 ...` | 组播转发表项（源组 → 下游端口） |
| `flow v4/v6 ...` | 已发布到 FE 的组播流 |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast_l3
head -1 /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

**坑**：`rejects` 增长通常意味着 VIF 未绑定或组条目超过硬件容量；先在 `mcast` 里确认 FIB 是否已满。

## napt6

`/sys/kernel/debug/4f4300000.ethernet/napt6` — `0600` 读写

**作用**：IPv6 NAPT（NAPT66）的 action 模板（12 个 32bit 字 = 48 字节）与 64bit 前缀表（用于把 IPv6 后 64bit 映射成 IPv4 可对应的形式）。

**门控**：模块参数 `napt6_enable` 关闭时，节点只接受 `dump`，其余命令返回 `-EOPNOTSUPP`。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `dump` | 无 | 空操作，读侧输出 |
| `pack` | 无 | 用驱动内部的解码结果重新打包成 12 字，再与当前硬件值比对，等于一次往返自检。改过 `action-raw` 后跑它可验证编码是否正确 |
| `action-raw <hex>` | 96 个 hex 字符（48 字节），允许空格/冒号分隔 | 整块灌入 12 个 action 字。不做语义校验，属于底层逃生门 |
| `prefix-add <u64>` | 0x 开头的 64bit | 加一条前缀，返回索引；表满返回 `-ENOSPC` |
| `prefix-del <idx>` | 索引 | 释放，引用数归零才真正回收 |
| `prefix-get <idx>` | 索引 | 把该前缀与引用数打进 `last:` |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'pack' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-add 0x0000000000000001' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-get 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-del 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

**坑**：`action-raw` 写错会让所有 NAPT66 流量行为异常且无任何报错提示；改前先 `cat` 保存原始 48 字节。

## tunnel

`/sys/kernel/debug/4f4300000.ethernet/tunnel` — `0600` 读写

**作用**：L3 隧道/Dual 资源池。三类槽位各自 16 个 32bit 字（`RTL_FE_DUAL_WORDS=16`）：

| 池 | 存什么 |
|---|---|
| content | 隧道内容描述（如内层/外层地址、协议字段） |
| control | 隧道控制描述（类型、标志、端口、TTL 等） |
| FMR | Forwarding Mapping Rule，6RD/MAP-T 的前缀与参数 |

另有 EIF hash 表（把流映射到物理行）和一组全局开关（ECN 检查、6RD 重映射、MAP-T 配置、VXLAN 端口）。

**读侧首行**：

```
ready=1 dual_hdr=1 ecn_check=0 6rd_remap=(0,0) mapt=(0,0,0) vxlan_sport=0..0 vxlan_dport0=0 last:
```

其后是三个池的分配位图、每槽 `owner/type`、EIF hash 槽与物理行。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `dump` | 无 | 空操作 |
| `content-alloc` / `control-alloc` / `fmr-alloc` | 无 | 从对应池取一个空槽，索引写进 `last:`；满则 `-ENOSPC` |
| `content-free N` / `control-free N` / `fmr-free N` | 槽索引 | 归还，引用数归零才回收 |
| `content-get N` / `control-get N` / `fmr-get N` | 槽索引 | 读回并按语义格式化到 `last:` |
| `content-raw N <hex>` | 64 个 hex 字符（16 字） | 整块写 content |
| `control-raw N <w0..w15>` | 16 个十进制或 0x 值 | 整块写 control |
| `control-set N <类型>` | 见下表 | 只改「类型」字段，其余保留 |
| `fmr-set N <prefix_hi> <prefix_lo> <word2>` | 三个 32bit | 直接写 FMR 三字（前两字是 64bit 前缀的高低半） |
| `eif-alloc N <param>` | N：槽号；param：32bit | 分配 EIF hash 槽并写参数 |
| `eif-free N` | 槽号 | 释放 |
| `eif N` | 槽号 | 查询该 hash 槽落到哪条物理行 |
| `vxlan-dport N <port>` | N：表项索引；port：0–65535 | 设 VXLAN 目的端口表项（常用 4789） |
| `vxlan-sport-range N <max>` | N：下界；max：上界 | 设 VXLAN 源端口哈希范围，`N..max` |
| `ecn-check 0\|1` | — | 隧道解封装时是否检查 ECN，异常则丢弃 |
| `6rd-remap 0\|1 [pre] [suf]` | pre 0–31、suf 0–63 | 6RD 地址重映射：前缀长度与后缀长度 |
| `mapt-cfg <32\|40\|48\|56\|64\|96> [fmr] [drf]` | fmr/drf 为索引 | MAP-T 前缀长度 + FMR 索引 + DRF 索引 |

**control-set 的类型名**：

| 名字 | 别名 | 对应协议 |
|---|---|---|
| `ds-lite` | `IP4INIP6` | DS-Lite（IPv4-in-IPv6） |
| `6rd` | — | 6RD |
| `mapt` | `MAP-T` | MAP-T |
| `vxlan` | — | VXLAN |
| `l2tp` | — | L2TP |
| `pptp` | — | PPTP |

**示例**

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

**坑**：`control-raw` / `content-raw` 是整块覆盖，写之前必须 `control-get` 保存原值，否则会毁掉已有的隧道配置；改 `mapt-cfg` 前缀长度会让现有 MAP-T 规则立即失配。

---

# TE 流量引擎

TE = L2TE + L3TE。L2TE 管二层 policer（storm/specpkt/ACL/PFC/整形），L3TE 管三层 policer、WRED/PIE、DoS、host policy、审计。节点由 `ni/ni_te_flow.c`、`ni_pie.c`、`ni_l2_sec.c`、`ni_qos.c` 注册到 `/sys/kernel/debug/rtl9617c_te/`。

## te_flow

`/sys/kernel/debug/rtl9617c_te/te_flow` — `0600` 读写

**作用**：L3TE 的总控面板，同时管 policer、聚合组、WRED、PIE 与 DoS 总开关。这是 TE 侧最常用的节点。

**规模**：WRED profile 32 个（每个 8 个 32bit 字）、WRED 队列 64 个、每个队列 8 个可选字段、aggregation group 8 个。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `dump` | 无 | 空操作，读侧导出全部槽位 |
| `policer <slot> <cir_kbps> <pir_kbps> <cbs> <pbs>` | slot：policer 索引；cir/pir 单位 kbps；cbs/pbs 单位字节 | 配置单流双速率三色标记（srTCM/trTCM）。`cir` 是承诺速率，`pir` 是峰值速率（必须 ≥ cir，否则 `-EINVAL`）；`cbs` 是承诺突发量，`pbs` 是峰值突发量。槽位不存在则自动分配 |
| `policer-free <slot>` | — | 释放该 policer，并把绑定它的流改回不限速 |
| `grp <slot> <cir> <pir> <cbs> <pbs>` | 同上，slot 为聚合组号（0–7） | 配置聚合组 policer。多端口共享一个速率池，用于「整个 LAN 合计限速」 |
| `grp-free <slot>` | — | 释放聚合组 |
| `wred <queue> <profile> [field\|all]` | queue 0–63；profile 0–31；field 0–7 | 把 WRED profile 绑到队列。第三参数缺省时用默认字段；写 `all` 则 8 个字段全绑；写数字则只绑该字段（用于按 DSCP/COS 分级丢弃） |
| `wred-prof <profile> <w0..w7>` | profile 0–31；8 个 32bit | 直接写 8 个 profile 字（阈值/斜率编码），不做语义校验 |
| `wred-dump <profile>` | profile 0–31 | 把某个 profile 解码后打到 dmesg（注意不是 stdout） |
| `wred-ctrl <0\|1> [ecn]` | 第 2 参数可选 0/1 | WRED 总开关。**开 WRED 会清掉 PIE 的 `CM_SEL_PIE`**，两者互斥。第 2 参数置 1 表示同时开 ECN 标记 |
| `wred-cfg <fast_decay> <weight> [sel_worst]` | fast_decay 0/1；weight 0–15；sel_worst 0/1 | AFGS（Adaptive Fair Green Slope）衰减参数。`weight` 越大，历史平均权重越高、反应越平滑 |
| `wred-afgs <idx> <depth> [depth_eq1]` | idx：表项；depth：深度值；第 3 参数 0/1 | 写一条 AFGS 表项，`depth_eq1` 表示该档位深度相等时也触发 |
| `pie <port> <value>` | port：端口；value：32bit | 把 `value` 原样写进 PIE/WRED 端口使能字。这是底层逃生门，不懂位定义别用 |
| `dos on` / `dos off` | — | DoS 引擎总开关。`off` 只关引擎，不清表；清表用 `dos` 节点的 `type ... off` |

**示例**

flow 槽 3 限速 100M/200M（CBS/PBS 用 0 表示按驱动默认）：

```
echo 'policer 3 100000 200000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

整个聚合组 1 限 500M：

```
echo 'grp 1 500000 500000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
echo 'grp-free 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

开 WRED 并同时开 ECN：

```
echo 'wred-ctrl 1 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

队列 0 的默认字段绑 profile 2：

```
echo 'wred 0 2' > /sys/kernel/debug/rtl9617c_te/te_flow
```

队列 1 的第 3 个字段单独绑 profile 4：

```
echo 'wred 1 4 3' > /sys/kernel/debug/rtl9617c_te/te_flow
```

AFGS：快速衰减、权重 8：

```
echo 'wred-cfg 1 8' > /sys/kernel/debug/rtl9617c_te/te_flow
```

开 DoS：

```
echo 'dos on' > /sys/kernel/debug/rtl9617c_te/te_flow
```

**坑**：
- `cir`/`pir` 单位是 **kbps**，写 100 表示 100kbps 不是 100Mbps。
- `policer` 分配后必须 `policer-free`，否则槽位泄漏，最终新流无法限速。
- WRED 与 PIE 互斥：`wred-ctrl 1` 与 `pie enable 1` 后写的会赢，前一个被静默清掉。
- `wred` 只绑字段不改阈值；阈值必须先 `wred-prof` 写好。

## dos

`/sys/kernel/debug/rtl9617c_te/dos` — `0600` 读写

**作用**：DoS 攻击检测。16 种攻击类型，每种独立使能，命中后动作可选「硬件丢弃」或「上送 CPU」。

**16 种类型**（`te_dos_type_name` 全表，写命令时用左边这个名字）：

| 名字 | 检测什么 |
|---|---|
| `icmp_flood` | ICMP 洪泛 |
| `fin_flood` | FIN 洪泛 |
| `syn_flood` | SYN 洪泛 |
| `syn_with_data` | SYN 带数据（异常） |
| `udp_bomb` | UDP 炸弹/超大 UDP |
| `ping_of_death` | 超长 ICMP（死亡之 ping） |
| `icmp_fragment` | ICMP 分片 |
| `tcp_frag_error` | TCP 分片异常 |
| `tcp_short_hdr` | TCP 头过短 |
| `syn1024` | SYN 载荷 1024 特征（疑似攻击工具） |
| `null_scan` | 全 0 标志位扫描 |
| `xma_scan` | Xmas 扫描（多标志位同时置位） |
| `syn_fin_scan` | SYN+FIN 组合扫描 |
| `blat_attacks` | Blat 攻击特征 |
| `land_attacks` | Land 攻击（源=目的） |
| `smac_eq_dmac` | 源 MAC 等于目的 MAC |

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `dump` | 无 | 空操作 |
| `type <类型> on` | L3 类型名 | 使能该检测（保留默认动作） |
| `type <类型> drop` | — | 使能并硬件丢弃；等价 `type-en` 置位 + drop 事件 |
| `type <类型> trap` | — | 使能并上送 CPU（用于采样/告警） |
| `type <类型> off` | — | 关闭该类型 |
| `l2-type <类型> on\|drop\|trap\|off` | L2 类型名 | 同上，但作用于 L2 检测表 |
| `type-en <值>` | 16bit 位图 | 直接写 L3 类型使能位图，位序按硬件定义 |
| `l2-type-en <值>` | — | 同上，L2 |
| `th <类型> <值>` | 值：9bit（0–511） | 写阈值（每秒报文数或字节数，视 `flood-unit`） |
| `l2-th <类型> <值>` | — | L2 阈值 |
| `pol-id <类型> <值>` | 值：policer 编号 | 给该类型绑定 L3 policer id。**L2 类型没有此字段**，对 L2 用会返回 `-EOPNOTSUPP` |
| `port-mask <mask>` | 64bit | 哪些内部端口参与检测。bit0=端口0 |
| `l2-port-mask <mask>` | 64bit | 同上，L2 |
| `trap <字段> <值>` | 字段见下 | 配置「上送 CPU」事件的行为 |
| `l2-trap <字段> <值>` | 同上 | L2 版本 |
| `drop <字段> <值>` | 同上 | 配置「丢弃」事件的行为 |
| `flood` / `l2-flood` | 无 | 空操作，计数在读侧 dump |
| `flood-clear` / `l2-flood-clear` | 无 | 清零洪泛计数 |
| `flood-unit <值>` | 0/1（pps 或 bps 语义） | 洪泛计数单位 |
| `l2-flood-unit <值>` | — | L2 版本 |
| `l3-raw <w0..wN>` | 整表字 | 直接灌整张 L3 检测表 |
| `l2-raw <w0..wN>` | — | L2 版本 |
| `l3-blit <mask> <w0..wN>` | mask 为位掩码 | 带掩码写入，只改掩码为 1 的位，比 `raw` 安全 |
| `l2-blit <mask> <w0..wN>` | — | L2 版本 |

**trap/drop 可用字段**：

| 字段 | 含义 |
|---|---|
| `ldpid` | 上送/丢弃后的目的端口号 |
| `cos` | 赋予的 COS |
| `keep` | 是否保留原始队列/COS |
| `t0`–`t5` | 六个事件标志位（计数/告警/限速等，按硬件定义） |

**示例**

开 SYN flood 并上送 CPU：

```
echo 'type syn_flood trap' > /sys/kernel/debug/rtl9617c_te/dos
```

阈值 200、上送端口 16：

```
echo 'th syn_flood 200' > /sys/kernel/debug/rtl9617c_te/dos
echo 'trap ldpid 16' > /sys/kernel/debug/rtl9617c_te/dos
```

只让端口 0/1/2 参与：

```
echo 'port-mask 0x7' > /sys/kernel/debug/rtl9617c_te/dos
```

关掉 ICMP flood 并清计数：

```
echo 'type icmp_flood off' > /sys/kernel/debug/rtl9617c_te/dos
echo 'flood-clear' > /sys/kernel/debug/rtl9617c_te/dos
```

安全地改一个位（而不是整表 raw）：

```
echo 'l3-blit 0x00010000 0x0 0x0' > /sys/kernel/debug/rtl9617c_te/dos
```

**坑**：`l3-raw` 一旦写错会覆盖全部 16 种类型的配置；优先用 `l3-blit` 或 `type` 单条设置。`trap ldpid` 写错可能把告警流量灌进管理口，造成拥塞。

## hostpol

`/sys/kernel/debug/rtl9617c_te/hostpol` — `0600` 读写

**作用**：主机策略表，按 MAC 做 ingress/egress 双向量限速。适合「每个终端各自限速」而不是按端口。

**规模**：32 个表项、32 个 vmeter（限速器实例），MAC 地址长度 6。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `dump` | 无 | 空操作 |
| `add <mac> <ingress> <egress>` | ingress/egress：kbps | 为该 MAC 加速率限制；写入时自动分配 vmeter |
| `add <mac> <ingress> <egress> <ivm> <egm>` | ivm/egm：0–255 | 显式指定 ingress/egress 用的 vmeter 编号。`0` 表示自动（`VMETER_AUTO`）。共享同一 vmeter 等于共享同一个速率池 |
| `del <mac>` | — | 删除该 MAC 的策略并释放 vmeter |
| `lookup <mac>` | — | 查询该 MAC 的上下行速率、绑定的 vmeter 编号、是否生效 |
| `mib` | 无 | 导出该表的收发计数 |
| `mib-clear` | 无 | 清零计数 |

**示例**

```
echo 'add aa:bb:cc:dd:ee:ff 100 200' > /sys/kernel/debug/rtl9617c_te/hostpol
echo 'lookup aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
echo 'del aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
cat /sys/kernel/debug/rtl9617c_te/hostpol
```

**坑**：只对**已经学到/已知 MAC**的流量生效；表项满（32）后新 `add` 返回 `-ENOSPC`，需先 `del` 旧的。两个 MAC 指定同一个 vmeter 会互相影响速率。

## audit

`/sys/kernel/debug/rtl9617c_te/audit` — `0600` 读写

**作用**：按组做收发计量（每 10 秒轮询一次，`RTL_TE_AUDIT_POLL_SEC=10`），并对组做 pol2 限速。32 个组，每组名字最长 32 字符。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `enable 0\|1` | — | 审计总开关。关闭后不再轮询、计数冻结 |
| `name <组号> <名字>` | 组号 1–31（0 保留）；名字 ≤32 字符 | 给组命名，只影响显示，不影响功能 |
| `rate <组号> <上行kbps> <下行kbps>` | 组号 1–31 | 设该组的 pol2 速率。写 0 表示不限 |
| `rate-clear` | 无 | 清所有组速率 |
| `clear` | 无 | 清全部组 MIB |
| `clear <组号>` | 组号 | 只清该组 MIB |
| `mode 0\|1` | — | pol2 配置模式切换（0=按组独立速率，1=共享/其它硬件模式） |
| `pol1_dummy 0\|1` | — | 把 pol1 槽置为「不限速哨兵」`RTL_TE_AUDIT_DUMMY_POL1=0x9F`，用于隔离调试，避免 pol1 干扰审计结果 |

**示例**

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/audit
echo 'name 2 lan' > /sys/kernel/debug/rtl9617c_te/audit
echo 'rate 2 10000 20000' > /sys/kernel/debug/rtl9617c_te/audit
echo 'clear 2' > /sys/kernel/debug/rtl9617c_te/audit
cat /sys/kernel/debug/rtl9617c_te/audit
```

**坑**：组 0 保留，`name 0` 与 `rate 0` 返回 `-EINVAL`。`enable 0` 后计数**不归零**，只是不再更新；要归零用 `clear`。

## pie

`/sys/kernel/debug/rtl9617c_te/pie` — `0600` 读写

**作用**：L3TE 的 PIE（Proportional Integral controller Enhanced）/ 队列管理，配合 3 个缓冲池（0=Small、1=Middle、2=Big）、16 个 VOQ。

**与 WRED 的关系**：互斥。`enable 1` 会置 `CM_SEL_PIE` 并清 `WRED_EN`；`te_flow` 的 `wred-ctrl 1` 反之。两者不能同时生效。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `reset` | 无 | 复位 PIE 硬件到默认（阈值/池/映射全部回初始值） |
| `enable 0\|1` | — | 总开关。开时同时设置 `aqm_enable=1`、`action_type=0` |
| `port <dir> <ldpid> <en>` | dir 0/1；ldpid：端口号；en 0/1 | 按方向（0=上行/1=下行，按硬件定义）与目的端口单独开关 PIE |
| `map <lpid> <cos> <pvoq> <en>` | lpid 逻辑端口；cos 0–7；pvoq 0–15；en 0/1 | VOQ 映射：把 (逻辑端口, COS) 绑到某个 VOQ。en=0 可解除绑定 |
| `target <v\|all> <p\|all> <tgt> [lo] [hi] [brst]` | tgt/lo/hi/brst：延迟/阈值单位（微秒级） | 设延迟目标。`v` 为单个 VOQ 编号、`p` 为池编号；写 `all` 表示整段。`lo`/`hi` 是高/低阈值对，`brst` 是突发复位阈值 |
| `rate <v\|all> <mbps> [peak_mbps]` | mbps | VOQ 服务速率；`peak` 为峰值速率（不填则等于 mbps） |
| `pool <p> <buff> <a> <b> <ceil> <qfull> <burst> <mean>` | p 0–2；8 个参数 | 缓冲池参数：总缓冲、a/b 分配系数、上限、队满阈值、突发阈值、均值权重。参数顺序固定，少一个就 `-EINVAL` |
| `aqm <mid> <big> [inter]` | mid/big：阈值；inter：间隔 | AQM 中包/大包阈值；`inter` 为测量间隔 |
| `ecn 0\|1` | — | ECN 标记开关。开则队列超阈值时打 CE 而非直接丢 |

**示例**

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

**坑**：`pool` 的 8 个参数无默认值，必须全给；`ceil` 常写成十六进制大数。`reset` 会把所有池参数打回默认，调好的限速全部丢失。

## storm

`/sys/kernel/debug/rtl9617c_te/storm` — `0600` 读写

**作用**：L2 广播/组播/未知单播的洪水抑制，底层是 L2TE policer（`0x2500` 起的 PKT_TYPE 表与 `0x25b8` 起的 AGR_FLOW 表）。

**类型码**（硬件内部值）：`MC_UC=0`、`UUC=1`（未知单播，别名 `dlf`）、`UMC=2`（未知组播）、`BC=3`（广播，别名 `bcast`）。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `l2 set <port> <type> <rate> [mode] [burst]` | port：内部端口号；type 见上；rate 非 0；mode `pps`（默认）或 `bps`；burst | 按端口+类型限速。`bps` 模式下 rate 单位是 kbps |
| `l2 clear <port> <type>` | — | 清除该组合的限制 |
| `l3 set <slot> <rate> [mode] [burst]` | slot 0–7 | 按 L3 槽位限速（不区分端口） |
| `l3 clear <slot>` | — | 清除 |
| `agr set <grp> <rate> [mode] [burst]` | grp 0–7 | 按聚合组限速，多个端口共享一个池 |
| `agr clear <grp>` | — | 清除 |
| `reset` | 无 | 复位全部风暴抑制 |

**示例**

端口 3 的广播限 1000pps、突发 100：

```
echo 'l2 set 3 bc 1000 pps 100' > /sys/kernel/debug/rtl9617c_te/storm
```

端口 3 的未知单播限 5Mbps：

```
echo 'l2 set 3 uuc 5000 bps' > /sys/kernel/debug/rtl9617c_te/storm
```

L3 槽 2 限 2000pps、聚合组 0 限 3000pps：

```
echo 'l3 set 2 2000' > /sys/kernel/debug/rtl9617c_te/storm
echo 'agr set 0 3000' > /sys/kernel/debug/rtl9617c_te/storm
```

清除与复位：

```
echo 'l2 clear 3 umc' > /sys/kernel/debug/rtl9617c_te/storm
echo 'reset' > /sys/kernel/debug/rtl9617c_te/storm
```

**坑**：`rate 0` 被拒绝（要「停止」请用 `clear`）。`bps` 模式是 **kbps**，不是 bit/s。

## specpkt

`/sys/kernel/debug/rtl9617c_te/specpkt` — `0600` 读写

**作用**：特殊报文（OAM、MPCP、DHCP、ARP、PPPoE、NDP、UDF 等）的处理动作。PON 注册依赖这些报文，代码对关键项做了硬保护。

**保护规则**：`spb=7`（PON 专用段）与 EFM-OAM/MPCP/UDF0 类型禁止改写，返回 `-EPERM`。

**已有类型码**（硬件定义，可作为 `type` 参考）：

| 码 | 报文 |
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

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `l2 set <spb> <type> <action> [cos] [agr]` | spb 1–6（7 禁止）；type 0–31；action `fwd`/`trap`/`drop`/`limit` | L2 特殊报文动作。`cos` 为赋予的 COS；`agr` 为限速用的聚合组（仅 `limit` 时有意义） |
| `l3 set <tbl> <type> <action> [ldpid] [cos] [pol] [grp] [mrr]` | tbl 0/1；type 0–63；action `off`/`fwd`/`trap`/`drop`/`limit` | L3 特殊报文动作。`ldpid` 目的端口、`pol` policer 号、`grp` 聚合组、`mrr` 镜像标记 |
| `arp_filter off` | 无 | 关闭 ARP 过滤 |
| `arp_filter on <ip> <mask>` | IPv4 + 点分掩码 | 只允许该网段的 ARP 通过，其余丢弃（防 ARP 泛洪/欺骗） |

**示例**

```
echo 'l2 set 2 5 drop' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l2 set 2 5 trap 4' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l2 set 2 5 limit 0 1' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l3 set 0 12 trap 3' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'arp_filter on 192.168.1.0 255.255.255.0' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'arp_filter off' > /sys/kernel/debug/rtl9617c_te/specpkt
```

**坑**：动了 `spb` 段或 OAM/MPCP 相关项会让 ONU 掉注册，且现象是「PON 灯闪、无法上线」，很难联想到是这里改的。`arp_filter on` 用错网段会直接切断 ARP，表现为全网不通。

## l2_cls

`/sys/kernel/debug/rtl9617c_te/l2_cls` — `0600` 读写

**作用**：L2 ACL。32 个槽，1–31 可用，**槽 0 保留**。

**子命令**：

| 子命令 | 参数 | 说明 |
|---|---|---|
| `add <slot> <k=v ...>` | slot 1–31 | 新增规则。至少给一个匹配键，否则规则恒真 |
| `del <slot>` | 1–31 | 删除并释放其 ethtype 编码等资源 |
| `clear` | 无 | 清空全部用户槽 |

**add 的键**：

| 键 | 取值 | 含义 |
|---|---|---|
| `mac_da` | MAC | 目的 MAC 匹配 |
| `mac_sa` | MAC | 源 MAC 匹配 |
| `vid` | 0–4095 | VLAN ID 匹配 |
| `ethtype` | 0x0000–0xFFFF | 以太类型匹配。**会消耗一条 ethtype 编码表项**，表项有限，用完返回 `-ENOSPC` |
| `spcl` | 0–31 | 特殊报文码，见 `specpkt` 的类型码表 |
| `ip_sa` / `ip_da` | IPv4，可带 `/前缀` | 源/目的 IP 匹配 |
| `proto` | 0–255 或协议名 | 协议匹配 |
| `dport` / `sport` | 0–65535 | L4 端口 |
| `action` | `drop`（默认）/`trap`/`permit` | 命中动作 |
| `cos` | 0–7 | 命中后赋予的 COS |
| `pol` | < 512 | 绑定 L2 policer |
| `grp` | < 8 | 绑定聚合组 |

**示例**

```
echo 'add 3 vid=100 action=drop' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'add 4 mac_sa=aa:bb:cc:dd:ee:01 action=permit' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'add 5 ethtype=0x0806 pol=5 action=trap' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'del 3' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'clear' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

**坑**：不写 `action` 默认是 **drop**，很容易把「只想统计」的规则变成静默丢包。`ethtype` 表项少，反复 `add`/`del` 不同 ethtype 容易耗尽。

## pfc

`/sys/kernel/debug/rtl9617c_te/pfc` — `0600` 读写

**作用**：XGE6（10G 口）的 802.1Qbb 优先级流控。**与 802.3x Pause 互斥**，开 PFC 会清 Pause。

**前置条件**：必须存在 port6（10G），否则 `-EOPNOTSUPP`。

**子命令**：

| 子命令 | 说明 |
|---|---|
| `on` 或 `1` | 同时打开 TX 与 RX PFC |
| `off` 或 `0` | 两者全关，并恢复 802.3x Pause 能力 |
| `tx` | 只开 TX（对外发 PFC 帧，告诉对端「我这边拥塞」） |
| `rx` | 只开 RX（响应对端的 PFC 帧，暂停自己发送） |

**示例**

```
echo 'on' > /sys/kernel/debug/rtl9617c_te/pfc
echo 'rx' > /sys/kernel/debug/rtl9617c_te/pfc
echo 'off' > /sys/kernel/debug/rtl9617c_te/pfc
cat /sys/kernel/debug/rtl9617c_te/pfc
```

**坑**：交换机侧也开 PFC 而 NIC 侧只开 TX 时，会出现「只暂停不恢复」的死锁，表现为链路假死。两端 PFC 配置必须对称。

## shaper

`/sys/kernel/debug/rtl9617c_te/shaper` — `0400` **只读**，无子命令

**作用**：查看 L2TE/L3TE 整形器的最终生效状态。改速率不在这里，要改走 `tc`/`pie`/`te_flow policer`。

**输出**：

| 字段 | 含义 |
|---|---|
| `l2te_glb=.. (shaper_en=..)` | L2TE 全局整形使能 |
| `l3te_glb=..` | L3TE 全局整形字 |
| `l2te_ipg=.. sel=..` | L2TE 最小包间隔与选择位 |
| `l3te_ipg=.. sel=..` | L3TE 同上 |
| `lan_dq_bufs=..` | LAN 目的队列缓冲 |
| 后续行 | 每个队列的整形参数（速率/突发/使能） |

**示例**

```
cat /sys/kernel/debug/rtl9617c_te/shaper
head -2 /sys/kernel/debug/rtl9617c_te/shaper
```

**坑**：这里看到的值可能是 `tc` 或 `pie` 算出来的结果，与你在 `tc` 里写的值不完全一致（驱动会做单位换算与取整）。

---

# PON

目录 `/sys/kernel/debug/rtl9617c-pon/`，由 `pon/pon_debug.c`、`pon_debug_events.c`、`pon_debug_regs.c` 注册。

PON 是**独立硬件块**，与交换/转发没有任何耦合。这里的节点几乎全是只读观测：用来判断 ONU 有没有注册上、光功率是否正常、寄存器块是否已退出复位。只有两个节点可写，且都有额外门控。

## state

`/sys/kernel/debug/rtl9617c-pon/state` — `0400` 只读

**作用**：PON 的「总状态页」。第一次定位 PON 问题先看它。

**内容**：

| 项 | 含义 |
|---|---|
| `mode` | 当前 PON 模式：`epon` / `gpon` / `xgpon` / `xgspon`（由硬件 strapping 与固件决定，运行时不可改） |
| `mpcp` | MPCP 注册状态机所处阶段（未注册 / RANGING / 已注册） |
| `ploam` | PLOAM 状态（是否完成能力协商） |
| `onu_id` | 分配到的 ONU-ID（GPON）或 LLID（EPON） |
| `omcc` | OMCC（OMCI 通道）是否就绪 |
| `llid` | EPON 下已建立的逻辑链路数 |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/state
```

**坑**：`mode` 不能通过 debugfs 改。想换 GPON/XGS-PON 必须改板级配置或硬件 strapping。

## pdc

`/sys/kernel/debug/rtl9617c-pon/pdc` — `0400` 只读

**作用**：PDC（Physical Downstream Channel，下行物理通道）的配置与队列映射状态。下行数据从 OLT 来，经 PDC 分发到 GEM/LLID 队列。

**内容**：PDC 通道使能、端口映射表、各队列当前绑定情况。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/pdc
```

**坑**：下行不通但 `state` 显示已注册时，先看 PDC 的队列映射是否为空。

## puc

`/sys/kernel/debug/rtl9617c-pon/puc` — `0400` 只读

**作用**：PUC（Physical Upstream Channel，上行物理通道）状态，含 `queue_map_81bc` 的四个字（上行队列到 T-CONT/alloc-ID 的映射）。

**内容**：上行通道使能、队列映射四字、各队列的分配状态。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/puc
```

**坑**：上行没带宽（`speedtest` 上行极低）时，PUC 的队列映射与 OLT 下发的 alloc-ID 对不上是常见原因。

## mpcp

`/sys/kernel/debug/rtl9617c-pon/mpcp` — `0400` 只读

**作用**：MPCP（Multi-Point Control Protocol）子层状态：使能位、注册相关寄存器、GATE/REPORT 帧的收发计数。

**内容**：MPCP 使能、激光器开关状态、注册尝试次数、收到的 GATE/REPORT 计数。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/mpcp
```

## ploam

`/sys/kernel/debug/rtl9617c-pon/ploam` — `0400` 只读

**作用**：PLOAM（Physical Layer Operations, Administration and Maintenance）消息统计，是判断「为什么注册不上」的关键。

**内容**：

| 项 | 含义 |
|---|---|
| 收发计数 | 收到/发出的 PLOAM 消息数 |
| `mic_error` | MIC 校验失败次数。持续增长说明密钥/序列号不同步 |
| 最后一条收报文 | `type` / `seq` / `len` / 时间戳 |
| 最后一条发报文 | 同上 |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/ploam
```

**坑**：`mic_error` 增长通常意味着 ONU 侧密钥与 OLT 不一致（一机一密相关），不是光功率问题。

## itu_paths

`/sys/kernel/debug/rtl9617c-pon/itu_paths` — `0400` 只读

**作用**：ITU-T G.984 / G.9807 的路径（T-CONT / GEM port）表。

**内容**：

| 项 | 含义 |
|---|---|
| `port0..1` | 两个 PWT（physical wrapper termination）通道 |
| `cir/pir 索引 0..7` | OMCC 专用的 alloc-ID 段 |
| `cir/pir 索引 8..255` | GEM port 段，每个 GEM 对应一条路径 |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/itu_paths
```

**坑**：GEM port 映射错位会让「某个业务（如 IPTV）不通而其它正常」。

## xgpon

`/sys/kernel/debug/rtl9617c-pon/xgpon` — `0400` 只读

**作用**：XG-PON / XGS-PON 的 XGTC（XGEM Transmission Convergence）层状态。

**内容**：`XGTC` 就绪标志、`alloc_valid`、XGTC 控制字、`actp`（allocation control）字。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/xgpon
```

**坑**：GPON 模式下这个节点内容无意义（显示未就绪是正常的）。

## oam

`/sys/kernel/debug/rtl9617c-pon/oam` — `0400` 只读

**作用**：EPON OAM 子层状态（MPCP + OAM 扩展）。

**内容**：OAM 使能、发现的 OAM 对象、链路状态。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/oam
```

**坑**：**仅 EPON 模式有效**。GPON/XGS-PON 下这里是空的，不要误判为故障。

## omci

`/sys/kernel/debug/rtl9617c-pon/omci` — `0400` 只读

**作用**：OMCI/OMCC（ONU 管理控制通道）状态：OMCC 是否就绪、绑定的 GEM port、OMCI 消息计数。

**内容**：`omcc_ready`、GEM port 号、收发计数。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/omci
```

**坑**：`omcc_ready=0` 时 OLT 无法下发任何业务配置，表现为「链路已注册但完全不能上网」。这是注册成功但业务不通的首要排查点。

## optical

`/sys/kernel/debug/rtl9617c-pon/optical` — `0400` 只读

**作用**：光模块（BOSA）状态，来自 `optical_status` 寄存器块。

**内容**：发光功率、收光功率、温度、电压、Bias 电流、LOS（loss of signal）标志。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/optical
```

**坑**：收光功率过低（一般 < -27dBm）时先查光纤/分光器，不要先怀疑驱动。LOS 置位时其它 PON 状态都不可信。

## serdes

`/sys/kernel/debug/rtl9617c-pon/serdes` — `0400` 只读

**作用**：PON SerDes 的 CSR（控制和状态寄存器）快照：CDR 锁定、均衡器设置、误码状态。

**内容**：SerDes 各 CSR 值与锁定标志。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/serdes
```

**坑**：CDR 未锁定时光功率可能正常但收不到数据；这类问题通常与硬件/焊接相关。

## irq

`/sys/kernel/debug/rtl9617c-pon/irq` — `0400` 只读

**作用**：PON 中断统计：各中断源的触发次数与最后一次事件的摘要。

**内容**：每个中断位对应的计数、最后事件时间。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/irq
```

**坑**：某个中断计数疯长（如 RX error）说明链路有物理层问题，不是配置问题。

## events

`/sys/kernel/debug/rtl9617c-pon/events` — `0400` 只读

**作用**：PON 事件的环形缓冲区，保留最近若干条状态变迁，用来还原「什么时候掉的注册」。

**每行格式**：

```
seq=12 t_ms=34567 mode=gpon ph=mpcp ev=register_done a=1 b=0 c=0
```

| 字段 | 含义 |
|---|---|
| `seq` | 事件序号，单调递增，用于判断是否有丢事件 |
| `t_ms` | 相对开机的时间（毫秒） |
| `mode` | 当时 PON 模式 |
| `ph` | 所处子层（mpcp/ploam/omci/optical…） |
| `ev` | 事件名 |
| `a`/`b`/`c` | 三个附属参数（含义随事件类型变化） |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/events
tail -20 /sys/kernel/debug/rtl9617c-pon/events
```

**坑**：缓冲区会覆盖，长时间运行的机器只能看到最近一段；要长期观察需自己轮询抓取。

## events_clear

`/sys/kernel/debug/rtl9617c-pon/events_clear` — `0200` **只写**

**作用**：清空事件环形缓冲，让 `seq` 与内容从头开始，便于「清空后复现一次故障」。

**写什么**：任意非空内容即可（值被忽略）。

**示例**

```
echo 1 > /sys/kernel/debug/rtl9617c-pon/events_clear
```

**坑**：这是普通写，不需要 `debug_poke`。但清掉后旧事件永久丢失，故障复现前先 `cat events > /tmp/pon_events.bak`。

## regs

`/sys/kernel/debug/rtl9617c-pon/regs` — `0400` 只读

**作用**：按窗口（block）打印 PON MAC 的寄存器快照，每行 `name: off=val ...`。

**内容**：各寄存器块的当前值。未退出复位的块显示 `n/a (in reset)`。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/regs
grep 'in reset' /sys/kernel/debug/rtl9617c-pon/regs
```

**坑**：看到 `n/a (in reset)` 说明该块电源/时钟未就绪，此时读到的其它值也不可信。

## reg_write

`/sys/kernel/debug/rtl9617c-pon/reg_write` — `0200` **只写**，需 `debug_poke=1`

**作用**：直接写 PON MAC 块寄存器。**这是整份文档里风险最高的一条**。

**格式**：`"%x %x"`，即 `偏移 值`，两者都是十六进制（`0x` 前缀可选）。

**约束**：偏移必须 4 字节对齐，且小于 `PON_REG_MAX_OFFSET`；模块加载时未带 `debug_poke=1` 则一律 `-EPERM`。

**示例**

```
echo '0x10 0xdeadbeef' > /sys/kernel/debug/rtl9617c-pon/reg_write
```

**坑**：
- 无锁、无范围校验之外的保护，写错可能让 PON 永久起不来，只能重启。
- 不要在没有 `regs` 备份的情况下批量写。
- 生产设备上建议卸载模块或直接不编译该节点。

---

# 无线

## pe_status

`/sys/kernel/debug/ieee80211/phyX/pe_status` — `0444` 只读，无子命令

**作用**：rtw89 驱动为 RTL9617C 加的 Wi-Fi offload（WFO）状态，用来确认「Wi-Fi 流量到底有没有走硬件加速」。由 `package/kernel/mac80211/patches/rtl/106-wifi-rtw89-rtl9617c-wfo.patch` 注入。

**内容**：Packet Engine（PE）的卸载使能状态、已卸载的路径/队列信息。

**示例**

```
ls /sys/kernel/debug/ieee80211/
cat /sys/kernel/debug/ieee80211/phy0/pe_status
```

**坑**：`phyX` 编号会随加载顺序变化，多 phy 时不要写死 `phy0`。这是 mac80211 子目录下的节点，不属于上面三个 SoC 目录。

---

# 全部节点速查表

| 节点 | 路径 | 权限 | 写 | 一句话 |
|---|---|---|---|---|
| state | `4f4300000.ethernet/state` | 0400 | 否 | FE 健康度与资源占用 |
| flows | `4f4300000.ethernet/flows` | 0400 | 否 | 已发布流快照 |
| resources | `4f4300000.ethernet/resources` | 0400 | 否 | 资源位图 |
| mirror | `4f4300000.ethernet/mirror` | 0600 | 是 | 端口镜像（私有） |
| cls | `4f4300000.ethernet/cls` | 0600 | 是 | L3 分类器/PBR/CIDR |
| mcast | `4f4300000.ethernet/mcast` | 0600 | 是 | L2 组播 FIB |
| mcast_l3 | `4f4300000.ethernet/mcast_l3` | 0400 | 否 | L3 组播状态 |
| napt6 | `4f4300000.ethernet/napt6` | 0600 | 是 | IPv6 NAPT |
| tunnel | `4f4300000.ethernet/tunnel` | 0600 | 是 | 隧道/Dual 资源池 |
| te_flow | `rtl9617c_te/te_flow` | 0600 | 是 | policer/WRED/PIE/DoS 总控 |
| dos | `rtl9617c_te/dos` | 0600 | 是 | 16 类 DoS 检测 |
| hostpol | `rtl9617c_te/hostpol` | 0600 | 是 | 按 MAC 限速 |
| audit | `rtl9617c_te/audit` | 0600 | 是 | 分组计量与 pol2 |
| pie | `rtl9617c_te/pie` | 0600 | 是 | PIE/队列管理 |
| storm | `rtl9617c_te/storm` | 0600 | 是 | 洪水抑制 |
| specpkt | `rtl9617c_te/specpkt` | 0600 | 是 | 特殊报文动作 |
| l2_cls | `rtl9617c_te/l2_cls` | 0600 | 是 | L2 ACL |
| pfc | `rtl9617c_te/pfc` | 0600 | 是 | 10G 口 PFC |
| shaper | `rtl9617c_te/shaper` | 0400 | 否 | 整形器状态 |
| state（PON） | `rtl9617c-pon/state` | 0400 | 否 | PON 总状态 |
| pdc | `rtl9617c-pon/pdc` | 0400 | 否 | 下行通道 |
| puc | `rtl9617c-pon/puc` | 0400 | 否 | 上行通道 |
| mpcp | `rtl9617c-pon/mpcp` | 0400 | 否 | MPCP 状态 |
| ploam | `rtl9617c-pon/ploam` | 0400 | 否 | PLOAM 消息统计 |
| itu_paths | `rtl9617c-pon/itu_paths` | 0400 | 否 | GEM/T-CONT 路径 |
| xgpon | `rtl9617c-pon/xgpon` | 0400 | 否 | XGTC 状态 |
| oam | `rtl9617c-pon/oam` | 0400 | 否 | EPON OAM |
| omci | `rtl9617c-pon/omci` | 0400 | 否 | OMCC 就绪 |
| optical | `rtl9617c-pon/optical` | 0400 | 否 | 光功率/温度 |
| serdes | `rtl9617c-pon/serdes` | 0400 | 否 | SerDes CSR |
| irq | `rtl9617c-pon/irq` | 0400 | 否 | 中断计数 |
| events | `rtl9617c-pon/events` | 0400 | 否 | 事件环 |
| events_clear | `rtl9617c-pon/events_clear` | 0200 | 是 | 清事件环 |
| regs | `rtl9617c-pon/regs` | 0400 | 否 | 寄存器快照 |
| reg_write | `rtl9617c-pon/reg_write` | 0200 | 是 | 直写寄存器（高风险） |
| pe_status | `ieee80211/phyX/pe_status` | 0444 | 否 | 无线 offload 状态 |

---

# 使用提醒

- 全部节点重启不保留；需要持久化写进开机脚本。
- 驱动在链路变化、下 VLAN/STP、流更新时会重写相关寄存器，手写的值可能被覆盖，这是架构行为。
- 会改变转发行为的写（`cls add`、`mire`、`l2_cls add`、`storm`、`specpkt`、`dos type`）请先记录原值并准备回滚。
- 涉及 PON 的写（`reg_write`）风险最高，只建议在实验设备上做。
- 本文所有参数范围来自驱动源码里的校验代码，不代表硬件全部能力；不同芯片版本可能更窄。
