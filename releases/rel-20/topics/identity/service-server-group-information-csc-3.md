# MC 业务服务器获取组信息：CSC-3

Rel-20 TS 23.280 V20.5.1（Stage 2）。CSC-3 连接 MC 业务服务器与组管理服务器。

## 业务服务器获取本业务的组信息

CSC-3 供 MC 业务服务器取得对应 MC 业务的组信息。（§7.5.2.4；正文第 1 句）

## 非订阅／通知信令：HTTP-1 和 HTTP-2

CSC-3 须使用 HTTP-1 和 HTTP-2 参考点传送和路由此类信令。（§7.5.2.4；正文第 2 句）

## 订阅／通知信令：SIP-2 和 SIP-3

CSC-3 须使用 SIP-2 和 SIP-3 参考点传送和路由此类信令。两个端点由不同 SIP 核心服务时，使用 SIP-3。（§7.5.2.4；正文第 3、4 句）

## 适用边界

本条未列 HTTP-3，也未按相同 SIP 核心单列完整路径。不将“不同 SIP 核心时使用 SIP-3”反推为同核心时禁止使用。这里的编号是参考点编号，不是协议版本，也不表示调用顺序。此条不指定请求方法、组信息字段或成员与归属状态。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [CSC-2：在网组管理客户端与服务器之间的组配置](on-network-group-configuration-csc-2.md)
- [CSC-7：两台组管理服务器之间的信令](same-security-domain-gms-signalling-csc-7.md)
- [MCX-1：业务服务器与网关的协调参考点](mcx-service-coordination-mcx-1.md)

[SIP-1／2／3：信令控制面各段连接的实体](sip-signalling-control-plane-reference-points.md)。
