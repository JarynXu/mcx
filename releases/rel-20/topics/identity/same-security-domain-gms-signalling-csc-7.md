# 同安全域的组管理服务器信令：CSC-7

Rel-20 TS 23.280 V20.5.1（Stage 2）。CSC-7 连接两个组管理服务器，供它们在同一安全域内处理组管理相关信令。

## 非订阅／通知信令：HTTP-1、HTTP-2 和 HTTP-3

CSC-7 须使用 HTTP-1、HTTP-2 和 HTTP-3 参考点传送和路由非订阅、非通知相关信令。（§7.5.2.7；正文第 2 句）

## 订阅／通知信令：SIP-2 和 SIP-3

CSC-7 须使用 SIP-2 和 SIP-3 参考点传送和路由订阅或通知相关信令。条文明确：两个组管理服务器由不同 SIP 核心服务时，使用 SIP-3。（§7.5.2.7；正文第 3、4 句）

## 适用边界

同一安全域不等于同一 SIP 核心，本条也没把它限定为同一 MC 系统。条文未单列同一 SIP 核心下的完整路径，不将“不同 SIP 核心时使用 SIP-3”反推为同核心时禁止使用 SIP-3。HTTP 和 SIP 的编号是参考点编号，不是协议版本，也不规定经过这些参考点的先后顺序。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [CSC-3：业务服务器向组管理服务器获取组信息](service-server-group-information-csc-3.md)
- [CSC-16：不同安全域、不同 MC 系统之间的组配置](cross-system-group-and-user-configuration-csc.md)
- [CSC-19：组管理服务器与网关之间的订阅和通知](gateway-configuration-subscription-csc.md)
