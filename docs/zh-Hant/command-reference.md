# 命令參考（詳解）

**語言:** [English](../en/command-reference.md) · [簡體中文](../zh-Hans/command-reference.md) · 繁體中文

[返回 README](../../README.zh-Hant.md)

本檔案逐個解釋 RTL9617C 全部 36 個非標 debugfs 節點：節點位置、權限、底層是什麼硬體表、有多少項、每條子命令做什麼、每個選項的取值範圍和含義、一個可貼上示例、以及容易踩的坑。

路徑約定（`4f4300000.ethernet` 來自 DTS `ethernet@4f4300000`，即 `dev_name(fe->dev)`，換板可能不同）：

| 目錄 | 節點數 | 負責 |
|---|---|---|
| `/sys/kernel/debug/4f4300000.ethernet/` | 9 | FE 轉發引擎（L2FE + L3FE） |
| `/sys/kernel/debug/rtl9617c_te/` | 10 | TE 流量引擎 / L2 安全 / QoS |
| `/sys/kernel/debug/rtl9617c-pon/` | 16 | PON MAC |
| `/sys/kernel/debug/ieee80211/phyX/` | 1 | rtw89 無線卸載狀態 |

**通用讀寫規則**

- 寫操作是「一次 write 一條命令」，用 `echo '<命令>' > <節點>` 即可；一次寫裡放兩條命令會整條失敗。
- 返回 `-EINVAL`：引數個數、取值或格式不對；`-EPERM`：該欄位被保護；`-EOPNOTSUPP`：硬體不具備（例如沒有 10G 口時開 PFC）；`-EBUSY`：槽位被佔用。
- 權限碼：`0400`/`0444` 只讀，`0600`/`0644` 讀寫，`0200` 只寫。全部需要 root。
- 所有值都**直接進硬體**，重啟即失效，不寫回任何配置檔案。

---

# FE 轉發引擎

FE = L2FE + L3FE 兩塊。L2FE 管橋接/組播/埠掩碼，L3FE 管路由/NAT/隧道/分類器。debugfs 節點由 `fe/fe_main.c`、`fe_cls.c`、`fe_mcast.c`、`fe_mcast_l3.c`、`fe_napt6.c`、`fe_tunnel.c` 分別註冊。

## state

`/sys/kernel/debug/4f4300000.ethernet/state` — `0400` 只讀，無子命令

**作用**：FE 的整體健康度與資源佔用。這是排障的第一入口，能一眼看出「表滿了沒有」。

**輸出分塊**：

| 欄位 | 含義 |
|---|---|
| `source_mac=<已用>/<總數>` | 源 MAC 索引表佔用。每張網絡卡/每條需要區分源的表項佔一個 |
| `interface=<已用>/<總數>` | 介面（lspid）表佔用，對應 FE 內部埠號 |
| `mtu=<已用>/<總數>` | MTU 描述符佔用，每個不同 MTU 值佔一項 |
| `hash=<已用>/<總數>` | 流 hash 槽佔用，`flows` 裡每條流都佔一個 |
| `counted=<已用>/<總數>` | 需要精確計數的流所佔的計數槽 |
| `tx_acct[...]` / `rx_acct[...]` | 每條 TX/RX 佇列繫結的使用者計數（供 `tc`/`ethtool -S` 取值） |
| `enabled=.. mode=.. arg0..2=.. len=..` | 鏡像總狀態彙總，與 `mirror` 節點同源 |
| `mirrored_flows=N` | 當前處於 MRR_EN 的流數量 |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/state
grep -E 'hash|counted' /sys/kernel/debug/4f4300000.ethernet/state
```

**坑**：`hash` 滿了以後新流不再進硬體，退化到軟體轉發，表現為「大流量正常、小流很慢」。此時要麼 `mirror flow` 之外的手段清流，要麼等老流超時。

## flows

`/sys/kernel/debug/4f4300000.ethernet/flows` — `0400` 只讀，無子命令

**作用**：已釋出到硬體的流錶快照。這是判斷「某條五元組到底有沒有進 FE」的唯一依據。

**每行欄位**：

| 欄位 | 含義 |
|---|---|
| `cookie=` | 核心側流標識 |
| `in=` / `out=` | 入/出介面名（lan1…lan4、pe0/pe1） |
| `hash=` | FE hash 槽號，用於 `mirror flow <hash>` 精確定位 |
| `counter=` | 計數槽號 |
| `cos=` / `cos_set=` | 該流被賦予的 COS，及是否由規則顯式設定 |
| `proto=` | 協議號（6=TCP、17=UDP、1=ICMP…） |
| `packets=` / `bytes=` | 硬體計數快照 |
| `learned=` | 是否由學習得到（而非靜態規則） |
| `deleting=` | 正在拆除中（有短暫過渡態） |
| `pol=-1` 或 `pol=N` | 繫結的 TE policer 槽，-1 表示未繫結 |
| `host=1` | 該流屬於主機/CPU 路徑（上送、本地終止），不是轉發流 |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/flows
wc -l < /sys/kernel/debug/4f4300000.ethernet/flows
grep 'pol=' /sys/kernel/debug/4f4300000.ethernet/flows | grep -v 'pol=-1'
grep 'host=1' /sys/kernel/debug/4f4300000.ethernet/flows
```

**坑**：`deleting=1` 的行說明流正在被非同步刪除，緊接著 `cat` 可能就消失了，不適合用來做穩定統計。

## resources

`/sys/kernel/debug/4f4300000.ethernet/resources` — `0400` 只讀，無子命令

**作用**：`state` 的資源計數背後那張點陣圖。當 `state` 顯示「已用 31/32」時，這裡能看出 31 個具體是哪些索引被佔，用於確認是否有洩漏。

**輸出**：source MAC、interface、MTU、hash、counted 五張表的點陣圖與分配情況。

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/resources
```

**坑**：只讀診斷，不能在這裡釋放資源。洩漏要靠重啟或對應的子系統重新初始化解決。

## mirror

`/sys/kernel/debug/4f4300000.ethernet/mirror` — `0600` 讀寫

**作用**：埠鏡像。本晶片**沒有** DSA 的 `tc mirred` 路徑，標準 `tc` 鏡像命令無效，只能用這個節點。

**底層**：L3FE 的一組鏡像欄位（`arg0/arg1/arg2/len/ctrl`）+ L2FE 的 4 條 MIRE（Mirror Engine）規則（`RTL_L2FE_MIRE_SESSIONS=4`），另有一個 `mire_ctrl` 三開關寄存器。

**讀側輸出**：

```
enabled=1 mode=selective arg0=2 arg1=0 arg2=0 len=128 ctrl=0x80000001 mirror_len=0x80 mirrored_flows=3
mire_ctrl=0x00000000 drop_src=0 keep_old=0 lspid_remap=0
mire[0] mode=ingress(1) lspid=2 ldpid=0 flowid=0 dst_ldpid=5 rx_mirror=0
```

**子命令逐條**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `disable` | 無 | 清掉 L3FE 鏡像的使能與各欄位，等同於把 `ctrl` 相關位歸零；不影響 4 條 MIRE 規則 |
| `raw <arg0> <arg1> <arg2>` | arg0：6bit（0–63）、arg1：3bit（0–7）、arg2：8bit（0–255） | 三個欄位直接寫。`raw` 不做語義檢查，arg0 可以落到保留段，屬於底層逃生門 |
| `port <arg0>` | arg0：6bit | `raw arg0 0 0` 的簡寫，最常用。**arg0 落在 16–23 會返回 `-EINVAL`**，這段 ldpid 保留給 CPU |
| `enable <arg0>` | 同上 | 與 `port` 完全等價，僅為語義清晰保留的別名 |
| `len <bytes>` | 12bit（0–4095） | 鏡像複製的位元組數。設 0 等於不複製有效載荷，只鏡像頭部；設 128 是常見折中；整幀鏡像需要設到最大幀長以上 |
| `mode global` | — | 所有經過 FE 的流都鏡像，不需要逐流開關。開銷最大、最直觀 |
| `mode selective` | — | 只有被 CLS `mirror=1` 標記、或 `flow <hash> 1` 單獨開啟的流才鏡像 |
| `flow <hash> <0\|1>` | hash 取 `flows` 裡的槽號 | 對單條流置/清 MRR_EN。必須先把 `mode` 設為 `selective` 才有意義 |
| `mire <sess> <off>` | sess：0–3 | 關閉該 MIRE 會話（清使能位） |
| `mire <sess> <ingress\|egress> <src>` | sess 0–3；src 在 ingress 時是 **lspid**，egress 時是 **ldpid** | 只給源、不給目的，表示「鏡像到預設目的」 |
| `mire <sess> <ingress\|egress> <src> <dst>` | dst 是目的 ldpid | 指定精確目的埠 |
| `mire <sess> <ingress\|egress> <src> <dst> <rx_mir>` | rx_mir：0/1 | 第 4 個可選引數控制 RX 方向是否也鏡像（雙向鏡像） |
| `mire-ctrl <drop_src> <keep_old> <lspid_remap>` | 各 0/1 | `drop_src`=鏡像後丟棄源報文（等於「複製到監控口但不影響業務」的反面）；`keep_old`=新規則與舊規則疊加而非替換；`lspid_remap`=鏡像副本使用重對映後的 lspid |

**示例**

把 lan2 全量鏡像到 lan4，只拷 128 位元組頭：

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2'     > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'len 128'    > /sys/kernel/debug/4f4300000.ethernet/mirror
```

只鏡像 `flows` 裡 hash=12 的那條流：

```
echo 'mode selective' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'flow 12 1'       > /sys/kernel/debug/4f4300000.ethernet/mirror
```

配一條入口 MIRE（會話 0，源 lspid=2，目的 ldpid=5，雙向）：

```
echo 'mire 0 ingress 2 5 1' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

疊加而非替換規則：

```
echo 'mire-ctrl 0 1 0' > /sys/kernel/debug/4f4300000.ethernet/mirror
```

全部撤銷：

```
echo 'mire 0 off' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'disable'    > /sys/kernel/debug/4f4300000.ethernet/mirror
```

**坑**：
- lspid 是 FE 內部埠號，不等於網絡卡序號。lan2 的 lspid 一般由 DTS 埠順序決定，可從 `state` 的 `interface` 表或 `flows` 的 `in=` 反推。
- `mode global` + `len` 設很大時，鏡像口可能被打爆，監控端丟包看不出來。
- `port` 只在 0–15 與 24–63 可用；16–23 是 CPU/PE 保留段。

## cls

`/sys/kernel/debug/4f4300000.ethernet/cls` — `0600` 讀寫

**作用**：L3 分類器 / PBR / CIDR 最長字首。硬體是 256 項 TCAM，分兩個 profile：

| profile | tunnel 保留 | 使用者可用 |
|---|---|---|
| 0（wan） | 行 0–15 | 行 16–127，共 112 行 |
| 1（lan） | 行 128–143 | 行 144–255，共 112 行 |

另有預設 FIB 1024–1039 永不在此節點出現。`slot` 引數是**相對使用者基址的索引**（0–111），驅動內部換算成真實 TCAM 行。

**命令**：

| 命令 | 引數 | 說明 |
|---|---|---|
| `add <k=v ...>` | 見下方鍵表 | 新增或覆蓋一條規則。未指定的鍵表示「不參與匹配」（通配） |
| `del <profile> <slot>` | profile：`wan`/`lan`/`0`/`1`；slot：0–111 | 刪除對應行，並釋放其佔用的 CIDR/FIB 資源 |
| `flush` | 無引數 | 清空**兩個** profile 的全部使用者行 |
| `flush wan` | — | 只清 profile 0 |
| `flush lan` | — | 只清 profile 1 |
| `flush all` | — | 與無引數等價 |

**add 的鍵**（全部來自 `cls_cmd_add` 的解析，範圍是程式碼裡的真實校驗）：

| 鍵 | 取值 | 含義 |
|---|---|---|
| `profile` | `wan`/`0`、`lan`/`1` | 目標 profile，預設 `lan` |
| `slot` / `id` | 0 – `RTL_FE_CLS_USER_ROWS-1` | 指定行號；不指定則由驅動挑空行 |
| `type` | `full` / `v4` / `v6` / `auto` | `full` 強制寫完整鍵（不壓縮通配）；`v6` 強制 IPv6 鍵；`v4`/`auto` 按 `src`/`dst` 自動判斷 |
| `pri` | 0–15 | 優先順序，**數字越小越先匹配**。衝突時決定誰生效 |
| `rslt` | 0–3 | 結果型別欄位（硬體 result 選擇），一般不必手填 |
| `override` | 0/1 | 置 1 時強制 `rslt=3`，且若未給 `pri` 則強制 `pri=15`（最低優先順序），用於「兜底規則」 |
| `src` / `dst` | IPv4/IPv6 CIDR，如 `10.0.0.0/8`、`2001:db8::/32` | 源/目的地址匹配。兩者必須同族，否則 `-EINVAL`；不帶 `/` 視為主機地址 |
| `proto` | `tcp`/`udp`/`icmp`/`icmpv6`/`gre`/`esp` 或 0–255 | 協議匹配 |
| `sport` / `dport` | 單埠，或 `1000-2000` 區間 | L4 埠。**sport 與 dport 不能同時用區間**（硬體只有一個 range 欄位） |
| `dscp` | 0–63 | DSCP 匹配 |
| `ecn` | 0–3 | ECN 位匹配 |
| `vid` | 0–4095 | VLAN ID 匹配 |
| `lspid` | 0–63 | FE 內部源埠匹配 |
| `frag` | 0/1 | 是否匹配 IP 分片 |
| `ttl1` | 0/1 | 是否匹配 TTL=1（用於識別 traceroute/環回探測） |
| `mc` | 0/1 | 是否匹配組播 |
| `mac_sa` | MAC 地址 | 源 MAC 匹配（需要 CLS 的 MAC 鍵模式） |
| `tcp_flags` | 0–0x1ff | TCP 標誌位掩碼匹配（9 bit：FIN/SYN/RST/PSH/ACK/URG/ECE/CWR/NS） |
| `action` | `drop`、`redirect`/`pbr`、`trap`、`qos`/`permit`/`mirror` | 命中後的動作，見下 |
| `ldpid` | `pe0`=0x14、`pe1`=0x15、`cpu0`=0x10，或 0–63 | 重定向/上送的目的埠 |
| `deepq` | 0/1 | 目的佇列選擇：置 1 走 deep queue |
| `continue` | 0/1 | 命中後是否繼續匹配後續規則（非終止規則） |
| `set_cos` | 0–7 | 命中後改寫 COS |
| `set_dscp` | 0–63 | 命中後改寫 DSCP |
| `pol1` | 0–255 | 繫結 POL1 限速器（對應 `te_flow`/`hostpol` 的 slot 名稱空間） |
| `pol2` | 0–63 | 繫結 POL2（L3TE policer） |
| `pol3` | 0–63 | 繫結 POL3（聚合組） |
| `mirror` | 0/1 | 給該規則打鏡像標記，配合 `mirror mode selective` 使用 |
| `dmac` / `smac` | MAC 地址 | 目的/源 MAC 的改寫或匹配（視硬體鍵模式） |

**action 的真實對映**（易踩坑）：

| 寫法 | 實際內部動作 |
|---|---|
| `drop` | `CLS_ACT_DROP`，硬體丟棄 |
| `redirect` 或 `pbr` | `CLS_ACT_REDIRECT`，按 `ldpid` 改寫目的埠 |
| `trap` | `CLS_ACT_TRAP`，上送 CPU |
| `qos` / `permit` / `mirror` | 三者都對映到 `CLS_ACT_QOS`。**`action=mirror` 本身不會鏡像**，只是走 QoS 路徑；真正鏡像要額外寫 `mirror=1` 並配合 `mirror` 節點的 selective 模式 |

**示例**

丟棄來自 10.1.2.0/24 的 UDP 53：

```
echo 'add profile=lan pri=5 src=10.1.2.0/24 proto=udp dport=53 action=drop' > /sys/kernel/debug/4f4300000.ethernet/cls
```

把 192.168.1.10 的 TCP 1000–2000 重定向到 pe1 並改 COS=5：

```
echo 'add profile=lan src=192.168.1.10/32 proto=tcp sport=1000-2000 action=redirect ldpid=pe1 set_cos=5' > /sys/kernel/debug/4f4300000.ethernet/cls
```

IPv6 字首匹配 + 上送 CPU：

```
echo 'add profile=wan type=v6 src=2001:db8::/32 proto=icmpv6 action=trap ldpid=cpu0' > /sys/kernel/debug/4f4300000.ethernet/cls
```

兜底規則（最低優先順序，標記鏡像）：

```
echo 'add profile=lan override=1 mirror=1 action=qos' > /sys/kernel/debug/4f4300000.ethernet/cls
```

條帶化驗證（先看規則表再刪）：

```
cat /sys/kernel/debug/4f4300000.ethernet/cls
echo 'del lan 7' > /sys/kernel/debug/4f4300000.ethernet/cls
```

清空一個 profile：

```
echo 'flush wan' > /sys/kernel/debug/4f4300000.ethernet/cls
```

**坑**：
- `pri` 是**越小越優先**，與常見「數字大優先」相反。
- `sport` 與 `dport` 同時給區間會失敗；硬體只有一套 range 欄位。
- `src`/`dst` 混用 v4 與 v6 會失敗。
- 每條 CIDR 規則會佔 FIB 項，`flush` 才會釋放；反覆 `add`/`del` 同一字首可能短期耗盡 FIB。
- 規則直接進 TCAM，寫錯 `pri` 可能讓管理流量被 drop 掉，遠端失聯。

## mcast

`/sys/kernel/debug/4f4300000.ethernet/mcast` — `0600` 讀寫

**作用**：L2 組播 FIB（ARB MC 表）。64 個 FIB 槽（`RTL_FE_MCAST_FIBS=64`），每組 1 個或多個成員，每個成員 3 個 32bit 字（`RTL_FE_MCAST_FIB_WORDS=3`）。

**讀側輸出**：`ready=`、`last:`（最近一條命令的返回）、`mce_hdr`（`in=`/`out=`）、`mcgid bitmap`（已分配的軟體組號）、`allocated`（計數）、`mce N: mcgid= members=`、`group <mac> vid= mcgid= ports=`（從報文反推的表項）。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `dump` | 無 | 空操作，僅為了讓 write 合法；讀側才是 dump |
| `alloc` | 無 | 申請一個空閒 MCGID，結果寫在 `last:`。用滿 64 個返回 `-EBUSY` |
| `free <mcgid>` | 0–63 | 釋放一個引用。組內成員引用歸零後才真正回收 |
| `get <mcgid>` | 0–63 | 把該組的當前快照格式化進 `last:`，用於核對 |
| `set <mcgid> <w0> <w1> <w2>` | 三個 32bit 值 | 給「唯一成員」直接寫 3 字；若該組還沒有成員則新建一個 |
| `member <mcgid> <idx> <w0> <w1> <w2>` | idx < 64 | 給顯式槽位寫 3 字，用於多成員組 |
| `program <mcgid> <mask> <w0> <w1> <w2>` | mask 為 64bit 十六進位制 | 重建埠掩碼並寫 3 字。掩碼哪一位為 1 就表示哪個內部埠收到該組播 |
| `program-ports <mcgid> <mask>` | 同上 | 只改埠掩碼，不動 FIB 字 |

**示例**

申請組並按返回值（假設 5）填成員字：

```
echo 'alloc' > /sys/kernel/debug/4f4300000.ethernet/mcast
echo 'set 5 0x00000001 0x00000002 0x00000003' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

只讓內部埠 0 和 2 收到：

```
echo 'program-ports 5 0x5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

多成員組的第 3 個槽：

```
echo 'member 5 3 0x11 0x22 0x33' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

核對與釋放：

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast
echo 'free 5' > /sys/kernel/debug/4f4300000.ethernet/mcast
```

**坑**：`alloc` 只分配軟體組號，**不寫硬體**；不跟 `set`/`program` 的話該組只是佔了個號，硬體裡沒有對應 FIB。真正讓流量走硬體的是 `program`/`program-ports`。

## mcast_l3

`/sys/kernel/debug/4f4300000.ethernet/mcast_l3` — `0400` 只讀，無子命令

**作用**：L3 組播（IGMP/MLD 代理 + MFC 卸載）的執行狀態。這裡能看到「組播路由到底有沒有進硬體」。

**輸出**：

| 欄位 | 含義 |
|---|---|
| `enabled=` | 該子系統是否啟用 |
| `mcast_hw=` | 硬體組播轉發是否可用 |
| `routes=` | 已建立的 L3 組播路由數 |
| `learned=` | 透過學習（IGMP/MLD 報文）得到的條目數 |
| `updates=` / `rejects=` / `drops=` | 下發硬體的更新次數 / 被拒絕 / 被丟棄 |
| `vif ...` | 組播虛擬介面（上游口）對映 |
| `mfc v4/v6 ...` | 組播轉發表項（源組 → 下游埠） |
| `flow v4/v6 ...` | 已釋出到 FE 的組播流 |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/mcast_l3
head -1 /sys/kernel/debug/4f4300000.ethernet/mcast_l3
```

**坑**：`rejects` 增長通常意味著 VIF 未繫結或組條目超過硬體容量；先在 `mcast` 裡確認 FIB 是否已滿。

## napt6

`/sys/kernel/debug/4f4300000.ethernet/napt6` — `0600` 讀寫

**作用**：IPv6 NAPT（NAPT66）的 action 模板（12 個 32bit 字 = 48 位元組）與 64bit 字首表（用於把 IPv6 後 64bit 對映成 IPv4 可對應的形式）。

**門控**：模組引數 `napt6_enable` 關閉時，節點只接受 `dump`，其餘命令返回 `-EOPNOTSUPP`。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `dump` | 無 | 空操作，讀側輸出 |
| `pack` | 無 | 用驅動內部的解碼結果重新打包成 12 字，再與當前硬體值比對，等於一次往返自檢。改過 `action-raw` 後跑它可驗證編碼是否正確 |
| `action-raw <hex>` | 96 個 hex 字元（48 位元組），允許空格/冒號分隔 | 整塊灌入 12 個 action 字。不做語義校驗，屬於底層逃生門 |
| `prefix-add <u64>` | 0x 開頭的 64bit | 加一條字首，返回索引；表滿返回 `-ENOSPC` |
| `prefix-del <idx>` | 索引 | 釋放，引用數歸零才真正回收 |
| `prefix-get <idx>` | 索引 | 把該字首與引用數打進 `last:` |

**示例**

```
cat /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'pack' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-add 0x0000000000000001' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-get 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
echo 'prefix-del 0' > /sys/kernel/debug/4f4300000.ethernet/napt6
```

**坑**：`action-raw` 寫錯會讓所有 NAPT66 流量行為異常且無任何報錯提示；改前先 `cat` 儲存原始 48 位元組。

## tunnel

`/sys/kernel/debug/4f4300000.ethernet/tunnel` — `0600` 讀寫

**作用**：L3 隧道/Dual 資源池。三類槽位各自 16 個 32bit 字（`RTL_FE_DUAL_WORDS=16`）：

| 池 | 存什麼 |
|---|---|
| content | 隧道內容描述（如內層/外層地址、協議欄位） |
| control | 隧道控制描述（型別、標誌、埠、TTL 等） |
| FMR | Forwarding Mapping Rule，6RD/MAP-T 的字首與引數 |

另有 EIF hash 表（把流對映到物理行）和一組全域開關（ECN 檢查、6RD 重對映、MAP-T 配置、VXLAN 埠）。

**讀側首行**：

```
ready=1 dual_hdr=1 ecn_check=0 6rd_remap=(0,0) mapt=(0,0,0) vxlan_sport=0..0 vxlan_dport0=0 last:
```

其後是三個池的分配點陣圖、每槽 `owner/type`、EIF hash 槽與物理行。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `dump` | 無 | 空操作 |
| `content-alloc` / `control-alloc` / `fmr-alloc` | 無 | 從對應池取一個空槽，索引寫進 `last:`；滿則 `-ENOSPC` |
| `content-free N` / `control-free N` / `fmr-free N` | 槽索引 | 歸還，引用數歸零才回收 |
| `content-get N` / `control-get N` / `fmr-get N` | 槽索引 | 讀回並按語義格式化到 `last:` |
| `content-raw N <hex>` | 64 個 hex 字元（16 字） | 整塊寫 content |
| `control-raw N <w0..w15>` | 16 個十進位制或 0x 值 | 整塊寫 control |
| `control-set N <型別>` | 見下表 | 只改「型別」欄位，其餘保留 |
| `fmr-set N <prefix_hi> <prefix_lo> <word2>` | 三個 32bit | 直接寫 FMR 三字（前兩字是 64bit 字首的高低半） |
| `eif-alloc N <param>` | N：槽號；param：32bit | 分配 EIF hash 槽並寫引數 |
| `eif-free N` | 槽號 | 釋放 |
| `eif N` | 槽號 | 查詢該 hash 槽落到哪條物理行 |
| `vxlan-dport N <port>` | N：表項索引；port：0–65535 | 設 VXLAN 目的埠表項（常用 4789） |
| `vxlan-sport-range N <max>` | N：下界；max：上界 | 設 VXLAN 源埠雜湊範圍，`N..max` |
| `ecn-check 0\|1` | — | 隧道解封裝時是否檢查 ECN，異常則丟棄 |
| `6rd-remap 0\|1 [pre] [suf]` | pre 0–31、suf 0–63 | 6RD 地址重對映：字首長度與字尾長度 |
| `mapt-cfg <32\|40\|48\|56\|64\|96> [fmr] [drf]` | fmr/drf 為索引 | MAP-T 字首長度 + FMR 索引 + DRF 索引 |

**control-set 的型別名**：

| 名字 | 別名 | 對應協議 |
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

**坑**：`control-raw` / `content-raw` 是整塊覆蓋，寫之前必須 `control-get` 儲存原值，否則會毀掉已有的隧道配置；改 `mapt-cfg` 字首長度會讓現有 MAP-T 規則立即失配。

---

# TE 流量引擎

TE = L2TE + L3TE。L2TE 管二層 policer（storm/specpkt/ACL/PFC/整形），L3TE 管三層 policer、WRED/PIE、DoS、host policy、審計。節點由 `ni/ni_te_flow.c`、`ni_pie.c`、`ni_l2_sec.c`、`ni_qos.c` 註冊到 `/sys/kernel/debug/rtl9617c_te/`。

## te_flow

`/sys/kernel/debug/rtl9617c_te/te_flow` — `0600` 讀寫

**作用**：L3TE 的總控面板，同時管 policer、聚合組、WRED、PIE 與 DoS 總開關。這是 TE 側最常用的節點。

**規模**：WRED profile 32 個（每個 8 個 32bit 字）、WRED 佇列 64 個、每個佇列 8 個可選欄位、aggregation group 8 個。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `dump` | 無 | 空操作，讀側匯出全部槽位 |
| `policer <slot> <cir_kbps> <pir_kbps> <cbs> <pbs>` | slot：policer 索引；cir/pir 單位 kbps；cbs/pbs 單位位元組 | 配置單流雙速率三色標記（srTCM/trTCM）。`cir` 是承諾速率，`pir` 是峰值速率（必須 ≥ cir，否則 `-EINVAL`）；`cbs` 是承諾突發量，`pbs` 是峰值突發量。槽位不存在則自動分配 |
| `policer-free <slot>` | — | 釋放該 policer，並把繫結它的流改回不限速 |
| `grp <slot> <cir> <pir> <cbs> <pbs>` | 同上，slot 為聚合組號（0–7） | 配置聚合組 policer。多埠共享一個速率池，用於「整個 LAN 合計限速」 |
| `grp-free <slot>` | — | 釋放聚合組 |
| `wred <queue> <profile> [field\|all]` | queue 0–63；profile 0–31；field 0–7 | 把 WRED profile 綁到佇列。第三引數預設時用預設欄位；寫 `all` 則 8 個欄位全綁；寫數字則只綁該欄位（用於按 DSCP/COS 分級丟棄） |
| `wred-prof <profile> <w0..w7>` | profile 0–31；8 個 32bit | 直接寫 8 個 profile 字（閾值/斜率編碼），不做語義校驗 |
| `wred-dump <profile>` | profile 0–31 | 把某個 profile 解碼後打到 dmesg（注意不是 stdout） |
| `wred-ctrl <0\|1> [ecn]` | 第 2 引數可選 0/1 | WRED 總開關。**開 WRED 會清掉 PIE 的 `CM_SEL_PIE`**，兩者互斥。第 2 引數置 1 表示同時開 ECN 標記 |
| `wred-cfg <fast_decay> <weight> [sel_worst]` | fast_decay 0/1；weight 0–15；sel_worst 0/1 | AFGS（Adaptive Fair Green Slope）衰減引數。`weight` 越大，歷史平均權重越高、反應越平滑 |
| `wred-afgs <idx> <depth> [depth_eq1]` | idx：表項；depth：深度值；第 3 引數 0/1 | 寫一條 AFGS 表項，`depth_eq1` 表示該檔位深度相等時也觸發 |
| `pie <port> <value>` | port：埠；value：32bit | 把 `value` 原樣寫進 PIE/WRED 埠使能字。這是底層逃生門，不懂位定義別用 |
| `dos on` / `dos off` | — | DoS 引擎總開關。`off` 只關引擎，不清表；清表用 `dos` 節點的 `type ... off` |

**示例**

flow 槽 3 限速 100M/200M（CBS/PBS 用 0 表示按驅動預設）：

```
echo 'policer 3 100000 200000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
```

整個聚合組 1 限 500M：

```
echo 'grp 1 500000 500000 0 0' > /sys/kernel/debug/rtl9617c_te/te_flow
echo 'grp-free 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

開 WRED 並同時開 ECN：

```
echo 'wred-ctrl 1 1' > /sys/kernel/debug/rtl9617c_te/te_flow
```

佇列 0 的預設欄位綁 profile 2：

```
echo 'wred 0 2' > /sys/kernel/debug/rtl9617c_te/te_flow
```

佇列 1 的第 3 個欄位單獨綁 profile 4：

```
echo 'wred 1 4 3' > /sys/kernel/debug/rtl9617c_te/te_flow
```

AFGS：快速衰減、權重 8：

```
echo 'wred-cfg 1 8' > /sys/kernel/debug/rtl9617c_te/te_flow
```

開 DoS：

```
echo 'dos on' > /sys/kernel/debug/rtl9617c_te/te_flow
```

**坑**：
- `cir`/`pir` 單位是 **kbps**，寫 100 表示 100kbps 不是 100Mbps。
- `policer` 分配後必須 `policer-free`，否則槽位洩漏，最終新流無法限速。
- WRED 與 PIE 互斥：`wred-ctrl 1` 與 `pie enable 1` 後寫的會贏，前一個被靜默清掉。
- `wred` 只綁欄位不改閾值；閾值必須先 `wred-prof` 寫好。

## dos

`/sys/kernel/debug/rtl9617c_te/dos` — `0600` 讀寫

**作用**：DoS 攻擊檢測。16 種攻擊型別，每種獨立使能，命中後動作可選「硬體丟棄」或「上送 CPU」。

**16 種型別**（`te_dos_type_name` 全表，寫命令時用左邊這個名字）：

| 名字 | 檢測什麼 |
|---|---|
| `icmp_flood` | ICMP 洪泛 |
| `fin_flood` | FIN 洪泛 |
| `syn_flood` | SYN 洪泛 |
| `syn_with_data` | SYN 帶資料（異常） |
| `udp_bomb` | UDP 炸彈/超大 UDP |
| `ping_of_death` | 超長 ICMP（死亡之 ping） |
| `icmp_fragment` | ICMP 分片 |
| `tcp_frag_error` | TCP 分片異常 |
| `tcp_short_hdr` | TCP 頭過短 |
| `syn1024` | SYN 載荷 1024 特徵（疑似攻擊工具） |
| `null_scan` | 全 0 標誌位掃描 |
| `xma_scan` | Xmas 掃描（多標誌位同時置位） |
| `syn_fin_scan` | SYN+FIN 組合掃描 |
| `blat_attacks` | Blat 攻擊特徵 |
| `land_attacks` | Land 攻擊（源=目的） |
| `smac_eq_dmac` | 源 MAC 等於目的 MAC |

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `dump` | 無 | 空操作 |
| `type <型別> on` | L3 型別名 | 使能該檢測（保留預設動作） |
| `type <型別> drop` | — | 使能並硬體丟棄；等價 `type-en` 置位 + drop 事件 |
| `type <型別> trap` | — | 使能並上送 CPU（用於取樣/告警） |
| `type <型別> off` | — | 關閉該型別 |
| `l2-type <型別> on\|drop\|trap\|off` | L2 型別名 | 同上，但作用於 L2 檢測表 |
| `type-en <值>` | 16bit 點陣圖 | 直接寫 L3 型別使能點陣圖，位序按硬體定義 |
| `l2-type-en <值>` | — | 同上，L2 |
| `th <型別> <值>` | 值：9bit（0–511） | 寫閾值（每秒報文數或位元組數，視 `flood-unit`） |
| `l2-th <型別> <值>` | — | L2 閾值 |
| `pol-id <型別> <值>` | 值：policer 編號 | 給該型別繫結 L3 policer id。**L2 型別沒有此欄位**，對 L2 用會返回 `-EOPNOTSUPP` |
| `port-mask <mask>` | 64bit | 哪些內部埠參與檢測。bit0=埠0 |
| `l2-port-mask <mask>` | 64bit | 同上，L2 |
| `trap <欄位> <值>` | 欄位見下 | 配置「上送 CPU」事件的行為 |
| `l2-trap <欄位> <值>` | 同上 | L2 版本 |
| `drop <欄位> <值>` | 同上 | 配置「丟棄」事件的行為 |
| `flood` / `l2-flood` | 無 | 空操作，計數在讀側 dump |
| `flood-clear` / `l2-flood-clear` | 無 | 清零洪泛計數 |
| `flood-unit <值>` | 0/1（pps 或 bps 語義） | 洪泛計數單位 |
| `l2-flood-unit <值>` | — | L2 版本 |
| `l3-raw <w0..wN>` | 整表字 | 直接灌整張 L3 檢測表 |
| `l2-raw <w0..wN>` | — | L2 版本 |
| `l3-blit <mask> <w0..wN>` | mask 為位掩碼 | 帶掩碼寫入，只改掩碼為 1 的位，比 `raw` 安全 |
| `l2-blit <mask> <w0..wN>` | — | L2 版本 |

**trap/drop 可用欄位**：

| 欄位 | 含義 |
|---|---|
| `ldpid` | 上送/丟棄後的目的埠號 |
| `cos` | 賦予的 COS |
| `keep` | 是否保留原始佇列/COS |
| `t0`–`t5` | 六個事件標誌位（計數/告警/限速等，按硬體定義） |

**示例**

開 SYN flood 並上送 CPU：

```
echo 'type syn_flood trap' > /sys/kernel/debug/rtl9617c_te/dos
```

閾值 200、上送埠 16：

```
echo 'th syn_flood 200' > /sys/kernel/debug/rtl9617c_te/dos
echo 'trap ldpid 16' > /sys/kernel/debug/rtl9617c_te/dos
```

只讓埠 0/1/2 參與：

```
echo 'port-mask 0x7' > /sys/kernel/debug/rtl9617c_te/dos
```

關掉 ICMP flood 並清計數：

```
echo 'type icmp_flood off' > /sys/kernel/debug/rtl9617c_te/dos
echo 'flood-clear' > /sys/kernel/debug/rtl9617c_te/dos
```

安全地改一個位（而不是整表 raw）：

```
echo 'l3-blit 0x00010000 0x0 0x0' > /sys/kernel/debug/rtl9617c_te/dos
```

**坑**：`l3-raw` 一旦寫錯會覆蓋全部 16 種型別的配置；優先用 `l3-blit` 或 `type` 單條設定。`trap ldpid` 寫錯可能把告警流量灌進管理口，造成擁塞。

## hostpol

`/sys/kernel/debug/rtl9617c_te/hostpol` — `0600` 讀寫

**作用**：主機策略表，按 MAC 做 ingress/egress 雙向量限速。適合「每個終端各自限速」而不是按埠。

**規模**：32 個表項、32 個 vmeter（限速器例項），MAC 地址長度 6。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `dump` | 無 | 空操作 |
| `add <mac> <ingress> <egress>` | ingress/egress：kbps | 為該 MAC 加速率限制；寫入時自動分配 vmeter |
| `add <mac> <ingress> <egress> <ivm> <egm>` | ivm/egm：0–255 | 顯式指定 ingress/egress 用的 vmeter 編號。`0` 表示自動（`VMETER_AUTO`）。共享同一 vmeter 等於共享同一個速率池 |
| `del <mac>` | — | 刪除該 MAC 的策略並釋放 vmeter |
| `lookup <mac>` | — | 查詢該 MAC 的上下行速率、繫結的 vmeter 編號、是否生效 |
| `mib` | 無 | 匯出該表的收發計數 |
| `mib-clear` | 無 | 清零計數 |

**示例**

```
echo 'add aa:bb:cc:dd:ee:ff 100 200' > /sys/kernel/debug/rtl9617c_te/hostpol
echo 'lookup aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
echo 'del aa:bb:cc:dd:ee:ff' > /sys/kernel/debug/rtl9617c_te/hostpol
cat /sys/kernel/debug/rtl9617c_te/hostpol
```

**坑**：只對**已經學到/已知 MAC**的流量生效；表項滿（32）後新 `add` 返回 `-ENOSPC`，需先 `del` 舊的。兩個 MAC 指定同一個 vmeter 會互相影響速率。

## audit

`/sys/kernel/debug/rtl9617c_te/audit` — `0600` 讀寫

**作用**：按組做收發計量（每 10 秒輪詢一次，`RTL_TE_AUDIT_POLL_SEC=10`），並對組做 pol2 限速。32 個組，每組名字最長 32 字元。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `enable 0\|1` | — | 審計總開關。關閉後不再輪詢、計數凍結 |
| `name <組號> <名字>` | 組號 1–31（0 保留）；名字 ≤32 字元 | 給組命名，隻影響顯示，不影響功能 |
| `rate <組號> <上行kbps> <下行kbps>` | 組號 1–31 | 設該組的 pol2 速率。寫 0 表示不限 |
| `rate-clear` | 無 | 清所有組速率 |
| `clear` | 無 | 清全部組 MIB |
| `clear <組號>` | 組號 | 只清該組 MIB |
| `mode 0\|1` | — | pol2 配置模式切換（0=按組獨立速率，1=共享/其它硬體模式） |
| `pol1_dummy 0\|1` | — | 把 pol1 槽置為「不限速哨兵」`RTL_TE_AUDIT_DUMMY_POL1=0x9F`，用於隔離除錯，避免 pol1 干擾審計結果 |

**示例**

```
echo 'enable 1' > /sys/kernel/debug/rtl9617c_te/audit
echo 'name 2 lan' > /sys/kernel/debug/rtl9617c_te/audit
echo 'rate 2 10000 20000' > /sys/kernel/debug/rtl9617c_te/audit
echo 'clear 2' > /sys/kernel/debug/rtl9617c_te/audit
cat /sys/kernel/debug/rtl9617c_te/audit
```

**坑**：組 0 保留，`name 0` 與 `rate 0` 返回 `-EINVAL`。`enable 0` 後計數**不歸零**，只是不再更新；要歸零用 `clear`。

## pie

`/sys/kernel/debug/rtl9617c_te/pie` — `0600` 讀寫

**作用**：L3TE 的 PIE（Proportional Integral controller Enhanced）/ 佇列管理，配合 3 個緩衝池（0=Small、1=Middle、2=Big）、16 個 VOQ。

**與 WRED 的關係**：互斥。`enable 1` 會置 `CM_SEL_PIE` 並清 `WRED_EN`；`te_flow` 的 `wred-ctrl 1` 反之。兩者不能同時生效。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `reset` | 無 | 復位 PIE 硬體到預設（閾值/池/對映全部回初始值） |
| `enable 0\|1` | — | 總開關。開時同時設定 `aqm_enable=1`、`action_type=0` |
| `port <dir> <ldpid> <en>` | dir 0/1；ldpid：埠號；en 0/1 | 按方向（0=上行/1=下行，按硬體定義）與目的埠單獨開關 PIE |
| `map <lpid> <cos> <pvoq> <en>` | lpid 邏輯埠；cos 0–7；pvoq 0–15；en 0/1 | VOQ 對映：把 (邏輯埠, COS) 綁到某個 VOQ。en=0 可解除繫結 |
| `target <v\|all> <p\|all> <tgt> [lo] [hi] [brst]` | tgt/lo/hi/brst：延遲/閾值單位（微秒級） | 設延遲目標。`v` 為單個 VOQ 編號、`p` 為池編號；寫 `all` 表示整段。`lo`/`hi` 是高/低閾值對，`brst` 是突發復位閾值 |
| `rate <v\|all> <mbps> [peak_mbps]` | mbps | VOQ 服務速率；`peak` 為峰值速率（不填則等於 mbps） |
| `pool <p> <buff> <a> <b> <ceil> <qfull> <burst> <mean>` | p 0–2；8 個引數 | 緩衝池引數：總緩衝、a/b 分配係數、上限、隊滿閾值、突發閾值、均值權重。引數順序固定，少一個就 `-EINVAL` |
| `aqm <mid> <big> [inter]` | mid/big：閾值；inter：間隔 | AQM 中包/大包閾值；`inter` 為測量間隔 |
| `ecn 0\|1` | — | ECN 標記開關。開則佇列超閾值時打 CE 而非直接丟 |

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

**坑**：`pool` 的 8 個引數無預設值，必須全給；`ceil` 常寫成十六進位制大數。`reset` 會把所有池引數打回預設，調好的限速全部丟失。

## storm

`/sys/kernel/debug/rtl9617c_te/storm` — `0600` 讀寫

**作用**：L2 廣播/組播/未知單播的洪水抑制，底層是 L2TE policer（`0x2500` 起的 PKT_TYPE 表與 `0x25b8` 起的 AGR_FLOW 表）。

**型別碼**（硬體內部值）：`MC_UC=0`、`UUC=1`（未知單播，別名 `dlf`）、`UMC=2`（未知組播）、`BC=3`（廣播，別名 `bcast`）。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `l2 set <port> <type> <rate> [mode] [burst]` | port：內部埠號；type 見上；rate 非 0；mode `pps`（預設）或 `bps`；burst | 按埠+型別限速。`bps` 模式下 rate 單位是 kbps |
| `l2 clear <port> <type>` | — | 清除該組合的限制 |
| `l3 set <slot> <rate> [mode] [burst]` | slot 0–7 | 按 L3 槽位限速（不區分埠） |
| `l3 clear <slot>` | — | 清除 |
| `agr set <grp> <rate> [mode] [burst]` | grp 0–7 | 按聚合組限速，多個埠共享一個池 |
| `agr clear <grp>` | — | 清除 |
| `reset` | 無 | 復位全部風暴抑制 |

**示例**

埠 3 的廣播限 1000pps、突發 100：

```
echo 'l2 set 3 bc 1000 pps 100' > /sys/kernel/debug/rtl9617c_te/storm
```

埠 3 的未知單播限 5Mbps：

```
echo 'l2 set 3 uuc 5000 bps' > /sys/kernel/debug/rtl9617c_te/storm
```

L3 槽 2 限 2000pps、聚合組 0 限 3000pps：

```
echo 'l3 set 2 2000' > /sys/kernel/debug/rtl9617c_te/storm
echo 'agr set 0 3000' > /sys/kernel/debug/rtl9617c_te/storm
```

清除與復位：

```
echo 'l2 clear 3 umc' > /sys/kernel/debug/rtl9617c_te/storm
echo 'reset' > /sys/kernel/debug/rtl9617c_te/storm
```

**坑**：`rate 0` 被拒絕（要「停止」請用 `clear`）。`bps` 模式是 **kbps**，不是 bit/s。

## specpkt

`/sys/kernel/debug/rtl9617c_te/specpkt` — `0600` 讀寫

**作用**：特殊報文（OAM、MPCP、DHCP、ARP、PPPoE、NDP、UDF 等）的處理動作。PON 註冊依賴這些報文，程式碼對關鍵項做了硬保護。

**保護規則**：`spb=7`（PON 專用段）與 EFM-OAM/MPCP/UDF0 型別禁止改寫，返回 `-EPERM`。

**已有型別碼**（硬體定義，可作為 `type` 參考）：

| 碼 | 報文 |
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

| 子命令 | 引數 | 說明 |
|---|---|---|
| `l2 set <spb> <type> <action> [cos] [agr]` | spb 1–6（7 禁止）；type 0–31；action `fwd`/`trap`/`drop`/`limit` | L2 特殊報文動作。`cos` 為賦予的 COS；`agr` 為限速用的聚合組（僅 `limit` 時有意義） |
| `l3 set <tbl> <type> <action> [ldpid] [cos] [pol] [grp] [mrr]` | tbl 0/1；type 0–63；action `off`/`fwd`/`trap`/`drop`/`limit` | L3 特殊報文動作。`ldpid` 目的埠、`pol` policer 號、`grp` 聚合組、`mrr` 鏡像標記 |
| `arp_filter off` | 無 | 關閉 ARP 過濾 |
| `arp_filter on <ip> <mask>` | IPv4 + 點分掩碼 | 只允許該網段的 ARP 透過，其餘丟棄（防 ARP 泛洪/欺騙） |

**示例**

```
echo 'l2 set 2 5 drop' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l2 set 2 5 trap 4' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l2 set 2 5 limit 0 1' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'l3 set 0 12 trap 3' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'arp_filter on 192.168.1.0 255.255.255.0' > /sys/kernel/debug/rtl9617c_te/specpkt
echo 'arp_filter off' > /sys/kernel/debug/rtl9617c_te/specpkt
```

**坑**：動了 `spb` 段或 OAM/MPCP 相關項會讓 ONU 掉註冊，且現象是「PON 燈閃、無法上線」，很難聯想到是這裡改的。`arp_filter on` 用錯網段會直接切斷 ARP，表現為全網不通。

## l2_cls

`/sys/kernel/debug/rtl9617c_te/l2_cls` — `0600` 讀寫

**作用**：L2 ACL。32 個槽，1–31 可用，**槽 0 保留**。

**子命令**：

| 子命令 | 引數 | 說明 |
|---|---|---|
| `add <slot> <k=v ...>` | slot 1–31 | 新增規則。至少給一個匹配鍵，否則規則恆真 |
| `del <slot>` | 1–31 | 刪除並釋放其 ethtype 編碼等資源 |
| `clear` | 無 | 清空全部使用者槽 |

**add 的鍵**：

| 鍵 | 取值 | 含義 |
|---|---|---|
| `mac_da` | MAC | 目的 MAC 匹配 |
| `mac_sa` | MAC | 源 MAC 匹配 |
| `vid` | 0–4095 | VLAN ID 匹配 |
| `ethtype` | 0x0000–0xFFFF | 以太型別匹配。**會消耗一條 ethtype 編碼表項**，表項有限，用完返回 `-ENOSPC` |
| `spcl` | 0–31 | 特殊報文碼，見 `specpkt` 的型別碼錶 |
| `ip_sa` / `ip_da` | IPv4，可帶 `/字首` | 源/目的 IP 匹配 |
| `proto` | 0–255 或協議名 | 協議匹配 |
| `dport` / `sport` | 0–65535 | L4 埠 |
| `action` | `drop`（預設）/`trap`/`permit` | 命中動作 |
| `cos` | 0–7 | 命中後賦予的 COS |
| `pol` | < 512 | 繫結 L2 policer |
| `grp` | < 8 | 繫結聚合組 |

**示例**

```
echo 'add 3 vid=100 action=drop' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'add 4 mac_sa=aa:bb:cc:dd:ee:01 action=permit' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'add 5 ethtype=0x0806 pol=5 action=trap' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'del 3' > /sys/kernel/debug/rtl9617c_te/l2_cls
echo 'clear' > /sys/kernel/debug/rtl9617c_te/l2_cls
```

**坑**：不寫 `action` 預設是 **drop**，很容易把「只想統計」的規則變成靜默丟包。`ethtype` 表項少，反覆 `add`/`del` 不同 ethtype 容易耗盡。

## pfc

`/sys/kernel/debug/rtl9617c_te/pfc` — `0600` 讀寫

**作用**：XGE6（10G 口）的 802.1Qbb 優先順序流控。**與 802.3x Pause 互斥**，開 PFC 會清 Pause。

**前置條件**：必須存在 port6（10G），否則 `-EOPNOTSUPP`。

**子命令**：

| 子命令 | 說明 |
|---|---|
| `on` 或 `1` | 同時開啟 TX 與 RX PFC |
| `off` 或 `0` | 兩者全關，並恢復 802.3x Pause 能力 |
| `tx` | 只開 TX（對外發 PFC 幀，告訴對端「我這邊擁塞」） |
| `rx` | 只開 RX（響應對端的 PFC 幀，暫停自己傳送） |

**示例**

```
echo 'on' > /sys/kernel/debug/rtl9617c_te/pfc
echo 'rx' > /sys/kernel/debug/rtl9617c_te/pfc
echo 'off' > /sys/kernel/debug/rtl9617c_te/pfc
cat /sys/kernel/debug/rtl9617c_te/pfc
```

**坑**：交換機側也開 PFC 而 NIC 側只開 TX 時，會出現「只暫停不恢復」的死鎖，表現為鏈路假死。兩端 PFC 配置必須對稱。

## shaper

`/sys/kernel/debug/rtl9617c_te/shaper` — `0400` **只讀**，無子命令

**作用**：檢視 L2TE/L3TE 整形器的最終生效狀態。改速率不在這裡，要改走 `tc`/`pie`/`te_flow policer`。

**輸出**：

| 欄位 | 含義 |
|---|---|
| `l2te_glb=.. (shaper_en=..)` | L2TE 全域整形使能 |
| `l3te_glb=..` | L3TE 全域整形字 |
| `l2te_ipg=.. sel=..` | L2TE 最小包間隔與選擇位 |
| `l3te_ipg=.. sel=..` | L3TE 同上 |
| `lan_dq_bufs=..` | LAN 目的佇列緩衝 |
| 後續行 | 每個佇列的整形引數（速率/突發/使能） |

**示例**

```
cat /sys/kernel/debug/rtl9617c_te/shaper
head -2 /sys/kernel/debug/rtl9617c_te/shaper
```

**坑**：這裡看到的值可能是 `tc` 或 `pie` 算出來的結果，與你在 `tc` 裡寫的值不完全一致（驅動會做單位換算與取整）。

---

# PON

目錄 `/sys/kernel/debug/rtl9617c-pon/`，由 `pon/pon_debug.c`、`pon_debug_events.c`、`pon_debug_regs.c` 註冊。

PON 是**獨立硬體塊**，與交換/轉發沒有任何耦合。這裡的節點幾乎全是隻讀觀測：用來判斷 ONU 有沒有註冊上、光功率是否正常、寄存器塊是否已退出復位。只有兩個節點可寫，且都有額外門控。

## state

`/sys/kernel/debug/rtl9617c-pon/state` — `0400` 只讀

**作用**：PON 的「總狀態頁」。第一次定位 PON 問題先看它。

**內容**：

| 項 | 含義 |
|---|---|
| `mode` | 當前 PON 模式：`epon` / `gpon` / `xgpon` / `xgspon`（由硬體 strapping 與韌體決定，執行時不可改） |
| `mpcp` | MPCP 註冊狀態機所處階段（未註冊 / RANGING / 已註冊） |
| `ploam` | PLOAM 狀態（是否完成能力協商） |
| `onu_id` | 分配到的 ONU-ID（GPON）或 LLID（EPON） |
| `omcc` | OMCC（OMCI 通道）是否就緒 |
| `llid` | EPON 下已建立的邏輯鏈路數 |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/state
```

**坑**：`mode` 不能透過 debugfs 改。想換 GPON/XGS-PON 必須改板級配置或硬體 strapping。

## pdc

`/sys/kernel/debug/rtl9617c-pon/pdc` — `0400` 只讀

**作用**：PDC（Physical Downstream Channel，下行物理通道）的配置與佇列對映狀態。下行資料從 OLT 來，經 PDC 分發到 GEM/LLID 佇列。

**內容**：PDC 通道使能、埠對映表、各佇列當前繫結情況。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/pdc
```

**坑**：下行不通但 `state` 顯示已註冊時，先看 PDC 的佇列對映是否為空。

## puc

`/sys/kernel/debug/rtl9617c-pon/puc` — `0400` 只讀

**作用**：PUC（Physical Upstream Channel，上行物理通道）狀態，含 `queue_map_81bc` 的四個字（上行佇列到 T-CONT/alloc-ID 的對映）。

**內容**：上行通道使能、佇列對映四字、各佇列的分配狀態。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/puc
```

**坑**：上行沒頻寬（`speedtest` 上行極低）時，PUC 的佇列對映與 OLT 下發的 alloc-ID 對不上是常見原因。

## mpcp

`/sys/kernel/debug/rtl9617c-pon/mpcp` — `0400` 只讀

**作用**：MPCP（Multi-Point Control Protocol）子層狀態：使能位、註冊相關寄存器、GATE/REPORT 幀的收發計數。

**內容**：MPCP 使能、鐳射器開關狀態、註冊嘗試次數、收到的 GATE/REPORT 計數。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/mpcp
```

## ploam

`/sys/kernel/debug/rtl9617c-pon/ploam` — `0400` 只讀

**作用**：PLOAM（Physical Layer Operations, Administration and Maintenance）訊息統計，是判斷「為什麼註冊不上」的關鍵。

**內容**：

| 項 | 含義 |
|---|---|
| 收發計數 | 收到/發出的 PLOAM 訊息數 |
| `mic_error` | MIC 校驗失敗次數。持續增長說明金鑰/序列號不同步 |
| 最後一條收報文 | `type` / `seq` / `len` / 時間戳 |
| 最後一條發報文 | 同上 |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/ploam
```

**坑**：`mic_error` 增長通常意味著 ONU 側金鑰與 OLT 不一致（一機一密相關），不是光功率問題。

## itu_paths

`/sys/kernel/debug/rtl9617c-pon/itu_paths` — `0400` 只讀

**作用**：ITU-T G.984 / G.9807 的路徑（T-CONT / GEM port）表。

**內容**：

| 項 | 含義 |
|---|---|
| `port0..1` | 兩個 PWT（physical wrapper termination）通道 |
| `cir/pir 索引 0..7` | OMCC 專用的 alloc-ID 段 |
| `cir/pir 索引 8..255` | GEM port 段，每個 GEM 對應一條路徑 |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/itu_paths
```

**坑**：GEM port 對映錯位會讓「某個業務（如 IPTV）不通而其它正常」。

## xgpon

`/sys/kernel/debug/rtl9617c-pon/xgpon` — `0400` 只讀

**作用**：XG-PON / XGS-PON 的 XGTC（XGEM Transmission Convergence）層狀態。

**內容**：`XGTC` 就緒標誌、`alloc_valid`、XGTC 控制字、`actp`（allocation control）字。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/xgpon
```

**坑**：GPON 模式下這個節點內容無意義（顯示未就緒是正常的）。

## oam

`/sys/kernel/debug/rtl9617c-pon/oam` — `0400` 只讀

**作用**：EPON OAM 子層狀態（MPCP + OAM 擴充套件）。

**內容**：OAM 使能、發現的 OAM 物件、鏈路狀態。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/oam
```

**坑**：**僅 EPON 模式有效**。GPON/XGS-PON 下這裡是空的，不要誤判為故障。

## omci

`/sys/kernel/debug/rtl9617c-pon/omci` — `0400` 只讀

**作用**：OMCI/OMCC（ONU 管理控制通道）狀態：OMCC 是否就緒、繫結的 GEM port、OMCI 訊息計數。

**內容**：`omcc_ready`、GEM port 號、收發計數。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/omci
```

**坑**：`omcc_ready=0` 時 OLT 無法下發任何業務配置，表現為「鏈路已註冊但完全不能上網」。這是註冊成功但業務不通的首要排查點。

## optical

`/sys/kernel/debug/rtl9617c-pon/optical` — `0400` 只讀

**作用**：光模組（BOSA）狀態，來自 `optical_status` 寄存器塊。

**內容**：發光功率、收光功率、溫度、電壓、Bias 電流、LOS（loss of signal）標誌。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/optical
```

**坑**：收光功率過低（一般 < -27dBm）時先查光纖/分光器，不要先懷疑驅動。LOS 置位時其它 PON 狀態都不可信。

## serdes

`/sys/kernel/debug/rtl9617c-pon/serdes` — `0400` 只讀

**作用**：PON SerDes 的 CSR（控制和狀態寄存器）快照：CDR 鎖定、均衡器設定、誤碼狀態。

**內容**：SerDes 各 CSR 值與鎖定標誌。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/serdes
```

**坑**：CDR 未鎖定時光功率可能正常但收不到資料；這類問題通常與硬體/焊接相關。

## irq

`/sys/kernel/debug/rtl9617c-pon/irq` — `0400` 只讀

**作用**：PON 中斷統計：各中斷源的觸發次數與最後一次事件的摘要。

**內容**：每個中斷位對應的計數、最後事件時間。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/irq
```

**坑**：某個中斷計數瘋長（如 RX error）說明鏈路有物理層問題，不是配置問題。

## events

`/sys/kernel/debug/rtl9617c-pon/events` — `0400` 只讀

**作用**：PON 事件的環形緩衝區，保留最近若干條狀態變遷，用來還原「什麼時候掉的註冊」。

**每行格式**：

```
seq=12 t_ms=34567 mode=gpon ph=mpcp ev=register_done a=1 b=0 c=0
```

| 欄位 | 含義 |
|---|---|
| `seq` | 事件序號，單調遞增，用於判斷是否有丟事件 |
| `t_ms` | 相對開機的時間（毫秒） |
| `mode` | 當時 PON 模式 |
| `ph` | 所處子層（mpcp/ploam/omci/optical…） |
| `ev` | 事件名 |
| `a`/`b`/`c` | 三個附屬引數（含義隨事件型別變化） |

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/events
tail -20 /sys/kernel/debug/rtl9617c-pon/events
```

**坑**：緩衝區會覆蓋，長時間執行的機器只能看到最近一段；要長期觀察需自己輪詢抓取。

## events_clear

`/sys/kernel/debug/rtl9617c-pon/events_clear` — `0200` **只寫**

**作用**：清空事件環形緩衝，讓 `seq` 與內容從頭開始，便於「清空後復現一次故障」。

**寫什麼**：任意非空內容即可（值被忽略）。

**示例**

```
echo 1 > /sys/kernel/debug/rtl9617c-pon/events_clear
```

**坑**：這是普通寫，不需要 `debug_poke`。但清掉後舊事件永久丟失，故障復現前先 `cat events > /tmp/pon_events.bak`。

## regs

`/sys/kernel/debug/rtl9617c-pon/regs` — `0400` 只讀

**作用**：按視窗（block）列印 PON MAC 的寄存器快照，每行 `name: off=val ...`。

**內容**：各寄存器塊的當前值。未退出復位的塊顯示 `n/a (in reset)`。

**示例**

```
cat /sys/kernel/debug/rtl9617c-pon/regs
grep 'in reset' /sys/kernel/debug/rtl9617c-pon/regs
```

**坑**：看到 `n/a (in reset)` 說明該塊電源/時鐘未就緒，此時讀到的其它值也不可信。

## reg_write

`/sys/kernel/debug/rtl9617c-pon/reg_write` — `0200` **只寫**，需 `debug_poke=1`

**作用**：直接寫 PON MAC 塊寄存器。**這是整份文件裡風險最高的一條**。

**格式**：`"%x %x"`，即 `偏移 值`，兩者都是十六進位制（`0x` 字首可選）。

**約束**：偏移必須 4 位元組對齊，且小於 `PON_REG_MAX_OFFSET`；模組載入時未帶 `debug_poke=1` 則一律 `-EPERM`。

**示例**

```
echo '0x10 0xdeadbeef' > /sys/kernel/debug/rtl9617c-pon/reg_write
```

**坑**：
- 無鎖、無範圍校驗之外的保護，寫錯可能讓 PON 永久起不來，只能重啟。
- 不要在沒有 `regs` 備份的情況下批次寫。
- 生產裝置上建議卸載模組或直接不編譯該節點。

---

# 無線

## pe_status

`/sys/kernel/debug/ieee80211/phyX/pe_status` — `0444` 只讀，無子命令

**作用**：rtw89 驅動為 RTL9617C 加的 Wi-Fi offload（WFO）狀態，用來確認「Wi-Fi 流量到底有沒有走硬體加速」。由 `package/kernel/mac80211/patches/rtl/106-wifi-rtw89-rtl9617c-wfo.patch` 注入。

**內容**：Packet Engine（PE）的卸載使能狀態、已卸載的路徑/佇列資訊。

**示例**

```
ls /sys/kernel/debug/ieee80211/
cat /sys/kernel/debug/ieee80211/phy0/pe_status
```

**坑**：`phyX` 編號會隨載入順序變化，多 phy 時不要寫死 `phy0`。這是 mac80211 子目錄下的節點，不屬於上面三個 SoC 目錄。

---

# 全部節點速查表

| 節點 | 路徑 | 權限 | 寫 | 一句話 |
|---|---|---|---|---|
| state | `4f4300000.ethernet/state` | 0400 | 否 | FE 健康度與資源佔用 |
| flows | `4f4300000.ethernet/flows` | 0400 | 否 | 已發布流快照 |
| resources | `4f4300000.ethernet/resources` | 0400 | 否 | 資源點陣圖 |
| mirror | `4f4300000.ethernet/mirror` | 0600 | 是 | 埠鏡像（私有） |
| cls | `4f4300000.ethernet/cls` | 0600 | 是 | L3 分類器/PBR/CIDR |
| mcast | `4f4300000.ethernet/mcast` | 0600 | 是 | L2 組播 FIB |
| mcast_l3 | `4f4300000.ethernet/mcast_l3` | 0400 | 否 | L3 組播狀態 |
| napt6 | `4f4300000.ethernet/napt6` | 0600 | 是 | IPv6 NAPT |
| tunnel | `4f4300000.ethernet/tunnel` | 0600 | 是 | 隧道/Dual 資源池 |
| te_flow | `rtl9617c_te/te_flow` | 0600 | 是 | policer/WRED/PIE/DoS 總控 |
| dos | `rtl9617c_te/dos` | 0600 | 是 | 16 類 DoS 檢測 |
| hostpol | `rtl9617c_te/hostpol` | 0600 | 是 | 按 MAC 限速 |
| audit | `rtl9617c_te/audit` | 0600 | 是 | 分組計量與 pol2 |
| pie | `rtl9617c_te/pie` | 0600 | 是 | PIE/佇列管理 |
| storm | `rtl9617c_te/storm` | 0600 | 是 | 洪水抑制 |
| specpkt | `rtl9617c_te/specpkt` | 0600 | 是 | 特殊報文動作 |
| l2_cls | `rtl9617c_te/l2_cls` | 0600 | 是 | L2 ACL |
| pfc | `rtl9617c_te/pfc` | 0600 | 是 | 10G 口 PFC |
| shaper | `rtl9617c_te/shaper` | 0400 | 否 | 整形器狀態 |
| state（PON） | `rtl9617c-pon/state` | 0400 | 否 | PON 總狀態 |
| pdc | `rtl9617c-pon/pdc` | 0400 | 否 | 下行通道 |
| puc | `rtl9617c-pon/puc` | 0400 | 否 | 上行通道 |
| mpcp | `rtl9617c-pon/mpcp` | 0400 | 否 | MPCP 狀態 |
| ploam | `rtl9617c-pon/ploam` | 0400 | 否 | PLOAM 訊息統計 |
| itu_paths | `rtl9617c-pon/itu_paths` | 0400 | 否 | GEM/T-CONT 路徑 |
| xgpon | `rtl9617c-pon/xgpon` | 0400 | 否 | XGTC 狀態 |
| oam | `rtl9617c-pon/oam` | 0400 | 否 | EPON OAM |
| omci | `rtl9617c-pon/omci` | 0400 | 否 | OMCC 就緒 |
| optical | `rtl9617c-pon/optical` | 0400 | 否 | 光功率/溫度 |
| serdes | `rtl9617c-pon/serdes` | 0400 | 否 | SerDes CSR |
| irq | `rtl9617c-pon/irq` | 0400 | 否 | 中斷計數 |
| events | `rtl9617c-pon/events` | 0400 | 否 | 事件環 |
| events_clear | `rtl9617c-pon/events_clear` | 0200 | 是 | 清事件環 |
| regs | `rtl9617c-pon/regs` | 0400 | 否 | 寄存器快照 |
| reg_write | `rtl9617c-pon/reg_write` | 0200 | 是 | 直寫寄存器（高風險） |
| pe_status | `ieee80211/phyX/pe_status` | 0444 | 否 | 無線 offload 狀態 |

---

# 使用提醒

- 全部節點重啟不保留；需要持久化寫進開機指令碼。
- 驅動在鏈路變化、下 VLAN/STP、流更新時會重寫相關寄存器，手寫的值可能被覆蓋，這是架構行為。
- 會改變轉發行為的寫（`cls add`、`mire`、`l2_cls add`、`storm`、`specpkt`、`dos type`）請先記錄原值並準備回滾。
- 涉及 PON 的寫（`reg_write`）風險最高，只建議在實驗裝置上做。
- 本文所有引數範圍來自驅動原始碼裡的校驗程式碼，不代表硬體全部能力；不同晶片版本可能更窄。
