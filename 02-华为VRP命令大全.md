# 华为 VRP 常用命令大全

> 💡 **使用说明**
>
> - 按“使用场景”分类，每条都注明**什么时候用**；命令基于 VRP V5/V8（eNSP 里的 AR2220 / S5700 / AC6005 / USG6000V 通用）。
> - **范围**：第 1～22 章是 HCIA 基础、V2.0 补充与 PPPoE 接入；第 23～35 章是 HCIP 主线与扩展；第 36 章是使用建议。
> - **视图说明**：“系统”= 系统视图，“接口”= 接口视图，“WLAN”= wlan 视图，“BGP 单播”= ipv4-family unicast 视图；“任意”= 多个视图可用，“用户”= 用户视图。
> - ⚠️ **简写**：`system-view` = `sys`，`interface GigabitEthernet0/0/1` = `int g0/0/1`。
> - 💡 不确定的命令按 `Tab` 补全，按 `?` 看帮助；不同 VRP 版本有差异，以设备的 `?` 为准。

---

## 1. 视图与基础操作

> 💡 **一句话用途**：快速认识华为 VRP 的命令视图，以及最基础的操作命令。

### 1.1 常用命令

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `system-view` | 用户 | 用户视图 `<R1>` → 系统视图 `[R1]` |
| `quit` | 当前视图 | 返回上一级 |
| `return` 或 `Ctrl+Z` | 任意 | 直接回用户视图 |
| `display current-configuration` | 任意 | 看当前运行配置（**最常用**） |
| `display saved-configuration` | 任意 | 看已保存的配置 |
| `save` | 用户 | **保存配置**（不保存，重启就丢） |
| `reset saved-configuration` | 用户 | 清空已保存配置（重启后生效） |
| `display version` | 任意 | 版本信息 |
| `display clock` | 任意 | 当前时间 |
| `display this` | 任意 | 看当前视图下的配置 |

---

## 2. 设备管理

> 💡 **一句话用途**：给设备起名、设时间，并查看软硬件状态。

### 2.1 常用命令

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `sysname R1` | 系统 | 改设备名 |
| `clock timezone CST add 8:00` | 系统 | 设时区 |
| `clock datetime 12:00:00 2026-11-24` | 系统 | 设时间 |
| `display device` | 任意 | 看设备硬件信息 |
| `display cpu-usage` | 任意 | 看 CPU 占用 |
| `display memory-usage` | 任意 | 看内存占用 |
| `display temperature all` | 任意 | 看温度 |
| `display power` | 任意 | 看电源状态 |
| `display fan` | 任意 | 看风扇状态 |
| `display logbuffer` | 任意 | 看日志缓冲区 |
| `display trapbuffer` | 任意 | 看告警缓冲区 |
| `info-center enable` | 系统 | 开启信息中心 |

---

## 3. 接口配置

> 💡 **一句话用途**：给物理接口配地址、调参数，并确认接口状态。

### 3.1 接口基础配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `interface GigabitEthernet 0/0/1` | 系统 | 进接口（简写 `int g0/0/1`） |
| `ip address 192.168.1.1 24` | 接口 | 配 IP（24 = 255.255.255.0） |
| `ip address 1.1.1.1 24 sub` | 接口 | 配从 IP |
| `shutdown` / `undo shutdown` | 接口 | 关闭 / 开启接口 |
| `description To-Core-Switch` | 接口 | 加描述（**强烈建议**） |
| `duplex full` / `auto` | 接口 | 双工模式 |
| `speed 1000` / `auto` | 接口 | 速率 |
| `mtu 1500` | 接口 | MTU |

### 3.2 查看接口

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display interface GigabitEthernet 0/0/1` | 任意 | 看某接口详情（错误包、CRC） |
| `display interface brief` | 任意 | **所有接口一览**（最常用） |
| `display ip interface brief` | 任意 | 看接口 IP + 协议状态 |
| `reset counters interface` | 用户 | **清接口计数**（看丢包前先清） |
| `display interface description` | 任意 | 看所有接口描述 |

---

## 4. 路由表

> 💡 **一句话用途**：看懂路由表，知道不同路由来源的优先级。

### 4.1 查看路由表

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display ip routing-table` | 任意 | **看完整路由表** |
| `display ip routing-table protocol static` | 任意 | 只看静态路由 |
| `display ip routing-table protocol ospf` | 任意 | 只看 OSPF 路由 |
| `display ip routing-table 192.168.1.0` | 任意 | 查某网段的路由 |
| `display ip routing-table verbose` | 任意 | 详细模式 |

### 4.2 华为默认优先级（越小越优先）

| 路由来源 | 默认优先级 |
| --- | --- |
| 直连 | **0** |
| OSPF 内部 | **10** |
| IS-IS | 15 |
| **静态路由** | **60** |
| RIP | 100 |
| OSPF 外部（ASE） | 150 |
| BGP | 255 |

---

## 5. 静态路由

> 💡 **一句话用途**：用静态路由打通网段，并掌握默认路由、备份与黑洞路由。

### 5.1 静态路由配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `ip route-static 192.168.2.0 24 10.0.0.2` | 系统 | 目的网段 + 掩码 + 下一跳 |
| `ip route-static 192.168.2.0 24 GigabitEthernet0/0/1` | 系统 | 指定出接口 |
| `ip route-static 0.0.0.0 0 10.0.0.2` | 系统 | **默认路由** |
| `ip route-static 192.168.2.0 24 10.0.0.2 preference 100` | 系统 | **浮动静态路由**（主备切换） |
| `ip route-static 192.168.2.0 24 NULL0` | 系统 | 黑洞路由（丢弃） |

---

## 6. OSPF

> 💡 **一句话用途**：用 OSPF 动态学习路由，并查看邻居、链路状态与路由。

### 6.1 基础配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `ospf 1 router-id 1.1.1.1` | 系统 | 启动 OSPF 进程 + 指定 RID |
| `area 0` | OSPF 进程 | 进入区域 0（骨干区域） |
| `network 192.168.1.0 0.0.0.255` | OSPF 区域 | 宣告网段（**反掩码**） |
| `quit` | 当前视图 | 退出区域/进程 |

### 6.2 接口级调优

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `ospf cost 10` | 接口 | 改接口开销 |
| `ospf dr-priority 100` | 接口 | 改 DR 优先级（0 = 不参与选举） |
| `ospf timer hello 10` | 接口 | 改 Hello 时间 |
| `ospf timer dead 40` | 接口 | 改 Dead 时间（默认 Hello 的 4 倍） |
| `ospf network-type broadcast` | 接口 | 改网络类型 |
| `ospf authentication-mode md5 1 cipher xxx` | 接口 | 接口认证 |

### 6.3 查看 OSPF

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display ospf peer` | 任意 | **看邻居详情** |
| `display ospf peer brief` | 任意 | 邻居简表（最常用） |
| `display ospf lsdb` | 任意 | 看链路状态数据库 |
| `display ospf routing` | 任意 | 看 OSPF 算出来的路由 |
| `display ospf interface` | 任意 | 看接口 OSPF 参数 |
| `display ospf error` | 任意 | 看 OSPF 错误统计 |
| `reset ospf process` | 用户 | 重启 OSPF 进程（慎用） |

---

## 7. VLAN 与交换

> 💡 **一句话用途**：用 VLAN 隔离广播域，并配置 Access、Trunk、Hybrid 与 VLANIF 通信。

### 7.1 VLAN 配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `vlan 10` | 系统 | 创建 VLAN 10 并进入 |
| `vlan batch 10 20 30` | 系统 | 批量创建 |
| `vlan batch 10 to 20` | 系统 | 批量创建范围 |
| `undo vlan 10` | 系统 | 删除 VLAN |

### 7.2 端口类型

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `port link-type access` | 接口 | 设为接入口 |
| `port default vlan 10` | 接口 | 接入口划入 VLAN 10 |
| `port link-type trunk` | 接口 | 设为干道口 |
| `port trunk allow-pass vlan 10 20` | 接口 | 允许指定 VLAN 通过 |
| `port trunk allow-pass vlan all` | 接口 | 允许所有 VLAN |
| `port trunk pvid vlan 10` | 接口 | 修改 PVID |
| `port link-type hybrid` | 接口 | 混合口（华为特色） |
| `port hybrid pvid vlan 10` | 接口 | Hybrid 口 PVID |
| `port hybrid untagged vlan 10` | 接口 | Hybrid 口以 untagged 方式放行 |
| `port hybrid tagged vlan 10` | 接口 | Hybrid 口以 tagged 方式放行 |

### 7.3 VLAN 间通信（三层）

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `interface Vlanif10` | 系统 | 进 VLAN 虚接口 |
| `ip address 192.168.10.254 24` | 接口 | 配网关 |

### 7.4 查看

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display vlan` | 任意 | **看所有 VLAN 和端口归属** |
| `display vlan 10` | 任意 | 看 VLAN 10 详情 |
| `display port vlan` | 任意 | 看端口 VLAN 信息 |
| `display mac-address` | 任意 | **看 MAC 地址表** |
| `display mac-address aging-time` | 任意 | MAC 老化时间 |

---

## 8. STP / 生成树

> 💡 **一句话用途**：用生成树消除二层环路，并检查端口角色与状态。

### 8.1 STP 基础配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `stp enable` / `undo stp enable` | 系统 | 开启/关闭（默认开） |
| `stp mode stp` / `rstp` / `mstp` | 系统 | 切换模式 |
| `stp priority 4096` | 系统 | 改桥优先级（步长 4096） |
| `stp root primary` | 系统 | 设为根桥（优先级自动 0） |
| `stp root secondary` | 系统 | 设为备份根桥 |
| `stp cost 20000` | 接口 | 接口开销 |
| `stp edged-port enable` | 接口 | 设为边缘端口 |
| `stp bpdu-protection` | 系统 | **BPDU 保护**（边缘口收到 BPDU 就 shutdown） |
| `stp root-protection` | 接口 | **根保护**（防根桥被抢） |
| `stp loop-protection` | 接口 | **环路保护** |
| `stp tc-protection` | 系统 | TC 保护 |

### 8.2 查看 STP

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display stp` | 任意 | 完整 STP 信息 |
| `display stp brief` | 任意 | **端口角色一览**（最常用） |
| `display stp interface GigabitEthernet0/0/1` | 任意 | 某端口 STP 详情 |
| `display stp root` | 任意 | 看根桥信息 |

---

## 9. 链路聚合

> 💡 **一句话用途**：用链路聚合把多条物理链路捆成一条逻辑链路。

### 9.1 链路聚合配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `interface Eth-Trunk 1` | 系统 | 创建聚合组 |
| `mode lacp-static` | 接口 | LACP 模式（推荐） |
| `mode manual load-balance` | 接口 | 手工模式 |
| `trunkport GigabitEthernet 0/0/1` | 接口 | 把物理口加入 |
| `trunkport GigabitEthernet 0/0/1 to 0/0/3` | 接口 | 批量加入 |
| `max active-linknumber 2` | 接口 | 最大活动链路数 |
| `load-balance src-dst-ip` | 接口 | 负载分担方式 |

### 9.2 查看

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display eth-trunk 1` | 任意 | **聚合组状态** |
| `display interface Eth-Trunk 1` | 任意 | 聚合口统计 |
| `display lacp peer` | 任意 | LACP 邻居 |

---

## 10. ACL

> 💡 **一句话用途**：用 ACL 匹配流量，并把它应用到接口。

### 10.1 基本 ACL（2000–2999，只匹配源 IP）

**配置示例：基本 ACL 2000**

```text
acl 2000
 rule 5 permit source 192.168.1.0 0.0.0.255
 rule 10 deny source any
quit
```

### 10.2 高级 ACL（3000–3999，源+目的+端口）

**配置示例：高级 ACL 3000**

```text
acl 3000
 rule 5 permit tcp source 192.168.1.0 0.0.0.255 destination 192.168.2.10 0 destination-port eq 80
quit
```

### 10.3 应用 ACL

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `traffic-filter inbound acl 3000` | 接口 | 接口入方向过滤 |
| `traffic-filter outbound acl 3000` | 接口 | 接口出方向过滤 |
| `nat outbound 2000` | 接口 | 用于 NAT |

### 10.4 查看

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display acl 3000` | 任意 | 看某 ACL |
| `display acl all` | 任意 | 看所有 ACL |

> 💡 **通配符（反掩码）**：`0.0.0.255` = 前 24 位固定，后 8 位任意
> `0` = 完全匹配，`255.255.255.255` = 任意

---

## 11. NAT

> 💡 **一句话用途**：用 NAT 让私网访问公网，或把内网服务发布到公网。

### 11.1 NAT 配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `nat outbound 2000` | 接口 | **Easy IP**（配合基本 ACL） |
| `nat outbound 2000 address-group 1` | 接口 | NAT 地址池 |
| `nat server protocol tcp global current-interface 80 inside 192.168.1.10 80` | 接口 | **端口映射** |
| `nat static global 200.1.1.1 inside 192.168.1.10` | 接口 | 静态一对一 |

### 11.2 查看

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display nat session all` | 任意 | **看 NAT 会话表** |
| `display nat outbound` | 任意 | 看出方向 NAT 配置 |
| `display nat server` | 任意 | 看端口映射 |
| `reset nat session` | 用户 | 清 NAT 会话 |

---

## 12. DHCP

> 💡 **一句话用途**：用 DHCP 给终端自动分配地址、网关和 DNS。

### 12.1 全局地址池

**配置示例：全局地址池**

```text
# 先开服务（必须！）
dhcp enable
ip pool p1
 network 192.168.1.0 mask 255.255.255.0
 gateway-list 192.168.1.254
 dns-list 223.5.5.5
 lease day 1
 quit
interface Vlanif10
 # 接口下指定用全局池
 dhcp select global
```

### 12.2 DHCP 中继

> ⚠️ **中继实验必踩的坑：DHCP 服务器上必须加一条回程静态路由**
> 原因：服务器会把 Offer 单播发给 `giaddr`（= 中继的客户端侧接口地址），
> 但它路由表里没有"客户端网段" → 包被丢弃 → 中继收不到 Offer。
> **实测现象**：服务器统计里 `Dhcp Offer` 在涨，但中继的 `received from servers = 0`。

**配置示例：中继设备 R1**

```text
dhcp enable
interface GigabitEthernet0/0/0
 ip address 192.168.10.254 24
 dhcp select relay
 dhcp relay server-ip 192.168.1.100
```

**配置示例：DHCP 服务器 R2**

```text
dhcp enable
ip pool p1
 # 客户端网段
 network 192.168.10.0 mask 255.255.255.0
 # 客户端网关
 gateway-list 192.168.10.254
 quit
interface GigabitEthernet0/0/0
 ip address 192.168.1.100 24
 dhcp select global
 quit

# ⭐ 关键：加回程路由，否则中继收不到 Offer
ip route-static 192.168.10.0 255.255.255.0 192.168.1.1
```

**验证命令**

```text
# 中继侧：received from servers 要 > 0
display dhcp relay statistics
# 服务器侧：要看到 Dhcp Request / Ack
display dhcp server statistics
# 看分配情况
display ip pool
```

**PC 验证命令**

```cmd
ipconfig /release
ipconfig /renew
# DHCP 服务器 = 服务器的 IP 就成功了
ipconfig /all
```

### 12.3 查看

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display ip pool` | 任意 | **看地址池使用情况** |
| `display ip pool name p1` | 任意 | 看指定池 |
| `display dhcp server statistics` | 任意 | 统计 |

---

## 13. PPPoE 接入（宽带拨号）

> 💡 **一句话用途**：让路由器向运营商（或模拟运营商的 AR）拨号取得地址，再通过 NAT 把内网带上网。

> 💡 **适用场景**：家庭宽带拨号、企业分支宽带接入，以及 eNSP 中“AR 当 PPPoE 服务端 + AR 当拨号客户端”的练习。命令基于 AR 系列常见 VRP，不同版本参数略有差异，配置前用 `?` 确认。

### 13.1 先记流程

把 PPPoE 想成“在以太网上给运营商打电话”：先找到对方，再接通、核验身份、领地址，最后挂断。

| 阶段 | 谁主动 | 关键报文 | 干什么 |
| --- | --- | --- | --- |
| 发现（Discovery） | 客户端 | PADI → PADO → PADR → PADS | 找到接入集中器 AC（Access Concentrator，别和无线控制器混淆），协商 Session ID；PPPoE 跑在以太网上，所以先用广播找 |
| 会话（Session） | 双方 | LCP、PAP/CHAP、NCP（IPCP） | 建立 PPP 会话，认证身份，协商 IP 等参数 |
| 终止（Terminate） | 任一方 | PADT | 断开 PPPoE 会话 |

- **发现阶段**：客户端发 PADI（广播），服务端回 PADO，客户端发 PADR，服务端回 PADS 确认并给出 Session ID。
- **会话阶段**：先 LCP 建链路，再 PAP 或 CHAP 认证，最后由 IPCP 协商地址。
- **终止阶段**：任一方发 PADT 结束会话。

> 🧠 **记忆**：PADI → PADO → PADR → PADS 是“发现四步”，Session ID 在 PADS 里定下来；认证的是 PPP 的用户名密码，不是 Wi-Fi 密码。

### 13.2 服务端配置（AR 模拟运营商）

拓扑假设：客户端路由器的 `GigabitEthernet0/0/0` 接服务端的 `GigabitEthernet0/0/0`；服务端通过虚拟模板 `Virtual-Template1` 给客户端分配 `120.0.12.0/24` 的地址。

**配置示例：PPPoE 服务端**

```text
system-view
sysname PPPoE-Server
ip pool pppoe
 network 120.0.12.0 mask 255.255.255.0
 gateway-list 120.0.12.1
 dns-list 8.8.8.8
 quit
aaa
 local-user user1 password cipher pwd@123
 local-user user1 service-type ppp
 quit
interface Virtual-Template1
 ppp authentication-mode chap
 remote address pool pppoe
 ip address 120.0.12.1 255.255.255.0
 quit
interface GigabitEthernet0/0/0
 pppoe-server bind Virtual-Template 1
 quit
return
save
```

> ⚠️ 演示账号和密码只用于实验，真实环境请换成强密码。服务端用 `ppp authentication-mode pap` 时，客户端也要改用下面的 PAP 配置；两端的认证方式必须一致。

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `ip pool pppoe` | 系统 | 创建名为 `pppoe` 的全局地址池 |
| `network 120.0.12.0 mask 255.255.255.0` | 地址池 | 指定可分配给客户端的地址网段 |
| `gateway-list 120.0.12.1` | 地址池 | 指定分配给客户端的网关 |
| `dns-list 8.8.8.8` | 地址池 | 指定分配给客户端的 DNS |
| `local-user user1 password cipher pwd@123` | AAA | 创建拨号用的本地账号 |
| `local-user user1 service-type ppp` | AAA | 允许该账号用于 PPP 拨号 |
| `interface Virtual-Template1` | 系统 | 创建并进入虚拟模板接口 |
| `ppp authentication-mode chap` | 虚拟模板 | 要求客户端通过 CHAP 认证（改 `pap` 则用 PAP） |
| `remote address pool pppoe` | 虚拟模板 | 从指定地址池给拨入的客户端分配 IP |
| `ip address 120.0.12.1 255.255.255.0` | 虚拟模板 | 配虚拟模板的网关地址，与地址池同网段 |
| `pppoe-server bind Virtual-Template 1` | 接口 | 在面向客户端的物理口开启 PPPoE 服务端并绑定虚拟模板 |

### 13.3 客户端配置（路由器拨号 + NAT）

拓扑假设：客户端路由器的 `GigabitEthernet0/0/0` 接服务端，`GigabitEthernet0/0/1` 接内网 `192.168.10.0/24`（网关 `192.168.10.1`）。路由器用 `Dialer1` 拨号，内网流量经 NAT 从 `Dialer1` 出去。

**配置示例：PPPoE 客户端**

```text
system-view
sysname PPPoE-Client
acl number 2000
 rule 5 permit source 192.168.10.0 0.0.0.255
 quit
interface GigabitEthernet0/0/1
 ip address 192.168.10.1 24
 quit
interface Dialer1
 link-protocol ppp
 ppp chap user user1
 ppp chap password cipher pwd@123
 ip address ppp-negotiate
 dialer bundle 1
 dialer-group 1
 nat outbound 2000
 quit
dialer-rule
 dialer-rule 1 ip permit
 quit
interface GigabitEthernet0/0/0
 pppoe-client dial-bundle-number 1
 quit
ip route-static 0.0.0.0 0.0.0.0 Dialer1
return
save
```

> 💡 **PAP 怎么写**：如果服务端是 `ppp authentication-mode pap`，把客户端的 `ppp chap user ...` 和 `ppp chap password ...` 两行换成 `ppp pap local-user user1 password cipher pwd@123`，并删除 CHAP 的那两行。

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `acl number 2000` | 系统 | 创建基本 ACL 2000，用来匹配要上网的内网流量 |
| `rule 5 permit source 192.168.10.0 0.0.0.255` | ACL | 允许 `192.168.10.0/24`（NAT 只转换匹配的流量） |
| `interface Dialer1` | 系统 | 创建并进入拨号接口 |
| `link-protocol ppp` | Dialer | 指链路层封装为 PPP |
| `ppp chap user user1` | Dialer | CHAP 认证的用户名 |
| `ppp chap password cipher pwd@123` | Dialer | CHAP 认证的密码，要与服务端账号一致 |
| `ppp pap local-user user1 password cipher pwd@123` | Dialer | 服务端用 PAP 时的写法，替代两条 CHAP 命令 |
| `ip address ppp-negotiate` | Dialer | 地址由 PPP 协商获得，不在 Dialer 上写死 |
| `dialer bundle 1` | Dialer | 把 Dialer1 加入拨号捆绑组 1 |
| `dialer-group 1` | Dialer | 指定触发拨号的拨号规则组 |
| `nat outbound 2000` | Dialer | 让匹配 ACL 2000 的内网流量从 Dialer 出去时做 Easy IP |
| `dialer-rule` | 系统 | 进入拨号规则视图 |
| `dialer-rule 1 ip permit` | 拨号规则 | 允许 IP 报文触发拨号组 1 |
| `pppoe-client dial-bundle-number 1` | 接口 | 在物理口开启 PPPoE 客户端，并绑定拨号捆绑组 1 |
| `ip route-static 0.0.0.0 0.0.0.0 Dialer1` | 系统 | 配默认路由，内网访问外网时从 Dialer1 发出 |

### 13.4 查看、重置与排障

先确认“拨号有没有成功、地址有没有拿到、内网有没有被 NAT”，再去看具体协议细节。

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display pppoe-client session summary` | 任意 | 看客户端 PPPoE 会话是否建立成功 |
| `display pppoe-client session packet` | 任意 | 看客户端会话的报文统计，判断有没有收到回应 |
| `display pppoe-server session all` | 任意 | 看服务端上的拨入会话 |
| `display pppoe-server session packet` | 任意 | 看服务端会话的报文统计 |
| `display ip interface brief` | 任意 | 看 Dialer1 有没有协商到 IP、协议状态是否 up |
| `display ip routing-table` | 任意 | 确认路由表里有默认路由 `0.0.0.0/0` |
| `display ip pool name pppoe` | 任意 | 看地址池使用情况 |
| `display acl 2000` | 任意 | 检查 NAT 要匹配的内网网段写对没有 |
| `display nat session all` | 任意 | 看内网流量有没有被 NAT 转换 |
| `reset pppoe-client dial-bundle-number 1` | 用户 | 重置客户端拨号会话并重新拨号 |
| `reset pppoe-client all` | 用户 | 重置所有 PPPoE 客户端会话 |
| `reset pppoe-server all` | 用户 | 重置服务端所有 PPPoE 会话 |

> 💡 **排障顺序**：先看物理链路与接口绑定 → 再看发现阶段有没有回应 → 然后看认证和 IPCP 地址 → 最后查默认路由、NAT 与回程路由。

| 现象 | 先查什么 | 怎么处理 |
| --- | --- | --- |
| 客户端一直拨不上、没有会话 | 物理口是否 UP；客户端 `pppoe-client` 是否配在接服务端的物理口；服务端是否在对应物理口 `pppoe-server bind`；中间二层 VLAN 是否放通 | 先用 `display pppoe-client session packet` 看有没有发包/收包；修正接口绑定和二层放通 |
| 有报文交互但认证失败 | 服务端 AAA 的账号、密码、`service-type ppp`；两端 PAP/CHAP 是否一致；CHAP 用户名是否写对 | 对照服务端账号修改客户端认证命令；不确定时先用 PAP 验证，再换回 CHAP |
| 认证通过但拿不到 IP | 地址池是否配置、是否耗尽；虚拟模板是否写了 `remote address pool`；虚拟模板地址与地址池是否同网段 | `display ip pool name pppoe` 看池；检查服务端地址池、`remote address pool` 与虚拟模板 IP |
| 能拨上但内网终端上不了网 | 内网终端的网关；ACL 网段；Dialer1 是否配 `nat outbound`；默认路由是否指向 Dialer1；内网有没有回程路由 | 在客户端查 `display ip routing-table`、`display acl 2000`、`display nat session all`，依次补齐 |
| 小包通、大包丢 | PPPoE 额外封装会占用一些 MTU，大包可能被丢 | 在 Dialer1 上按设备调小 MTU（例如 `mtu 1492`），并用 `ping -s` 验证 |

> ⚠️ eNSP 里 AR 的 PPPoE 功能随 VRP 版本有差异；敲命令报错时，先用 `display version` 看版本，再用 `?` 查本机支持的语法，不要硬套不同版本的参数。

---

## 14. AAA 与用户管理

> 💡 **一句话用途**：用 AAA 本地用户管理登录，并配置 Console 与 Telnet。

### 14.1 AAA 本地用户

**配置示例：本地用户**

```text
aaa
 local-user admin password cipher Huawei@123
 local-user admin privilege level 15
 local-user admin service-type telnet ssh
quit
```

### 14.2 配 Console/Telnet 登录

**配置示例：Console 与 Telnet 登录**

```text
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

### 14.3 查看

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display local-user` | 任意 | 看本地用户 |
| `display aaa` | 任意 | AAA 配置 |
| `display users` | 任意 | 在线用户 |

---

## 15. VRRP（网关冗余）

> 💡 **一句话用途**：用 VRRP 让多台三层设备共用一个虚拟网关，实现网关备份。

### 15.1 VRRP 配置

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `vrrp vrid 1 virtual-ip 192.168.10.254` | 接口 | 配虚拟 IP |
| `vrrp vrid 1 priority 120` | 接口 | 改优先级（默认 100） |
| `vrrp vrid 1 preempt-mode timer delay 20` | 接口 | 抢占延迟 |
| `vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 30` | 接口 | 跟踪接口，故障时降优先级 |

### 15.2 查看

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display vrrp` | 任意 | 详细状态 |
| `display vrrp brief` | 任意 | 简表 |

---

## 16. 端口安全

> 💡 **一句话用途**：用端口安全限制接入 MAC，用 DHCP Snooping 防私接 DHCP 服务器。

### 16.1 端口安全

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `port-security enable` | 接口 | 开启 |
| `port-security max-mac-num 2` | 接口 | 限制 MAC 数量 |
| `port-security mac-address sticky` | 接口 | MAC 粘滞（自动学习并绑定） |
| `port-security protect-action shutdown` | 接口 | 违规时关闭端口 |

### 16.2 DHCP Snooping

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `dhcp snooping enable` | 系统 | 全局开启 |
| `vlan 10` → `dhcp snooping enable` | 系统 → VLAN | VLAN 视图下开启（该 VLAN 才生效） |
| `dhcp snooping trusted` | 接口 | 设为信任端口（连 DHCP 服务器的口） |
| `display dhcp snooping` | 任意 | 查看 |

> ⚠️ 信任端口的写法随版本：有的在接口视图敲 `dhcp snooping trusted`，有的在 VLAN 视图敲 `dhcp snooping trusted interface GigabitEthernet0/0/4`，以设备 `?` 为准。

---

## 17. 监控与排障（最实用）

> 💡 **一句话用途**：用 ping、tracert、ARP/MAC 表、日志与调试命令定位网络故障。

### 17.1 常用监控命令

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `ping -c 4 8.8.8.8` | 任意 | 测试连通性（发 4 个包） |
| `ping -a 192.168.1.1 8.8.8.8` | 任意 | 指定源 IP ping |
| `ping -s 1500 8.8.8.8` | 任意 | 指定包大小（测 MTU） |
| `tracert 8.8.8.8` | 任意 | 路径追踪 |
| `display arp` | 任意 | **ARP 表** |
| `display mac-address` | 任意 | **MAC 表** |
| `display ip routing-table` | 任意 | 路由表 |
| `display logbuffer` | 任意 | 日志 |
| `terminal monitor` | 用户 | 在终端显示日志 |
| `terminal debugging` | 用户 | 在终端显示调试信息 |
| `debugging ip packet` | 用户 | 开调试（**慎用，会刷屏**） |
| `undo debugging all` | 用户 | **关所有调试** |
| `display diagnostic-information` | 任意 | 一键收集诊断信息 |

### 17.2 排障口诀

**排障顺序**

```text
ping 不通 → 按这个顺序查：
① 接口物理状态：display interface brief（UP 还是 DOWN？）
② IP 配置：display ip interface brief（IP 对不对？）
③ ARP：display arp（有没有学到对方 MAC？）
④ 路由：display ip routing-table（有没有去程？回程有没有？）
⑤ ACL：display acl all（是不是被拦了？）
⑥ NAT：display nat session all（NAT 生效了吗？）
```

---

## 18. 文件系统

> 💡 **一句话用途**：在设备上管理配置文件、目录与文件。

### 18.1 文件与目录操作

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `dir` | 用户 | 看当前目录文件 |
| `pwd` | 用户 | 当前路径 |
| `cd flash:/` | 用户 | 切目录 |
| `mkdir test` | 用户 | 建目录 |
| `delete test.txt` | 用户 | 删除文件 |
| `delete /unreserved test.txt` | 用户 | **彻底删除**（不进回收站） |
| `rename a.txt b.txt` | 用户 | 改名 |
| `copy a.txt b.txt` | 用户 | 复制 |
| `display startup` | 任意 | 看下次启动用哪个配置 |

---

## 19. 快捷键（提效必备）

> 💡 **一句话用途**：记住 VRP 常用快捷键，提高敲命令的效率。

### 19.1 常用快捷键

| 键 | 作用 |
| --- | --- |
| `Tab` | **命令补全**（最常用） |
| `?` | 帮助（列命令/参数） |
| `Ctrl+Z` | 返回用户视图 |
| `Ctrl+A` | 光标移到行首 |
| `Ctrl+E` | 光标移到行尾 |
| `Ctrl+C` | 中断当前操作 |
| `Ctrl+U` | 删除整行 |
| `↑` / `↓` | 历史命令 |

---

## 20. 默认值速记

> 💡 **一句话用途**：记住关键默认值，排障时快速发现“没改过”的参数。

### 20.1 默认值速记

| 项目 | 默认值 |
| --- | --- |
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

## 21. 一个“最小可用”的配置模板

> 💡 **一句话用途**：套用路由器与三层交换机的最小可用配置模板。

### 21.1 路由器最小配置

**配置示例：路由器最小配置**

```text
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

### 21.2 三层交换机 VLAN 配置

**配置示例：三层交换机最小配置**

```text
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

## 22. 常见报错对照

> 💡 **一句话用途**：对照常见报错、原因与解决办法。

### 22.1 常见报错对照

| 报错 | 原因 | 解决 |
| --- | --- | --- |
| `Error: Unrecognized command found at '^' position.` | 命令拼错或视图不对 | 检查拼写、`Tab` 补全、确认在正确视图 |
| `Error: Wrong parameter found at '^' position.` | 参数不对（IP/掩码写错） | 检查参数格式 |
| `Error: The specified interface does not exist.` | 接口编号写错 | 确认设备型号的接口编号 |
| `Error: The IP address is in use.` | IP 已被占用 | 换一个或先删原来的 |
| `Error: Please save the configuration.` | 某些操作需先保存 | `save` |
| `Info: The configuration takes effect only after the device is restarted.` | 部分配置需重启 | 重启设备 |

---

## 23. WLAN 无线局域网（AC + Fit AP）

> 💡 **一句话用途**：掌握 AC + Fit AP 的 WLAN 组网、配置与上线排障流程。

> 💡 对应上篇第 28 节。命令对象：eNSP 的 **AC6005 + AP**（VRP V200R 系列）。
> ⚠️ WLAN 命令随 AC 版本变化较大，敲之前先用 `?` 确认。顺序是：**先让 AP 上线，再配业务**。

### 23.1 先记流程

**上线流程**

```text
AP 加电
  → ① DHCP 拿管理 IP
  → ② 找 AC（同二层广播 / Option 43 / DNS 解析）
  → ③ 建 CAPWAP 隧道（控制 UDP 5246，数据 UDP 5247）
  → ④ AC 认证 AP（MAC / SN / 不认证）→ 上线 normal
  → ⑤ AC 下发 SSID / 安全 / VAP 配置
  → ⑥ 终端连 SSID、认证、拿业务 IP → 上网
```

### 23.2 名词与模板关系

**模板关系**

```text
SSID 模板（网络名）——┐
安全模板（密码/认证）—┼─→ VAP 模板（服务 VLAN、转发模式）─→ AP 组（绑 radio 0/1，wlan-id 1）                │
域管理模板（国家码） —┴─→ AP 组 ─→ AP
```

| 名词 | 一句话 |
| --- | --- |
| AC | 无线控制器，管一堆 AP |
| Fit AP | 瘦 AP，自己不存配置，靠 AC 下发（当前主流） |
| Fat AP | 胖 AP，自己独立配置、独立工作 |
| CAPWAP | AC 和 AP 之间的隧道协议（UDP 5246 / 5247） |
| SSID / BSSID | 手机搜到的 Wi-Fi 名 / 每个射频发出的 MAC |
| 直接转发 | 数据从 AP 直接回接入交换机，不绕 AC |
| 隧道转发 | 数据封装进 CAPWAP，经 AC 再转发 |

### 23.3 AC 基础 + 建模板

**配置示例：AC 与 AP 基础配置**

```text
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

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `wlan` | 系统 | 进 WLAN 视图（所有模板在这建） |
| `capwap source interface Vlanif100` | 系统 | 指定 CAPWAP 源接口（系统视图） |
| `regulatory-domain-profile name domain1` | WLAN | 建域管理模板 |
| `country-code cn` | 域管理模板 | 国家码（信道、功率按中国区） |
| `ssid-profile name ssid1` | WLAN | 建 SSID 模板 |
| `ssid HUAWEI-WLAN` | SSID 模板 | 设置 Wi-Fi 名字 |
| `security-profile name sec1` | WLAN | 建安全模板 |
| `security wpa-wpa2 psk pass-phrase 密码 aes` | 安全模板 | WPA/WPA2-PSK 加密 |
| `vap-profile name vap1` | WLAN | 建 VAP 模板（业务核心） |
| `service-vlan vlan-id 101` | VAP 模板 | 业务 VLAN（用户拿的 IP 在这） |
| `forward-mode direct-forward` / `tunnel` | VAP 模板 | 直接转发 / 隧道转发 |
| `ap-group name group1` | WLAN | 建 AP 组（AP 的模板都从组继承） |
| `vap-profile vap1 wlan 1 radio all` | AP 组 | AP 组内：VAP 绑到 wlan-id 1 的 radio 0/1 |
| `ap auth-mode mac-auth` | WLAN | AP 认证方式：MAC 认证 |
| `ap-id 0 ap-mac 00e0-fc12-3456` | WLAN | 手工加 AP（进 AP 视图） |
| `ap-name AP1` / `ap-group group1` | AP | AP 改名字 / 加入 AP 组 |

### 23.4 AP 怎么找到 AC（DHCP Option 43）

AP 先要拿到管理地址；跨网段时在 DHCP 池里告诉它 AC 的 IP：

**配置示例：DHCP Option 43**

```text
dhcp enable
ip pool ap-pool
 network 192.168.100.0 mask 255.255.255.0
 gateway-list 192.168.100.254
 # Option 43：把 AC 的 IP 塞给 AP（两种版本写法，二选一）
 option 43 sub-option 2 ip-address 192.168.100.1
 # option 43 sub-option 3 ascii 192.168.100.1
 quit
```

> 💡 AP 与 AC 同二层时可以直接广播发现；跨二层时靠 Option 43 或 DNS。

### 23.5 查看与排障

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display ap all` | 任意 | **AP 列表**：State 必须是 `normal` |
| `display ap online-fail-record` | 任意 | AP 上线失败记录（原因） |
| `display station all` | 任意 | 已连接 Wi-Fi 的终端 |
| `display vap all` | 任意 | VAP 是否已生效 |
| `display radio all` | 任意 | 射频状态 |
| `display ip pool` | 任意 | AP / 用户拿到地址没 |

**排障顺序**

```text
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

## 24. RSTP / MSTP 与园区高可靠

> 💡 **一句话用途**：用 RSTP、MSTP 与保护机制构建高可靠的二层园区网络。

> 💡 第八章是最基础的 STP；下篇第 22–25 节在这上面加 **快速收敛 + 多实例负载分担 + 保护机制**。

### 24.1 RSTP（802.1w，快速生成树）

| 项 | STP | RSTP |
| --- | --- | --- |
| 端口状态 | 5 个（Blocking/Listening/Learning/Forwarding/Disabled） | 3 个（Discarding/Learning/Forwarding） |
| 新增端口角色 | — | Alternate（替代根口）、Backup（备份指定口） |
| 收敛 | 30–50 秒 | 秒级（P/A 机制：Proposal/Agreement） |
| 边缘端口 | — | `stp edged-port enable`，口一 UP 就转发、不参与 STP |

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `stp mode rstp` / `stp mode mstp` / `stp mode stp` | 系统 | 切换生成树模式 |
| `stp enable` | 系统 | STP 总开关（默认开） |
| `stp edged-port enable` | 接口 | 接终端的口设为边缘端口（快速转发，不发 BPDU） |
| `display stp brief` | 任意 | **看端口角色/状态**（最常用） |
| `display stp interface GigabitEthernet0/0/1` | 任意 | 某口 STP 详情 |
| `display stp` | 任意 | 完整 STP 信息 |

### 24.2 MSTP（802.1s：多实例生成树）

**配置示例：MSTP 多实例**

```text
# 所有交换机必须配成同一个“域”才是一个实例（域名/修订级别/实例-VLAN 映射 三样都要一模一样）
stp mode mstp
stp region-configuration
 region-name RG1
 revision-level 1
 instance 1 vlan 10 20
 instance 2 vlan 30 40
 # ⚠️ 必敲，不敲不生效！
 active region-configuration
 quit

# 实例 1 让 SW1 当根桥，实例 2 让 SW2 当根桥 → 两条链路负载分担
stp instance 1 root primary
stp instance 2 root secondary
```

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `stp region-configuration` | 系统 | 进 MSTP 域配置视图 |
| `region-name RG1` / `revision-level 1` | MSTP 域 | 域名 / 修订级别（同一实例内所有交换机必须一致） |
| `instance 1 vlan 10 20` | MSTP 域 | 把 VLAN 10、20 映射到实例 1（实例 0 是默认实例） |
| `active region-configuration` | MSTP 域 | **激活**域配置 |
| `stp instance 1 root primary` | 系统 | 实例 1 设为主根桥（优先级自动 0） |
| `stp instance 1 priority 4096` | 系统 | 改实例 1 的桥优先级（步长 4096） |
| `display stp region-configuration` | 任意 | 查 MSTP 域配置是否一致 |
| `display stp brief` | 任意 | 看每个实例（MSTID）的端口角色 |

### 24.3 STP 保护机制（下篇第 25 节）

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `stp bpdu-protection` | 系统 | **BPDU 保护**：边缘口收到 BPDU 就 error-down（防终端下挂交换机乱发 BPDU） |
| `error-down auto-recovery cause bpdu-protection interval 30` | 系统 | （可选）被 BPDU 保护关掉的端口 30 秒后自动恢复 |
| `stp root-protection` | 接口 | **根保护**：根桥的指定口收到更优 BPDU 就 Discarding，防根桥被抢 |
| `stp loop-protection` | 接口 | **环路保护**：根口/Alternate 口长时间收不到 BPDU 时不转发，防单向链路成环 |
| `stp tc-protection` | 系统 | **TC 保护**：限制单位时间内处理 TC BPDU 次数，防拓扑频繁震荡 |
| `stp edged-port enable` | 接口 | 边缘端口（配合 BPDU 保护使用） |

> 🧠 记忆：**BPDU 保护管边缘口，根保护管根桥，环路保护管根口/Alternate 口**。

> 💡 堆叠 / 集群（iStack/CSS）：属于下篇第 31 节，命令随型号差别很大（eNSP 里也受限），先记概念：**多台交换机逻辑上变一台，做冗余 + 增端口**；真机按对应型号的官方配置指南来，别在这里死背。

---

## 25. 路由控制：前缀列表、Route-Policy、PBR

> 💡 **一句话用途**：用前缀列表、Route-Policy 与 PBR 精确控制路由。

> 💡 下篇第 8–10 节：**引入（import-route）→ 过滤（filter-policy / ip-prefix）→ 改属性（route-policy）→ 策略路由（PBR）**。

### 25.1 前缀列表 ip-prefix（比 ACL 精准，匹配“网段 + 掩码长度”）

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `ip ip-prefix P1 index 10 permit 192.168.0.0 16` | 系统 | 匹配 192.168.0.0/16 这一条 |
| `ip ip-prefix P1 index 10 permit 192.168.0.0 16 greater-equal 24 less-equal 28` | 系统 | 匹配前 16 位固定、掩码 24–28 的网段 |
| `ip ip-prefix P1 index 20 deny 0.0.0.0 0 less-equal 32` | 系统 | 拒绝所有（常写在最后兜底） |

> ⚠️ `ip-prefix` 里的 `24` 是**掩码长度**，不是反掩码；`greater-equal/less-equal` 限制可接受的掩码范围。**不写**则只匹配掩码长度恰好相等的。
> 末尾默认隐含 deny：没匹配上任何 permit 就不通过。

### 25.2 Route-Policy（路由策略：匹配 + 改属性）

**配置示例：Route-Policy 匹配与改属性**

```text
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

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `if-match ip-prefix P1` / `if-match acl 2000` | Route-policy | 匹配前缀列表 / ACL |
| `if-match interface GigabitEthernet0/0/1` | Route-policy | 匹配出接口 |
| `if-match tag 10` | Route-policy | 匹配路由 tag |

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `apply cost 100` | Route-policy | 改开销（IGP 的 cost / BGP 的 MED） |
| `apply preference 80` | Route-policy | 改路由优先级 |
| `apply tag 10` | Route-policy | 打 tag |
| `apply local-preference 200` | Route-policy | BGP 本地优先值（大者优先，仅在本地 AS 内传） |
| `apply preferred-value 100` | Route-policy | 华为 BGP 权重（最大者最优先，仅本地有效） |
| `apply ip-address next-hop 10.0.0.2` | Route-policy | 改下一跳 |
| `apply community 100:1` | Route-policy | BGP 团体属性（配合 `peer x advertise-community`） |

> 🧠 记忆：**node 从上往下编号匹配；permit 节点“匹配且通过” → 改属性后退出；deny 节点“匹配” → 直接拒绝；没匹配上 → 继续下一个 node。** 所以 `route-policy` 末尾常配 `deny node 100` 兜底；没有任何节点匹配时默认拒绝。

### 25.3 引入与过滤（方向别搞反）

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `import-route direct` / `import-route ospf 1` | 路由进程 | **把别的协议的路由引进来**（在 OSPF 进程里敲就是引到 OSPF） |
| `import-route static type 1 cost 10 tag 20 route-policy RP` | OSPF 进程 | 引入静态路由并改属性（type 1 外部路由） |
| `filter-policy ip-prefix P1 import` | OSPF / IS-IS 进程 | 收进来的路由过滤（不接收这些） |
| `filter-policy ip-prefix P1 export` | OSPF / IS-IS 进程 | 发布出去的过滤 |
| `peer 10.0.0.2 route-policy RP import` | BGP 单播 | BGP 的入方向过滤/改属性 |
| `peer 10.0.0.2 route-policy RP export` | BGP 单播 | BGP 的出方向 |
| `default-route-advertise always` | OSPF 进程 | 向 OSPF 通告默认路由（`always` 表示不管本地有没有） |
| `abr-summary 10.0.0.0 255.0.0.0` | OSPF 区域 | ABR 区域间汇总 |
| `asbr-summary 10.0.0.0 255.0.0.0` | OSPF 进程 | ASBR 外部路由汇总 |
| `aggregate 192.168.0.0 255.255.0.0 detail-suppressed` | BGP 单播 | BGP 路由聚合，只发汇总 |

### 25.4 策略路由 PBR（不按路由表，按自己定的策略转发）

**配置示例：策略路由 PBR**

```text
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

> 💡 区别：route-policy 是“**控制路由**”，PBR 是“**控制报文怎么走**”（在接口入方向抓包，优先于路由表）。改路由用 route-policy，改路径用 PBR。

---

## 26. IS-IS

> 💡 **一句话用途**：用 IS-IS 动态学习路由，并查看邻居、LSDB 与路由。

### 26.1 IS-IS 基础配置

> 💡 链路状态协议、直接用两层地址；和 OSPF 很像，但**没有 area 0、用 NET 地址、广播网选 DIS**。

**配置示例：IS-IS 基础配置**

```text
isis 1
 # 默认 level-1-2；只做骨干就 level-2
 is-level level-2
 # 宽开销（默认 narrow，实验/考试建议 wide）
 cost-style wide
 network-entity 49.0001.0000.0000.0001.00
 quit
interface GigabitEthernet0/0/0
 ip address 10.0.0.1 24
 isis enable 1
 # 点对点可手动指定，收敛更快
 isis circuit-type p2p
 quit
```

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `isis 1` | 系统 | 启动 IS-IS 进程 |
| `network-entity 49.0001.0000.0000.0001.00` | IS-IS 进程 | NET = 区域(49.0001) + System ID(6 字节) + NSEL(00) |
| `is-level level-1` / `level-2` / `level-1-2` | IS-IS 进程 | 路由器级别 |
| `cost-style wide` | IS-IS 进程 | 宽度量风格（接口 cost 可到很大） |
| `isis enable 1` | 接口 | 在接口上启 IS-IS |
| `isis circuit-type p2p` | 接口 | 接口网络类型设 P2P |
| `isis circuit-level level-2` | 接口 | 只建 Level-2 邻居 |
| `isis cost 10` | 接口 | 改接口开销（默认 10） |
| `import-route direct` | IS-IS 进程 | 引入直连路由 |
| `import-route isis level-2 into level-1` | IS-IS 进程 | 把 L2 路由渗透进 L1（L1 才能访问其它区域） |
| `display isis peer` | 任意 | **邻居表**（Level/状态/接口） |
| `display isis lsdb` | 任意 | 链路状态数据库 |
| `display isis route` | 任意 | IS-IS 算出的路由 |
| `display isis interface` | 任意 | 接口的 IS-IS 状态 |

> 🧠 记忆：**L1 只会在本区域内找路（靠 L2 出去）；L2 只做区域间（骨干）；L1-2 两种都能建邻居。** 广播网里选 **DIS**（类似 OSPF 的 DR），L1/L2 各选各的。用 `display isis peer` 能看到邻居级别。

---

## 27. BGP

> 💡 **一句话用途**：用 BGP 在 AS 之间交换路由，并掌握邻居与选路属性。

> 💡 下篇第 11–14 节：**BGP 是路径向量（Path-Vector）协议，用“属性”选路**。eBGP 传 AS 号防环；iBGP 不传 AS 号，用“从 iBGP 学的不再传给 iBGP”防环，所以要全互联或 RR。

### 27.1 三种邻居怎么写

**配置示例：三种 BGP 邻居**

```text
# eBGP：和另一个 AS 的对等体（默认用直连口建邻居）
bgp 65001
 router-id 1.1.1.1
 peer 10.0.0.2 as-number 65002
 ipv4-family unicast
  # 只宣告本地已有、且掩码完全一致的路由
  network 192.168.1.0 255.255.255.0
  quit
 quit

# iBGP：同一个 AS，建议用 Loopback 建邻居
bgp 65001
 router-id 1.1.1.1
 peer 2.2.2.2 as-number 65001
 peer 2.2.2.2 connect-interface LoopBack0
 ipv4-family unicast
  # 把 iBGP 路由的下一跳改成自己
  peer 2.2.2.2 next-hop-local
  quit
 quit

# 路由反射器 RR：让客户端把路由“反射”给其它客户端（打破 iBGP 全互联）
bgp 65001
 ipv4-family unicast
  peer 2.2.2.2 reflect-client
  quit
 quit
```

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `bgp 65001` | 系统 | 启动 BGP，本地 AS 号 65001 |
| `router-id 1.1.1.1` | BGP | BGP Router ID（建议用 Loopback 地址） |
| `peer 10.0.0.2 as-number 65002` | BGP | 建邻居 + 指定对方 AS |
| `peer 2.2.2.2 connect-interface LoopBack0` | BGP | 用 Loopback 作 iBGP 源接口 |
| `peer 2.2.2.2 next-hop-local` | BGP 单播 | iBGP 路由的下一跳改为自己（在 ipv4-family 视图敲） |
| `peer 2.2.2.2 reflect-client` | BGP 单播 | 把邻居设为 RR 客户端 |
| `peer 10.0.0.2 ebgp-max-hop 2` | BGP | 非直连 eBGP 需要（如用 Loopback 建 eBGP） |
| `network 192.168.1.0 255.255.255.0` | BGP | 通告本地路由（必须本地路由表里有） |
| `import-route ospf 1` | BGP | 引入 OSPF 路由（origin 为 ?） |
| `peer x route-policy RP import` / `export` | BGP 单播 | BGP 入/出方向策略 |
| `peer x advertise-community` | BGP 单播 | 把团体属性传给邻居 |
| `display bgp peer` | 任意 | **BGP 邻居表**（State=Established 才通） |
| `display bgp routing-table` | 任意 | BGP 路由表 |
| `display bgp routing-table 192.168.1.0` | 任意 | 看某条路由的全部属性 |
| `display bgp routing-table peer 10.0.0.2 advertised-routes` | 任意 | 我发给它的路由 |
| `display bgp routing-table peer 10.0.0.2 received-routes` | 任意 | 它发给我的路由 |

> 💡 `display bgp routing-table` 里路径前面带的 `*>`：`*` = 有效（valid），`>` = 最优（best）。

### 27.2 属性与选路顺序（背下来够考试和排障）

| 属性 | 口诀 | 大小方向 |
| --- | --- | --- |
| Preferred-Value（华为私有，权重） | 只在本地有效 | **越大越优** |
| LOCAL_PREF | 本地优先，给本 AS 出口定偏好 | **越大越优** |
| AS_Path | 经过的 AS 序列，也用于 eBGP 防环 | **越短越优** |
| Origin | IGP(i) > EGP(e) > Incomplete(?) | 越小越优 |
| MED | 多出口时的“邻居代价”，同邻居 AS 才比较 | **越小越优** |
| 下一跳 IGP cost | 到 next-hop 的开销 | **越小越优** |

**选路顺序（简化版）**

```text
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

> 🧠 记住前几条就够用了：**权重 → 本地优先 → 本地始发 → 最短 AS_Path**。

---

## 28. IPv6

> 💡 **一句话用途**：配置 IPv6 地址与路由，理解 SLAAC 与 IPv6 路由协议。

> 💡 下篇第 17–19 节。IPv6 的路由协议命令和 IPv4 差不多，区别就在**地址/掩码写法**和**接口用 `ipv6 enable` 开启**。

### 28.1 地址与基础

| 类型 | 范围 | 说明 |
| --- | --- | --- |
| GUA 全球单播 | `2000::/3` | 公网地址 |
| ULA 唯一本地 | `fc00::/7` | 私网地址（类似 10.0.0.0/8） |
| LLA 链路本地 | `fe80::/10` | 每个接口自动生成，只在链路内有效 |
| 环回 / 未指定 | `::1` / `::` |  |
| 组播 | `ff00::/8` | 如 `ff02::1` 所有节点、`ff02::2` 所有路由器 |

**配置示例：IPv6 地址配置**

```text
# 全局开启 IPv6（系统视图）
ipv6

interface GigabitEthernet0/0/0
 ipv6 enable
 ipv6 address 2001:db8:1::1/64
 # 用 MAC 生成后 64 位
 ipv6 address 2001:db8:2::/64 eui-64
 # 自动生成链路本地地址（默认已有）
 ipv6 address auto link-local
 quit
```

### 28.2 地址自动配置（SLAAC）

**配置示例：SLAAC**

```text
# 路由器接口：发 RA 才能让主机无状态自动配置（默认 RA 被 halt）
interface GigabitEthernet0/0/0
 undo ipv6 nd ra halt
 quit

# 主机接口：无状态拿全球地址
interface GigabitEthernet0/0/1
 ipv6 address auto global
 quit
```

| 协议报文 | 作用 |
| --- | --- |
| RS / RA（133 / 134） | 路由器发现 + 无状态地址自动配置（SLAAC） |
| NS / NA（135 / 136） | 地址解析（替代 ARP）+ DAD 重复地址检测 |

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display ipv6 neighbors` | 任意 | **IPv6 邻居（≈ ARP 表）** |
| `display ipv6 interface brief` | 任意 | 接口 IPv6 地址一览 |
| `display ipv6 routing-table` | 任意 | IPv6 路由表 |
| `ping ipv6 2001:db8:1::2` | 任意 | 测连通性 |
| `tracert ipv6 2001:db8:2::1` | 任意 | 路径追踪 |

### 28.3 IPv6 路由

**配置示例：IPv6 路由与 OSPFv3 / BGP4+ / IS-IS**

```text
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

## 29. 组播基础（IGMP / PIM）

> 💡 **一句话用途**：用 IGMP 和 PIM 配置组播，让一份流量发给多个接收者。

### 29.1 组播基础配置

> 🧠 HCIP 路由部分小专题。记住三个角色：**组播源（发）→ 组播路由器（跑 PIM）→ 组成员（IGMP 加入）**；组播地址是“目的”，源还是单播地址。

| 地址/范围 | 用途 |
| --- | --- |
| `224.0.0.0–239.255.255.255` | IPv4 组播地址（D 类） |
| `224.0.0.0/24` | 本地链路组播（如 224.0.0.1 所有主机、224.0.0.2 所有路由器） |
| `232.0.0.0/8` | SSM（指定源组播）使用 |
| `239.0.0.0/8` | 管理作用域内的私网组播 |

**配置示例：IGMP 与 PIM-SM**

```text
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

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `multicast routing-enable` | 系统 | 全局开启组播路由（**全部组播命令的前提**） |
| `igmp enable` | 接口 | 接口开 IGMP（面向组成员） |
| `pim sm` / `pim dm` | 接口 | 接口启用 PIM-SM（稀疏）/ PIM-DM（稠密） |
| `static-rp 1.1.1.1` | PIM | 静态指定 RP（PIM 视图） |
| `display igmp group` | 任意 | 看接口上 IGMP 组成员 |
| `display pim neighbor` | 任意 | PIM 邻居 |
| `display pim routing-table` | 任意 | PIM 路由表 |
| `display multicast routing-table` | 任意 | 组播路由表 |

> 💡 排障关键：**RPF 检查**——组播包从“到源最近”的接口进才收；以及 RP 要可达、IGMP 要在接成员的接口上开。

---

## 30. MPLS 与 MPLS VPN 入门

> 💡 **一句话用途**：用 MPLS LDP 建立标签交换路径，并用 MPLS L3VPN 承载私网路由。

> 💡 17 缺口里的硬骨头（HCIP/HCIE 都考）。这里只列“最小可用命令”，原理和跨域方案（Option A/B/C）等学到再展开。不同模拟器支持程度不同，先记命令框架。

### 30.1 MPLS LDP（只要标签转发）

**配置示例：MPLS LDP**

```text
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

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `mpls lsr-id 1.1.1.1` | 系统 | 指定 LSR-ID（全网唯一，建议用 Loopback） |
| `mpls` | 系统 | 全局使能 MPLS |
| `mpls ldp` | 系统 | 全局使能 LDP |
| `mpls enable` | 接口 | 接口使能 MPLS |
| `mpls ldp enable` | 接口 | 接口使能 LDP |
| `display mpls lsp` | 任意 | **看 LSP 标签交换路径** |
| `display mpls ldp session` | 任意 | LDP 会话状态（Operational 才对） |
| `display mpls ldp peer` | 任意 | LDP 邻居 |

### 30.2 MPLS L3VPN（VPNv4 + RD/RT）

**配置示例：MPLS L3VPN**

```text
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
  # 和 CE 建 BGP
  peer 10.1.1.2 as-number 65001
  quit
 quit
```

| 名词 | 一句话 |
| --- | --- |
| PE / P / CE | 边缘设备（接客户）/ 骨干设备（只转标签）/ 客户设备 |
| RD | 64 位，区分“不同 VPN 里相同的地址前缀” |
| RT | 决定路由“导入/导出”给哪些 VPN 实例（export = 打标签，import = 收） |
| VPNv4 | MP-BGP 的地址族，带 RD 的 IPv4 路由 |
| 标签 | 外层 LDP 标签（PE 到 PE）+ 内层 VPN 标签（区分实例） |

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display ip vpn-instance` | 任意 | VPN 实例列表 |
| `display bgp vpnv4 all peer` | 任意 | VPNv4 的 BGP 邻居 |
| `display bgp vpnv4 all routing-table` | 任意 | VPNv4 路由表 |
| `display mpls lsp` | 任意 | LSP |

---

## 31. QoS 基础（MQC：分类 → 标记 → 限速 → 调度）

> 💡 **一句话用途**：用 MQC 三件套做流分类、重标记与流量监管。

### 31.1 QoS 与 MQC 配置

> 💡 17 缺口里“HCIP 必考”的一块。核心就是**流量分类、标记、管制/整形、队列调度**四件事。VRP 上用 MQC 三件套：**流分类 → 流行为 → 流策略**，再绑到接口。

**配置示例：MQC 三件套**

```text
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

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `traffic classifier 名字 operator or/and` | 系统 | 建流分类（多条 if-match 的“或/且”） |
| `if-match acl 3000` | 流分类 | 匹配 ACL（也可 `if-match vlan-id 10` 等） |
| `traffic behavior 名字` | 系统 | 建流行为 |
| `remark dscp ef` | 流行为 | 重标记 DSCP（`remark 8021p 5` 等） |
| `car cir 1000` | 流行为 | （行为视图）流量监管（CIR 单位 kbit/s，超速丢弃/降级） |
| `traffic policy 名字` | 系统 | 建流策略 |
| `classifier VOIP behavior VOIP` | 流策略 | 把分类和行为绑定 |
| `traffic-policy QOS-IN inbound/outbound` | 接口 | 接口下应用（入/出方向） |
| `display traffic policy statistics interface GigabitEthernet0/0/1 inbound` | 任意 | 看策略统计 |

**DSCP 常用值（记名字）**

| DSCP | 十进制 | 用途 |
| --- | --- | --- |
| EF | 46 | 语音（Expedited Forwarding） |
| AF41 / AF31 / AF21 / AF11 | 34 / 26 / 18 / 10 | 视频 / 信令 / 数据等不同等级 |
| CS6 | 48 | 网络控制协议 |
| BE | 0 | 默认尽力而为 |

> 💡 四个动作别混：**分类（看是谁）→ 标记（打 DSCP/802.1p）→ 监管/整形（限速：丢还是缓存）→ 队列调度（PQ/DRR/WFQ 谁先发）**。
> 命令细节（WFQ、WRED 等）不同型号差别大，后面按设备 `?` 补；先把 MQC 三件套用熟。

---

## 32. IPSec 与 GRE（VPN）

> 💡 **一句话用途**：用 GRE 封装隧道，用 IPSec 为站点间流量提供加密保护。

> 💡 下篇第 36–44 节。两种最常见的站点到站点 VPN：
> **GRE** = 简单隧道（把一种报文套进另一种，不加密）；
> **IPSec** = 加密 + 认证（可以套 GRE，也可以直接保护私网流量）。

### 32.1 GRE 隧道

**配置示例：GRE 隧道**

```text
interface Tunnel0/0/0
 tunnel-protocol gre
 ip address 10.10.10.1 24
 # 本端公网口 IP（或出接口）
 source 10.0.0.1
 # 对端公网口 IP
 destination 10.0.0.2
 quit
# 私网路由指向隧道
ip route-static 192.168.2.0 24 10.10.10.2
```

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `interface Tunnel0/0/0` | 系统 | 建隧道口 |
| `tunnel-protocol gre` | 接口（Tunnel） | 封装协议 GRE |
| `source` / `destination` | 接口（Tunnel） | 隧道两端公网地址 |
| `ip address 10.10.10.1 24` | 接口（Tunnel） | 给隧道口配互联 IP |
| `display ip interface brief` | 任意 | 看 Tunnel 口 UP 没 |

### 32.2 IPSec（IKEv1 主模式骨架）

**配置示例：IPSec（IKEv1 主模式）**

```text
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

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `display ike sa` | 任意 | IKE 安全联盟（阶段 1 是否建好） |
| `display ipsec sa` | 任意 | IPSec SA（阶段 2） |
| `display ipsec policy` | 任意 | 策略 |

> ⚠️ 算法名字/可用参数**因 VRP 版本而异**（如 `aes-cbc-256` 和 `aes-256`、`sha2-256` 和 `sha1`），敲前 `?`。
> SSL VPN 主要在 USG 的 Web 界面配置；L2TP 等用 `l2tp enable` / `l2tp-group`，等学到那节再按设备来。

---

## 33. 防火墙（USG6000V 系列）

> 💡 **一句话用途**：配置 USG 防火墙的安全区域、安全策略、NAT 与双机热备。

> 💡 下篇第 45–53 节。防火墙 = **安全区域 + 安全策略 + 会话表**。默认策略是**拒绝**（没有允许就是不通）。
> eNSP 里常见的是 USG6000V：默认账号 admin，首次登录按提示改密码。

### 33.1 接口入区域

**配置示例：接口加入安全区域**

```text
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

### 33.2 安全策略（放行 trust → untrust）

**配置示例：安全策略**

```text
security-policy
 rule name trust_to_untrust
  source-zone trust
  destination-zone untrust
  source-address 192.168.1.0 mask 255.255.255.0
  destination-address 0.0.0.0 mask 0.0.0.0
  action permit
  quit
 quit

# 看策略
display security-policy rule all
```

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `firewall zone trust` | 系统 | 进安全区域视图 |
| `add interface GigabitEthernet0/0/0` | 安全区域 | 接口加入区域 |
| `security-policy` | 系统 | 进安全策略视图 |
| `rule name 名字` | 安全策略 | 建规则 |
| `source-zone trust` / `destination-zone untrust` | 安全策略规则 | 源/目的区域 |
| `source-address 192.168.1.0 mask 255.255.255.0` | 安全策略规则 | 源地址 |
| `destination-address 0.0.0.0 mask 0.0.0.0` | 安全策略规则 | 目的地址（全 0 表示任意） |
| `action permit` / `deny` | 安全策略规则 | 放行 / 拒绝 |
| `service icmp` / `service http` 等 | 安全策略规则 | （可选）只放行某协议 |
| `display security-policy rule all` | 任意 | 查看所有安全策略 |

### 33.3 NAT（USG 用 nat-policy）

**配置示例：源 NAT 与服务器映射**

```text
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

# 会话表
display firewall session table
# NAT 规则
display nat-policy rule all
```

### 33.4 双机热备（HRP）

**配置示例：双机热备 HRP**

```text
# 主/备两台同样配；心跳口互指对端地址
interface GigabitEthernet0/0/2
 ip address 10.0.0.1 24
 quit
hrp interface GigabitEthernet0/0/2 remote 10.0.0.2
hrp enable
# 同步会话表，切换不断连接
hrp mirror session enable
# 看主备状态
display hrp state
```

> 💡 防火墙排障口诀：**区域加对没 → 策略放行没 → 路由回程有没 → NAT 配没 → 会话表有没有**。
> `display firewall session table` 有会话 = 流量已经过了策略；没会话先查策略/区域。

---

## 34. 运维管理（SNMP / NTP / 日志 / LLDP）

> 💡 **一句话用途**：用 SNMP、NTP、日志与 LLDP 做基础运维与监控。

### 34.1 运维监控命令

> 💡 HCIP「网络管理」小节。都是“让设备能被看见、能被管理”的命令。

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `snmp-agent` | 系统 | 开启 SNMP 代理 |
| `snmp-agent sys-info version v2c` | 系统 | SNMP 版本（v2c 最常用，v3 更安全） |
| `snmp-agent community read cipher Public@123` | 系统 | 读团体名（网管用这个读设备） |
| `snmp-agent sys-info contact xxx` | 系统 | 设备联系人（网管能看到） |
| `snmp-agent sys-info location xxx` | 系统 | 设备位置 |
| `snmp-agent trap enable` | 系统 | 开启告警主动上报 |
| `snmp-agent target-host trap address udp-domain 192.168.1.100 params securityname public v2c` | 系统 | 告警发给网管服务器 |
| `display snmp-agent sys-info` | 任意 | 查看 SNMP 信息 |
| `ntp-service unicast-server 192.168.1.100` | 系统 | NTP 服务器（本设备去同步时间） |
| `display ntp-service status` | 任意 | 时钟同步状态 |
| `info-center enable` | 系统 | 开启信息中心（日志） |
| `info-center loghost 192.168.1.100` | 系统 | 日志发到 Syslog 服务器 |
| `display logbuffer` | 任意 | 看本机日志 |
| `lldp enable` | 系统 | 开启 LLDP（链路层发现，看邻居） |
| `display lldp neighbor brief` | 任意 | **看 LLDP 邻居**（画拓扑神器） |

> 💡 NETCONF（SSH 之上的自动化配置接口）属于自动化的入口，等学 Python 网络自动化时再碰；现在先记住 **SNMP 管监控、NTP 管时间、Syslog 管日志、LLDP 管邻居**。

---

## 35. AAA 进阶（SSH / RADIUS / HWTACACS）

> 💡 **一句话用途**：用 SSH 加密远程登录，并用 RADIUS 集中认证。

> 💡 第十四章是本地 AAA 入门。到了 HCIP 要会 **SSH 远程登录** 和 **RADIUS 集中认证**。

### 35.1 SSH 远程登录（替代 Telnet，密文传输）

**配置示例：SSH 远程登录**

```text
# 开启 SSH 服务
stelnet server enable
# 生成密钥（按提示输入 y，长度默认 2048）
rsa local-key-pair create
ssh user admin authentication-type password
ssh user admin service-type stelnet

aaa
 local-user admin password irreversible-cipher Huawei@123
 local-user admin privilege level 15
 local-user admin service-type ssh
 quit

user-interface vty 0 4
 authentication-mode aaa
 # 只允许 SSH 进
 protocol inbound ssh
 quit
```

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `stelnet server enable` | 系统 | 开 SSH 服务器（Stelnet） |
| `rsa local-key-pair create` | 系统 | 生成本机 RSA 密钥 |
| `ssh user admin authentication-type password` | 系统 | 建 SSH 用户 |
| `ssh user admin service-type stelnet` | 系统 | 允许该用户走 Stelnet |
| `user-interface vty 0 4` → `protocol inbound ssh` | 系统 → VTY | VTY 只放行 SSH |
| `display ssh server status` / `display ssh user-information` | 任意 | 查看 SSH 状态 / 用户 |

### 35.2 RADIUS 集中认证（账号放服务器，不在每台设备上建）

**配置示例：RADIUS 认证**

```text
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

| 命令 | 视图 | 作用 |
| --- | --- | --- |
| `radius-server template RAD1` | 系统 | 建 RADIUS 服务器模板 |
| `radius-server shared-key cipher 密钥` | RADIUS 模板 | 和设备/服务器共享密钥 |
| `radius-server authentication IP 1812` | RADIUS 模板 | 认证服务器地址/端口 |
| `radius-server accounting IP 1813` | RADIUS 模板 | 计费服务器地址/端口 |
| `authentication-scheme AU1` → `authentication-mode radius` | AAA | 认证方案：走 RADIUS |
| `domain domain1` → `authentication-scheme AU1` → `radius-server RAD1` | AAA | 认证域绑定方案 + 服务器模板 |
| `hwtacacs-server template TAC1` | 系统 | 建 HWTACACS 模板（命令与 RADIUS 类似；授权/审计更细） |

> 🧠 记忆：**RADIUS = 认证 + 计费（UDP 1812/1813）；HWTACACS = 认证 + 授权 + 审计（TCP 49，更细）**。

---

## 36. 用这份表的建议

> 💡 **一句话用途**：按基础、排障、场景的顺序使用这份表，并明确后续扩展方向。

### 36.1 原文建议

**使用建议**

```text
① 不要背，用的时候查
② 按 Tab 补全，比记全拼快
③ 每个实验做完，把用到的命令抄一遍到笔记（写一遍顶看十遍）
④ 遇到不认识的命令，按 ? 看帮助
```

**最后一句**：
> 💡 **命令是"手"，原理是"脑"。**
> 只会命令不会原理 = 照抄；懂原理再查命令 = 工程师。
