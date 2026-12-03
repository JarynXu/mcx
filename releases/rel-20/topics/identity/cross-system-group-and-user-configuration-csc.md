# 跨系统配置：CSC-16 的组配置与 CSC-17 的用户配置

Rel-20 TS 23.280 V20.5.1（Stage 2）。限位于不同安全域的不同 MC 系统之间的 CSC-16、CSC-17 参考点。

## CSC-16：两个组管理服务器共享组配置

CSC-16 连接两个组管理服务器，用于共享可参加互联 MC 业务组呼的 MC 业务组配置。（§7.5.2.16；第 1 段）

## CSC-16：订阅／通知与其他信令分开传送

订阅或通知相关信令用 SIP-2 和 SIP-3 传送与路由；非订阅／通知相关信令用 HTTP-1、HTTP-2 和 HTTP-3。（§7.5.2.16；第 2 段）

## CSC-17：两个配置管理服务器共享用户配置

CSC-17 连接两个配置管理服务器，用于共享获准在两个 MC 系统间迁移的 MC 业务用户配置。（§7.5.2.17；第 1 段）

## CSC-17：本节只列非订阅／通知信令的路径

此类信令用 HTTP-1、HTTP-2 和 HTTP-3 传送与路由。§7.5.2.17 未给出订阅／通知相关信令的路径。（§7.5.2.17；第 2 段）

## 适用边界

§7.5.2.17 只给出 CSC-17 的非订阅／通知信令路径，未在本节指明订阅／通知路径。不套用 CSC-16 的 SIP 参考点，也不据此断言 CSC-17 禁止订阅。HTTP-1 至 HTTP-3 是参考点名，不是协议版本。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [CSC-7：同一安全域的组管理信令](same-security-domain-gms-signalling-csc-7.md)
- [伙伴迁移时读取和订阅用户配置档的流程](partner-migration-profile.md)
- [互联信息交换时的保护要求](interconnected-system-exchange-safeguards.md)
- [终端离网配置使用的 CSC-11 和 CSC-12](offnetwork-csc-reference-points.md)
