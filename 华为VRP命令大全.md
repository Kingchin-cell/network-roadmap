# 华为 VRP 常用命令大全

> 按"使用场景"分类，每条都注明**什么时候用**。
> 命令基于 VRP V5/V8（eNSP 里的 AR2220 / S5700 / AC6005 / USG6000V 通用）。
> **范围**：上篇（HCIA 基础 + V2.0 补充）+ 下篇（HCIP 主线）+ 05 缺口里的 MPLS VPN / QoS 入门。
>
> ⚠️ 命令支持简写：`system-view` = `sys`，`interface GigabitEthernet0/0/1` = `int g0/0/1`
> ⚠️ 不确定的命令按 `Tab` 补全，按 `?` 看帮助
> ⚠️ 带「视图」列的命令：系统 = 系统视图，接口 = 接口视图，WLAN = wlan 视图，BGP 单播 = ipv4-family unicast 视图
>
> **这份表怎么查**
> - **一～二十一**：HCIA 基础 + V2.0 补充（VLAN、STP、ACL、NAT、DHCP、VRRP……）
> - **二十二～三十四**：HCIP 主线与缺口（WLAN、RSTP/MSTP、路由控制、IS-IS、BGP、IPv6、组播、MPLS VPN、QoS、VPN、防火墙、运维、AAA）
> - **三十五**：用这份表的建议

---

# 一、视图与基础操作

| 命令                              | 作用                        |
| ------------------------------- | ------------------------- |
| `system-view`                   | 用户视图 `<R1>` → 系统视图 `[R1]` |
| `quit`                          | 返回上一级                     |
| `return` 或 `Ctrl+Z`             | 直接回用户视图                   |
| `display current-configuration` | 看当前运行配置（**最常用**）          |
| `display saved-configuration`   | 看已保存的配置                   |
| `save`                          | **保存配置**（不保存，重启就丢）        |
| `reset saved-configuration`     | 清空已保存配置（重启后生效）            |
| `display version`               | 版本信息                      |
| `display clock`                 | 当前时间                      |
| `display this`                  | 看当前视图下的配置                 |

---

# 二、设备管理

| 命令                                   | 作用       |
| ------------------------------------ | -------- |
| `sysname R1`                         | 改设备名     |
| `clock timezone CST add 8:00`        | 设时区      |
| `clock datetime 12:00:00 2026-11-24` | 设时间      |
| `display device`                     | 看设备硬件信息  |
| `display cpu-usage`                  | 看 CPU 占用 |
| `display memory-usage`               | 看内存占用    |
| `display temperature all`            | 看温度      |
| `display power`                      | 看电源状态    |
| `display fan`                        | 看风扇状态    |
| `display logbuffer`                  | 看日志缓冲区   |
| `display trapbuffer`                 | 看告警缓冲区   |
| `info-center enable`                 | 开启信息中心   |

---

# 三、接口配置

| 命令 | 作用 |
|---|---|
| `interface GigabitEthernet 0/0/1` | 进接口（简写 `int g0/0/1`） |
| `ip address 192.168.1.1 24` | 配 IP（24 = 255.255.255.0） |
| `ip address 1.1.1.1 24 sub` | 配从 IP |
| `shutdown` / `undo shutdown` | 关闭 / 开启接口 |
| `description To-Core-Switch` | 加描述（**强烈建议**） |
| `duplex full` / `auto` | 双工模式 |
| `speed 1000` / `auto` | 速率 |
| `mtu 1500` | MTU |

## 查看接口

| 命令                                        | 作用                |
| ----------------------------------------- | ----------------- |
| `display interface GigabitEthernet 0/0/1` | 看某接口详情（错误包、CRC）   |
| `display interface brief`                 | **所有接口一览**（最常用）   |
| `display ip interface brief`              | 看接口 IP + 协议状态     |
| `reset counters interface`                | **清接口计数**（看丢包前先清） |
| `display interface description`           | 看所有接口描述           |

---

# 四、路由表

| 命令 | 作用 |
|---|---|
| `display ip routing-table` | **看完整路由表** |
| `display ip routing-table protocol static` | 只看静态路由 |
| `display ip routing-table protocol ospf` | 只看 OSPF 路由 |
| `display ip routing-table 192.168.1.0` | 查某网段的路由 |
| `display ip routing-table verbose` | 详细模式 |

## 华为默认优先级（越小越优先）

| 路由来源 | 默认优先级 |
|---|---|
| 直连 | **0** |
| OSPF 内部 | **10** |
| IS-IS | 15 |
| **静态路由** | **60** |
| RIP | 100 |
| OSPF 外部（ASE） | 150 |
| BGP | 255 |

---

# 五、静态路由

| 命令 | 作用 |
|---|---|
| `ip route-static 192.168.2.0 24 10.0.0.2` | 目的网段 + 掩码 + 下一跳 |
| `ip route-static 192.168.2.0 24 GigabitEthernet0/0/1` | 指定出接口 |
| `ip route-static 0.0.0.0 0 10.0.0.2` | **默认路由** |
| `ip route-static 192.168.2.0 24 10.0.0.2 preference 100` | **浮动静态路由**（主备切换） |
| `ip route-static 192.168.2.0 24 NULL0` | 黑洞路由（丢弃） |

---

# 六、OSPF

## 基础配置

| 命令                              | 作用                  |
| ------------------------------- | ------------------- |
| `ospf 1 router-id 1.1.1.1`      | 启动 OSPF 进程 + 指定 RID |
| `area 0`                        | 进入区域 0（骨干区域）        |
| `network 192.168.1.0 0.0.0.255` | 宣告网段（**反掩码**）       |
| `quit`                          | 退出区域/进程             |

## 接口级调优

| 命令 | 作用 |
|---|---|
| `ospf cost 10` | 改接口开销 |
| `ospf dr-priority 100` | 改 DR 优先级（0 = 不参与选举） |
| `ospf timer hello 10` | 改 Hello 时间 |
| `ospf timer dead 40` | 改 Dead 时间（默认 Hello 的 4 倍） |
| `ospf network-type broadcast` | 改网络类型 |
| `ospf authentication-mode md5 1 cipher xxx` | 接口认证 |

## 查看 OSPF

| 命令 | 作用 |
|---|---|
| `display ospf peer` | **看邻居详情** |
| `display ospf peer brief` | 邻居简表（最常用） |
| `display ospf lsdb` | 看链路状态数据库 |
| `display ospf routing` | 看 OSPF 算出来的路由 |
| `display ospf interface` | 看接口 OSPF 参数 |
| `display ospf error` | 看 OSPF 错误统计 |
| `reset ospf process` | 重启 OSPF 进程（慎用） |

---

# 七、VLAN 与交换

## VLAN 配置

| 命令 | 作用 |
|---|---|
| `vlan 10` | 创建 VLAN 10 并进入 |
| `vlan batch 10 20 30` | 批量创建 |
| `vlan batch 10 to 20` | 批量创建范围 |
| `undo vlan 10` | 删除 VLAN |

## 端口类型

| 命令 | 作用 |
|---|---|
| `port link-type access` | 设为接入口 |
| `port default vlan 10` | 接入口划入 VLAN 10 |
| `port link-type trunk` | 设为干道口 |
| `port trunk allow-pass vlan 10 20` | 允许指定 VLAN 通过 |
| `port trunk allow-pass vlan all` | 允许所有 VLAN |
| `port trunk pvid vlan 10` | 修改 PVID |
| `port link-type hybrid` | 混合口（华为特色） |
| `port hybrid pvid vlan 10` | Hybrid 口 PVID |
| `port hybrid untagged vlan 10` | Hybrid 口以 untagged 方式放行 |
| `port hybrid tagged vlan 10` | Hybrid 口以 tagged 方式放行 |

## VLAN 间通信（三层）

| 命令 | 作用 |
|---|---|
| `interface Vlanif10` | 进 VLAN 虚接口 |
| `ip address 192.168.10.254 24` | 配网关 |

## 查看

| 命令 | 作用 |
|---|---|
| `display vlan` | **看所有 VLAN 和端口归属** |
| `display vlan 10` | 看 VLAN 10 详情 |
| `display port vlan` | 看端口 VLAN 信息 |
| `display mac-address` | **看 MAC 地址表** |
| `display mac-address aging-time` | MAC 老化时间 |

---

# 八、STP / 生成树

| 命令 | 作用 |
|---|---|
| `stp enable` / `undo stp enable` | 开启/关闭（默认开） |
| `stp mode stp` / `rstp` / `mstp` | 切换模式 |
| `stp priority 4096` | 改桥优先级（步长 4096） |
| `stp root primary` | 设为根桥（优先级自动 0） |
| `stp root secondary` | 设为备份根桥 |
| `stp cost 20000` | 接口开销 |
| `stp edged-port enable` | 设为边缘端口 |
| `stp bpdu-protection` | **BPDU 保护**（边缘口收到 BPDU 就 shutdown） |
| `stp root-protection` | **根保护**（防根桥被抢） |
| `stp loop-protection` | **环路保护** |
| `stp tc-protection` | TC 保护 |

## 查看 STP

| 命令 | 作用 |
|---|---|
| `display stp` | 完整 STP 信息 |
| `display stp brief` | **端口角色一览**（最常用） |
| `display stp interface GigabitEthernet0/0/1` | 某端口 STP 详情 |
| `display stp root` | 看根桥信息 |

---

# 九、链路聚合

| 命令 | 作用 |
|---|---|
| `interface Eth-Trunk 1` | 创建聚合组 |
| `mode lacp-static` | LACP 模式（推荐） |
| `mode manual load-balance` | 手工模式 |
| `trunkport GigabitEthernet 0/0/1` | 把物理口加入 |
| `trunkport GigabitEthernet 0/0/1 to 0/0/3` | 批量加入 |
| `max active-linknumber 2` | 最大活动链路数 |
| `load-balance src-dst-ip` | 负载分担方式 |

## 查看

| 命令 | 作用 |
|---|---|
| `display eth-trunk 1` | **聚合组状态** |
| `display interface Eth-Trunk 1` | 聚合口统计 |
| `display lacp peer` | LACP 邻居 |

---

# 十、ACL

## 基本 ACL（2000–2999，只匹配源 IP）

```bash
acl 2000
 rule 5 permit source 192.168.1.0 0.0.0.255
 rule 10 deny source any
quit
```

## 高级 ACL（3000–3999，源+目的+端口）

```bash
acl 3000
 rule 5 permit tcp source 192.168.1.0 0.0.0.255 destination 192.168.2.10 0 destination-port eq 80
quit
```

## 应用 ACL

| 命令 | 作用 |
|---|---|
| `traffic-filter inbound acl 3000` | 接口入方向过滤 |
| `traffic-filter outbound acl 3000` | 接口出方向过滤 |
| `nat outbound 2000` | 用于 NAT |

## 查看

| 命令 | 作用 |
|---|---|
| `display acl 3000` | 看某 ACL |
| `display acl all` | 看所有 ACL |

> 💡 **通配符（反掩码）**：`0.0.0.255` = 前 24 位固定，后 8 位任意
> `0` = 完全匹配，`255.255.255.255` = 任意

---

# 十一、NAT

| 命令 | 作用 |
|---|---|
| `nat outbound 2000` | **Easy IP**（配合基本 ACL） |
| `nat outbound 2000 address-group 1` | NAT 地址池 |
| `nat server protocol tcp global current-interface 80 inside 192.168.1.10 80` | **端口映射** |
| `nat static global 200.1.1.1 inside 192.168.1.10` | 静态一对一 |

## 查看

| 命令 | 作用 |
|---|---|
| `display nat session all` | **看 NAT 会话表** |
| `display nat outbound` | 看出方向 NAT 配置 |
| `display nat server` | 看端口映射 |
| `reset nat session` | 清 NAT 会话 |

---

# 十二、DHCP

## 全局地址池

```bash
dhcp enable                          # 先开服务（必须！）
ip pool p1
 network 192.168.1.0 mask 255.255.255.0
 gateway-list 192.168.1.254
 dns-list 223.5.5.5
 lease day 1
 quit
interface Vlanif10
 dhcp select global                  # 接口下指定用全局池
```

## DHCP 中继

> ⚠️ **中继实验必踩的坑：DHCP 服务器上必须加一条回程静态路由**
> 原因：服务器会把 Offer 单播发给 `giaddr`（= 中继的客户端侧接口地址），
> 但它路由表里没有"客户端网段" → 包被丢弃 → 中继收不到 Offer。
> **实测现象**：服务器统计里 `Dhcp Offer` 在涨，但中继的 `received from servers = 0`。

**中继设备（R1）：**
```bash
dhcp enable
interface GigabitEthernet0/0/0
 ip address 192.168.10.254 24
 dhcp select relay
 dhcp relay server-ip 192.168.1.100
```

**DHCP 服务器（R2）：**
```bash
dhcp enable
ip pool p1
 network 192.168.10.0 mask 255.255.255.0     ← 客户端网段
 gateway-list 192.168.10.254                 ← 客户端网关
 quit
interface GigabitEthernet0/0/0
 ip address 192.168.1.100 24
 dhcp select global
 quit

# ⭐ 关键：加回程路由，否则中继收不到 Offer
ip route-static 192.168.10.0 255.255.255.0 192.168.1.1
```

**验证：**
```bash
display dhcp relay statistics      # 中继侧：received from servers 要 > 0
display dhcp server statistics     # 服务器侧：要看到 Dhcp Request / Ack
display ip pool                    # 看分配情况
```

**PC 上：**
```cmd
ipconfig /release
ipconfig /renew
ipconfig /all                     # DHCP 服务器 = 服务器的 IP 就成功了
```


## 查看

| 命令 | 作用 |
|---|---|
| `display ip pool` | **看地址池使用情况** |
| `display ip pool name p1` | 看指定池 |
| `display dhcp server statistics` | 统计 |

---

# 十三、AAA 与用户管理

```bash
aaa
 local-user admin password cipher Huawei@123
 local-user admin privilege level 15
 local-user admin service-type telnet ssh
quit
```

## 配 Console/Telnet 登录

```bash
# Console
user-interface console 0
 authentication-mode password
 set authentication password cipher xxx

# Telnet
user-interface vty 0 4
 authentication-mode password
 set authentication password cipher xxx
 protocol inbound telnet
```

## 查看

| 命令 | 作用 |
|---|---|
| `display local-user` | 看本地用户 |
| `display aaa` | AAA 配置 |
| `display users` | 在线用户 |

---

# 十四、VRRP（网关冗余）

| 命令 | 作用 |
|---|---|
| `vrrp vrid 1 virtual-ip 192.168.10.254` | 配虚拟 IP |
| `vrrp vrid 1 priority 120` | 改优先级（默认 100） |
| `vrrp vrid 1 preempt-mode timer delay 20` | 抢占延迟 |
| `vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 30` | 跟踪接口，故障时降优先级 |

## 查看

| 命令 | 作用 |
|---|---|
| `display vrrp` | 详细状态 |
| `display vrrp brief` | 简表 |

---

# 十五、端口安全

| 命令 | 作用 |
|---|---|
| `port-security enable` | 开启 |
| `port-security max-mac-num 2` | 限制 MAC 数量 |
| `port-security mac-address sticky` | MAC 粘滞（自动学习并绑定） |
| `port-security protect-action shutdown` | 违规时关闭端口 |

## DHCP Snooping

| 命令 | 作用 |
|---|---|
| `dhcp snooping enable` | 全局开启 |
| `vlan 10` → `dhcp snooping enable` | VLAN 视图下开启（该 VLAN 才生效） |
| `dhcp snooping trusted` | 设为信任端口（连 DHCP 服务器的口） |
| `display dhcp snooping` | 查看 |

> ⚠️ 信任端口的写法随版本：有的在接口视图敲 `dhcp snooping trusted`，有的在 VLAN 视图敲 `dhcp snooping trusted interface GigabitEthernet0/0/4`，以设备 `?` 为准。

---

# 十六、监控与排障（最实用）

| 命令 | 作用 |
|---|---|
| `ping -c 4 8.8.8.8` | 测试连通性（发 4 个包） |
| `ping -a 192.168.1.1 8.8.8.8` | 指定源 IP ping |
| `ping -s 1500 8.8.8.8` | 指定包大小（测 MTU） |
| `tracert 8.8.8.8` | 路径追踪 |
| `display arp` | **ARP 表** |
| `display mac-address` | **MAC 表** |
| `display ip routing-table` | 路由表 |
| `display logbuffer` | 日志 |
| `terminal monitor` | 在终端显示日志 |
| `terminal debugging` | 在终端显示调试信息 |
| `debugging ip packet` | 开调试（**慎用，会刷屏**） |
| `undo debugging all` | **关所有调试** |
| `display diagnostic-information` | 一键收集诊断信息 |

## 排障口诀

```
ping 不通 → 按这个顺序查：
① 接口物理状态：display interface brief（UP 还是 DOWN？）
② IP 配置：display ip interface brief（IP 对不对？）
③ ARP：display arp（有没有学到对方 MAC？）
④ 路由：display ip routing-table（有没有去程？回程有没有？）
⑤ ACL：display acl all（是不是被拦了？）
⑥ NAT：display nat session all（NAT 生效了吗？）
```

---

# 十七、文件系统

| 命令 | 作用 |
|---|---|
| `dir` | 看当前目录文件 |
| `pwd` | 当前路径 |
| `cd flash:/` | 切目录 |
| `mkdir test` | 建目录 |
| `delete test.txt` | 删除文件 |
| `delete /unreserved test.txt` | **彻底删除**（不进回收站） |
| `rename a.txt b.txt` | 改名 |
| `copy a.txt b.txt` | 复制 |
| `display startup` | 看下次启动用哪个配置 |

---

# 十八、快捷键（提效必备）

| 键 | 作用 |
|---|---|
| `Tab` | **命令补全**（最常用） |
| `?` | 帮助（列命令/参数） |
| `Ctrl+Z` | 返回用户视图 |
| `Ctrl+A` | 光标移到行首 |
| `Ctrl+E` | 光标移到行尾 |
| `Ctrl+C` | 中断当前操作 |
| `Ctrl+U` | 删除整行 |
| `↑` / `↓` | 历史命令 |

---

# 十九、默认值速记

| 项目 | 默认值 |
|---|---|
| 端口 PVID | VLAN 1 |
| STP 优先级 | 32768 |
| STP 模式 | MSTP（部分版本） |
| OSPF Cost | 10⁸ / 带宽（百兆 = 1，千兆 = 1） |
| OSPF Hello | 10 秒（广播网络） |
| OSPF Dead | 40 秒 |
| VRRP 优先级 | 100 |
| 静态路由优先级 | 60 |
| 直连优先级 | 0 |

---

# 二十、一个"最小可用"的配置模板

**新建一台路由器，从零开始：**

```bash
system-view
sysname R1
interface GigabitEthernet0/0/0
 ip address 10.0.0.1 24
 description To-R2
 quit
ip route-static 0.0.0.0 0 10.0.0.2
quit
save
y
```

**新建一台三层交换机，配两个 VLAN：**

```bash
system-view
sysname SW1
vlan batch 10 20
interface GigabitEthernet0/0/1
 port link-type access
 port default vlan 10
 quit
interface GigabitEthernet0/0/2
 port link-type access
 port default vlan 20
 quit
interface Vlanif10
 ip address 192.168.10.254 24
 quit
interface Vlanif20
 ip address 192.168.20.254 24
 quit
save
y
```

---

# 二十一、常见报错对照

| 报错 | 原因 | 解决 |
|---|---|---|
| `Error: Unrecognized command found at '^' position.` | 命令拼错或视图不对 | 检查拼写、`Tab` 补全、确认在正确视图 |
| `Error: Wrong parameter found at '^' position.` | 参数不对（IP/掩码写错） | 检查参数格式 |
| `Error: The specified interface does not exist.` | 接口编号写错 | 确认设备型号的接口编号 |
| `Error: The IP address is in use.` | IP 已被占用 | 换一个或先删原来的 |
| `Error: Please save the configuration.` | 某些操作需先保存 | `save` |
| `Info: The configuration takes effect only after the device is restarted.` | 部分配置需重启 | 重启设备 |

---

# 二十二、WLAN 无线局域网（AC + Fit AP）

> 对应上篇第 28 节。命令对象：eNSP 的 **AC6005 + AP**（VRP V200R 系列）。
> ⚠️ WLAN 命令随 AC 版本变化较大，敲之前先用 `?` 确认。顺序是：**先让 AP 上线，再配业务**。

## 先记流程

```
AP 加电
  → ① DHCP 拿管理 IP
  → ② 找 AC（同二层广播 / Option 43 / DNS 解析）
  → ③ 建 CAPWAP 隧道（控制 UDP 5246，数据 UDP 5247）
  → ④ AC 认证 AP（MAC / SN / 不认证）→ 上线 normal
  → ⑤ AC 下发 SSID / 安全 / VAP 配置
  → ⑥ 终端连 SSID、认证、拿业务 IP → 上网
```

## 名词与模板关系

```
SSID 模板（网络名）——┐
安全模板（密码/认证）—┼─→ VAP 模板（服务 VLAN、转发模式）─→ AP 组（绑 radio 0/1，wlan-id 1）
                     │
域管理模板（国家码）—┴─→ AP 组 ─→ AP
```

| 名词 | 一句话 |
|---|---|
| AC | 无线控制器，管一堆 AP |
| Fit AP | 瘦 AP，自己不存配置，靠 AC 下发（当前主流）|
| Fat AP | 胖 AP，自己独立配置、独立工作 |
| CAPWAP | AC 和 AP 之间的隧道协议（UDP 5246 / 5247）|
| SSID / BSSID | 手机搜到的 Wi-Fi 名 / 每个射频发出的 MAC |
| 直接转发 | 数据从 AP 直接回接入交换机，不绕 AC |
| 隧道转发 | 数据封装进 CAPWAP，经 AC 再转发 |

## 1. AC 基础 + 建模板

```bash
# AC：建管理 VLAN 100、业务 VLAN 101
vlan batch 100 101
interface GigabitEthernet 0/0/1
 port link-type trunk
 port trunk allow-pass vlan 100 101
 quit
interface Vlanif 100
 ip address 192.168.100.1 24
 quit

# AC 的 CAPWAP 源接口（AP 就用这个地址找 AC）
capwap source interface Vlanif 100

wlan
 # ① 域管理模板：国家码
 regulatory-domain-profile name domain1
  country-code cn
  quit

 # ② SSID 模板：Wi-Fi 名字
 ssid-profile name ssid1
  ssid HUAWEI-WLAN
  quit

 # ③ 安全模板：WPA/WPA2-PSK，密码至少 8 位
 security-profile name sec1
  security wpa-wpa2 psk pass-phrase Huawei@123 aes
  quit

 # ④ VAP 模板：业务 VLAN + 转发模式 + 绑定 SSID/安全
 vap-profile name vap1
  ssid-profile ssid1
  security-profile sec1
  service-vlan vlan-id 101
  forward-mode direct-forward
  quit

 # ⑤ AP 组：绑域管理模板 + 把 VAP 绑到 radio 0/1
 ap-group name group1
  regulatory-domain-profile domain1
  vap-profile vap1 wlan 1 radio all
  quit

 # ⑥ 加 AP（MAC 认证）；eNSP 里 AP 的 MAC 在拓扑上看
 ap auth-mode mac-auth
 ap-id 0 ap-mac 00e0-fc12-3456
  ap-name AP1
  ap-group group1
  quit
 quit
```

> ⚠️ 有些版本/教程用 `ap auth-mode no-auth` 让 AP 自动上线；不同认证方式的 `ap-id / ap-mac` 写法不同，先 `?` 看当前版本支持哪种。
> 直接转发时，AP 的业务 VLAN 流量得能从接 AP 的交换机 trunk 通过（放行 VLAN 101）；隧道转发时服务 VLAN 要在 AC 上配网关和地址池。

| 命令 | 作用 |
|---|---|
| `wlan` | 进 WLAN 视图（所有模板在这建）|
| `capwap source interface Vlanif100` | 指定 CAPWAP 源接口（系统视图）|
| `regulatory-domain-profile name domain1` | 建域管理模板 |
| `country-code cn` | 国家码（信道、功率按中国区）|
| `ssid-profile name ssid1` | 建 SSID 模板 |
| `ssid HUAWEI-WLAN` | 设置 Wi-Fi 名字 |
| `security-profile name sec1` | 建安全模板 |
| `security wpa-wpa2 psk pass-phrase 密码 aes` | WPA/WPA2-PSK 加密 |
| `vap-profile name vap1` | 建 VAP 模板（业务核心）|
| `service-vlan vlan-id 101` | 业务 VLAN（用户拿的 IP 在这）|
| `forward-mode direct-forward` / `tunnel` | 直接转发 / 隧道转发 |
| `ap-group name group1` | 建 AP 组（AP 的模板都从组继承）|
| `vap-profile vap1 wlan 1 radio all` | AP 组内：VAP 绑到 wlan-id 1 的 radio 0/1 |
| `ap auth-mode mac-auth` | AP 认证方式：MAC 认证 |
| `ap-id 0 ap-mac 00e0-fc12-3456` | 手工加 AP（进 AP 视图）|
| `ap-name AP1` / `ap-group group1` | AP 改名字 / 加入 AP 组 |

## 2. AP 怎么找到 AC（DHCP Option 43）

AP 先要拿到管理地址；跨网段时在 DHCP 池里告诉它 AC 的 IP：

```bash
dhcp enable
ip pool ap-pool
 network 192.168.100.0 mask 255.255.255.0
 gateway-list 192.168.100.254
 # Option 43：把 AC 的 IP 塞给 AP（两种版本写法，二选一）
 option 43 sub-option 2 ip-address 192.168.100.1
 # option 43 sub-option 3 ascii 192.168.100.1
 quit
```

> AP 与 AC 同二层时可以直接广播发现；跨二层时靠 Option 43 或 DNS。

## 3. 查看与排障

| 命令 | 作用 |
|---|---|
| `display ap all` | **AP 列表**：State 必须是 `normal` |
| `display ap online-fail-record` | AP 上线失败记录（原因）|
| `display station all` | 已连接 Wi-Fi 的终端 |
| `display vap all` | VAP 是否已生效 |
| `display radio all` | 射频状态 |
| `display ip pool` | AP / 用户拿到地址没 |

排障顺序：

```
AP 没上线？
 ① 有管理 IP 吗（display ip pool；AP 上 ipconfig）
 ② 能到 AC 吗（capwap source interface + Option 43）
 ③ 认证过了吗（ap auth-mode、ap-mac 写对没）
 ④ 版本匹配吗（AC/AP 版本）
用户连不上 / 拿不到 IP？
 ① SSID 绑到 radio 了吗（display vap all）
 ② 服务 VLAN 和 AP 口放行了吗（trunk allow-pass）
 ③ 业务 DHCP 池配了吗
```

---

# 二十三、RSTP / MSTP 与园区高可靠

> 第八章是最基础的 STP；下篇第 22–25 节在这上面加 **快速收敛 + 多实例负载分担 + 保护机制**。

## RSTP（802.1w，快速生成树）

| 项 | STP | RSTP |
|---|---|---|
| 端口状态 | 5 个（Blocking/Listening/Learning/Forwarding/Disabled）| 3 个（Discarding/Learning/Forwarding）|
| 新增端口角色 | — | Alternate（替代根口）、Backup（备份指定口）|
| 收敛 | 30–50 秒 | 秒级（P/A 机制：Proposal/Agreement）|
| 边缘端口 | — | `stp edged-port enable`，口一 UP 就转发、不参与 STP |

| 命令 | 视图 | 作用 |
|---|---|---|
| `stp mode rstp` / `stp mode mstp` / `stp mode stp` | 系统 | 切换生成树模式 |
| `stp enable` | 系统 | STP 总开关（默认开）|
| `stp edged-port enable` | 接口 | 接终端的口设为边缘端口（快速转发，不发 BPDU）|
| `display stp brief` | 任意 | **看端口角色/状态**（最常用）|
| `display stp interface GigabitEthernet0/0/1` | 任意 | 某口 STP 详情 |
| `display stp` | 任意 | 完整 STP 信息 |

## MSTP（802.1s：多实例生成树）

```bash
# 所有交换机必须配成同一个“域”才是一个实例（域名/修订级别/实例-VLAN 映射 三样都要一模一样）
stp mode mstp
stp region-configuration
 region-name RG1
 revision-level 1
 instance 1 vlan 10 20
 instance 2 vlan 30 40
 active region-configuration        # ⚠️ 必敲，不敲不生效！
 quit

# 实例 1 让 SW1 当根桥，实例 2 让 SW2 当根桥 → 两条链路负载分担
stp instance 1 root primary
stp instance 2 root secondary
```

| 命令 | 作用 |
|---|---|
| `stp region-configuration` | 进 MSTP 域配置视图 |
| `region-name RG1` / `revision-level 1` | 域名 / 修订级别（同一实例内所有交换机必须一致）|
| `instance 1 vlan 10 20` | 把 VLAN 10、20 映射到实例 1（实例 0 是默认实例）|
| `active region-configuration` | **激活**域配置 |
| `stp instance 1 root primary` | 实例 1 设为主根桥（优先级自动 0）|
| `stp instance 1 priority 4096` | 改实例 1 的桥优先级（步长 4096）|
| `display stp region-configuration` | 查 MSTP 域配置是否一致 |
| `display stp brief` | 看每个实例（MSTID）的端口角色 |

## STP 保护机制（下篇第 25 节）

| 命令 | 视图 | 作用 |
|---|---|---|
| `stp bpdu-protection` | 系统 | **BPDU 保护**：边缘口收到 BPDU 就 error-down（防终端下挂交换机乱发 BPDU）|
| `error-down auto-recovery cause bpdu-protection interval 30` | 系统 | （可选）被 BPDU 保护关掉的端口 30 秒后自动恢复 |
| `stp root-protection` | 接口 | **根保护**：根桥的指定口收到更优 BPDU 就 Discarding，防根桥被抢 |
| `stp loop-protection` | 接口 | **环路保护**：根口/Alternate 口长时间收不到 BPDU 时不转发，防单向链路成环 |
| `stp tc-protection` | 系统 | **TC 保护**：限制单位时间内处理 TC BPDU 次数，防拓扑频繁震荡 |
| `stp edged-port enable` | 接口 | 边缘端口（配合 BPDU 保护使用）|

> 📌 记忆：**BPDU 保护管边缘口，根保护管根桥，环路保护管根口/Alternate 口**。

> 堆叠 / 集群（iStack/CSS）：属于下篇第 31 节，命令随型号差别很大（eNSP 里也受限），先记概念：**多台交换机逻辑上变一台，做冗余 + 增端口**；真机按对应型号的官方配置指南来，别在这里死背。

---

# 二十四、路由控制：前缀列表、Route-Policy、PBR

> 下篇第 8–10 节：**引入（import-route）→ 过滤（filter-policy / ip-prefix）→ 改属性（route-policy）→ 策略路由（PBR）**。

## 1. 前缀列表 ip-prefix（比 ACL 精准，匹配“网段 + 掩码长度”）

| 命令 | 作用 |
|---|---|
| `ip ip-prefix P1 index 10 permit 192.168.0.0 16` | 匹配 192.168.0.0/16 这一条 |
| `ip ip-prefix P1 index 10 permit 192.168.0.0 16 greater-equal 24 less-equal 28` | 匹配前 16 位固定、掩码 24–28 的网段 |
| `ip ip-prefix P1 index 20 deny 0.0.0.0 0 less-equal 32` | 拒绝所有（常写在最后兜底）|

> ⚠️ `ip-prefix` 里的 `24` 是**掩码长度**，不是反掩码；`greater-equal/less-equal` 限制可接受的掩码范围。**不写**则只匹配掩码长度恰好相等的。
> 末尾默认隐含 deny：没匹配上任何 permit 就不通过。

## 2. Route-Policy（路由策略：匹配 + 改属性）

```bash
# 允许 192.168.1.0/24，并把它的开销改成 100、打上 tag 10
ip ip-prefix P1 index 10 permit 192.168.1.0 24
route-policy RP permit node 10
 if-match ip-prefix P1
 apply cost 100
 apply tag 10
 quit
# 其它路由全部拒绝（兜底，可选）
route-policy RP deny node 100
 quit
```

| 匹配子句 | 作用 |
|---|---|
| `if-match ip-prefix P1` / `if-match acl 2000` | 匹配前缀列表 / ACL |
| `if-match interface GigabitEthernet0/0/1` | 匹配出接口 |
| `if-match tag 10` | 匹配路由 tag |

| 修改子句（apply） | 作用 |
|---|---|
| `apply cost 100` | 改开销（IGP 的 cost / BGP 的 MED）|
| `apply preference 80` | 改路由优先级 |
| `apply tag 10` | 打 tag |
| `apply local-preference 200` | BGP 本地优先值（大者优先，仅在本地 AS 内传）|
| `apply preferred-value 100` | 华为 BGP 权重（最大者最优先，仅本地有效）|
| `apply ip-address next-hop 10.0.0.2` | 改下一跳 |
| `apply community 100:1` | BGP 团体属性（配合 `peer x advertise-community`）|

> 记忆：**node 从上往下编号匹配；permit 节点“匹配且通过” → 改属性后退出；deny 节点“匹配” → 直接拒绝；没匹配上 → 继续下一个 node。** 所以 `route-policy` 末尾常配 `deny node 100` 兜底；没有任何节点匹配时默认拒绝。

## 3. 引入与过滤（方向别搞反）

| 命令 | 视图 | 作用 |
|---|---|---|
| `import-route direct` / `import-route ospf 1` | 路由进程视图 | **把别的协议的路由引进来**（在 OSPF 进程里敲就是引到 OSPF）|
| `import-route static type 1 cost 10 tag 20 route-policy RP` | OSPF 视图 | 引入静态路由并改属性（type 1 外部路由）|
| `filter-policy ip-prefix P1 import` | OSPF / IS-IS 视图 | 收进来的路由过滤（不接收这些）|
| `filter-policy ip-prefix P1 export` | OSPF / IS-IS 视图 | 发布出去的过滤 |
| `peer 10.0.0.2 route-policy RP import` | BGP 单播 | BGP 的入方向过滤/改属性 |
| `peer 10.0.0.2 route-policy RP export` | BGP 单播 | BGP 的出方向 |
| `default-route-advertise always` | OSPF 视图 | 向 OSPF 通告默认路由（`always` 表示不管本地有没有）|
| `abr-summary 10.0.0.0 255.0.0.0` | OSPF area 视图 | ABR 区域间汇总 |
| `asbr-summary 10.0.0.0 255.0.0.0` | OSPF 视图 | ASBR 外部路由汇总 |
| `aggregate 192.168.0.0 255.255.0.0 detail-suppressed` | BGP 单播 | BGP 路由聚合，只发汇总 |

## 4. 策略路由 PBR（不按路由表，按自己定的策略转发）

```bash
acl 3000
 rule 5 permit ip source 192.168.1.0 0.0.0.255 destination 10.0.0.0 0.0.0.255
 quit
policy-based-route PBR permit node 10
 if-match acl 3000
 apply ip-address next-hop 10.1.1.2
 quit
interface GigabitEthernet0/0/1
 ip policy-based-route PBR
 quit
```

> 区别：route-policy 是“**控制路由**”，PBR 是“**控制报文怎么走**”（在接口入方向抓包，优先于路由表）。改路由用 route-policy，改路径用 PBR。

---

# 二十五、IS-IS

> 链路状态协议、直接用两层地址；和 OSPF 很像，但**没有 area 0、用 NET 地址、广播网选 DIS**。

```bash
isis 1
 is-level level-2                    # 默认 level-1-2；只做骨干就 level-2
 cost-style wide                     # 宽开销（默认 narrow，实验/考试建议 wide）
 network-entity 49.0001.0000.0000.0001.00
 quit
interface GigabitEthernet0/0/0
 ip address 10.0.0.1 24
 isis enable 1
 isis circuit-type p2p               # 点对点可手动指定，收敛更快
 quit
```

| 命令 | 视图 | 作用 |
|---|---|---|
| `isis 1` | 系统 | 启动 IS-IS 进程 |
| `network-entity 49.0001.0000.0000.0001.00` | IS-IS | NET = 区域(49.0001) + System ID(6 字节) + NSEL(00) |
| `is-level level-1` / `level-2` / `level-1-2` | IS-IS | 路由器级别 |
| `cost-style wide` | IS-IS | 宽度量风格（接口 cost 可到很大）|
| `isis enable 1` | 接口 | 在接口上启 IS-IS |
| `isis circuit-type p2p` | 接口 | 接口网络类型设 P2P |
| `isis circuit-level level-2` | 接口 | 只建 Level-2 邻居 |
| `isis cost 10` | 接口 | 改接口开销（默认 10）|
| `import-route direct` | IS-IS | 引入直连路由 |
| `import-route isis level-2 into level-1` | IS-IS | 把 L2 路由渗透进 L1（L1 才能访问其它区域）|
| `display isis peer` | 任意 | **邻居表**（Level/状态/接口）|
| `display isis lsdb` | 任意 | 链路状态数据库 |
| `display isis route` | 任意 | IS-IS 算出的路由 |
| `display isis interface` | 任意 | 接口的 IS-IS 状态 |

> 记忆：**L1 只会在本区域内找路（靠 L2 出去）；L2 只做区域间（骨干）；L1-2 两种都能建邻居。** 广播网里选 **DIS**（类似 OSPF 的 DR），L1/L2 各选各的。用 `display isis peer` 能看到邻居级别。

---

# 二十六、BGP

> 下篇第 11–14 节：**BGP 是路径向量（Path-Vector）协议，用“属性”选路**。eBGP 传 AS 号防环；iBGP 不传 AS 号，用“从 iBGP 学的不再传给 iBGP”防环，所以要全互联或 RR。

## 1. 三种邻居怎么写

```bash
# eBGP：和另一个 AS 的对等体（默认用直连口建邻居）
bgp 65001
 router-id 1.1.1.1
 peer 10.0.0.2 as-number 65002
 ipv4-family unicast
  network 192.168.1.0 255.255.255.0      # 只宣告本地已有、且掩码完全一致的路由
  quit
 quit

# iBGP：同一个 AS，建议用 Loopback 建邻居
bgp 65001
 router-id 1.1.1.1
 peer 2.2.2.2 as-number 65001
 peer 2.2.2.2 connect-interface LoopBack0
 ipv4-family unicast
  peer 2.2.2.2 next-hop-local            # 把 iBGP 路由的下一跳改成自己
  quit
 quit

# 路由反射器 RR：让客户端把路由“反射”给其它客户端（打破 iBGP 全互联）
bgp 65001
 ipv4-family unicast
  peer 2.2.2.2 reflect-client
  quit
 quit
```

| 命令 | 作用 |
|---|---|
| `bgp 65001` | 启动 BGP，本地 AS 号 65001 |
| `router-id 1.1.1.1` | BGP Router ID（建议用 Loopback 地址）|
| `peer 10.0.0.2 as-number 65002` | 建邻居 + 指定对方 AS |
| `peer 2.2.2.2 connect-interface LoopBack0` | 用 Loopback 作 iBGP 源接口 |
| `peer 2.2.2.2 next-hop-local` | iBGP 路由的下一跳改为自己（在 ipv4-family 视图敲）|
| `peer 2.2.2.2 reflect-client` | 把邻居设为 RR 客户端 |
| `peer 10.0.0.2 ebgp-max-hop 2` | 非直连 eBGP 需要（如用 Loopback 建 eBGP）|
| `network 192.168.1.0 255.255.255.0` | 通告本地路由（必须本地路由表里有）|
| `import-route ospf 1` | 引入 OSPF 路由（origin 为 ?）|
| `peer x route-policy RP import` / `export` | BGP 入/出方向策略 |
| `peer x advertise-community` | 把团体属性传给邻居 |
| `display bgp peer` | **BGP 邻居表**（State=Established 才通）|
| `display bgp routing-table` | BGP 路由表 |
| `display bgp routing-table 192.168.1.0` | 看某条路由的全部属性 |
| `display bgp routing-table peer 10.0.0.2 advertised-routes` | 我发给它的路由 |
| `display bgp routing-table peer 10.0.0.2 received-routes` | 它发给我的路由 |

> `display bgp routing-table` 里路径前面带的 `*>`：`*` = 有效（valid），`>` = 最优（best）。

## 2. 属性与选路顺序（背下来够考试和排障）

| 属性 | 口诀 | 大小方向 |
|---|---|---|
| Preferred-Value（华为私有，权重）| 只在本地有效 | **越大越优** |
| LOCAL_PREF | 本地优先，给本 AS 出口定偏好 | **越大越优** |
| AS_Path | 经过的 AS 序列，也用于 eBGP 防环 | **越短越优** |
| Origin | IGP(i) > EGP(e) > Incomplete(?) | 越小越优 |
| MED | 多出口时的“邻居代价”，同邻居 AS 才比较 | **越小越优** |
| 下一跳 IGP cost | 到 next-hop 的开销 | **越小越优** |

选路顺序（简化版，华为）：

```
① Preferred-Value 最高
② LOCAL_PREF 最高
③ 本地始发（network / import-route / aggregate）
④ AS_Path 最短
⑤ Origin 最小（IGP < EGP < Incomplete）
⑥ MED 最小
⑦ eBGP 优于 iBGP
⑧ 到下一跳 IGP cost 最小
⑨ 集群列表最短 → Router ID 最小 → 对等体地址最小
```

> 记住前几条就够用了：**权重 → 本地优先 → 本地始发 → 最短 AS_Path**。

---

# 二十七、IPv6

> 下篇第 17–19 节。IPv6 的路由协议命令和 IPv4 差不多，区别就在**地址/掩码写法**和**接口用 `ipv6 enable` 开启**。

## 1. 地址与基础

| 类型 | 范围 | 说明 |
|---|---|---|
| GUA 全球单播 | `2000::/3` | 公网地址 |
| ULA 唯一本地 | `fc00::/7` | 私网地址（类似 10.0.0.0/8）|
| LLA 链路本地 | `fe80::/10` | 每个接口自动生成，只在链路内有效 |
| 环回 / 未指定 | `::1` / `::` | |
| 组播 | `ff00::/8` | 如 `ff02::1` 所有节点、`ff02::2` 所有路由器 |

```bash
# 全局开启 IPv6（系统视图）
ipv6

interface GigabitEthernet0/0/0
 ipv6 enable
 ipv6 address 2001:db8:1::1/64
 ipv6 address 2001:db8:2::/64 eui-64     # 用 MAC 生成后 64 位
 ipv6 address auto link-local             # 自动生成链路本地地址（默认已有）
 quit
```

## 2. 地址自动配置（SLAAC）

```bash
# 路由器接口：发 RA 才能让主机无状态自动配置（默认 RA 被 halt）
interface GigabitEthernet0/0/0
 undo ipv6 nd ra halt
 quit

# 主机接口：无状态拿全球地址
interface GigabitEthernet0/0/1
 ipv6 address auto global
 quit
```

| 协议报文 / 命令 | 作用 |
|---|---|
| RS / RA（133 / 134）| 路由器发现 + 无状态地址自动配置（SLAAC）|
| NS / NA（135 / 136）| 地址解析（替代 ARP）+ DAD 重复地址检测 |
| `display ipv6 neighbors` | **IPv6 邻居（≈ ARP 表）** |
| `display ipv6 interface brief` | 接口 IPv6 地址一览 |
| `display ipv6 routing-table` | IPv6 路由表 |
| `ping ipv6 2001:db8:1::2` | 测连通性 |
| `tracert ipv6 2001:db8:2::1` | 路径追踪 |

## 3. IPv6 路由

```bash
# 静态
ipv6 route-static 2001:db8:2:: 64 2001:db8:1::2

# OSPFv3：接口下启，不再用 network 宣告
ospfv3 1
 router-id 1.1.1.1
 quit
interface GigabitEthernet0/0/0
 ipv6 enable
 ospfv3 1 area 0
 quit
# 查看
display ospfv3 peer
display ospfv3 routing
display ospfv3 interface

# BGP4+
bgp 65001
 peer 2001:db8::2 as-number 65002
 ipv6-family unicast
  peer 2001:db8::2 enable
  network 2001:db8:1:: 64
  quit
 quit

# IS-IS for IPv6（在 IS-IS 进程里加）
isis 1
 ipv6 enable topology standard
 network-entity 49.0001.0000.0000.0001.00
 quit
interface GigabitEthernet0/0/0
 ipv6 enable
 isis ipv6 enable 1
 quit
```

---

# 二十八、组播基础（IGMP / PIM）

> HCIP 路由部分小专题。记住三个角色：**组播源（发）→ 组播路由器（跑 PIM）→ 组成员（IGMP 加入）**；组播地址是“目的”，源还是单播地址。

| 地址/范围 | 用途 |
|---|---|
| `224.0.0.0–239.255.255.255` | IPv4 组播地址（D 类）|
| `224.0.0.0/24` | 本地链路组播（如 224.0.0.1 所有主机、224.0.0.2 所有路由器）|
| `232.0.0.0/8` | SSM（指定源组播）使用 |
| `239.0.0.0/8` | 管理作用域内的私网组播 |

```bash
# 路由器全局先开组播路由
multicast routing-enable

# 连接组成员（主机）的接口：开 IGMP
interface GigabitEthernet0/0/0
 igmp enable
 quit

# 路由器之间跑 PIM-SM 的接口
interface GigabitEthernet0/0/1
 pim sm
 quit

# 指定 RP（汇聚点）——PIM-SM 必配
pim
 static-rp 1.1.1.1
 quit
```

| 命令 | 作用 |
|---|---|
| `multicast routing-enable` | 全局开启组播路由（**全部组播命令的前提**）|
| `igmp enable` | 接口开 IGMP（面向组成员）|
| `pim sm` / `pim dm` | 接口启用 PIM-SM（稀疏）/ PIM-DM（稠密）|
| `static-rp 1.1.1.1` | 静态指定 RP（PIM 视图）|
| `display igmp group` | 看接口上 IGMP 组成员 |
| `display pim neighbor` | PIM 邻居 |
| `display pim routing-table` | PIM 路由表 |
| `display multicast routing-table` | 组播路由表 |

> 排障关键：**RPF 检查**——组播包从“到源最近”的接口进才收；以及 RP 要可达、IGMP 要在接成员的接口上开。

---

# 二十九、MPLS 与 MPLS VPN 入门

> 05 缺口里的硬骨头（HCIP/HCIE 都考）。这里只列“最小可用命令”，原理和跨域方案（Option A/B/C）等学到再展开。不同模拟器支持程度不同，先记命令框架。

## 1. MPLS LDP（只要标签转发）

```bash
# 每台 LSR：LSR-ID 用 Loopback，先让 IGP 把 Loopback 互通
mpls lsr-id 1.1.1.1
mpls
mpls ldp
 quit
interface GigabitEthernet0/0/0
 mpls enable
 mpls ldp enable
 quit
```

| 命令 | 作用 |
|---|---|
| `mpls lsr-id 1.1.1.1` | 指定 LSR-ID（全网唯一，建议用 Loopback）|
| `mpls` | 全局使能 MPLS |
| `mpls ldp` | 全局使能 LDP |
| `mpls enable` | 接口使能 MPLS |
| `mpls ldp enable` | 接口使能 LDP |
| `display mpls lsp` | **看 LSP 标签交换路径** |
| `display mpls ldp session` | LDP 会话状态（Operational 才对）|
| `display mpls ldp peer` | LDP 邻居 |

## 2. MPLS L3VPN（VPNv4 + RD/RT）

```bash
# PE 上：建 VPN 实例
ip vpn-instance VPN1
 ipv4-family
  route-distinguisher 100:1
  vpn-target 100:1 export-extcommunity
  vpn-target 100:1 import-extcommunity
  quit
 quit

# 绑到接 CE 的接口
interface GigabitEthernet0/0/1
 ip binding vpn-instance VPN1
 ip address 10.1.1.1 24
 quit

# MP-BGP：PE 之间用 VPNv4 交换路由
bgp 100
 peer 2.2.2.2 as-number 100
 peer 2.2.2.2 connect-interface LoopBack0
 ipv4-family vpnv4
  peer 2.2.2.2 enable
  quit
 ipv4-family vpn-instance VPN1
  peer 10.1.1.2 as-number 65001     # 和 CE 建 BGP
  quit
 quit
```

| 名词 | 一句话 |
|---|---|
| PE / P / CE | 边缘设备（接客户）/ 骨干设备（只转标签）/ 客户设备 |
| RD | 64 位，区分“不同 VPN 里相同的地址前缀” |
| RT | 决定路由“导入/导出”给哪些 VPN 实例（export = 打标签，import = 收）|
| VPNv4 | MP-BGP 的地址族，带 RD 的 IPv4 路由 |
| 标签 | 外层 LDP 标签（PE 到 PE）+ 内层 VPN 标签（区分实例）|

| 查看命令 | 作用 |
|---|---|
| `display ip vpn-instance` | VPN 实例列表 |
| `display bgp vpnv4 all peer` | VPNv4 的 BGP 邻居 |
| `display bgp vpnv4 all routing-table` | VPNv4 路由表 |
| `display mpls lsp` | LSP |

---

# 三十、QoS 基础（MQC：分类 → 标记 → 限速 → 调度）

> 05 缺口里“HCIP 必考”的一块。核心就是**流量分类、标记、管制/整形、队列调度**四件事。VRP 上用 MQC 三件套：**流分类 → 流行为 → 流策略**，再绑到接口。

```bash
# ① 流分类：谁来匹配（ACL 3000 标出语音流量）
traffic classifier VOIP operator or
 if-match acl 3000
 quit

# ② 流行为：匹配到的流量做什么（重标记 DSCP EF）
traffic behavior VOIP
 remark dscp ef
 quit

# ③ 流策略：把分类和行为绑一起
traffic policy QOS-IN
 classifier VOIP behavior VOIP
 quit

# ④ 下发到接口入方向
interface GigabitEthernet0/0/1
 traffic-policy QOS-IN inbound
 quit
```

| 命令 | 作用 |
|---|---|
| `traffic classifier 名字 operator or/and` | 建流分类（多条 if-match 的“或/且”）|
| `if-match acl 3000` | 匹配 ACL（也可 `if-match vlan-id 10` 等）|
| `traffic behavior 名字` | 建流行为 |
| `remark dscp ef` | 重标记 DSCP（`remark 8021p 5` 等）|
| `car cir 1000` | （行为视图）流量监管（CIR 单位 kbit/s，超速丢弃/降级）|
| `traffic policy 名字` | 建流策略 |
| `classifier VOIP behavior VOIP` | 把分类和行为绑定 |
| `traffic-policy QOS-IN inbound/outbound` | 接口下应用（入/出方向）|
| `display traffic policy statistics interface GigabitEthernet0/0/1 inbound` | 看策略统计 |

**DSCP 常用值（记名字）**

| DSCP | 十进制 | 用途 |
|---|---|---|
| EF | 46 | 语音（Expedited Forwarding）|
| AF41 / AF31 / AF21 / AF11 | 34 / 26 / 18 / 10 | 视频 / 信令 / 数据等不同等级 |
| CS6 | 48 | 网络控制协议 |
| BE | 0 | 默认尽力而为 |

> 四个动作别混：**分类（看是谁）→ 标记（打 DSCP/802.1p）→ 监管/整形（限速：丢还是缓存）→ 队列调度（PQ/DRR/WFQ 谁先发）**。
> 命令细节（WFQ、WRED 等）不同型号差别大，后面按设备 `?` 补；先把 MQC 三件套用熟。

---

# 三十一、IPSec 与 GRE（VPN）

> 下篇第 36–44 节。两种最常见的站点到站点 VPN：
> **GRE** = 简单隧道（把一种报文套进另一种，不加密）；
> **IPSec** = 加密 + 认证（可以套 GRE，也可以直接保护私网流量）。

## GRE 隧道

```bash
interface Tunnel0/0/0
 tunnel-protocol gre
 ip address 10.10.10.1 24
 source 10.0.0.1                 # 本端公网口 IP（或出接口）
 destination 10.0.0.2            # 对端公网口 IP
 quit
ip route-static 192.168.2.0 24 10.10.10.2   # 私网路由指向隧道
```

| 命令 | 作用 |
|---|---|
| `interface Tunnel0/0/0` | 建隧道口 |
| `tunnel-protocol gre` | 封装协议 GRE |
| `source` / `destination` | 隧道两端公网地址 |
| `ip address 10.10.10.1 24` | 给隧道口配互联 IP |
| `display ip interface brief` | 看 Tunnel 口 UP 没 |

## IPSec（IKEv1 主模式骨架）

```bash
# ① 感兴趣流：哪些私网流量要加密
acl 3000
 rule 5 permit ip source 192.168.1.0 0.0.0.255 destination 192.168.2.0 0.0.0.255
 quit

# ② IKE 提议（阶段 1 的加密/认证算法）
ike proposal 10
 encryption-algorithm aes-cbc-256
 authentication-algorithm sha2-256
 dh group14
 authentication-method pre-share
 integrity-algorithm hmac-sha2-256
 quit

# ③ IKE 对等体
ike peer R2
 pre-shared-key cipher Huawei@123
 ike-proposal 10
 remote-address 202.1.1.2
 quit

# ④ IPSec 提议（阶段 2）
ipsec proposal 10
 esp encryption-algorithm aes-256
 esp authentication-algorithm sha2-256
 quit

# ⑤ IPSec 策略
ipsec policy MAP 10 isakmp
 security acl 3000
 ike-peer R2
 proposal 10
 quit

# ⑥ 应用到公网出接口
interface GigabitEthernet0/0/1
 ipsec policy MAP
 quit
```

| 命令 | 作用 |
|---|---|
| `display ike sa` | IKE 安全联盟（阶段 1 是否建好）|
| `display ipsec sa` | IPSec SA（阶段 2）|
| `display ipsec policy` | 策略 |

> ⚠️ 算法名字/可用参数**因 VRP 版本而异**（如 `aes-cbc-256` 和 `aes-256`、`sha2-256` 和 `sha1`），敲前 `?`。
> SSL VPN 主要在 USG 的 Web 界面配置；L2TP 等用 `l2tp enable` / `l2tp-group`，等学到那节再按设备来。

---

# 三十二、防火墙（USG6000V 系列）

> 下篇第 45–53 节。防火墙 = **安全区域 + 安全策略 + 会话表**。默认策略是**拒绝**（没有允许就是不通）。
> eNSP 里常见的是 USG6000V：默认账号 admin，首次登录按提示改密码。

## 1. 接口入区域

```bash
firewall zone trust
 add interface GigabitEthernet0/0/0
 quit
firewall zone untrust
 add interface GigabitEthernet0/0/1
 quit

# 接口配 IP，并且允许 ping 防火墙自己（默认很多管理服务被关）
interface GigabitEthernet0/0/1
 ip address 202.1.1.1 24
 service-manage ping permit
 quit
```

## 2. 安全策略（放行 trust → untrust）

```bash
security-policy
 rule name trust_to_untrust
  source-zone trust
  destination-zone untrust
  source-address 192.168.1.0 mask 255.255.255.0
  destination-address 0.0.0.0 mask 0.0.0.0
  action permit
  quit
 quit

display security-policy rule all      # 看策略
```

| 命令 | 作用 |
|---|---|
| `firewall zone trust` | 进安全区域视图 |
| `add interface GigabitEthernet0/0/0` | 接口加入区域 |
| `security-policy` | 进安全策略视图 |
| `rule name 名字` | 建规则 |
| `source-zone trust` / `destination-zone untrust` | 源/目的区域 |
| `source-address 192.168.1.0 mask 255.255.255.0` | 源地址 |
| `destination-address 0.0.0.0 mask 0.0.0.0` | 目的地址（全 0 表示任意）|
| `action permit` / `deny` | 放行 / 拒绝 |
| `service icmp` / `service http` 等 | （可选）只放行某协议 |
| `display security-policy rule all` | 查看所有安全策略 |

## 3. NAT（USG 用 nat-policy）

```bash
nat-policy
 rule name snat_easyip
  source-zone trust
  destination-zone untrust
  source-address 192.168.1.0 mask 255.255.255.0
  action source-nat easy-ip
  quit
 quit

# 服务器映射（公网访问私网；端口按需改）
nat server web protocol tcp global 202.1.1.10 80 inside 192.168.1.10 80

display firewall session table          # 会话表
display nat-policy rule all             # NAT 规则
```

## 4. 双机热备（HRP）

```bash
# 主/备两台同样配；心跳口互指对端地址
interface GigabitEthernet0/0/2
 ip address 10.0.0.1 24
 quit
hrp interface GigabitEthernet0/0/2 remote 10.0.0.2
hrp enable
hrp mirror session enable     # 同步会话表，切换不断连接
display hrp state             # 看主备状态
```

> 防火墙排障口诀：**区域加对没 → 策略放行没 → 路由回程有没 → NAT 配没 → 会话表有没有**。
> `display firewall session table` 有会话 = 流量已经过了策略；没会话先查策略/区域。

---

# 三十三、运维管理（SNMP / NTP / 日志 / LLDP）

> HCIP「网络管理」小节。都是“让设备能被看见、能被管理”的命令。

| 命令 | 作用 |
|---|---|
| `snmp-agent` | 开启 SNMP 代理 |
| `snmp-agent sys-info version v2c` | SNMP 版本（v2c 最常用，v3 更安全）|
| `snmp-agent community read cipher Public@123` | 读团体名（网管用这个读设备）|
| `snmp-agent sys-info contact xxx` | 设备联系人（网管能看到）|
| `snmp-agent sys-info location xxx` | 设备位置 |
| `snmp-agent trap enable` | 开启告警主动上报 |
| `snmp-agent target-host trap address udp-domain 192.168.1.100 params securityname public v2c` | 告警发给网管服务器 |
| `display snmp-agent sys-info` | 查看 SNMP 信息 |
| `ntp-service unicast-server 192.168.1.100` | NTP 服务器（本设备去同步时间）|
| `display ntp-service status` | 时钟同步状态 |
| `info-center enable` | 开启信息中心（日志）|
| `info-center loghost 192.168.1.100` | 日志发到 Syslog 服务器 |
| `display logbuffer` | 看本机日志 |
| `lldp enable` | 开启 LLDP（链路层发现，看邻居）|
| `display lldp neighbor brief` | **看 LLDP 邻居**（画拓扑神器）|

> NETCONF（SSH 之上的自动化配置接口）属于自动化的入口，等学 Python 网络自动化时再碰；现在先记住 **SNMP 管监控、NTP 管时间、Syslog 管日志、LLDP 管邻居**。

---

# 三十四、AAA 进阶（SSH / RADIUS / HWTACACS）

> 第十三章是本地 AAA 入门。到了 HCIP 要会 **SSH 远程登录** 和 **RADIUS 集中认证**。

## 1. SSH 远程登录（替代 Telnet，密文传输）

```bash
stelnet server enable              # 开启 SSH 服务
rsa local-key-pair create          # 生成密钥（按提示输入 y，长度默认 2048）
ssh user admin authentication-type password
ssh user admin service-type stelnet

aaa
 local-user admin password irreversible-cipher Huawei@123
 local-user admin privilege level 15
 local-user admin service-type ssh
 quit

user-interface vty 0 4
 authentication-mode aaa
 protocol inbound ssh              # 只允许 SSH 进
 quit
```

| 命令 | 作用 |
|---|---|
| `stelnet server enable` | 开 SSH 服务器（Stelnet）|
| `rsa local-key-pair create` | 生成本机 RSA 密钥 |
| `ssh user admin authentication-type password` | 建 SSH 用户 |
| `ssh user admin service-type stelnet` | 允许该用户走 Stelnet |
| `user-interface vty 0 4` → `protocol inbound ssh` | VTY 只放行 SSH |
| `display ssh server status` / `display ssh user-information` | 查看 SSH 状态 / 用户 |

## 2. RADIUS 集中认证（账号放服务器，不在每台设备上建）

```bash
radius-server template RAD1
 radius-server shared-key cipher Huawei@123
 radius-server authentication 192.168.1.100 1812
 radius-server accounting 192.168.1.100 1813
 quit

aaa
 authentication-scheme AU1
  authentication-mode radius
  quit
 domain domain1
  authentication-scheme AU1
  radius-server RAD1
  quit
```

| 命令 | 作用 |
|---|---|
| `radius-server template RAD1` | 建 RADIUS 服务器模板 |
| `radius-server shared-key cipher 密钥` | 和设备/服务器共享密钥 |
| `radius-server authentication IP 1812` | 认证服务器地址/端口 |
| `radius-server accounting IP 1813` | 计费服务器地址/端口 |
| `authentication-scheme AU1` → `authentication-mode radius` | 认证方案：走 RADIUS |
| `domain domain1` → `authentication-scheme AU1` → `radius-server RAD1` | 认证域绑定方案 + 服务器模板 |
| `hwtacacs-server template TAC1` | 建 HWTACACS 模板（命令与 RADIUS 类似；授权/审计更细）|

> 记忆：**RADIUS = 认证 + 计费（UDP 1812/1813）；HWTACACS = 认证 + 授权 + 审计（TCP 49，更细）**。

---

# 三十五、用这份表的建议

```
① 不要背，用的时候查
② 按 Tab 补全，比记全拼快
③ 每个实验做完，把用到的命令抄一遍到笔记（写一遍顶看十遍）
④ 遇到不认识的命令，按 ? 看帮助
```

**最后一句**：
> **命令是"手"，原理是"脑"。**
> 只会命令不会原理 = 照抄；懂原理再查命令 = 工程师。
