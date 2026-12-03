# KMS 怎样向客户端和服务器提供安全信息：CSC-8／9／10

Rel-20 TS 23.280 V20.5.1（Stage 2）。KMS 指密钥管理服务器；三条参考点都用于由 KMS 向各自接收方提供安全相关信息，例如加密密钥。

## CSC-8：KMS 到密钥管理客户端

CSC-8 连接 KMS 与密钥管理客户端。向该客户端传送和路由安全相关信息须使用 HTTP-1 和 HTTP-2 参考点。（§7.5.2.8；正文）

## CSC-9：KMS 到 MC 业务服务器

CSC-9 连接 KMS 与 MC 业务服务器。向该服务器传送和路由安全相关信息须使用 HTTP-1 和 HTTP-2 参考点。（§7.5.2.9；正文）

## CSC-10：KMS 到组管理服务器

CSC-10 连接 KMS 与组管理服务器。向该服务器传送和路由安全相关信息须使用 HTTP-1 和 HTTP-2，也可使用 HTTP-3 参考点。HTTP-3 是可选项，不代替前两者的要求。（§7.5.2.10；正文）

## 适用边界

HTTP-1、HTTP-2、HTTP-3 是参考点名，不是 HTTP 版本。加密密钥是示例，不是每次必传的数据。三条接口的规范定义均指向 TS 33.180；本页只核架构用途和路由要求，不规定报文、密钥取得时机或采用情况。录制服务器的 REC-2 另有定义，不能认定由 CSC-8 或 CSC-9 实现。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [Stage 1：密钥管理的业务要求](mcx-cryptographic-key-management.md)
- [录制服务器的 REC-2 及尚未确定的接口复用](mcrec-replay-and-key-service-reference-points.md)
- [Stage 3：MCPTT 用户档怎样记录组的 KMS 联系地址](mcptt-user-profile-group-server-info.md)
