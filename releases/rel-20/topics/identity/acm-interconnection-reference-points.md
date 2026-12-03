# 互联管理类配置：ACM-1、ACM-2 与 ACM-3

Rel-20 TS 23.280 V20.5.1（Stage 2）。ACM 指管理类配置管理（administrative configuration management）。

## ACM-1：在网 ACM 客户端与 ACM 服务器

ACM-1 连接在网 ACM 客户端与 ACM 服务器，支持互联 MC 系统交换管理类配置数据。它支持为授权取得 ACM 客户端用户配置数据；向伙伴系统发交换请求；接收伙伴系统对此的响应；接收伙伴系统 ACM 客户端发起的交换请求；决定如何处理收到的请求，并向伙伴系统的请求方返回状态。（§7.5.2.26；开头和五项能力）

## ACM-1：HTTP-1／2 与 SIP-1／2

非订阅／通知相关信令须通过 HTTP-1 和 HTTP-2 传送与路由；订阅／通知相关信令须通过 SIP-1 和 SIP-2。（§7.5.2.26；末段）

## ACM-2：主系统与伙伴系统的 ACM 服务器

ACM-2 连接主 MC 系统和伙伴 MC 系统中分属不同安全域的 ACM 服务器，供互联系统交换管理类配置数据。非订阅／通知相关信令使用 HTTP-2 和 HTTP-3 传送与路由；订阅／通知相关信令使用 SIP-2 和 SIP-3。（§7.5.2.27；标题与正文两段）

## ACM-3：ACM 服务器与 MC 网关

ACM-3 连接 ACM 服务器与 MC 网关服务器，处理与管理类配置管理有关的信令。共享这类管理信息是为了给互联 MC 系统的合作提供前提。条文列出 SIP-2 和 SIP-3 用于传送与路由信令；两个服务器由不同 SIP 核心服务时使用 SIP-3。（§7.5.2.28；正文两段）

## 适用边界

本页描述参考点用途和信令分类，不规定三段必然串联。为授权取得用户配置数据，不代表已授权。ACM-3 没有沿用 ACM-1 或 ACM-2 的订阅／通知分类，也没有在本条规定同一 SIP 核心时的完整路由。HTTP 和 SIP 后的编号是参考点编号，不是协议版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [两个 MC 网关之间的订阅与通知参考点 CSC-21](../location/interconnected-lms-and-gateway-reference-points.md)
- [互联系统交换信息的保护要求](interconnected-system-exchange-safeguards.md)
- [组配置和用户配置订阅使用的网关参考点](gateway-configuration-subscription-csc.md)
