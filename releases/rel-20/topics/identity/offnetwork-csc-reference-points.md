# 离网配置接口：CSC-11 与 CSC-12

Rel-20 TS 23.280 V20.5.1。限 CSC-11 与 CSC-12 的离网配置参考点。

## CSC-11 连接配置管理客户端与服务器

MC 服务客户端处于离网状态。 CSC-11 位于 CMC 与 CMS 之间，提供 MC 服务需要的配置。它与 CSC-4 对应，但不支持订阅／通知，因此不要求 SIP-1 或 SIP-2。（§7.5.2.11；main paragraphs）

## CSC-12 连接组管理客户端与服务器

UE 使用离网组配置路径。 CSC-12 位于组管理客户端与组管理服务器之间，用于 MC 服务数据管理的应用信令。它与 CSC-2 对应，但不支持订阅／通知，因此不要求 SIP-1 或 SIP-2。（§7.5.2.12；heading and main paragraphs）

## 两条路径保留非订阅／通知信令的 HTTP 参考点

CSC-11 或 CSC-12 承载非订阅／通知类信令。 按两个离网条款继承的 CSC-4 或 CSC-2，传送与路由须用 HTTP-1 和 HTTP-2。它们是 3GPP 参考点名，不是 HTTP 协议版本。（§7.5.2.11、§7.5.2.12、§7.5.2.3、§7.5.2.5；CSC-11/12 exception paragraphs and CSC-2/4 transport paragraphs）

## 适用边界

条文取消的是这两个参考点的订阅／通知能力和对应 SIP-1／SIP-2 要求，不禁止系统其他交互使用 SIP，也不表示离网配置无需可用连接。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [Stage 3 离线配置、设备状态和连接要求](offline-ue-configuration.md)
- [录制配置的 CSC-4、CSC-5 用途](mcrec-recording-config-csc-reference-points.md)
- [录制目标的配置路径](mcrec-recording-target-configuration.md)
