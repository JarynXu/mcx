# 互联位置管理：区分网关订阅与 LMS 信令

Rel-20 TS 23.280 V20.5.1（Stage 2）。CSC-21、CSC-22、CSC-23 的端点和用途各自定义。

## CSC-21：两个 MC 网关共享订阅和通知信令

CSC-21 连接不同 MC 系统、不同安全域的 MC 网关服务器。它用 SIP-3 传送与路由组配置、用户配置管理、管理类配置的管理（administrative configuration management）和位置管理的订阅／通知相关信令，以支持 MC 系统间互联和迁移。（§7.5.2.22；正文两段）

## CSC-22：不同系统的 LMS 共享位置信息相关信令

CSC-22 连接不同 MC 系统的 LMS，用于互联 MC 系统的位置管理。它共享位置信息相关信令，使用 HTTP-1、HTTP-2 和 HTTP-3。（§7.5.2.23；正文两段）

## CSC-23：LMS 与 MC 网关处理位置管理信令

CSC-23 连接 LMS 和 MC 网关服务器，用于处理位置管理相关信令，使用 HTTP-1、HTTP-2 和 HTTP-3。（§7.5.2.24；正文两段）

## 适用边界

这三条定义不同参考点，不规定三段必然串联，不定义位置报文或端到端路由。不同安全域是 CSC-21 明列的条件，不能从这里加到 CSC-22 或 CSC-23。SIP-3、HTTP-1 至 HTTP-3 是参考点名，不是协议版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [终端上报和 MC 服务服务器查位置的 CSC-14 与 CSC-15](lms-location-csc-reference-points.md)
- [管理服务器向网关收发配置订阅和通知的 CSC-19 与 CSC-20](../identity/gateway-configuration-subscription-csc.md)
- [互联系统交换信息的保护要求](../identity/interconnected-system-exchange-safeguards.md)
