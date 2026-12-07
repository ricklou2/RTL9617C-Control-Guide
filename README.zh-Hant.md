# RTL9617C-Control-Guide

[English](README.md) · [簡體中文](README.zh-Hans.md) · **繁體中文**

Realtek RTL9617C（Taurus）PON/路由 SoC 的交換控制面指南。所有內容來自對開源驅動的靜態分析，逐個節點核對原始碼裡的讀寫實現，每條命令都配可直接貼上的示例。

## 為什麼要這份指南

RTL9617C 常被當成「又一個 OpenWrt 裝置」，但它的交換控制方式和常見的三種模型都不一樣：

- 不是 `swconfig`：沒有 `switch0`，`swconfig dev` 找不到裝置；
- 不是 DSA：沒有 master/conduit，`lan1` 本身就是一張網絡卡；
- 不是「外接交換晶片 + 主控」：交換邏輯在 SoC 內部的 NI/FE 引擎裡。

於是網上大量教程給出的 `swconfig`、`robocfg`、`switch` 命令在這臺機器上全部無效，而真正能用的介面散落在驅動的 `debugfs` 裡，且沒有任何文件。這份指南把那些介面逐條整理出來。

## 控制面一覽

| 層面 | 用什麼控制 | 核心入口 |
|---|---|---|
| 埠 / 鏈路 / PHY | `ip`、`ethtool`、phylink | `ni_port.c` |
| L2（VLAN/FDB/MDB/STP） | 標準 Linux bridge | `fe_bridge.c` 註冊 switchdev notifier，監聽 `FDB_ADD/DEL`、`PORT_OBJ_ADD/DEL`(MDB)、`PORT_ATTR_SET`，卸載到 FE |
| L3（路由 / NAT fast path） | `tc flower` + `flowtable` / `nft` | `ndo_setup_tc` → `fe_cls.c`，flowtable 卸載到 FE |
| 埠映象 | 私有 debugfs `mirror`（0600 可寫） | `fe_main.c` |
| 硬體診斷 / 安全 / QoS | 私有 debugfs | FE / TE 目錄 |

一句話：**L2/L3 走標準工具，硬體私有能力走 debugfs，兩者不要混用。**

## 節點總覽

三組 debugfs 目錄，共 35 個節點；另有 1 個無線節點在 mac80211 下，合計 36 個：

| 目錄 | 節點數 | 內容 |
|---|---|---|
| `/sys/kernel/debug/4f4300000.ethernet/` | 9 | FE：state、flows、resources、mirror、cls、mcast、mcast_l3、napt6、tunnel |
| `/sys/kernel/debug/rtl9617c_te/` | 10 | TE/NI：te_flow、dos、hostpol、audit、pie、storm、specpkt、l2_cls、pfc、shaper |
| `/sys/kernel/debug/rtl9617c-pon/` | 16 | PON：state、pdc、puc、mpcp、ploam、itu_paths、xgpon、oam、omci、optical、serdes、irq、events、events_clear、regs、reg_write（其中 events_clear 與 reg_write 為 0200 寫） |
| `/sys/kernel/debug/ieee80211/phyX/` | 1 | 無線：pe_status（0444 只讀） |

> 目錄名 `4f4300000.ethernet` 來自 DTS 節點 `ethernet@4f4300000`，即 `dev_name(fe->dev)`。換板子或改 DTS 後名字可能不同，以實機 `ls /sys/kernel/debug` 為準。

## 文件索引

1. **[架構與標準控制面](docs/zh-Hant/overview.md)**
   <br>NI/FE/TE 分層、埠為什麼是獨立網絡卡、L2/L3 怎麼卸載、和 AN758x 的區別、寄存器訪問的三種方式

2. **[命令參考（詳解）](docs/zh-Hant/command-reference.md)**
   <br>35 個 debugfs 節點（外加無線 pe_status）的權限、底層硬體表與規模、每條子命令的作用、每個選項的取值範圍和含義、示例、常見坑

## 快速上手

確認裝置和節點存在：

```
uname -r
ls /sys/kernel/debug/
ls /sys/kernel/debug/4f4300000.ethernet/
ls /sys/kernel/debug/rtl9617c_te/
ls /sys/kernel/debug/rtl9617c-pon/
```

看埠（每個都是獨立網絡卡）：

```
ip -br link
ethtool lan1
```

看引擎狀態：

```
cat /sys/kernel/debug/4f4300000.ethernet/state
head -1 /sys/kernel/debug/rtl9617c_te/te_flow
cat /sys/kernel/debug/rtl9617c-pon/state
```

建橋（自動卸載到 FE）：

```
ip link add br-lan type bridge
ip link set lan2 master br-lan
ip link set lan3 master br-lan
ip link set br-lan up
bridge fdb show br br-lan
```

開一個映象：

```
echo 'mode global' > /sys/kernel/debug/4f4300000.ethernet/mirror
echo 'port 2'     > /sys/kernel/debug/4f4300000.ethernet/mirror
```

## 權限與前提

- 所有 debugfs 節點需要 root；`0400`/`0444` 只讀，`0600`/`0644` 讀寫，`0200` 只寫。
- 需要核心掛了 debugfs（OpenWrt 預設 `CONFIG_DEBUG_FS=y`；若精簡韌體關閉了它，這些節點全部不存在）。
- `mirror` 的 `port`/`mire` 引數落在 16–23 段會被拒絕，這是保留給 CPU 的 ldpid。
- `napt6` 需模組引數 `napt6_enable` 開啟，否則只能 `dump`。
- `pfc` 需要 10G 口（port6）存在，否則返回 `-EOPNOTSUPP`。
- PON `reg_write` 需載入時帶 `debug_poke=1`，否則 `-EPERM`。

## 範圍與說明

- 本專案只覆蓋 RTL9617C 的控制面，不含 LuCI、netifd 配置、Wi-Fi 驅動本身的調參。
- 內容透過對 `crysister/rtl9617c-immortalwrt` 與 `Enceka/ponwrt` 原始碼的靜態分析整理，**未在真實裝置上逐條執行**。不同板型、不同核心小版本的節點和引數可能有差異，以本機原始碼/幫助為準。
- 寄存器與交換表寫入可能中斷網路或使裝置失聯，請把破壞性操作限制在實驗裝置上。
- AN758x（EN7581/AN7583）是另一套架構（mt7530 DSA），對照說明見 overview 的最後一節，不要照搬本文命令。

## 許可

文件採用 GPL-2.0-or-later。引用的驅動原始碼版權歸 Realtek 及各提交者所有。

## 致謝

- `crysister/rtl9617c-immortalwrt`：RTL9617C 開源移植與 NI/FE/PON 驅動
- `Enceka/ponwrt`：Airoha AN758x 移植，作為架構對照

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
