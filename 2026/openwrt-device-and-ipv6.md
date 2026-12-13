---
author: "Certseeds"
date: "2026-12-13"
lastmod: "2026-12-13"
title: "agent managed openwrt as router"
description: "使用agent优化的openwrt作为主路由器的事项记录"
tags: ["notes", "experience", "network"]
---

# 重返OpenWrt: 米家 IoT 访客 Wi-Fi 与 OpenWrt IPv6 配置复盘

> 设备：MT7981 with OpenWrt 25.12.6
> 上游：光猫（路由模式）→ 中间设备 → OpenWrt

本文记录两个关键问题

1. 米家 IoT 的访客 Wi-Fi 兼容性
2. 在上游开启 IPv6 后, 如何在 OpenWrt 上正确分配 IPv6 并保持统一去广告 DNS

> [!NOTE]
>
> 本文内的网络拓扑只保留关键阶段, ip地址已经过模糊处理

## 一、米家 IoT 连不上访客 Wi-Fi

### 现象

访客 SSID 由 `prefix_GUEST` 生成, 给米家 IoT 使用：

+ 台灯
+ 屏幕挂灯
+ 厨房设备
+ 米家扫拖机器人
+ 米家智能摄像机
+ ...

最初的配置使用了 WPA3/WPA2 混合设置.

结果是这批米家设备大多无法正常关联: 无论是哪一个设备, 进度都是卡在 100%, 最后直接失败.

但是还留了一台较新的设备能**正常**连上, 这让人一度以为配置本身没问题.

### 排查过程中绕的弯

一开始把问题归因到射频和环境：

+ 换信道
+ 关闭限速
+ 重置设备再配网
+ 给旧网络改名, 新网络改名, 互相改名
+ 砍掉认证

最后发现, 砍掉认证, 变成开放网络能连上, 说明不是信号强度、限速或 SSID 冲突.

但换回加密网络仍然失败. 中途反复改 `ieee80211w`、改认证方式、甚至用 WPA1 做诊断, 都没有真正解决.

最迷惑的是那台新设备：它支持 `ieee80211w=1` + `WPA-PSK-SHA256`, 所以用它的测试结果看, “配置是对的”. 但米家老设备并不支持这套组合, 新设备能连接 !== 旧设备能连接.

### 根因

这里其实是三件事被混在了一起：

1. **PMF（802.11w）**：`ieee80211w=1` 要求管理帧保护. 老 IoT 不支持 PMF, 关联阶段就会失败.
2. **WPA-PSK-SHA256**：这是 AKM 6, 不是普通的 WPA2-PSK（AKM 2）. 部分设备只支持 WPA2-PSK/CCMP, 不支持 SHA256 AKM.
3. **WPA3/SAE**：更老的一批 IoT 连 SAE 都不支持.

把 `ieee80211w=1` 和 `WPA-PSK-SHA256` 同时打开, 等于把兼容性门槛抬到了这批老设备达不到的高度. 新设备能过, 不代表老设备能过.

### 最终方案

论坛里常见的结论是：这类米家 IoT 只认 WPA2-PSK + AES/CCMP, 不要开 PMF, 也不要用 SHA256 AKM.

最终访客配置：

``` text
encryption='psk2'
ieee80211w='0'
ap_isolate='1'
```

也就是：

+ WPA2-PSK, AES/CCMP
+ PMF 关闭
+ 访客之间隔离
+ 2.4G `HE20`, channel 6, 接口 `phy0-ap1`

改成 `psk2 + ieee80211w=0` 后, 米家设备全部正常关联, hostapd 日志里能看到正常的 WPA2/RSN 认证.

主网络 `NETWORK-24` / `NETWORK-5` 仍然保持 WPA3-SAE + PMF required, 不受影响；只有访客 IoT 网络为了兼容性退回 WPA2.

### 结论

+ 老 IoT 的 Wi-Fi 兼容性要按**最差**设备设计.
  + 或者说最差级别
+ 快速完成最低档位, 然后一点一点抬 >> 按最高配置, 一点一点降低

## 二、上游开启 IPv6 后, OpenWrt 怎么配

### 上游情况

在上游打开 IPv6 后, 拓扑是：

``` text
光猫 192.168.114.1（路由模式）
   └─ 中间设备 192.168.1.1（IPv4 NAT；IPv6 透传/转发）
        └─ OpenWrt WAN 192.168.1.114
             └─ LAN 192.168.0.1/24
```

确认结果：

+ OpenWrt `wan6` 能拿到全局 IPv6 地址
+ `ping6` 能访问 IPv6 公网
+ 但上游**没有 DHCPv6-PD**：`ifstatus wan6` 的 `ipv6-prefix` 为空

也就是说, 上游只给了一个 `/64`, 没有可委派的前缀.

### 为什么用 relay, 而不是再分子网

一个 `/64` 不能再切成多个 `/64` 分配给 LAN；没有 PD 时, 常见的错误做法是：

+ 在 LAN 上开 `ra=server` / `dhcpv6=server`, 但没有全局前缀可用
+ 或者直接上 NAT66, 把 ULA 伪装成公网 IPv6

这次选择的是 odhcpd 的 **relay / NDP proxy**：

+ 上游的 `/64` 保留在 WAN 侧
+ LAN 客户端通过 relay 使用同一个 `/64`
+ OpenWrt 用 NDP proxy 处理邻居发现和转发
+ 不需要 PD, 也不需要 NAT66

### 具体配置

`/etc/config/dhcp`：

``` text
config dhcp 'wan'
    option interface 'wan'
    option ignore '1'
    option master '1'
    option ra 'relay'
    option dhcpv6 'relay'
    option ndp 'relay'

config dhcp 'lan'
    option interface 'lan'
    option dhcpv4 'server'
    option dhcpv6 'relay'
    option ra 'relay'
    option ndp 'relay'
    list dns 'fe80::b7e2:4c9a:1f6d:8a30'
```

+ `wan` 是 master, 负责从上游 relay
+ `lan` 是 relay 的下游
+ IPv4 DHCP 仍然是 server, 不受影响
+ guest / lan4 继续保持 `dhcpv6=disabled`、`ra=disabled`, 避免 IPv6 绕过现有的 IPv4 隔离规则
+ 修改后执行 `/etc/init.d/odhcpd restart`

### 统一去广告 DNS

局域网里 `dns-server` 提供去广告 DNS：

+ IPv4：`192.168.0.AB`
+ IPv6：`fe80::b7e2:4c9a:1f6d:8a30`（link-local）

OpenWrt 本身的 dnsmasq 只做 DHCP, 不做 DNS 缓存/转发：

``` text
port=0
localuse=0
noresolv=1
```

DHCP option 6 全部指向 `192.168.0.AB`.

但 IPv6 有一个坑：上游 RA/DHCPv6 会下发 `fe80::1`、`240c::6666` 这类 IPv6 DNS, 设备可能绕过 `dns-server`.

因此做了两件事：

1. 在 `dhcp.lan` 里指定 IPv6 DNS：

``` text
list dns 'fe80::b7e2:4c9a:1f6d:8a30'
```

2. 加一条 IPv6 防火墙规则 `Block-LAN-IPv6-DNS-to-WAN`：

``` text
src lan → dest wan
proto tcp udp
dest_port 53
family ipv6
target REJECT
```

这样：

+ PC 的 IPv6 DNS 列表第一项是 `dns-server`
+ 上游的 `fe80::1` / `240c::6666` 可能还留在列表里, 但 WAN 方向 53 被拒绝
+ `nslookup openwrt.org 240c::6666` 超时
+ `nslookup openwrt.org fe80::b7e2:4c9a:1f6d:8a30` 正常
+ `ping6 2400:3200::1` 仍然正常

使用 link-local 作为 IPv6 DNS 的好处是：真实的 link-local 由 `dns-server` 的 MAC 推导, MAC 不变就稳定；文中地址为遮蔽示例, 不需要给 `dns-server` 固定一个会随 ISP 前缀变化的全局 IPv6 地址.

### 验证与旁路观察

PC 有线/WLAN 都拿到了 `1BF5:...` 全局地址, 默认路由指向 OpenWrt LAN 的 link-local；`ping -6` 正常.

### 结论

+ 上游只有 `/64`、没有 PD：用 **odhcpd relay / NDP proxy**.
+ IPv6 DNS 单独收敛到 `dns-server`：下发 link-local + 封掉 WAN 方向 IPv6 53, 避免绕过局域网去广告 DNS.
+ guest / lan4 保持 IPv4-only；以后要开 IPv6 必须补隔离规则
+ 后续可以考虑封禁 IPv4 公网 DNS
