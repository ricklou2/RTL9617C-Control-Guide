# 命令參考

**語言:** [English](../en/command-reference.md) · [簡體中文](../zh-Hans/command-reference.md) · 繁體中文

[返回 README](../../README.zh-Hant.md)

每個節點都寫在 `debugfs` 裡，路徑固定如下（目錄名 `4f4300000.ethernet` 來自 DTS 的 `ethernet@4f4300000`，以實機 `ls /sys/kernel/debug` 為準）：

- FE 轉發引擎：`/sys/kernel/debug/4f4300000.ethernet/`
- TE 流量引擎：`/sys/kernel/debug/rtl9617c_te/`
- PON：`/sys/kernel/debug/rtl9617c-pon/`

所有寫命令都是「一次 write 一條命令」，用 shell 重定向即可：

```
echo '<命令>' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

寫失敗返回 `-EINVAL`（引數錯）或 `-EPERM`/`-EOPNOTSUPP`（硬體不支援/被禁止），`dmesg` 裡一般沒有額外提示。

## 模組導航

**FE**：[state](#state) · [flows](#flows) · [resources](#resources) · [mirror](#mirror) · [cls](#cls) · [mcast](#mcast) · [mcast_l3](#mcast_l3) · [napt6](#napt6) · [tunnel](#tunnel)

**TE**：[te_flow](#te_flow) · [dos](#dos) · [hostpol](#hostpol) · [audit](#audit)

**NI**：[pie](#pie) · [storm](#storm) · [specpkt](#specpkt) · [l2_cls](#l2_cls) · [pfc](#pfc) · [shaper](#shaper)

**PON**：[state 等 16 項](#pon)

**無線**：[pe_status](#pe_status)

---

# FE 轉發引擎

## state

`/sys/kernel/debug/4f4300000.ethernet/state` — 權限 `0400`（只讀）

FE 引擎的全域狀態與資源佔用總覽，輸出包含 `source_mac=已用/總數`、`interface=已用/總數`、`mtu=已用/總數`、`hash=已用/總數`、`counted=已用/總數`，以及每條 TX/RX 佇列的 `tx_acct[...]`/`rx_acct[...]` 使用者計數和映象彙總行（`enabled=`、`mode=`、`arg0..2`、`len`、`ctrl`、`mirrored_flows`）。排查「流表滿 / hash 衝突 / 埠計數異常」時先看這裡。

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

`/sys/kernel/debug/4f4300000.ethernet/flows` — 權限 `0400`（只讀）

當前所有已發布流的快照，每行一條，格式形如：

```
cookie=1a2b in=lan1 out=lan3 hash=12 counter=5 cos=3 cos_set=1 proto=17 packets=42 bytes=9000 learned=1 deleting=0 pol=-1 host=1
```

`in`/`out` 是網絡卡名，`hash` 是 FE hash 槽位，`pol`>0 表示繫結了 TE policer，`host` 表示主機/CPU 相關流。確認某條五元組是否真的進了硬體，就看這一行。

**示例**

看全部流：

```
cat /sys/kernel/debug/4f4300000.ethernet/flows
```

統計流數量：

```
wc -l < /sys/kernel/debug/4f4300000.ethernet/flows
```

挑出綁了 policer 的流：

```
grep -v 'pol=-1' /sys/kernel/debug/4f4300000.ethernet/flows
```

## resources

`/sys/kernel/debug/4f4300000.ethernet/resources` — 權限 `0400`（只讀）

硬體資源池的佔用明細：source MAC 表、interface 表、MTU 表、hash 表、counted 表各自的使用量與分配點陣圖。屬於只讀診斷，不可寫。

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/resources
```

## mirror

`/sys/kernel/debug/4f4300000.ethernet/mirror` — 權限 `0600`（讀寫）

埠映象。這是**私有實現**，標準 DSA 的 `tc mirred` 在這顆晶片上不生效，必須走這個節點。讀操作列印當前映象狀態與 4 條 L2FE MIRE 規則：

```
enabled=1 mode=selective arg0=2 arg1=0 arg2=0 len=128 ctrl=0x80000001 mirror_len=0x80 mirrored_flows=3
mire_ctrl=0x00000000 drop_src=0 keep_old=0 lspid_remap=0
mire[0] mode=ingress(1) lspid=2 ldpid=0 flowid=0 dst_ldpid=5 rx_mirror=0
```

寫命令共 7 條（原始碼 `fe_main.c` 的 usage 註釋原文）：

| 命令 | 作用 |
|---|---|
| `disable` | 清空 L3PE 映象暫存器 |
| `raw <arg0> <arg1> <arg2>` | 直接寫三個欄位（arg0 6bit / arg1 3bit / arg2 8bit） |
| `port <arg0>` 或 `enable <arg0>` | 簡寫，只設 arg0；arg0 落在 16–23 段會返回 `-EINVAL` |
| `len <bytes>` | 映象複製長度（12bit） |
| `mode <global\|selective>` | 全域映象所有流，還是按流/CLS 選擇性映象 |
| `flow <hash_index> <0\|1>` | 對某條已發布流單獨開關 MRR_EN |
| `mire <sess 0..3> <off\|ingress\|egress> [src_ldpid] [dst_ldpid] [rx_mir]` | 配一條 L2FE MIRE 規則；`ingress` 時 src 是 lspid，`egress` 時 src 是 ldpid |
| `mire-ctrl <drop_src> <keep_old> <lspid_remap>` | 三個 0/1 開關 |

**示例**

把 lan2 的流量映象到 lan4（先全域）：

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

設定複製長度 128 位元組：

```
echo 'len 128' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

只映象其中一條流（先 `cat flows` 找 hash）：

```
echo 'mode selective' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'flow 12 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

配一條入口 MIRE 規則（會話 0，源 lspid=2，目的 ldpid=5）：

```
echo 'mire 0 ingress 2 5' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

帶 RX 映象：

```
echo 'mire 0 ingress 2 5 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

清掉會話 0：

```
echo 'mire 0 off' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

全部關閉：

```
echo 'disable' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

## cls

`/sys/kernel/debug/4f4300000.ethernet/cls` — 權限 `0600`（讀寫）

L3 分類器（CLS）規則表，直寫硬體行。分成 WAN / LAN 兩個 profile，user 行之外還有 0..15、128..143 被 tunnel 保留。讀操作列印 `wan_rows=x/y lan_rows=x/y reserved_tunnel_rows=0..15,128..143` 以及每條規則的完整欄位。

命令：

| 命令 | 作用 |
|---|---|
| `add <k=v ...>` | 新增/覆蓋一條規則 |
| `del <profile> <slot>` | 刪除指定 profile 的 slot（profile 可寫 `wan`/`lan`/`0`/`1`） |
| `flush [wan\|lan\|all]` | 批次清空 |

`add` 支援的鍵（原始碼 `cls_cmd_add` 全表）：

`profile`（wan/lan/0/1，預設 lan）、`slot`／`id`（槽位）、`type`（`full` 強制完整鍵 / `v6` / `v4` / `auto`）、`pri`（0–15，越小越優先）、`rslt`（0–3）、`override`（0/1，置 1 會強制 rslt=3 且 pri=15）、`src`／`dst`（IPv4/IPv6 CIDR，如 `10.0.0.0/8`）、`proto`、`sport`、`dport`（支援 `100-200` 區間）、`dscp`、`ecn`、`vid`、`lspid`、`frag`、`ttl1`、`mc`、`mac_sa`、`tcp_flags`、`action`（`drop`/`redirect`｜`pbr`/`trap`/`qos`｜`permit`｜`mirror`）、`ldpid`（`pe0`/`pe1`/`cpu0` 或數字）、`deepq`、`continue`、`set_cos`、`set_dscp`、`pol1`、`pol2`、`pol3`、`mirror`、`dmac`、`smac`。

**示例**

丟棄來自 10.1.2.0/24 的 UDP 53：

```
echo 'add profile=lan pri=5 src=10.1.2.0/24 proto=udp dport=53 action=drop' > /sys/kernel/debug/4f4300000.ethernet/cls
```

把源 192.168.1.10 的 TCP 1000-2000 重定向到 pe1，並改 COS=5：

```
echo 'add profile=lan src=192.168.1.10/32 proto=tcp sport=1000-2000 action=redirect ldpid=pe1 set_cos=5' > /sys/kernel/debug/4f4300000.ethernet/cls
```

按目的 MAC 映象：

```
echo 'add profile=lan dmac=aa:bb:cc:dd:ee:ff action=mirror' > /sys/kernel/debug/4f4300000.ethernet/cls
```

指定固定槽位 7 寫（便於回滾定位）：

```
echo 'add profile=lan slot=7 pri=15 proto=icmp action=trap' > /sys/kernel/debug/4f4300000.ethernet/cls
```

刪掉 lan profile 的第 7 槽：

```
echo 'del lan 7' > /sys/kernel/debug/4f4300000.ethernet/cls
```

清空全部：

```
echo 'flush all' > /sys/kernel/debug/4f4300000.ethernet/cls
```

看規則表：

```
cat /sys/kernel/debug/4f4300000.ethernet/cls
```

## mcast

`/sys/kernel/debug/4f4300000.ethernet/mcast` — 權限 `0600`（讀寫）

L2 組播 FIB 表（ARB MC）。64 個 FIB 槽位 + MCGID 點陣圖分配器。讀操作列印 `ready=`、`last:`、`mce_hdr`、`mcgid bitmap`、`allocated`、每個 `mce N: mcgid= members=`、以及 `group <mac> vid= mcgid= ports=`。

命令（原始碼 usage 註釋原文）：

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，讀側才是 dump |
| `alloc` | 申請一個軟體 MCGID，結果看 `last:` |
| `free <mcgid>` | 釋放一個引用 |
| `get <mcgid>` | 把該組的快照打回 `last:` |
| `set <mcgid> <w0> <w1> <w2>` | 直接寫該組唯一成員的 3 個 ARB MC FIB 字 |
| `member <mcgid> <idx> <w0> <w1> <w2>` | 寫指定槽位（idx<64） |
| `program <mcgid> <mask> <w0> <w1> <w2>` | 重建埠掩碼（64bit 十六進位制）並寫 3 個字 |
| `program-ports <mcgid> <mask>` | 只重建埠掩碼 |

**示例**

申請一個組：

```
echo 'alloc' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

用返回的 mcgid（假設是 5）設定成員字：

```
echo 'set 5 0x00000001 0x00000002 0x00000003' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

把組 5 的埠掩碼設為 bit0/bit2：

```
echo 'program-ports 5 0x5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

寫指定槽位 3：

```
echo 'member 5 3 0x11 0x22 0x33' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

檢視：

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast
```

釋放：

```
echo 'free 5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

## mcast_l3

`/sys/kernel/debug/4f4300000.ethernet/mcast_l3` — 權限 `0400`（只讀）

L3 組播（IGMP/MLD 代理與 MFC 解除安裝）狀態。首行 `enabled= mcast_hw= routes= learned= updates= rejects= drops=`，隨後是 `vif`、`mfc v4/v6`、`flow v4/v6` 明細。只讀。

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

只看路由數：

```
head -1 /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

## napt6

`/sys/kernel/debug/4f4300000.ethernet/napt6` — 權限 `0600`（讀寫）

IPv6 NAPT（NAPT66）的 action 模板與 64bit 字首表。預設關閉，由模組引數 `napt6_enable` 控制；關閉時只有 `dump` 可用。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，讀側輸出 |
| `pack` | 用內部解碼結果重新打包，做 12 字往返自檢 |
| `action-raw <48位元組十六進位制>` | 直接灌 12 個 action 字（96 個 hex 字元，可帶空格/冒號） |
| `prefix-add <u64 字首>` | 加一條字首，返回索引 |
| `prefix-del <idx>` | 刪字首 |
| `prefix-get <idx>` | 讀回字首與引用數 |

**示例**

讀狀態：

```
cat /sys/kernel/debug/4f4300000.ethernet/napt6
```

自檢打包：

```
echo 'pack' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

加字首：

```
echo 'prefix-add 0x0000000000000001' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

讀字首 0：

```
echo 'prefix-get 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

刪字首 0：

```
echo 'prefix-del 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

## tunnel

`/sys/kernel/debug/4f4300000.ethernet/tunnel` — 權限 `0600`（讀寫）

L3 隧道/Dual（DS-Lite、6RD、MAP-T、VXLAN、L2TP/PPTP）資源池：content / control / FMR 三類槽位，外加 EIF hash 表。首行是 `ready= dual_hdr= ecn_check= 6rd_remap=(pre,suf) mapt=(pre,fmr,drf) vxlan_sport=a..b vxlan_dport0= last:`，然後是三類點陣圖、各槽 `owner/type`、EIF hash 槽與物理行。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作 |
| `content-alloc` / `control-alloc` / `fmr-alloc` | 申請一個槽，返回索引 |
| `content-free N` / `control-free N` / `fmr-free N` | 釋放 |
| `content-get N` / `control-get N` / `fmr-get N` | 讀回並格式化到 `last:` |
| `content-raw N <hex>` | 直接寫 content 16 字 |
| `control-raw N <w0..w15>` | 直接寫 control 16 字（十進位制/0x） |
| `control-set N <型別>` | 只改型別欄位 |
| `fmr-set N <prefix_hi> <prefix_lo> <word2>` | 寫 FMR 三個字 |
| `eif-alloc N <param>` / `eif-free N` / `eif N` | EIF hash 槽分配/釋放/查詢物理行 |
| `vxlan-dport N <port>` | 設定 VXLAN 目的埠表項 |
| `vxlan-sport-range N <max>` | 設定源埠範圍 N..max |
| `ecn-check 0\|1` | 開關 ECN 檢查 |
| `6rd-remap 0\|1 [pre] [suf]` | 6RD 地址重對映，pre 0–31、suf 0–63 |
| `mapt-cfg <32\|40\|48\|56\|64\|96> [fmr] [drf]` | MAP-T 字首長度與 FMR 索引 |

`control-set` 的型別名：`ds-lite`（別名 `IP4INIP6`）、`6rd`、`mapt`（別名 `MAP-T`）、`vxlan`、`l2tp`、`pptp`。

**示例**

看資源：

```
cat /sys/kernel/debug/4f4300000.ethernet/tunnel
```

申請一個 control 槽（假設得到 3）：

```
echo 'control-alloc' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

把它標成 VXLAN：

```
echo 'control-set 3 vxlan' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

設 VXLAN 目的埠 4789（槽 0）：

```
echo 'vxlan-dport 0 4789' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

設源埠範圍 10000..20000：

```
echo 'vxlan-sport-range 10000 20000' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

開 ECN 檢查：

```
echo 'ecn-check 1' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

配置 MAP-T，字首 32bit：

```
echo 'mapt-cfg 32 0 0' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

釋放：

```
echo 'control-free 3' > /sys/kernel/debug/4f4300000.ethernet/tunnel
```

---

# TE 流量引擎

## te_flow

`/sys/kernel/debug/rtl9617c_te/te_flow` — 權限 `0600`（讀寫）

TE 側的限速器（policer）、聚合組（group）、WRED profile / 繫結 / AFGS、PIE 與 DoS 總開關。讀操作匯出全部槽位狀態。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，讀側輸出 |
| `policer <slot> <cir_kbps> <pir_kbps> <cbs> <pbs>` | 配置單個 flow policer，不存在則自動分配 |
| `policer-free <slot>` | 釋放 |
| `grp <slot> <cir> <pir> <cbs> <pbs>` | 配置聚合組 policer |
| `grp-free <slot>` | 釋放聚合組 |
| `wred <queue> <profile> [field\|all]` | 把 WRED profile 綁到佇列的某個欄位（或全部） |
| `wred-prof <profile> <w0..w7>` | 直接寫 8 個 profile 字 |
| `wred-dump <profile>` | 匯出某個 profile（結果進 dmesg） |
| `wred-ctrl <0\|1> [ecn]` | WRED 總開關，可選同時開 ECN；開 WRED 會切走 PIE |
| `wred-cfg <fast_decay 0\|1> <weight 0..15> [sel_worst 0\|1]` | AFGS 衰減引數 |
| `wred-afgs <idx> <depth> [depth_eq1]` | 寫一條 AFGS 表項 |
| `pie <port> <value>` | 直接寫 PIE/WRED 埠使能字（原樣透傳） |
| `dos on\|off` | DoS 引擎總開關 |

**示例**

給 flow 槽 3 配 100M/200M 限速，CBS/PBS 用 0：

```
echo 'policer 3 100000 200000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

配聚合組 1：

```
echo 'grp 1 500000 500000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

開啟 WRED 並同時開 ECN：

```
echo 'wred-ctrl 1 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

佇列 0 綁 profile 2（只綁預設欄位）：

```
echo 'wred 0 2' > /sys/kernel/debug/rtl9617c_te/te_flow
```

佇列 0 全欄位綁 profile 2：

```
echo 'wred 0 2 all' > /sys/kernel/debug/rtl9617c_te/te_flow
```

設 AFGS 衰減權重 8、開快速衰減：

```
echo 'wred-cfg 1 8' > /sys/kernel/debug/rtl9617c_te/te_flow
```

開 DoS：

```
echo 'dos on' > /sys/kernel/debug/rtl9617c_te/te_flow
```

檢視全部：

```
cat /sys/kernel/debug/rtl9617c_te/te_flow
```

## dos

`/sys/kernel/debug/rtl9617c_te/dos` — 權限 `0600`（讀寫）

DoS 攻擊檢測表：16 種攻擊型別，每種可獨立使能並選擇硬體動作（丟棄 / 上送 CPU）。

攻擊型別名（原始碼 `te_dos_type_name` 全表）：

`icmp_flood` · `fin_flood` · `syn_flood` · `syn_with_data` · `udp_bomb` · `ping_of_death` · `icmp_fragment` · `tcp_frag_error` · `tcp_short_hdr` · `syn1024` · `null_scan` · `xma_scan` · `syn_fin_scan` · `blat_attacks` · `land_attacks` · `smac_eq_dmac`

| 命令 | 作用 |
|---|---|
| `dump` | 空操作，讀側輸出 |
| `type <型別> on\|drop\|trap\|off` | 單個 L3 型別：`on`/`drop` 硬體丟棄，`trap` 上送 CPU，`off` 關閉 |
| `l2-type <型別> on\|drop\|trap\|off` | 同上，L2 型別 |
| `type-en <值>` / `l2-type-en <值>` | 直接寫型別使能點陣圖 |
| `th <型別> <值>` | 寫閾值（9bit 候選欄位） |
| `l2-th <型別> <值>` | L2 閾值 |
| `pol-id <型別> <值>` | 寫 L3 policy id（L2 無此欄位，返回 `-EOPNOTSUPP`） |
| `port-mask <mask>` / `l2-port-mask <mask>` | 埠掩碼（64bit） |
| `trap <欄位> <值>` / `l2-trap <欄位> <值>` | 配置上送 CPU 事件欄位：`ldpid`、`cos`、`keep`、`t0`–`t5` |
| `drop <欄位> <值>` | 配置丟棄事件欄位 |
| `flood` / `l2-flood` | 空操作，計數在讀側 dump |
| `flood-clear` / `l2-flood-clear` | 清洪泛計數 |
| `flood-unit <值>` / `l2-flood-unit <值>` | 設洪泛計數單位 |
| `l3-raw <w0..wN>` / `l2-raw <w0..wN>` | 整表灌 32bit 字 |
| `l3-blit <mask> <w0..wN>` / `l2-blit <mask> <w0..wN>` | 帶掩碼的整表寫入 |

**示例**

開 SYN flood 並上送 CPU：

```
echo 'type syn_flood trap' > /sys/kernel/debug/rtl9617c_te/dos
```

關掉 ICMP flood：

```
echo 'type icmp_flood off' > /sys/kernel/debug/rtl9617c_te/dos
```

設定 SYN flood 閾值 200：

```
echo 'th syn_flood 200' > /sys/kernel/debug/rtl9617c_te/dos
```

上送 CPU 事件的 ldpid 設為 16：

```
echo 'trap ldpid 16' > /sys/kernel/debug/rtl9617c_te/dos
```

只讓 0、1、2 號口參與檢測：

```
echo 'port-mask 0x7' > /sys/kernel/debug/rtl9617c_te/dos
```

清洪泛計數：

```
echo 'flood-clear' > /sys/kernel/debug/rtl9617c_te/dos
```

檢視：

```
cat /sys/kernel/debug/rtl9617c_te/dos
```

## hostpol

`/sys/kernel/debug/rtl9617c_te/hostpol` — 權限 `0600`（讀寫）

主機策略表（按 MAC 的 ingress/egress 雙向量限速）。讀操作 dump 表項與 MIB。

| 命令 | 作用 |
|---|---|
| `dump` | 空操作 |
| `add <mac> <ingress> <egress> [ivm egm]` | 加一條；第 3、4 引數是可選的 meter 編號（`0` 為自動） |
| `del <mac>` | 刪除 |
| `lookup <mac>` | 查詢該 MAC 的 ingress/egress 限速與是否繫結 |
| `mib` | 匯出計數 |
| `mib-clear` | 清零 |

**示例**

限制 aa:bb:cc:dd:ee:ff 上下行各 100/200：

```
echo 'add aa:bb:cc:dd:ee:ff 100 200' > /sys/kernel/debug/rtl9617c_te/hostpol
```

查詢：

```
echo 'lookup aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
```

刪除：

```
echo 'del aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
```

看計數：

```
cat /sys/kernel/debug/rtl9617c_te/hostpol
```

## audit

`/sys/kernel/debug/rtl9617c_te/audit` — 權限 `0600`（讀寫）

審計/分組計量（按組統計收發並做 pol2 限速）。

| 命令 | 作用 |
|---|---|
| `enable 0\|1` | 總開關 |
| `name <組號> <名字>` | 給組起名（組號 1..N-1） |
| `rate <組號> <上行kbps> <下行kbps>` | 設速率 |
| `rate-clear` | 清全部速率 |
| `clear [組號]` | 清 MIB（不帶組號清全部） |
| `mode 0\|1` | 切換 pol2 配置模式 |
| `pol1_dummy 0\|1` | 除錯用 pol1 佔位 |

**示例**

開啟審計：

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/audit
```

給 2 號組起名 lan：

```
echo 'name 2 lan' > /sys/kernel/debug/rtl9617c_te/audit
```

設 2 號組 10M/20M：

```
echo 'rate 2 10000 20000' > /sys/kernel/debug/rtl9617c_te/audit
```

清 2 號組計數：

```
echo 'clear 2' > /sys/kernel/debug/rtl9617c_te/audit
```

檢視：

```
cat /sys/kernel/debug/rtl9617c_te/audit
```

---

# NI / L2 安全 / QoS

## pie

`/sys/kernel/debug/rtl9617c_te/pie` — 權限 `0600`（讀寫）

L3TE 的 PIE / 佇列管理（8 埠、64 VOQ、多緩衝池）。和 WRED 互斥：開 PIE 會清 `WRED_EN`、置 `CM_SEL_PIE`。

| 命令 | 作用 |
|---|---|
| `reset` | 復位 PIE 硬體 |
| `enable 0\|1` | 總開關 |
| `port <dir 0\|1> <ldpid> <0\|1>` | 按方向+埠開關 PIE |
| `map <lpid> <cos> <pvoq> <0\|1>` | VOQ 對映 |
| `target <v\|all> <p\|all> <tgt> [lo] [hi] [brst]` | 延遲目標/高低閾值/突發復位，`all` 表示整段 |
| `rate <v\|all> <mbps> [peak_mbps]` | 服務速率與峰值速率 |
| `pool <p> <buff> <a> <b> <ceil> <qfull> <burst> <mean>` | 緩衝池引數（8 個引數，順序固定） |
| `aqm <mid> <big> [inter]` | AQM 中/大包閾值與間隔 |
| `ecn 0\|1` | ECN 標記 |

**示例**

開 PIE：

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/pie
```

8 號邏輯埠 COS 3 對映到 VOQ 5：

```
echo 'map 8 3 5 1' > /sys/kernel/debug/rtl9617c_te/pie
```

所有 VOQ、所有池把延遲目標設為 5000，burst 設為 100：

```
echo 'target all all 5000 0 0 100' > /sys/kernel/debug/rtl9617c_te/pie
```

所有 VOQ 服務速率 1000Mbps、峰值 2000Mbps：

```
echo 'rate all 1000 2000' > /sys/kernel/debug/rtl9617c_te/pie
```

池 0 引數（buff=64, a=32, b=512, ceil=0x0fffffff, qfull=1000, burst=200, mean=8）：

```
echo 'pool 0 64 32 512 268435455 1000 200 8' > /sys/kernel/debug/rtl9617c_te/pie
```

AQM 閾值：

```
echo 'aqm 128 2048' > /sys/kernel/debug/rtl9617c_te/pie
```

開 ECN：

```
echo 'ecn 1' > /sys/kernel/debug/rtl9617c_te/pie
```

復位：

```
echo 'reset' > /sys/kernel/debug/rtl9617c_te/pie
```

## storm

`/sys/kernel/debug/rtl9617c_te/storm` — 權限 `0600`（讀寫）

L2 廣播/組播/未知單播的洪水抑制（storm guard），底層是 L2TE policer。

| 命令 | 作用 |
|---|---|
| `l2 set <port> <type> <rate> [mode] [burst]` | 按埠+型別限速 |
| `l2 clear <port> <type>` | 清除 |
| `l3 set <slot 0..7> <rate> [mode] [burst]` | 按 L3 槽位限速 |
| `l3 clear <slot>` | 清除 |
| `agr set <grp 0..7> <rate> [mode] [burst]` | 按聚合組限速 |
| `agr clear <grp>` | 清除 |
| `reset` | 復位全部 |

`<type>` 取 `uuc`（等同 `dlf`）、`umc`、`bc`（等同 `bcast`）。`mode` 預設 `pps`，寫 `bps` 切到頻寬單位。`rate` 不能為 0。

**示例**

限制 lan3（埠 3）的廣播為 1000 pps，突發 100：

```
echo 'l2 set 3 bc 1000 pps 100' > /sys/kernel/debug/rtl9617c_te/storm
```

限制埠 3 的未知單播為 5Mbps：

```
echo 'l2 set 3 uuc 5000 bps' > /sys/kernel/debug/rtl9617c_te/storm
```

清除埠 3 的組播限制：

```
echo 'l2 clear 3 umc' > /sys/kernel/debug/rtl9617c_te/storm
```

L3 槽 2 限 2000 pps：

```
echo 'l3 set 2 2000' > /sys/kernel/debug/rtl9617c_te/storm
```

聚合組 0 限 3000 pps：

```
echo 'agr set 0 3000' > /sys/kernel/debug/rtl9617c_te/storm
```

全部復位：

```
echo 'reset' > /sys/kernel/debug/rtl9617c_te/storm
```

## specpkt

`/sys/kernel/debug/rtl9617c_te/specpkt` — 權限 `0600`（讀寫）

特殊報文處理（OAM/MPCP/UDF 等）。程式碼裡硬隔離：`spb=7` 與 EFM-OAM/MPCP/UDF0 型別禁止改寫（返回 `-EPERM`），避免打斷 PON 註冊。

| 命令 | 作用 |
|---|---|
| `l2 set <spb 1..6> <type 0..31> <fwd\|trap\|drop\|limit> [cos] [agr]` | L2 特殊報文動作 |
| `l3 set <tbl 0\|1> <type 0..63> <off\|fwd\|trap\|drop\|limit> [ldpid] [cos] [pol] [grp] [mrr]` | L3 特殊報文動作 |
| `arp_filter off` 或 `arp_filter on <ip> <mask>` | ARP 過濾 |

**示例**

把 L2 spb=2、type=5 的報文丟棄：

```
echo 'l2 set 2 5 drop' > /sys/kernel/debug/rtl9617c_te/specpkt
```

上送 CPU 並帶 COS 4：

```
echo 'l2 set 2 5 trap 4' > /sys/kernel/debug/rtl9617c_te/specpkt
```

對該類報文限速（用 agr 組 1）：

```
echo 'l2 set 2 5 limit 0 1' > /sys/kernel/debug/rtl9617c_te/specpkt
```

L3 表 0 type 12 重定向到 ldpid 3：

```
echo 'l3 set 0 12 trap 3' > /sys/kernel/debug/rtl9617c_te/specpkt
```

開啟 ARP 過濾（只允許 192.168.1.0/24 的 ARP）：

```
echo 'arp_filter on 192.168.1.0 255.255.255.0' > /sys/kernel/debug/rtl9617c_te/specpkt
```

關閉：

```
echo 'arp_filter off' > /sys/kernel/debug/rtl9617c_te/specpkt
```

## l2_cls

`/sys/kernel/debug/rtl9617c_te/l2_cls` — 權限 `0600`（讀寫）

L2 ACL（32 個槽，1..31 可用；槽 0 保留）。讀操作匯出規則表。

| 命令 | 作用 |
|---|---|
| `add <slot 1..31> <k=v ...>` | 加規則 |
| `del <slot>` | 刪規則 |
| `clear` | 清全部 |

`add` 支援的鍵：`mac_da`、`mac_sa`、`vid`（0–4095）、`ethtype`（會佔一條 ethtype 編碼表項）、`spcl`（特殊報文碼 0–31）、`ip_sa`／`ip_da`（支援 `/字首`，如 `10.0.0.0/24`）、`proto`、`dport`、`sport`、`action`（`drop`/`trap`/`permit`，預設 `drop`）、`cos`、`pol`（<512）、`grp`（<8）。

**示例**

丟棄 VID 100 的報文：

```
echo 'add 3 vid=100 action=drop' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

放行來自 aa:bb:cc:dd:ee:01 的所有幀：

```
echo 'add 4 mac_sa=aa:bb:cc:dd:ee:01 action=permit' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

限制 ethtype 0x0806（ARP）到 policer 5：

```
echo 'add 5 ethtype=0x0806 pol=5 action=trap' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

刪 3 號槽：

```
echo 'del 3' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

清空：

```
echo 'clear' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

## pfc

`/sys/kernel/debug/rtl9617c_te/pfc` — 權限 `0600`（讀寫）

XGE6（10G 口）的 802.1Qbb PFC。和 802.3x Pause 互斥，開 PFC 會清 Pause。要求 port6（10G）存在，否則返回 `-EOPNOTSUPP`。

| 命令 | 作用 |
|---|---|
| `on` / `1` | 同時開 TX+RX PFC |
| `off` / `0` | 全關 |
| `tx` | 只開 TX |
| `rx` | 只開 RX |

**示例**

開 PFC：

```
echo 'on' > /sys/kernel/debug/rtl9617c_te/pfc
```

只開 RX：

```
echo 'rx' > /sys/kernel/debug/rtl9617c_te/pfc
```

關：

```
echo 'off' > /sys/kernel/debug/rtl9617c_te/pfc
```

檢視：

```
cat /sys/kernel/debug/rtl9617c_te/pfc
```

## shaper

`/sys/kernel/debug/rtl9617c_te/shaper` — 權限 `0400`（只讀）

L2TE/L3TE 的整形器狀態：首行 `l2te_glb=... (shaper_en=..) l3te_glb=...`，第二行 `l2te_ipg=.. sel=.. l3te_ipg=.. sel=.. lan_dq_bufs=..`，隨後是各佇列的整形引數。**只讀**，改速率請走 `tc`/`pie`/`te_flow policer`。

**示例**

```
cat /sys/kernel/debug/rtl9617c_te/shaper
```

只看全域行：

```
head -2 /sys/kernel/debug/rtl9617c_te/shaper
```

---

# PON

目錄 `/sys/kernel/debug/rtl9617c-pon/`，除 `events_clear` 與 `reg_write` 外全部是 `0400` 只讀診斷。PON 與交換是兩套硬體，這裡只做狀態觀測。

| 節點 | 內容 |
|---|---|
| `state` | 當前 PON 模式（epon/gpon/xgpon/xgspon）、MPCP 註冊狀態、PLOAM 狀態、ONU ID、OMCC 就緒、LLID 數 |
| `pdc` | PDC（下行）通道狀態與佇列對映 |
| `puc` | PUC（上行）通道狀態、`queue_map_81bc` 四個字 |
| `mpcp` | MPCP 暫存器/使能/註冊幀計數 |
| `ploam` | PLOAM 收發計數、MIC 錯誤、最後一條收/發報文的 type/seq/len/時間 |
| `itu_paths` | ITU-T G.984/G.9807 路徑表：port0..1=pvt，cir/pir 索引 0..7=omcc、8..255=gem |
| `xgpon` | XGTC 就緒、alloc_valid、XGTC ctrl/actp 字 |
| `oam` | EPON OAM 狀態（僅 EPON 模式有效） |
| `omci` | OMCI/OMCC 就緒與 GEM 埠 |
| `optical` | 光模組狀態（`optical_status` 塊暫存器） |
| `serdes` | SerDes CSR 狀態 |
| `irq` | PON 中斷統計與最後事件 |
| `events` | 環形事件緩衝區，每行 `seq= t_ms= mode= ph= ev= a= b= c=` |
| `events_clear` | `0200` 只寫，清空事件環 |
| `regs` | 按視窗列印各暫存器塊（`name: off=val ...`），未就緒的塊顯示 `n/a (in reset)` |
| `reg_write` | `0200` 只寫，直接寫 MAC 塊暫存器，**需載入時 `debug_poke=1`** |

`reg_write` 的格式是 `"%x %x"`（偏移 值），偏移必須 4 位元組對齊且小於 `PON_REG_MAX_OFFSET`。

**示例**

看 PON 模式與註冊狀態：

```
cat /sys/kernel/debug/rtl9617c-pon/state
```

看 PLOAM 收發：

```
cat /sys/kernel/debug/rtl9617c-pon/ploam
```

看最近事件：

```
cat /sys/kernel/debug/rtl9617c-pon/events
```

清空事件（必須在 `debug_poke=1` 之外也能寫，因為它是 0200 普通寫）：

```
echo 1 > /sys/kernel/debug/rtl9617c-pon/events_clear
```

列印暫存器視窗：

```
cat /sys/kernel/debug/rtl9617c-pon/regs
```

寫暫存器（先確認模組載入時帶了 `debug_poke=1`，否則返回 `-EPERM`）：

```
echo '0x10 0xdeadbeef' > /sys/kernel/debug/rtl9617c-pon/reg_write
```

---

# 無線

## pe_status

`/sys/kernel/debug/ieee80211/phyX/pe_status` — 權限 `0444`（只讀）

rtw89 驅動為 RTL9617C 加的 Wi-Fi offload（WFO）狀態節點，由 `106-wifi-rtw89-rtl9617c-wfo.patch` 注入。讀取當前 PE（Packet Engine）解除安裝狀態，用於確認 Wi-Fi 流量是否真的走了硬體加速。`phyX` 換成實際 phy 編號。

**示例**

找到 phy 編號：

```
ls /sys/kernel/debug/ieee80211/
```

讀狀態：

```
cat /sys/kernel/debug/ieee80211/phy0/pe_status
```

---

# 使用提醒

- 所有節點都在 `debugfs`，重啟不保留；需要持久化請寫進開機指令碼。
- 驅動會在鏈路變化、下 VLAN/STP 時重寫部分暫存器，手動寫的值可能被覆蓋，這是架構行為，不是 bug。
- 會改變轉發行為的寫（`cls add`、`mire`、`l2_cls add`、`storm`、`specpkt`）請先記錄原值並準備回滾。
- 涉及 PON 的寫（`reg_write`）風險最高，只建議在實驗裝置上做。
