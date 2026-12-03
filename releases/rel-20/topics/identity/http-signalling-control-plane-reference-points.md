# HTTP 信令控制面：HTTP-1、HTTP-2、HTTP-3

Rel-20 TS 23.280 V20.5.1（Stage 2）§7.5.3 的 HTTP 信令控制面。HTTP-1、HTTP-2、HTTP-3 是参考点名称，不是 HTTP 协议版本。

## HTTP-1：HTTP 客户端与 HTTP 代理

HTTP-1 连接 HTTP 客户端与 HTTP 代理。当两端是 MC 业务 UE 与 HTTP 代理时，须采用 TS 23.002 定义的 Ut 参考点，并按特定 MC 业务要求作必要增强。HTTP-1 基于 HTTP；此条允许用 SSL、TLS 等方式保护 HTTP，未在此处要求必须启用。（§7.5.3.5；正文三句）

## HTTP-2：HTTP 代理与 HTTP 服务器

HTTP-2 连接 HTTP 代理与 HTTP 服务器，基于 HTTP。此条允许用 SSL、TLS 等方式保护 HTTP，未在此处要求必须启用。（§7.5.3.6；正文）

## HTTP-3：不同网络中的两个 HTTP 代理

HTTP-3 连接一个 HTTP 代理与位于不同网络的另一个 HTTP 代理，基于 HTTP。此条允许用 SSL、TLS 等方式保护 HTTP，未在此处要求必须启用。（§7.5.3.7；正文）

## 适用边界

这三条定义参考点的两端和传输基础，不要求每次业务交互经过三段，不指定 TLS 版本或证书配置。是否有更具体的安全义务或是否要用某一段，查相应业务与安全条款；此处未核验 TS 23.002 中 Ut 的具体版本和条款。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [同层信令控制面：SIP-1／2／3](sip-signalling-control-plane-reference-points.md)
- [CSC-7：同安全域 GMS 之间何时用 HTTP 或 SIP](same-security-domain-gms-signalling-csc-7.md)
