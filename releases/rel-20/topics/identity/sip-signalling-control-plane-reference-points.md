# SIP 信令控制面：SIP-1、SIP-2、SIP-3

Rel-20 TS 23.280 V20.5.1（Stage 2）§7.5.3 的 SIP 信令控制面。以下是为支持 MC 业务而建立会话的三个参考点。

## SIP-1：信令用户代理与 SIP 核心

SIP-1 连接信令用户代理与 SIP 核心，须采用 TS 23.002 定义的 Gm 参考点，按 MC 业务需要增强，并采用满足 MC 业务支持最低要求的规范配置。SIP-1 满足 TS 23.468 的 GC1 要求。用途包括 SIP 注册、到业务层的认证与安全、事件订阅和通知、组播所用 TMGI 的传递、过载控制、会话管理和媒体协商。（§7.5.3.2；正文及七项用途）

## SIP-2：SIP 核心与 SIP 应用服务器

SIP-2 连接 SIP 核心与 SIP 应用服务器（SIP AS），须采用 TS 23.002 定义的 ISC 和 Ma 参考点。用途包括将 MC 业务 UE 的 SIP 注册通知给 MC 业务服务器、到业务层的认证与安全、事件订阅和通知、组播所用 TMGI 的传递、会话管理和媒体协商。这里列的是注册通知，不是 UE 发起注册。（§7.5.3.3；正文及六项用途）

## SIP-3：一个 SIP 核心与另一个 SIP 核心

SIP-3 连接两个 SIP 核心，须采用 TS 23.002 定义的 Mm 和 ICi 参考点。该条列出事件订阅和通知、会话管理、媒体协商三项用途。（§7.5.3.4；正文及三项用途）

## 适用边界

这里列接口两端、所用参考点与用途，不规定每次业务交互必经三个接口，不等同于注册或认证的消息流程。没有核验 TS 23.002 或 TS 23.468 的外部版本和具体条款；CSC 等业务参考点何时使用哪一段，要查该业务条款。

[规范原文](https://www.3gpp.org/ftp/Specs/archive/23_series/23.280/23280-k51.zip)。

## 相关主题

- [CSC-2：在网组配置的 SIP 订阅与通知](on-network-group-configuration-csc-2.md)
- [CSC-3：业务服务器取组信息的 SIP 接口选择](service-server-group-information-csc-3.md)

[HTTP-1／2／3：HTTP 信令控制面各段的端点](http-signalling-control-plane-reference-points.md)。

[AAA-1／2：SIP 数据库和 Diameter 代理分别接哪一段](aaa-signalling-control-plane-reference-points.md)。

[SIP 身份：私有／公有用户身份、PSI 和 GRUU](sip-identities-and-service-id-mapping.md)。

[在网架构中 SIP 核心与应用层、EPS 的分工](on-network-application-sip-and-bearer-layers.md)。
