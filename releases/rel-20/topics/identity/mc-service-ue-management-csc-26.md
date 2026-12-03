# 终端停用与重新启用：服务器之间的 CSC-26

Rel-20 TS 23.280 V20.5.1（Stage 2）。限目标 MC 业务终端临时停用和重新启用的服务端信令。

## CSC-26 连接哪两个服务器

CSC-26 连接 MC 业务终端管理服务器与 MC 业务服务器，用于目标终端临时停用和重新启用相关的信令。（§7.5.2.25b；正文第 1 句）

## CSC-26 须使用 HTTP-1 和 HTTP-2

CSC-26 须使用 HTTP-1 和 HTTP-2。（§7.5.2.25b；正文第 2 句）

## 适用边界

CSC-26 的两个端点都是服务器，不包含目标 UE。本条不定义发给 UE 的通知、确认或执行结果，也不定义 HTTP 方法、报文或鉴权。HTTP-1 和 HTTP-2 是参考点名，不是协议版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [停用和重新启用的请求与响应内容](mc-service-ue-disable-reenable-information-flows.md)
- [服务器和终端如何分别处理停用与重新启用](mc-service-ue-disable-reenable-procedures.md)
